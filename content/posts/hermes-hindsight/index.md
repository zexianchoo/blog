---
title: "Hermes and Hindsight"
date: 2026-11-29
summary: "I wanted to recover an old decision without trusting a surprisingly confident memory of it."
description: "Engineering notes on scoped memory, ranked recall, source attribution, and recovering a memory store."
tags: ["Hermes", "Hermes Integrations", "Hindsight", "Self-Hosting"]
author: "Sean"
draft: false
---

“Did we already decide which sign to use?” feels like the sort of thing a long-running assistant ought to answer. Unfortunately, it’s also the sort of thing an assistant can answer very fluently without finding the original decision.

That’s what I wanted to work on with Hindsight. For this chapter of the Hermes integration series, the entire conversation is made up. Imagine an event committee tried two names for a workshop, then decided to use *Repair Lab* on the sign. A few weeks later someone asks, “What did we settle on for the sign?” There are sensible words in several conversations. I care about the decision, when it was made, and whether I can trace it back to something that actually happened in the example.

## Saving and looking something up are different jobs

Hindsight is an open-source memory service with separate operations for writing evidence and retrieving relevant memories. For an assistant, that gives me an interesting split. I can decide what is useful to retain, then work out how to bring the right part of it back when there’s a relevant question. A recall result can include an attributed piece of evidence instead of just a little bit of prose.

I like this distinction because a conversation has many things that shouldn’t become lasting facts. “Maybe put *Fixing Club* on the sign” is a proposal. “Use *Repair Lab* on the sign” could be the following decision. Storing both sentences as identical preferences would make the later lookup rather less useful than keeping the conversation open.

What I want to carry into storage is enough to understand where an item came from and when it was valid. In a synthetic import that could mean a source record identifier and a date. The latter needs to be the date of the evidence. If I import an old discussion on Tuesday, I don’t want its decision to look like it happened on Tuesday. Import time can be useful in operations. It means something different from the time a decision was made.

This is also where the application needs to know which material was eligible for a particular recall. A model can rank text by meaning. A permission decision has to happen before I let it use restricted text. I kept the checks for what can be retrieved separate from the ranking because the most relevant result can still be one I shouldn’t serve in that context.

## A search term is only an approximation

A person can call the same thing a sign, a poster, a placard, or the thing we’re putting by the door. A lookup that depends on matching the exact original phrase will miss plenty of questions that sound entirely reasonable to me.

Ranked recall gives me a better way to find candidates. I can judge more than the presence of the exact word. I still need to inspect what got returned. A highly ranked memory is evidence that the system found something relevant. It cannot decide whether *Fixing Club* was a rejected draft or the actual decision. Dates and source text still matter.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A question about a sign retrieves two eligible fictional memories. The assistant uses the later confirmed decision and cites its date." caption="Relevance finds candidates. A dated, attributable decision gives me a reason to trust the answer." >}}

A useful answer from the example might say, “The later workshop note says to use *Repair Lab* on the sign.” I can see where the answer came from and why it may differ from an earlier recollection. If the source is ambiguous, I’d rather see the two possibilities than have the assistant blend them into a name neither note mentioned.

I also want to be able to ask “which discussion was that?” without guessing again from scratch. The second turn is a useful test. If attribution disappears after the first answer, I can ask a follow-up and get a confident explanation with no connection to the record I was asking about. The source reference should travel with the result as far as it needs to be usable.

There’s a less exciting part of a ranked system here. If I only show it a small set of eligible documents, the answer may be no match. That may be exactly right. If the service times out, the lookup didn't complete. Those two cases need distinct outcomes for much the same reason as a file search. An unavailable memory service is very weak evidence that nobody ever made the decision.

## Duplicate evidence is a surprisingly useful bug

When I import synthetic conversations, I want to be able to retry a batch without filling the store with multiple copies of the same decision. This matters when something interrupts a job after it writes some records and before it reports success. Starting the import from the beginning is reasonable if the importer can recognize the evidence it already read.

I kept source provenance stable in the importer tests. The same original material should keep its identity on replay. If what’s in the store already matches the upcoming record, the importer has a reason to skip creating a second one. If the next attempt appears to describe different material under the same identity, that needs review instead of being counted as an ordinary successful retry.

This is partly a data-quality problem. If one sentence is copied repeatedly, a recall result can look like several independent records support a fact when there was only one conversation. I would rather teach the importer what it has already processed than ask the model to work out how many of its search results are actually duplicates.

