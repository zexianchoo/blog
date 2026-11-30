---
title: "Hermes and Homebox"
date: 2026-11-29
summary: "Looking up the spare filter and deciding that a photo proves I own one are two very different jobs."
description: "An inventory integration with separate paths for Homebox lookup, photo and receipt drafts, and verified saves."
tags: ["Hermes", "Hermes Integrations", "Homebox", "Self-Hosting"]
author: "Sean"
draft: false
---

Homebox answers a question I have with a fairly predictable frequency. I know I bought the spare thing. I have no idea where I put it.

I wanted to try that question from Hermes, which is the easy part to explain. The more interesting part is the opposite direction. How does a useful item arrive in an inventory in the first place? A typed lookup starts from an existing record. A photo, a walkthrough, or a receipt starts from evidence that may be incomplete or out of date. I ended up wanting separate paths because the same chat box hides that difference very well.

For this post, the item is a completely invented spare filter. Its box, label and receipt are invented too. The only location in the example is a bin in a pretend storage room. This is one chapter of the Hermes integration series.

## Start with the record that already exists

Homebox organizes inventory into items and locations. That’s already enough structure to answer “where’s the spare filter?” The assistant needs a small search and possibly one item lookup. If the search returns two filters, with one under a desk and another in spare supplies, I can pick the one I meant.

The result needs to reflect the quality of the inventory. If Homebox has the filter and its location is blank, I want the assistant to say it found the item and doesn’t know the location. That’s still a useful match. If Homebox is unavailable, it couldn’t check at all. It’s tempting to combine those into “I couldn’t find where it is,” but the next thing I do is different in each case. One sends me to the app to fill in a missing field. The other sends me to check whether the app is up.

A location can also be a path rather than a label. “Spare supplies” is much more useful when I can distinguish the bin in the storage room from a bin with the same name elsewhere. A lookup can return the saved location context without handing the model a full copy of the inventory tree. The data that would help me decide among these matches usually fits in one reply.

One of the reasons I kept this as a lookup is that it’s easy to set a useful expectation for it. A phrase in chat can be broad. The operation can be small. I don’t need a guess at my entire collection to answer a question about one item.

## A warm connection is still a scoped lookup

An early version spent work preparing the connection on each request. That made the overhead of a one-item lookup much more noticeable than the search itself. I worked on keeping the Homebox lookup path warm so a request could reuse a prepared session. I still wanted every call to be handled on its own merits.

There’s a distinction here I had to keep in mind when testing. Reusing the setup needed for a request is different from reusing yesterday’s record. If I moved the filter in Homebox, the next result still needs a way to reflect that change. If access is no longer valid, a previously usable connection doesn’t make the next request legitimate. The warm path is useful because it avoids work that can be shared. A successful old lookup is very weak evidence for what’s in the app now.

I exercised the existing-item path through the running integration and used controlled fixtures for broad queries, empty fields and service failures. The real request gave me evidence that the tool could reach Homebox and return recorded item information. The fixtures are how I checked the cases I’d never want to manufacture in my own inventory just to see how the chat looks.

One shortcut I’m glad I avoided is making the assistant retrieve all details first and then decide what to mention. Search can return just enough to choose a record. The item detail path can answer a narrower follow-up. Thinking in two calls made both outputs easier to reason about.

## A photo should produce a draft

Now suppose I send Hermes a photo of the pretend filter box. The picture provides evidence that a box was in front of the camera. It might show a printed size and part of a product name. It can’t reliably tell whether the box is full, whether I still own it, or whether there is already an inventory record for it. A label on the box also doesn’t tell me where I’m going to put it after I take the picture.

I split media intake into extraction and review. The preview can suggest an item name and carry notes about what it saw. If the print is too blurry, I want that uncertainty to survive as an incomplete field. The temptation in a nice-looking demo is to make every card feel filled out. A blank field is much easier to correct than a confident transcription that happens to be wrong.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A fictional Homebox photo yields evidence and a proposed item. A review can change or discard the draft before any separate save." caption="Image evidence is enough to propose an item. It takes another decision to add it to the inventory." >}}

Video makes this more obvious. The camera can pass the same object twice, stop on a label, and then point at a dark shelf. Three frames with the filter in them are still evidence of one visible box. I tested photos and walkthroughs with synthetic material so I could check that they produced the expected drafts. I also tested a photo that was just part of an ordinary chat. That control mattered. Sending a photo and asking for inventory intake need to remain two different things.

