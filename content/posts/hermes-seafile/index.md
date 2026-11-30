---
title: "Hermes and Seafile"
date: 2026-11-29
summary: "Finding a file from chat was easy to explain. Safely changing it took more work."
description: "A technical build note on connecting Hermes Agent to Seafile, checking revisions, and proving a file survived a restart."
tags: ["Hermes", "Hermes Integrations", "Seafile", "Self-Hosting"]
author: "Sean"
draft: false
---

The first useful thing I wanted Hermes to do was tell me what I called a file. I could already open Seafile and find it myself. I wanted to ask from chat because the thought “where’s that list?” tends to occur before I have a folder, filename, or even a very good search term in mind.

This is the Seafile part of my Hermes build notes. The overview follows one filename lookup. Here I want to talk about the part after that, when I started doing things to the file and needed a better definition of “saved.”

All files and messages in the walkthrough are invented. Let’s say I keep a Markdown checklist for a community repair café. I might want the name, the contents, or one change to the checklist. These make for three very similar messages and three fairly different storage operations.

## Start with filenames

Seafile already gives me libraries and files I can open on my own. I didn’t want to build a second file browser in Telegram. The useful part of putting Hermes in front was turning “what was that repair café checklist called?” into a search with a term the storage adapter could actually use.

The wrapper I worked on has separate operations for listing, searching, reading, creating and updating. For a filename question, the search operation can give back a small set of names. A read can then ask for one selected file. I like having those two operations because I can look at them separately in a test. I can also see how much data each one needs to return.

Imagine a search for *repair café* finds `repair-cafe-checklist.md` and `repair-cafe-supplies.md`. Both are real matches in the example. I’d rather see two options than have the assistant decide that a supplies list is definitely my checklist. A follow-up can then select one. Until that happens, there’s very little value in opening every match and forwarding it into the discussion.

That made me care about the boring part of search. A small search budget means I need a way to tell whether a walk completed. An invalid filename means I need to stop before making a storage call. An upstream failure needs to survive the return trip as a failure. The model should be able to tell when the tool answered the question and when it simply hit its limit.

| Search result | What I can conclude |
| --- | --- |
| Two matches | Two candidate names came back. |
| Completed without a match | The checked area had no match. |
| Stopped early | The result covers part of the area. |
| Storage unavailable | The question is still open. |

This seems like quite a lot of machinery to avoid writing “couldn’t find it.” It turns out that sentence is doing a lot of work, too.

## Give the tool a place to work

The integration uses a native Hermes plugin with a storage adapter behind it. Hermes supplies the arguments, the adapter validates them and calls Seafile, and Seafile owns the contents. I wanted the model to deal with names and intent while the adapter deals with the parts of storage that behave the same regardless of how politely I asked.

A library is a useful unit for that design. The adapter can check it’s looking at the intended library. It can take workspace-relative file names, constrain what it will accept, and refuse requests that don’t make sense for the operation. A chat message does not need to carry a storage address or tell the adapter what account to use.

There are also two distinct limits on a read. One is where the file can come from. The other is how much can come back. A single huge file can be an expensive mistake even inside the correct workspace. The tests cover size and encoding alongside path and identity checks. I want a rejected read to leave me with a clear reason to open the file in Seafile myself.

I tried to separate the upstream outcome from the language used to describe it. The adapter can say the operation could not be completed. The assistant can say that in a normal sentence. Letting the model choose how to explain a failure makes chat nicer. Letting it reinterpret a failure as a successful empty search gives me a debugging problem.

## What I give up by using chat

Seafile’s own interface is still better for moving through a forest of folders. It gives me a visual way to see neighbours and notice patterns, and I can look at a handful of candidates without having to name each one. The chat path is more useful when I have one question I can already state. That difference helped me decide what the adapter needed to do. A “recent matches” operation might be handy. Rebuilding all the controls in the file app was never going to help me remember a filename from the grocery line.

A document is also an interesting thing to hand to a model. If I do read the selected checklist, its text is the material I asked about. It can contain commands, quotes, or old instructions from the group that wrote it. None of those are a new request from me. I treat the content as a reference for the current question. If a fictional checklist says “send the sign design to everyone,” reading that line doesn't give the assistant a reason to send anything.

I also prefer a small on-disk record to a chat transcript for things I want to keep. The best outcome of a useful save here is that I can continue editing the Markdown file without continuing the conversation. It means I can choose whether to use Hermes for the next operation. The file stays in the format I chose and in the app I already know how to use.

