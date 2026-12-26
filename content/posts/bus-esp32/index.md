---
title: "Computing leave-by times on an ESP32-S3 with Google Routes"
date: 2026-07-18
summary: "Why I subtract the first walk, keep the last transit arrival and ask for the next trip a minute after boarding."
tags: ["ESP32", "E-Ink", "C++", "APIs", "Hardware"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
description: "Tracing a multi-transfer itinerary through an ESP32 sketch and onto a three-color WeAct e-paper display."
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
UseHugoToc: true
cover:
  image: "cover-ai.jpg"
  alt: "Illustrated red, black, and white e-paper commute display overlooking a train and bus at dawn"
  caption: "A quiet morning display for one practical question: when should I leave?"
  hiddenInSingle: true
---

The train leaves at 8:00. If my display says I can leave home at 8:00, I’ve built a very nice little machine for missing trains.

I got tired of checking three transit apps to see whether the train lined up with the final bus. So naturally I spent significantly more time putting an ESP32-S3 behind a 2.9-inch WeAct e-paper panel. The question that matters when debugging a row is **which departure did I subtract the walk from, and which arrival am I printing next to it?**

![ESP32 commute display pipeline](commute-pipeline.svg)

## Five steps, one row

Here’s a fictional itinerary, using local times for readability. `fetchOne()` in `bus-esp32.ino` reads the steps of the first leg of the first route. Watch what happens to the arrival column as it goes.

| Step | Time or duration | Accumulated approach | Saved departure | Saved arrival |
|---|---|---:|---:|---:|
| Walk to station | 420 seconds | 420 s | none | none |
| Train T | 08:00 to 08:22 | 420 s | 08:00 | 08:22 |
| Walk to bus | 180 seconds | 420 s | 08:00 | 08:22 |
| Bus B | 08:30 to 08:45 | 420 s | 08:00 | 08:45 |
| Walk to office | 240 seconds | 420 s | 08:00 | 08:45 |

The row reads **07:53 T -> 08:45**. That’s a slightly weird combination: the name belongs to the train, the arrival belongs to the bus. I want the name of the thing I have to catch first and the time I get off the last one. If I’m checking whether I can make an 08:47 meeting, though, I still have four minutes of walking to do. The row doesn’t tell me that.

`foundTransit` acts as a latch. Until it flips, every non-transit step contributes its `staticDuration` to `walkBefore`. The first transit step supplies the departure and line (short name preferred). Every transit step overwrites the arrival. The last bit of arithmetic is literally:

```cpp
o.leaveEpoch = o.depEpoch - walkBefore;
```

There’s no extra time in there for finding my keys. Adding up *all* the walking instead would give 07:46, which accidentally buys me a buffer for entirely the wrong reason.

## The second request starts at 08:01

{{< figure src="successive-routes.svg" width="760" align="center" alt="Successive route query sequence where each request begins after the previous departure and complete itineraries become leave-by times" caption="Moving the next request past the previous departure avoids showing three nearly identical versions of the same trip." >}}

`fetchOptions()` starts with the device clock. After each usable result it sets `after = o.depEpoch + 60` and calls `fetchOne()` again, up to three results. The next request uses a UTC timestamp. In the example that’s the instant corresponding to 08:01 local, not 07:54. Starting at 07:54 could still leave time to catch the same train via a shorter approach.

There’s a cost to advancing that far. Imagine an 08:06 train with the same seven-minute walk. I could leave home at 07:59 for that one, but by 08:01 I’m already too late. These are successive route suggestions, not an exhaustive timetable. The loop doesn’t compare trip IDs either.

On the ESP32 I cut the response down twice. The Google Routes field mask asks for step mode, static duration and transit details. An ArduinoJson filter then retains just the timing and line fields I need from those details. The distinction matters because `https.getString()` de-chunks the response into a `String` **before** parsing. The filter saves space in the JSON document, but the whole masked body still has to fit.

## What I’d check on the paper

{{< figure src="commute-display-output.svg" width="700" align="center" alt="Faithful redraw of the ESP32's 296 by 128 pixel e-paper output, showing three leave-by times with line and arrival details" caption="A redraw of the actual drawScreen() output: one header, one divider, and three route rows. The sample times are fictional; the layout is not." >}}

The SSD1680 panel is 128 × 296, rotated for three rows. `drawScreen()` clips the line label to ten characters. I get one exciting color, so red means the leave time is at most 300 seconds away **at draw time**. Here are the boundary cases I’d use to check the sketch by hand:

- Draw the example at 07:47:59 and the leave time is black. Draw at 07:48:00 and it’s red. Draw at 07:54 and it’s still red. There’s no lower bound on that comparison.
- Give the first request only walking steps and I get `no transit leg` on the diagnostics page. A zero first departure fails the same check. An invalid final arrival doesn’t get an equivalent check.
- Give the second request only walking steps and I get one perfectly normal row. `fetchOptions()` only copies the error out if the first request failed. I can’t tell from one row whether I ran out of service or the second lookup broke.

## When the clock in the corner stops changing

I’d check the boot sequence before blaming Google. The sketch initializes SPI and resets the panel **before** connecting to Wi-Fi. Leaving the control pins floating during connection can wedge the panel so the refresh returns immediately without drawing. On e-paper that looks remarkably like a successful refresh of yesterday’s commute.

The header is the draw time, or `--:--` without a synced clock. After drawing, the panel hibernates and the ESP32 deep-sleeps for 180 seconds. That’s sleep time, not a precise three-minute interval between frames. The next boot still has to connect, fetch and redraw.

`TEST_MODE` is enabled in this sketch. It bypasses the weekday window but still sleeps, even after diagnostics. With the schedule enabled, an off-hours boot sleeps until the next window **without drawing**. That leaves the previous frame visible. The schedule check also runs before diagnostics, so an unsynced clock can send the board straight back to sleep.

One thing I still need to fix: the Routes client calls `setInsecure()`. I need certificate verification with a maintained trust root before I’d trust that connection. In the meantime the first thing I look at over coffee is the little clock, then the big red number.
