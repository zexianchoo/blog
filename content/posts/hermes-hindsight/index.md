---
title: "Debugging Hindsight recall in Hermes: source labels and duplicate writes"
date: 2026-11-29
lastmod: 2026-12-21
summary: "A ranked Hindsight result can point to the wrong workshop name. I trace what survives recall and how a lost write receipt can turn one decision into two copies."
description: "A ranked Hindsight result can point to the wrong workshop name. I trace what survives recall and how a lost write receipt can turn one decision into two copies."
tags: ["Hermes", "Hermes Integrations", "Hindsight", "Self-Hosting"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A wrench in a speech bubble stands out among older conversations."
---

I want to print a workshop sign. We spent weeks discussing *Fixing Club*, picked *Repair Lab* in one message and moved on. If I ask Hermes what goes on the sign and it says *Fixing Club*, where do I start debugging?

I’d like to see what Hindsight returned before I start fiddling with the search query. Finding the wrong message and misreading the right pair of messages are two very different bugs.

## Give the losing name every chance to win

Here’s my fictional committee’s paper trail. The dates and notes are illustrative, not a transcript or an actual ranking.

| Evidence date | Note |
| --- | --- |
| May 2 | “Maybe put Fixing Club on the workshop sign?” |
| May 5 | “Here’s the Fixing Club sign mock-up.” |
| May 8 | “Approved for printing: Repair Lab.” |

The first two notes have the exact word *sign*. My favourite one doesn’t. If I ask “what did we decide to put by the door?”, I want ranked recall to find candidates even when the words don’t line up. Then I want to know whether the May 8 note made it into those candidates.

{{< figure class="hermes-figure" src="integration-flow-f81bfa68.svg" width="640" height="346" align="center" alt="The earlier draft and later decision both match the query. Only one settled the name." caption="Relevance finds candidates. A dated, attributable decision gives me a reason to trust the answer." >}}

If I only get the first two, I’ve got a proposal and a mock-up. I’d check whether the approval was retained, eligible for this conversation and retrievable before blaming the model for missing it. I wouldn’t broaden access just to get a better match.

If all three come back, I can ask a much better question: did the answer use “approved for printing”? Swap that phrase for “another idea” and I’d expect the answer to change. May 8 is still the newest note, but now I have two candidates and no decision. That’s the counterexample I’d use to catch a system that just picks the latest date.

## How far can I follow a source label?

The gateway’s `format-recall-provenance.py` makes a small change to the Hindsight plugin. The formatter keeps the result text and the existing mention and occurrence information. It looks for `source` in dictionary metadata and appends a label for a short list of known origins: `chatgpt`, `codex`, `hermes` and `hermes-legacy`. An unrecognised origin gets no suffix.

For example, with no date fragments, the formatted text could look like this:

```text
Approved for printing: Repair Lab. [source: hermes]
```

Now ask “which discussion was that?” I can tell you the origin from that suffix. I can’t tell you which of a dozen discussions in Hermes it came from. I need a resolvable reference to the original evidence for that. And if the recalled text is an extracted fact, I shouldn’t present it as a verbatim quote from the committee.

The same patch changes what gets captured on the way in. It keeps user text, assistant text and the author label, dropping the separate tool-call lines from that capture. Anything the assistant repeats in its own prose is still prose. I wouldn’t treat this as a general-purpose redactor.

I also don’t want a plugin update to silently undo either change. The patch checks the original file digest and expects a single matching fragment. For an already patched file it reverses the substitution in memory and checks the digest again. An unexpected edit stops the patch for review. That’s a maintenance cost I can see at install time rather than discovering it when every source label disappears.

## Did I save it twice?

Suppose I import all three notes on May 10. I want to keep the original evidence dates and stable source identities. Otherwise a retry on May 11 could make an old suggestion look both newer and better corroborated. In the importer tests I kept the provenance stable across replays.

There’s a particularly nice failure case in a **separate** Hindsight document writer, `FamilyDocuments.retain` in `hindsight_documents.py`. The store saves the document, then the transport loses the response. From the caller’s end that looks remarkably like a write that never happened.

Here’s the retry logic in abbreviated pseudocode, after input validation:

```text
existing = read(desired.identifier)
if existing == desired: return success
if existing != expected_previous: stop for conflict
write replacement synchronously
check the receipt and read back the desired document
```

For a new document the expected previous state is absence. On the first attempt the read finds nothing, the write succeeds and the caller gets an error. On retry, rebuilding the same desired document lets the first comparison succeed. No second write. If somebody edited the document in between, neither comparison matches and the writer stops.

`test_replay_after_transport_loses_a_successful_write` interrupts the fake transport after persistence, constructs a fresh writer and retries. The assertion I care about counts `POST` calls across both attempts: **one**. Recreating the writer helps rule out a convenient explanation like “the first object remembered doing it.” This test covers a lost response, not two concurrent writers racing between the read and the replacement.

## An empty memory can look perfectly healthy

In an isolated restore rehearsal I checked the synthetic documents against their expected text, checked retrieval and followed the underlying source references. Those give me three places to look if the sign question goes wrong after a restore. Missing text sends me back to the restored data. Present text that never comes back in recall sends me to retrieval. A useful answer with a dead reference leaves me unable to check the original wording.

On the running chat path I verified explicit ranked recall and a follow-up. Prefetch timed out during that same verification. I keep those results separate because an automatic lookup that didn’t finish tells me nothing about whether the approval exists. The fixtures also covered refusal, timeouts and ordinary turns that didn’t need recall.

“How do I design a sign?” is one of those questions I’m quite happy to answer without excavating the committee minutes. “What did we approve?” is the one where I want the receipt before I pay the printer.

- [Hindsight source](https://github.com/vectorize-io/hindsight)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
