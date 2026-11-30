---
title: "Hermes and Google Calendar"
date: 2026-11-29
summary: "Finding half an hour, showing me a proposal, and actually booking it are three different things."
description: "A technical build note on calendar availability, confirmed event drafts, retries, and provider readback."
tags: ["Hermes", "Hermes Integrations", "Google Calendar", "APIs"]
author: "Sean"
draft: false
---

I wanted to try asking Hermes, “Do I have half an hour tomorrow morning?” This is very close to the question I already ask myself while staring at a calendar. It’s also dangerously close to “put something on my calendar,” which is where I wanted the integration to slow down and show me what it thought I meant.

This chapter of the Hermes integration series covers a calendar candidate and what I verified with test data. Everything in the walkthrough is fictional. Imagine I’m planning a short brake inspection for a bicycle I’m fixing for a community workshop. I want time for the work. I have no reason to invite anyone, send a message, or let the assistant infer the rest of my schedule.

## Availability is a window with holes in it

Google Calendar can report busy ranges. That’s a better starting point for “when am I free?” than asking the model to read a whole day’s worth of event descriptions. The integration can work from intervals. The assistant can translate “tomorrow morning” into the kind of request a person might make. The time handling needs to belong somewhere more predictable than that.

Say the fictional range runs from 9:00 to 11:00, with one busy block from 9:30 to 10:00. A 30-minute request fits at 9:00. Another fits at 10:00. The interpretation of the boundaries matters. If the first appointment starts at 9:30, I can fit something that ends at 9:30. I don’t want to count the shared edge as an overlap.

There are uninteresting ways for this to go wrong, which is exactly why I wanted tests for them. A range might be backwards. A duration might be larger than the requested window. The source might report part of the requested set and fail on the rest. If I can’t confirm the schedule for the requested window, I want the result to explain the gap, rather than quietly treating the missing part as free time.

I also want the resulting times shown in the calendar’s intended timezone. A start time and offset together tell me much more about what will be saved than the phrase “tomorrow at nine.” The calendar service and the adapter can keep a stable meaning for those values across sessions. The next user turn can then refer to the actual proposal without inventing a second interpretation of *tomorrow*.

## A suggested time isn't an event

Picking a space on a calendar and creating an event are different operations. The first gives me information. The second changes what I see the next time I open the app.

I designed the create flow around a preview. It shows the title and time the integration intends to save. I get to see those values before the application can make the change. If I ask for a different title or choose a different slot, that means preparing a new proposal. I don’t want the words “yes, that looks right” to refer to an event the assistant silently rebuilt after showing me something else.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A fictional free slot leads to a reviewable event proposal, an explicit confirmation, and a readback of the event saved by Google Calendar." caption="An available slot, an accepted proposal, and a saved event each have their own evidence." >}}

This is particularly useful when the title comes from another application. The fixture used a TodoChoo task as a title candidate. If the query returns multiple tasks, I want the assistant to ask which one I mean. I’d be fairly surprised to see a calendar entry called *check the workshop posters* when I wanted to check the bicycle brakes. A selected task supplies a title. It does not have to become a complicated cross-app object before I can use it.

I also differentiate a personal time block from something that contacts another person. In the example I’m putting a note on a calendar I use. An invitation can have side effects beyond that calendar. It deserves a different workflow, including showing who would receive it and agreeing to the send. In this candidate, the fixture exercises event creation without attendees.

## The slot can disappear while I look at it

There’s a small gap between the moment I see the proposal and the moment I decide to use it. If another event is added in that gap, the proposal can still look perfectly reasonable in chat and be wrong for the current calendar.

So the confirmation path needs a conflict check. In my example, the bike inspection was proposed for 9:00. Someone changes the schedule before I confirm. The right answer is that the slot needs another look. Automatically moving it to 10:00 would be convenient until 10:00 is on the wrong side of a change in my plans. I want a new proposal I can recognize and evaluate.

This is also why I wanted proposals to expire. The thread might persist for days. An old message is useful history, but confirming an old preview should not be a way of bringing back its original interpretation of a relative date. If I find yesterday’s conversation later, the operation can make me ask again and pick a slot with current data.

Here’s the distinction I’m after.

| What changed | What I want to happen |
| --- | --- |
| Same proposal, same slot | Continue with the confirmed request. |
| I want a different time | Show a new proposal. |
| Another event took the slot | Ask me to choose again. |
| The proposal is too old | Recheck against the current calendar. |