I also like using two dates in an import example. In the fictional committee story, the proposed name comes from one discussion and the decision comes from another. Both can be loaded on the same day without becoming equally recent. That is a small thing to verify, and it affects how useful the answer feels the first time I ask about a change.

## What I leave out matters to the result

I found it helpful to distinguish the message I keep from the fact a retrieval system can derive from it. The message can record that someone offered *Fixing Club* as an idea. An extracted memory might compress that into “workshop sign idea was Fixing Club.” Useful, as long as the word *idea* stays attached. A later note might record the actual decision. The system should be able to point me back to evidence for both rather than replacing one with a tidier summary and losing the context.

A lookup can also surface old or withdrawn material. If the example committee wants an abandoned idea removed from future recommendations, keeping a copy of the original words in a different index can make it show up again when I least expect it. The design work I cared about was making the lookup depend on eligible evidence whose source can still be identified. I’d rather get a short “I don’t have a current source for that” than discover that the same withdrawn item can live on in a distilled answer.

I don’t expect memory to answer every ordinary question. If I ask for the weather, loading up the name of an old workshop is probably going to be a waste of context for everyone involved. Even within the synthetic committee example, “how do I design a sign?” is a different request from “what did we decide to put on this sign?” The first might use no memory at all. The second is where I want the ranked lookup to help.

## The result needs enough detail for me to disagree

One of the more useful results is two genuinely competing pieces of evidence. Suppose the workshop notes mention one name in a planning document and another in a later design file. The assistant shouldn’t just return the second one because it’s more recent if neither note says who approved it. It can show both dates, mention the difference and ask whether there’s another decision record. That is still a useful answer. It reduces the search space and preserves the reason I’m uncertain.

A fixture for that case needs more than one perfect record and one unrelated record. If I seed equally plausible candidates and a later decided version, I can look for whether the explanation uses the evidence that distinguishes them. I also want to see the no-result case after deliberately removing the supporting record. The answer should get weaker when the evidence gets weaker. It is very easy to make a useful-looking demo in which there was only one possible answer.

What I’d keep from the project is this kind of test design. For memory, guessing the right words is a rather low standard. Recovering a dated, attributable decision through the tool, then showing why the answer changes when I take away the evidence, is the more interesting thing to prove.

## I wanted to test restore, too

A service can be ready while its useful records are missing or inaccessible. That gets especially interesting for memory because the empty version may still respond. “I don’t remember anything about that” is a normal-looking answer even if the actual issue is that the data didn’t make it into a restored instance.

In an isolated restore rehearsal, I checked that the fixture documents were present and matched their expected text. I also checked retrieval and that the underlying source references resolved. Those answer different questions. A row can exist without being retrievable in the way the application uses it. A search result can contain text and still point to evidence I can’t look up.

The restore checks used invented data and the memory store’s actual backing services. I wanted a data test without dragging an actual conversation through yet another copy just to prove the backup works. There’s plenty to verify with a handful of synthetic records if they include the awkward cases, such as two similarly worded suggestions, a decision, and a date that should survive replay.

A bulk import or another client adds a new acceptance test. A synthetic record recalled from one chat tells me something useful about that route. It is not evidence that every client can connect, that each unrelated workspace gets the intended result, or that an importer has finished processing a collection. I keep those questions open until I’ve exercised the relevant path.

## What I observed with the running integration

I verified an explicit ranked recall and a follow-up through the running chat path. A prefetch attempt timed out in the same verification, so I kept that behavior separate from the explicit lookup that worked. I’m much more comfortable saying “this recall path worked” than saying “the assistant always remembers.” One of those statements is something I can actually check.

The other checks used fixtures around the tool and retrieval path. I could observe how a result was attributed, what happened if the memory service refused or timed out, and whether a casual turn needed to call recall at all. Those checks also made one of the tradeoffs fairly obvious. Putting recall behind every ordinary reply can add time and pull irrelevant history into questions that have nothing to do with it. Waiting for a useful question can be more predictable, but it also means I need the assistant to recognize when there’s something to look up.

What I wanted at the beginning was a better answer to a tiny question about the past. It turns out that the answer needs a lot of work before the assistant talks. The source has to be eligible, the evidence has to remain attributable, and the integration has to admit when the lookup couldn’t finish. With those in place, “the note says *Repair Lab*” is finally a fairly simple thing to say.

- [Hindsight source](https://github.com/vectorize-io/hindsight)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
