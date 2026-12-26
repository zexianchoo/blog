---
title: "Booking a Google Calendar slot from Hermes after a lost reply"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I walk through a 30-minute availability search, the conflict check at confirmation and why a missing event can still block another booking."
description: "I walk through a 30-minute availability search, the conflict check at confirmation and why a missing event can still block another booking."
tags: ["Hermes", "Hermes Integrations", "Google Calendar", "APIs"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A clock with half its face highlighted overlaps a calendar."
---

“Do I have half an hour tomorrow morning?”

If the answer is yes, great. Please don’t put a meeting called *Half an hour* on my calendar.

I used a fictional bike workshop to exercise the Google Calendar integration. I want thirty minutes to check the brakes. The awkward question comes after I pick a slot, confirm it and get no reply: **if the next calendar read shows nothing, can I safely book it again?**

My candidate deliberately leaves that slot in limbo. Here’s how it gets there.

## Finding half an hour with a cursor

Take an illustrative 09:00 to 11:00 search with one busy interval, 09:30 to 10:00. I only need busy times for this. I don’t particularly want an assistant reading meeting descriptions to work out how long a brake inspection takes.

The availability loop in `hermes_google_calendar/broker.py` has a neat little trick. It appends a zero-length busy interval at the end of the window. That gives the last gap exactly the same treatment as the first.

```text
Pseudocode for a search with a duration:
  cursor = window start
  for begin, finish in busy intervals followed by (end, end):
      while cursor + duration <= begin and fewer than 3 slots:
          offer [cursor, cursor + duration)
          advance cursor by duration
      cursor = max(cursor, finish)
```

At 09:00 the `<=` lets me finish exactly as the 09:30 appointment starts. The cursor jumps to 10:00. The artificial 11:00 boundary then yields 10:00 and 10:30. Without that last iteration I’d lose an entire free hour. On a completely empty calendar I’d lose the whole morning.

These are up to three non-overlapping suggestions, so 10:15 won’t appear even though it fits. The duration must be an integer from 1 to 720 minutes. Leave it out and I get busy intervals without suggested slots. Times come back with offsets in the requested zone. A failed availability read doesn’t give me an empty morning to fill.

## What exactly did I agree to?

I used a TodoChoo task as a possible source for the event title. If the choice is between checking the brakes and checking the workshop posters, I’d rather settle that before seeing the preview. The calendar only needs the chosen title.

The preview stores a serialized private, busy event with no guests. The binding and originating message determine the event ID. Ask for the same preview again while it’s pending and I can get the same confirmation code. Change the title or time under that same identity and I get `preview_changed` instead.

{{< figure class="hermes-figure" src="integration-flow-a6ff8271.svg" width="640" height="402" align="center" alt="Check availability again after confirmation. Only a free slot can be booked." caption="An available slot, an accepted proposal, and a saved event each have their own evidence." >}}

Confirmation needs a later message. A pending preview expires after 15 minutes or at the start of the event, whichever comes first. If I choose 09:00 and someone books it before I confirm, the fresh busy check records a conflict. Even if they immediately cancel, repeating my confirmation still gets `slot_conflict`. I need a new preview. I didn’t agree to 10:00.

There’s still a race between the last busy read and the provider insert. Neither the preview nor the local SQLite transaction locks somebody else’s calendar client out of that gap.

## The one line I’d look for after a timeout

I’d check whether the preview reached `attempted`. The broker commits that state **before** calling the provider. Here’s an illustrative failure trace for the 09:00 slot:

```text
local       pending -> attempted, commit
provider    creates 09:00 to 09:30 event
network     insert reply lost
broker      fetch event by the draft’s ID
```

Even a normal insert goes through that last read. `reconcile` checks the ID and a private operation marker, confirmed status, title, start and end instants, privacy, busy status and absence of attendees. A match lets it save a receipt and mark the preview `complete`. A repeat confirmation can now return the receipt without another insert.

Suppose that read fails, returns no event or finds the right ID with the wrong marker. I get `calendar_outcome_unknown`. A retry of the same confirmation goes straight back to reconciliation. A different proposal for 09:15 to 09:45 also gets blocked because it overlaps an unresolved attempt on the same binding. One starting at 09:30 clears that particular check because the comparison uses strict inequalities at both ends.

The cost is easiest to see if the broker dies just after committing `attempted` and *before* sending anything. The event might never have existed. The retry still won’t insert it. I’d rather have to investigate that gap than have a timeout turn into permission to book twice.

## The bug that needed an open conversation

The simulated provider tests in `test_calendar.py` cover competing confirmations after a lost response, a wrong marker, a permanently ambiguous result, expiry and replay after restart. They can count inserts. They can’t tell me whether Hermes will even have the confirmation tool available.

I hit that one exercising direct tool schemas through the actual messaging path with a scripted model. Preview worked. On the next turn in the already open conversation, the tool list was missing what I needed to confirm. Starting a fresh conversation for each half would have hidden the problem. Keeping the tools available through the warm session let the review and confirmation work together in the retest.

That’s evidence for the candidate with a synthetic schedule. I haven’t counted it as an authorized write to a live Google Calendar, or as proof that a model will always interpret “tomorrow morning” the way I do.

- [Google Calendar Freebusy API](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
- [Google Calendar Events API](https://developers.google.com/workspace/calendar/api/v3/reference/events)
- [Hermes integration series](/posts/hermes/)
