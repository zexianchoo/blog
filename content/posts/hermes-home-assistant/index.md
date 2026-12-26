---
title: "Which Home Assistant timestamp makes a temperature current?"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I use last_reported to age sensor readings in Hermes. At the freshness cutoff, one second decides whether the reply gets a number."
description: "I use last_reported to age sensor readings in Hermes. At the freshness cutoff, one second decides whether the reply gets a number."
tags: ["Hermes", "Hermes Integrations", "Home Assistant", "Self-Hosting"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A thermometer inside a house beside a disconnected power plug."
---

The thermometer says 21 °C. Unplug it. What does the thermometer say now?

I can still get a very convincing 21 °C out of Home Assistant. Worse, if I try to fix that by rejecting a temperature that hasn’t *changed* lately, I’ve just written a bug that only shows up when the heating works particularly well.

## Hold the temperature still and move the clock

In the scoped status adapter I use `project_state(binding, payload, now)` in `status.py`. I can give it a fixed `now` and vary one field in the payload. That’s a much nicer way to debug this than trying to persuade a room to stay at exactly 21 degrees.

Here’s an illustrative run on paper. It’s noon UTC, the configured temperature sensor reports `"21"` in `°C`, and `last_changed` was a week ago. I’m using the adapter’s 30-minute temperature limit.

| `last_reported` today (UTC) | Age at noon | Projection |
| --- | --- | --- |
| 11:59:00 | 1 minute | Current, 21 °C |
| 11:30:00 | 30 minutes | Current, 21 °C |
| 11:29:59 | 30 minutes and 1 second | Stale, no value or unit |
| 12:00:01 | In the future | Unknown, no reading |
| Missing | Can’t calculate | Unknown, no reading |

The comparison is `now - reported > binding.max_age`. That strict `>` accounts for the middle two rows. A future report would sail through that comparison, so the adapter rejects it first. It also rejects a timestamp with no time zone. Setting `last_changed` to noon won’t rescue a missing `last_reported`.

{{< figure class="hermes-figure" src="integration-flow-50dde8cb.svg" width="640" height="327" align="center" alt="Reading a cached value today does not change the time it was measured." caption="Fetching a cached state now can still turn up an old measurement." >}}

There’s a limit to what I can claim here. I’m measuring the age of the report in Home Assistant. I don’t have an independent clock on the thermometer telling me when it sampled the air. If something upstream keeps reporting a cached number as new, this check can’t spot it. And if I unplug the sensor a minute after a good report, the age test alone won’t tell me that either.

## Why did the number disappear?

I start with the binding. Say I have a sensor and a calculated average for the same fictional room. I want the configured one, even if the other one has a nicer display name. The projection checks the returned `entity_id` against the binding before it looks at the reading. A mismatch gives me `MISSING_BINDING`, even with a perfectly plausible value.

Then the order of the checks matters. Here’s the temperature path in abbreviated pseudocode:

```text
if state is unavailable: return unavailable
if state or attributes are unusable: return unknown
validate the number and unit, parse last_reported
if either validation fails or the report is in the future: return unknown
if report age exceeds the binding limit: return stale
return current status plus the validated number and unit
```

So an old report with `rpm` as its temperature unit comes back unknown. Calling it stale would suggest I’d found a temperature worth dating. The accepted temperature units are `°C`, `°F` and `K`. The adapter keeps the reported unit. I don’t get to assume Celsius because I happen to expect it.

There’s a useful distinction in the result shape. A stale reading can still be available at the source. Only the current branch merges the reading into the status result. That means I don’t have to hope the model notices a warning next to an enticingly precise number. If Home Assistant explicitly says `unavailable`, I can look at the entity. If the request failed before I got state, I’d start with the connection instead.

## Two places I checked for the answer

`tests/test_status.py` pairs a week-old change time with a fresh report and checks the projected fields. It also exercises the missing report, future clock, wrong unit and wrong binding. The battery case is a good guard against quietly applying my room-temperature rule to everything. With its 48-hour limit, a 25-hour-old battery report passes and a 49-hour-old one loses the reading.

I used a disposable Home Assistant instance and fictional readings for the integration checks. I deliberately mismatched a selection, corrected it and retried. The transport fixture also checked connection identity failures. Denied or disabled requests in the fixture made zero source calls.

For the protected Telegram path I wanted almost opposite assertions about the same reading. The permitted reply had to contain it. The scripted model’s request and the stored history I inspected had to omit it. The model got a receipt, and I used a distinctive extra source field to check for accidental copying. The chat still got the answer. That distinction matters a lot more to me than calling the whole thing read-only.

I also exercised a contextual follow-up. “And the humidity?” can reuse the room from the conversation, but still needs its own permitted binding. I evaluated the official MCP integration separately. A successful transport call by itself tells me nothing about which clock the result used.

## Yesterday’s energy needs another test

For “how much energy did the desk lamp use yesterday?” I’d start by drawing two local midnights. On a daylight-saving change they can be 23 or 25 hours apart. A fresh last sample tells me nothing about a hole halfway through that interval. I want to check the requested calendar period and its coverage separately, and a broken energy panel shouldn’t cost me a perfectly good room temperature. Those are different checks from the sensor fixtures above.

- [Home Assistant REST API](https://developers.home-assistant.io/docs/api/rest/)
- [Home Assistant MCP server integration](https://www.home-assistant.io/integrations/mcp_server/)
- [Home Assistant sensor developer documentation](https://developers.home-assistant.io/docs/core/entity/sensor/)
- [Hermes integration series](/posts/hermes/)
