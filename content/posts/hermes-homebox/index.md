---
title: "How Hermes resolves duplicate Homebox names and reviews photo drafts"
date: 2026-11-29
lastmod: 2026-12-21
summary: "Two filters in two bins called Storage explain why I check full location paths, defer photo reads and keep video sightings separate from inventory counts."
description: "Two filters in two bins called Storage explain why I check full location paths, defer photo reads and keep video sightings separate from inventory counts."
tags: ["Hermes", "Hermes Integrations", "Homebox", "Self-Hosting"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A pleated filter emerges from a box between storage drawers."
---

I know I bought the spare filter. I even went to the trouble of putting it in Homebox. I ask Hermes where it is and the answer is “Storage”.

Brilliant. Which Storage?

Here’s my fictional inventory for debugging that question. I’ve managed to give two items the same name and two bins the same name. I can see myself doing both.

| Item | Saved location |
| --- | --- |
| Spare filter | Office / Storage |
| Spare filter | Garage / Storage |
| Spare filter housing | Garage / Workbench |

If I ask for a photo of the spare filter, **how many attachments should the integration fetch?** My favourite assertion in the lookup tests says zero.

## The housing disappears first

In `receipts_homebox/lookup.py`, `item_details` asks Homebox for up to five pages of search results. It skips archived records and locations, then checks whether the query occurs in the item name, ignoring case. It gets the path from the inventory placement map, falling back to the parent name.

Here’s the tiny bit of Python that changes what I see next:

```python
matches = exact or matches
```

If all three rows above come back for “spare filter”, the two exact names win. The housing drops out. Searching for just “filter” would keep all three because none has that exact name.

The order matters. The area filter runs *before* that line. Here’s how I’d trace the same illustrative query with different areas:

| Area supplied | Candidates after filtering and exact-name preference |
| --- | --- |
| None | Both filters |
| `Storage` | Still both filters |
| `office / storage` | The office filter |
| `Workbench` | The housing, the only remaining substring match |

That last one is worth remembering if I get a very confident answer about the wrong spare part. The code trims and case-folds the components of the path, then accepts either the full path or its last component. It doesn’t know what a filter does.

With multiple matches the tool returns `ambiguous` and up to eight choices, each with a name, area and selection ID. The duplicate-name test in `test_item_details.py` checks that neither the detail read nor the attachment read happens yet. A follow-up selection narrows the search to a specific ID. The detail read checks the returned ID and rejects archived items and locations again.

I spent time keeping the lookup connection warm because setting it up for every question was annoying. I still want the next call to check access and look up the item again. If I moved the box to the garage in Homebox, yesterday’s answer is actively unhelpful.

## A saved photo and a photo I just sent

Once I’ve picked the office filter, I can ask for its saved photo. The fixture checks that the primary attachment comes back as a JPEG with no EXIF data and a longest side of at most 1,000 pixels. A bad image leaves the item details intact with `photo_status` set to `unavailable`. I can still go look in the office.

Sending Hermes a picture of a box goes the other way. I might want to inventory it. I might just want help reading the tiny print. I tested an ordinary chat photo alongside explicitly requested inventory previews so the presence of an image alone wouldn’t count as a request to add something.

{{< figure class="hermes-figure" src="integration-flow-2b3a6d9e.svg" width="640" height="382" align="center" alt="A photo supplies a candidate name. A person still has to review the location and save." caption="Image evidence is enough to propose an item. It takes another decision to add it to the inventory." >}}

For intake, the location problem comes back. The placement test in `test_observations.py` supplies two paths ending in the same label. A bare label leaves the choice unset and returns the alternatives. A full path picks one. A perfectly legible box can still give me a draft with a missing location.

## How many boxes did I walk past?

Imagine I pan across the office shelf, stop to read the label and come back to it on my way out. Counting the frames containing a filter would make my inventory depend on how slowly I walk.

The video tests use timestamped samples, check that audio and metadata are stripped and account for spans the vision step didn’t observe. The observation fixture has a nice concrete example: a TV seen at 0 and 2,000 milliseconds ends up as one object with two sightings. Another test flags uncertain quantities when repeated observations lack overlapping tracks. If the camera loses sight of the box, I’d like to review whether it came back to the same one.

Now add a fictional receipt line, “air filter, pack of two”. That gives me a purchase quantity. I might track the sealed pack as one item, or I might already have used one filter. The receipt intake can propose a line item for review. I still have to decide what’s actually on the shelf and whether either existing record covers it.

I exercised lookup against the running integration and used controlled cases for missing fields, broad searches and service failures. I used synthetic photos and walkthroughs for the draft path. A preview tells me the media reached the right place. To verify a save I’d look for the resulting Homebox record, then replay the same evidence and check that I still had just that record. I’m not counting a good-looking preview as that test.

- [Homebox source](https://github.com/sysadminsmedia/homebox)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