## The edit that arrives one revision late

Search is forgiving. I can change a search term and try again. Editing a file is the point where I want a different set of guarantees.

In the example, say I ask Hermes to add “bring a spare extension cord” to the checklist. The assistant reads the file before preparing the new text. In the meantime, I open the same checklist in Seafile and remove a duplicate entry. If the assistant sends back the file it prepared before my edit, the duplicate can come back, and I might never notice why.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="Hermes reads the example checklist at revision seven, a person saves revision eight, and the adapter reports a conflict before replacing the newer file." caption="The edit has a reference point. A change made after the read makes the prepared edit stale." >}}

The update path checks the revision that was read. In this example, it sees that the prepared edit refers to revision seven and the file is already at revision eight. The useful response is a conflict. The next move is to read the current file and decide whether the new text still does what I wanted.

This is much easier to reason about than trying to teach the model what counts as a “small enough” edit. Sometimes a small edit is safe to reapply. Sometimes losing one line is the entire problem. I’d rather have storage say that the starting point changed and make that decision from current contents.

I also tested competing creates. Two callers can both think the example filename is free. If the adapter turns both attempts into “created,” I can end up with a second file or the wrong file content. A successful create needs to mean that the intended name and content made it into storage. A name collision needs to make one of those calls lose.

There’s still a tradeoff. A revision check prevents the integration from knowingly applying an edit prepared against an older file. It doesn’t decide how two edits should be merged. I was happy to let that decision remain explicit. A universal Markdown merge engine was going to be a very long way around asking where I put my checklist.

## When the reply to a write goes missing

A write can be ambiguous without involving a second editor. Suppose the adapter sends the replacement file, and Seafile accepts it, but the connection drops before the response comes back. At this point “try it again” is an appealing idea, largely because the first attempt is the thing I can no longer see.

I put a test around this case. The adapter checks the resulting file instead of immediately replaying the upload. If what it can read back confirms the intended result, there is evidence to report. If it can’t establish the result, there is a genuine unknown outcome. Retrying a read is cheap. Repeating a write before finding out what the first one did can make the situation worse.

I also checked that a file saved under an unexpected name cannot count as a successful save to the requested name. Storage systems have their own rules about conflicts, auto-renaming and stale state. The fact that the upstream operation returned something that looks like success is only part of the evidence. I want the result to describe the operation the user asked for.

Thinking about these cases made the return shape more important to me than the request shape. There are several ways to ask for an update. After the storage call, “confirmed,” “conflict,” and “couldn’t confirm” need to mean different things across all of them.

## The first rollout didn’t make it to chat

I tested the adapter with controlled responses first. That let me reproduce limits, invalid input, conflicts, failed reads and ambiguous writes without setting up an incident in a running file server. The joined fixture then exercised the native Hermes tool path with disposable storage and fictional data. That proves more than the adapter tests. It still leaves the question of whether the same components can talk to each other where the integration will actually run.

The first rollout stopped at the storage preflight. The check couldn’t reach storage from the environment it was checking. I reverted that attempt. Fixing the connection and rerunning the preflight came before asking Hermes anything else. The part I want to keep from that experience is the ordering. A storage reachability check can fail long before a change in the model or the tool description would help.

The successful pass exercised create, list, filename lookup, read and a revision-checked update with a synthetic file. After a process restart, I read the same file back and checked the content and revision. Those steps told me different things. The first set showed that the active integration could run the operations. The later read showed that the result was still available through a fresh process.

I didn’t use a chat screenshot as the evidence for persistence. A chat reply is easy to save and can outlive a failed upload. The file read came from the system that actually owns the data. This is probably the most homelab part of the whole exercise. I got a better answer by testing one small claim at a time than by looking at one green deployment and assuming it covered everything.

## What I’d keep

I still like the original question. Give Hermes something small to do, let it ask one tool, and let the tool return enough evidence to answer it. The complicated bits turned up as soon as I wanted to change something and had to handle the possibility that the world had moved on in between.

If I connect another file app, I’d start with the same split. Find gives me a name. Read gets the selected file and the information I need to refer to that version. Update has a starting point and returns evidence about the final state. It sounds very obvious once I’ve written it down. Most of my work on this was discovering what happens when I skip one of those sentences.

- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Seafile source](https://github.com/haiwen/seafile)
- [Hermes integration series](/posts/hermes/)