I don’t need the assistant to decide how to repair every rejected proposal by itself. If it gives me enough information to make the next decision, I’m generally quite happy.

## Time on the calendar has several forms

A timed event can tell me when it begins and ends with offsets. An all-day event is usually represented as calendar dates. A phrase such as “tomorrow morning” is a third thing. It belongs to the conversation until it gets mapped to a window. I wanted the examples to make those differences visible because they are annoyingly easy to mix when everything is printed as a string.

In a fictional test I’d look for half an hour at the boundary of a busy block. Then I’d move the same test to a date where the local clock jumps. The start and end of the search should still refer to a meaningful local period. There isn’t much benefit to an elegant-looking availability chart if it quietly returned the wrong hour because the fixture host happens to be in a different timezone from the calendar.

I also want to confirm the window the person actually asked about. If I requested a time between nine and eleven, a perfectly good slot in the afternoon is a different answer. The tool can tell me none of the checked slots fit. The assistant can then ask if I want it to look further. Expanding the range automatically might be useful someday, but I want the result to show that something changed before treating the new range as the original question.

## The part that stays in the calendar

Once an event has been saved, I want to open the calendar and see what I confirmed. The assistant shouldn't have to keep a second model of every event it created. The useful part to retain for retries is enough evidence to identify the operation and the result it got back. The calendar application remains the authority on what exists now.

That’s helpful because people edit their own calendars. I could move the inspection in the actual calendar app fifteen minutes after creating it through Hermes. A repeat notification about the original operation can identify what it did. It shouldn't write the original event again or describe the old start time as a current calendar fact. If I ask a new availability question, that needs a fresh read.

I separated these cases in the design so that a live retry would never need to guess what the conversation meant days later. The useful unit for creation is one specific confirmed proposal. The useful unit for availability is one specified window. Making both states explicit costs a little bit of interface work. It also gives me a much more pleasant place to start when I have to figure out why I ended up with the wrong half hour.

## The same confirmation can arrive twice

There’s also a delivery problem. What if I confirm an event, the service accepts it, and the reply goes missing? If a second attempt submits another event, I get two blocks for one bike. If the assistant gives up and says it failed, I might manually add another event without realizing the first one is already there.

The candidate keeps a durable record for the confirmed operation. A repeat can recover the existing result. The provider can also be read after an uncertain response so the integration can check whether the expected event already exists. The point is to use evidence about the original operation before deciding what another attempt should do.

This was one of those places where I wrote more tests for uncertainty than for the normal path. In the normal path, I send a request and get an event. That’s lovely. In the other cases, the difference between “I didn’t see a response” and “the event does not exist” is the whole feature.

A receipt in chat needs to refer to the event that was checked. If all I can prove is that the request was submitted and the result is still unknown, that is where the answer should stop. I’d like confirmation to be a thing I can trust enough to avoid opening the calendar for every request. The occasional uncertain result can still tell me when I should open it.

## What I verified in a disposable calendar

I exercised the availability and creation paths with a simulated provider and a synthetic schedule. The fixture controlled the busy block, the slot boundaries, what happened during competing writes, and whether a response was lost after creation. The same setup could confirm one proposal and repeat that confirmation while checking the saved event count.

I also exercised the tool through the actual Hermes messaging path around a scripted model. A later test with direct tool schemas found a difference in a conversation that was already open. The tool list available at the time of confirmation didn’t include what the turn needed. That was a genuine integration bug. The initial preview worked, and a fixture that started another fresh conversation could have made the entire path look healthy. Keeping the relevant tools available through the warm session let the actual review-to-confirm sequence work in the retest.

I’m treating those controlled tests as candidate evidence. They establish what that provider and chat fixture did. They don’t tell me that every natural phrase will choose the right tool, or stand in for an authorized live-calendar write. I want a separate test on the intended service before claiming that kind of result. It’s a very different thing to prove you can save a disposable record and to ask a running integration to change a calendar somebody depends on.

The feature is more deliberate than I initially pictured. I thought it would be one line in chat and then a new event would appear. I still want the availability question to feel that simple. For the write, I’m happy to spend one extra turn checking whether Hermes and I are imagining the same half hour.

- [Google Calendar Freebusy API](https://developers.google.com/workspace/calendar/api/v3/reference/freebusy/query)
- [Google Calendar Events API](https://developers.google.com/workspace/calendar/api/v3/reference/events)
- [Hermes integration series](/posts/hermes/)
