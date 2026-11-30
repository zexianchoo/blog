---
title: "Hermes and Uptime Kuma"
date: 2026-11-29
summary: "There’s a big difference between ‘it’s up,’ ‘it was up,’ and ‘I haven’t checked lately.’"
description: "How I made a chat status and outage-history integration report freshness, recovery, and incomplete monitoring evidence."
tags: ["Hermes", "Hermes Integrations", "Uptime Kuma", "Monitoring"]
author: "Sean"
draft: false
---

The useful question about a service changes depending on when I ask. “Is it up right now?” is what I ask when I want to open it. “Was it down overnight?” is what I ask when I wake up to something odd and there’s no obvious problem anymore.

I wanted Hermes to answer both with evidence from Uptime Kuma. A status answer that sounds sensible is very easy to get. An answer that separates fresh state, historical checks, and the times nobody was checking took quite a bit more work.

This is part of the Hermes integration series. The examples use a fictional service called *Workshop Pages*. It has an invented monitor and made-up heartbeat times. The questions are the same kind I’d ask about a real service. The answers in the examples describe the fixture.

## A status page is a useful starting point

Uptime Kuma runs checks and records their results as heartbeats. The dashboard is handy when I want to manage a monitor or see an uptime chart. From chat I mostly want access to the evidence that answers a question about a service.

I looked at using a much broader integration first. A general monitoring service interface is attractive because it gives you a lot of operations up front. Most of those operations were irrelevant to what I wanted to ask. Reading the status of a monitor shouldn’t need the ability to pause it, erase its history, or poke at notification settings.

I used a narrower source for the read path and built the parts I needed for chat around it. The monitoring view supplies the latest head of the data and a limited set of recent heartbeats. A collector can retain observations for the history questions that outgrow one recent response. I wanted to be able to verify those as separate paths. A dashboard working in my browser gives me weak evidence that either chat path has the data it expects.

## A green result has a time attached to it

The latest healthy heartbeat is useful if it’s recent enough to be evidence about now. A monitor can stop checking after a perfectly healthy result. If I ask later, the honest answer is that the last known check passed and I have no current check to support an answer about now.

| Last observation | What it can support |
| --- | --- |
| Recent healthy check | Reached the target on the last check. |
| Recent failing check | The last check failed. |
| Old healthy or failing check | Last known state and age, with current state unknown. |
| Source is unreachable | The read couldn’t establish a current result. |

A monitor can also be awaiting its first result or report maintenance. Those cases deserve their own language. Turning every non-green result into a failure makes the chat response louder than the source. Turning it all into green hides the reasons the monitor may not be checking. I wanted the reply to occupy the same fairly boring middle ground as the original observation.

There’s also no magic in the name of a monitor. The fact that *Workshop Pages* has a passing heartbeat tells me that Kuma’s configured check got its expected outcome. It may say nothing about a particular browser, a separate route or being able to sign in. I try to keep the wording close to the check I actually have. After all, I’ve looked at enough green homelab dashboards while the one thing I wanted to use refused to load.

## History needs a different answer

For overnight history, I want the observations in order. Suppose the example service failed a check at 01:30, failed again at 01:35, and passed at 01:40. I can say the first observed failure was at 01:30 and the first observed recovery was at 01:40. Those are check times. The service could have actually gone down between the previous passing check and 01:30.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="An overnight monitor history shows a last passing check, an interval with failed checks, and a later passing check that confirms recovery." caption="Report the time of the observed failures and recovery. The interval between checks remains an estimate." >}}

If I want to know how long the outage lasted, the difference is important. The observations give me a range and a confidence level. An assistant can put that in one sentence. I’d rather have “first failed check at 01:30, healthy again by 01:40” than an exact-sounding ten-minute outage when the checks don’t support that precision.

Another useful case is a failure that started before the requested window. If the first in-window heartbeat is already down, the history can show that the service was observed down at the start of the window. I need additional evidence to establish where the event actually began. Likewise, if the last available heartbeat remains down, I can describe an observed failure with no observed recovery. I don’t know everything that happened after the last observation.

Gaps are relevant too. If the collector was unavailable for an hour, a healthy check on either side does not fill that hour in for me. “No observed outages” needs to sit beside how much of the window the available evidence actually covers. That’s the best way I found to avoid making monitoring downtime look like application uptime.

## The collector only knows what it collected

A recent heartbeat list can be bounded even when it looks long enough at first glance. If the source only gives me the most recent portion, I need another way to answer a question about an older window. The collector retains observations to make longer queries possible. It still needs to tell whether its own coverage has holes.

