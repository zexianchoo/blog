---
title: "How I reconstruct outages from Uptime Kuma heartbeats"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I trace how Hermes links failed checks to a recovery, where a gap breaks the chain, and why a green monitor can still have partial overnight history."
description: "I trace how Hermes links failed checks to a recovery, where a gap breaks the chain, and why a green monitor can still have partial overnight history."
tags: ["Hermes", "Hermes Integrations", "Uptime Kuma", "Monitoring"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A heartbeat trace breaks beneath a crescent moon."
---

Everything’s green by the time I open the status page. Lovely. What happened at 3 am?

I gave my fictional *Workshop Pages* monitor a couple of failures and a recovery. Then I took away one failed check. When should that make the recovery disappear from the incident, even though the passing check is still sitting in the database?

## Five minutes between checks

Here’s an illustrative slice of the retained history. Assume a five-minute cadence and no longer retry interval or push deadline. The collector allows a gap of twice the cadence, so I’ve got ten minutes to play with.

| Time | Check | What `summarize` does in `timeline.py` |
| --- | --- | --- |
| 01:25 | Healthy | Keep as the previous observation. |
| 01:30 | Down | Open an episode. Save 01:25 as the last observed healthy check. |
| 01:35 | Down | Move the last observed failure to 01:35. |
| 01:40 | Healthy | Record the first observed recovery and close the episode. |

{{< figure class="hermes-figure" src="integration-flow-849cc316.svg" width="640" height="338" align="center" alt="Two failed checks five minutes apart are followed by a passing check at 01:40." caption="Report the time of the observed failures and recovery. The interval between checks remains an estimate." >}}

If I delete 01:35, the gap from 01:30 to 01:40 is exactly ten minutes. The link survives because the comparison is `<=`. The last observed failure moves back to 01:30. I still have a recovery at 01:40.

Now move that passing check one second later, keeping 01:35 missing. The gap is 601 seconds against a limit of 600. The loop marks coverage incomplete and drops its pointer to the open episode **before** processing the healthy check. The episode stays in the results with no observed recovery attached. The healthy check is still perfectly good evidence that the monitor passed at 01:40:01.

That’s the distinction I want when I follow up with “when did it get back?” I can tell you when I next saw green. Across that hole I can’t connect it to the earlier failure under the collector’s rules. Even in the original sequence, ten minutes from first failure to first pass isn’t a measured ten-minute outage. I don’t know when the service failed between 01:25 and 01:30, or what it did between probes.

## The extra row outside the query

The overnight helper builds a window from 22:00 local time to 08:00 the following morning, stopping at now if the night’s still in progress. It constructs those endpoints on local calendar dates before converting them to epoch milliseconds. Subtracting ten hours from 08:00 would pick the wrong start on a night when the clocks change.

The collector passes `summarize` the checks in `[start, end)` **and one predecessor**. I’d be very tempted to leave that last bit out if I were writing the query from the chart alone.

Suppose the last check before the window was down at 21:58. With the same five-minute cadence:

- A pass exactly at 22:00 closes the prior episode. The final filter leaves it out of tonight’s incidents.
- A pass at 22:01 leaves an episode marked `already_down_at_start`, with recovery observed a minute into the window.
- A first pass at 22:12 is too far away to link. I’ve got a coverage problem again.

The predecessor itself expires if it’s more than one allowed gap before the start. Complete coverage also needs evidence at or before the start, a last check within one allowed gap of the end, and no oversized gaps inside. An in-window pending retry, maintenance marker or conflicting check breaks the episode and makes coverage partial. Maintenance can explain the interruption. It doesn’t count as a pass.

## Why I keep a collector

The status view gives me a bounded list of recent heartbeats. I tested a snapshot with more checks than one response could carry. A perfectly good latest check can sit at the end of a list that’s missing most of last night. Retaining observations lets me query further back, but a collector that missed data can’t fill the hole just by coming back online.

`test_coverage_requires_both_ends_and_no_gap` in `tests/test_collector.py` feeds in a healthy check every minute in batches of 100. It asserts complete coverage and zero outages for one monitor and partial coverage for another. I like that pair of assertions because a loop that just counts failures could return zero for both.

The current read has its own clocks. The collector needs a recent receipt from the source, then it checks the monitor and the age of the heartbeat. In seconds, these are the two age limits from `current`:

```text
receipt limit   = 2 × poll interval + 8
heartbeat limit = 2 × monitor cadence + 60 + poll interval
```

Repeatedly fetching the same old green row can refresh the receipt without refreshing the heartbeat. There’s a regression test for old and repeated rows. An inactive monitor or a missing cadence also leaves current status unknown. I’d check those before trying to debug the application behind the monitor.

## What I asked from chat

I kept the read interface narrow. The collector tests reject an arbitrary monitor ID, an alternate slug and a pause operation. If a short name matches two configured services, the test expects choices. Picking the wrong one would give me beautifully consistent answers about somebody else’s outage.

With disposable Kuma data I exercised failures, maintenance, missing checks, recovery and a failed source read. The joined fixture used the actual Hermes chat adapter, synthetic Telegram messages and a scripted model. I checked current status, an overnight failure, a recovery follow-up and a paused monitor with an old result.

I also checked the running integration could get monitoring evidence through chat. I used the disposable timeline for the awkward timing cases. I’m quite happy to move a fictional recovery by one second. I’d rather not arrange that experiment on something I use.

- [Uptime Kuma source](https://github.com/louislam/uptime-kuma)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