I leave the photo or video-derived entry in review unless a distinct save path can prove what it did. A draft has no business saying that Homebox now contains the item. That is a second test, with different evidence and failure cases.

## A receipt is evidence of a purchase

A receipt can tell me what was bought. It has less to say about whether I still own it, where it is now, or whether someone returned it. Even a clean line item can represent a multipack, an accessory already counted under something else, or a consumable I don’t care to inventory.

One path I worked on takes candidate line items from receipt material and turns them into reviewable proposals. In a fixture, the pretend receipt might say “air filter, pack of two.” The question is whether I want one inventory record representing the pack or some other way of tracking it. The source can provide the quantity on paper. It can’t choose how I want the record represented.

There’s also a project-boundary question buried in receipt capture. The intake may see information that the inventory record never needs. A named item and a reference to the source can be enough. Feeding a full document into every step can make it harder to know what the later steps are supposed to retain. It also makes it much more awkward to debug with synthetic examples, which are what I wanted to use for this post.

A particularly boring test that turned out to matter is submitting the same evidence again. If the review already produced one saved record, a replay should give me a way to recover that outcome. If the item was only previewed, the workflow should still be able to tell me it’s a draft. Those states need different language even if the proposed name looks exactly the same.

## Matching people’s names for things

An inventory is only as helpful as the names I’m willing to enter into it. The fictional filter might be “air filter,” “desk purifier spare,” or a manufacturer name printed on the box. A user may remember any one of those words. An assistant can try a narrower query or ask a follow-up, but I don’t want it to pick an item on the strength of a plausible-sounding name if Homebox returns several.

For the lookup I care about whether the item is unique and whether there’s a usable location. For the intake I care about whether we have evidence for each field. It’s tempting to reuse the same result for both because each has a title and location. The title in the first result refers to a saved object. In the second it could be a suggestion from an image. I wanted the UI and chat output to let me see that difference as soon as I look at the card.

This is also why the normal Homebox interface remains useful. Once we know which filter the question was about, I can inspect or correct the actual record there. If I move the item, I can also update the saved location without revisiting the photo I took when I first entered it. An intake is a snapshot of the evidence, not something I want to consult every time I look at a location.

## A useful fixture has a boring control case

For my pretend item photo I’d test an inventory caption and another photo described with an ordinary chat caption. The first should enter the inventory draft path. The other should stay in the ordinary image path. I’d also include a follow-up that refers to the first image. That exercises the case where the intent and the media aren't on the same message. The tests are much less convincing if the two types of photos always arrive on entirely separate conversations.

I don’t need to write anything to tell whether the routing is working. A recognizable draft and the absence of a saved row give me a useful proof for that stage. The later approval and save can get a separate test. Giving myself a way to test each half turns out to be useful when a media provider succeeds at transcription and something else gets stuck delivering the preview.

## Four replies I want to be able to tell apart

| Stage | What the reply should let me do |
| --- | --- |
| Found an existing record | Open or identify that specific Homebox item. |
| Proposed an item from evidence | Review the fields and change or discard them. |
| Caught a possible duplicate | Compare the old item with the proposal. |
| Saved the record | Find the saved record in the inventory. |

A failed conversion, a missing location and an unavailable inventory are also useful distinctions. I can retry a failed conversion with a clearer image. I can fill in a missing location. I can repair or wait for an unavailable search. Which response I want depends on the result of the specific operation.

I checked the running lookup and used isolated examples to exercise media routing and the draft response. The controlled media tests could distinguish the ordinary photo from an explicitly requested inventory preview and check the output. I keep that evidence separate from claims about creating items. There are also intake paths at different stages of release. I’d use the app’s actual record or a fixture result to verify each write path on its own.

The integration made me think much more about the moment when evidence becomes state. A location returned by Homebox is a statement about what’s currently recorded. A photo or a receipt can be good evidence for a new record. I still want to be able to tell which one I’m looking at. As much fun as it is to make a bot that recognizes the filter box, the sensible version is a bot that recognizes the box, asks about the missing location, and leaves me with a record I can find later.

- [Homebox source](https://github.com/sysadminsmedia/homebox)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