I tested a snapshot with more checks than one response could carry. That’s where an implementation can accidentally make a convincing “nothing happened” report based on data it never received. It’s a useful fixture because the current check may still be accurate. Only the history is incomplete.

The same problem makes collecting too much by default less appealing than it sounds. I need timestamps and useful status values for the questions I’m asking here. I don’t necessarily need the full text of every source response. History is expensive to keep and easy to overinterpret, so I’d rather be able to say what the saved records support than collect a large pile of data because disk space is cheap until it isn’t.

I also wanted to test how the requested period gets interpreted. A date range names a clock and its boundaries. An overnight request spanning a daylight-saving transition deserves a real fixture because a wall-clock hour can repeat. Recording observation times in UTC and presenting the period consistently are different jobs. Mixing the two in a sort is something I’d much rather catch with a fictional monitor.

## Current, history, and recovery can disagree

The three questions I wanted to ask from chat have different operations behind them. The current-state read needs the newest suitable observation. The history question needs a window. A recovery question needs some evidence of both the earlier problem and a subsequent healthy check. I could ask all of them in almost the same words. I found it easier to implement them separately and look at exactly what each one needs.

For the fictional Workshop Pages monitor, suppose I last saw a failure at 01:35 and have a healthy check at 01:40. If I ask again at lunchtime, the current-state answer can use the latest fresh check if there is one. If the monitor stopped checking altogether at 01:40, the old recovery is still evidence about that particular incident. The monitor itself is no longer giving me good evidence about lunchtime. I’d like the assistant to be able to hold both of those conclusions at once.

It’s tempting to rely on the chart the monitoring app already generates. The chart is good for humans and the numbers are useful, but a statistic over a time range is another claim. When the window is only partly observed, the statistic may say more about the recorded checks than the service’s overall availability. For a chat answer I find the boundaries easier to inspect. Last failed check, last observed recovery, and any gap are concrete statements I can follow back to the monitoring view.

## I wanted the follow-up to show its work

A realistic test has at least two questions. First I ask “was Workshop Pages down overnight?” Then I ask “when did it get back?” The follow-up is easy for a model to answer if it has already guessed a plausible incident. The best verification is that it uses the result from the relevant source rather than inventing another recovery timestamp.

It’s useful to put a second failure and recovery in the fixture. If I just ask about “the recovery” after a broad overnight query, there might be two. If the earlier turn identified a specific window, I expect the follow-up to apply to that window or ask which one I mean. The query can make the actual monitor and dates explicit even when the conversation sounds casual.

I also like having evidence that a failed lookup isn’t being hidden by a cached response from an earlier successful check. When the monitoring view can’t be reached, a response can say when the last saved observation was and that the current read failed. I can decide whether that’s enough for me or whether I need to check the monitoring service directly.

This is where I think a monitoring integration fits the rest of the homelab nicely. I can look at a dashboard if I want to explore. I can ask a short question if I want one narrow answer. The work behind the answer is making sure those shortcuts refer to roughly the same set of facts.

I also keep maintenance in the fixture set because it speaks to a slightly different part of the design. A planned maintenance marker can explain why I shouldn’t read a missing check as a normal pass or failure. It doesn’t prove the service was fine. Keeping that label intact makes the result less alarming without inventing any checks for the period.

## How I tested the answers

I started with a disposable Kuma instance and synthetic heartbeats. That gave me known sequences of passes, failures, missing checks, maintenance and recovery. I could replay questions against the same source and compare what the integration said with the data behind it. I also tested a source that failed, so I could tell whether it was actually going to report uncertainty rather than silently treat the missing response as a healthy result.

The joined fixture put the actual Hermes chat adapter around the integration, with a scripted model and fake Telegram messages. I checked a current result, an overnight failure, a follow-up with a recovery, and a paused monitor whose latest result had aged out. I wanted the follow-up in particular because I don’t always repeat a monitor’s full name once I’ve started asking about it. The app still needed to use the correct result.

I also exercised the running monitoring integration. The live check confirmed the chat path could get evidence from the deployed service. The examples here still use the disposable monitor. A real check is useful for proving the pieces connect, and a controlled timeline is useful for proving what a particular sequence should mean. I don’t want one used as a replacement for the other.

The goal I had at the beginning was much simpler. I wanted to know whether a thing was down without opening another dashboard. I got there by making the assistant say a little more about how it knows. “Last check passed five minutes ago” is only a few extra words. It’s also a much better answer to a question I might actually make a decision from.

- [Uptime Kuma source](https://github.com/louislam/uptime-kuma)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes integration series](/posts/hermes/)
