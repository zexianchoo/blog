---
title: "Counting tokens per second across live Jcode streams"
date: 2026-12-21
summary: "An idle tab was still worth 80 tokens/s if I summed the last reported rates. I tied each sample to the lifetime of a Rust stream instead."
description: "How I use a Rust drop guard, cumulative usage baselines and a background poller to measure Jcode throughput across processes."
tags: ["Jcode", "Rust", "Terminal"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "Three token streams feed a speedometer. Only one is lit."
---

I had three Jcode sessions open and two perfectly reasonable answers to “how fast is this thing going?”

| Session | Last reported rate | What’s happening now |
| --- | ---: | --- |
| A | 35 tokens/s | The model is writing Rust. |
| B | 80 tokens/s | The reply is finished. |
| C | 45 tokens/s | The terminal is running `cargo test`. |

Those are example numbers. Add the last rates and I get **160 tokens/s**. If I unplug the network and leave the tabs open, that calculation will happily keep telling me 160.

I wanted **35**. After [getting my tabs labelled](/posts/herdr-tab-titles/), I added a combined throughput counter to my local Jcode build. The important decision was where to subtract a session from the total.

{{< figure src="streams.svg" width="640" height="362" alt="At the sample time only the Rust reply is streaming at 35 tokens per second. The other sessions are idle or running tests." >}}

## A turn can contain several generations

A single turn might include some text, the arguments to a tool, a minute waiting for a compiler and then a short explanation of the error. The model generates the tool arguments. The compiler generates the error. Only one of those belongs in my counter.

In `streaming.rs`, `StreamUsageRecorder` owns an `Option<GenerationTps>`. It starts with a fresh recorder for the stream. Events such as `ToolUseEnd`, `NativeToolCall` and `ToolResult` suspend generation:

```rust
pub(super) fn suspend_generation(&mut self) {
    self.generation = None;
}
```

That assignment drops the guard. Its `Drop` implementation aborts the heartbeat task, takes the state lock, marks the sample inactive and removes its JSON file. The heartbeat holds the same lock while checking the active flag and writing. If a tick is already writing, cleanup runs after it. If cleanup gets the lock first, the tick can’t recreate the file.

The stream recorder also calls `finish()` when dropped. I don’t need every early return and cancellation path to remember to remove a throughput sample.

## The clock resets, but the provider counter might not

When the next text, thinking or tool-input event starts a new generation, I start a fresh clock and save the most recently observed output count as a baseline. Here’s the line that turns a subsequent usage frame into output for this stretch:

```rust
generation.observe(output.saturating_sub(self.generation_baseline));
```

Suppose the last frame before the compiler ran said 600 tokens. The next frame says 620, two seconds into the resumed generation. The three calculations answer very different questions:

- `620 / 2 = 310` tokens/s charges the previous response to the last two seconds.
- `(620 − 600) / 2 = 10` tokens/s is what I want for this interval.
- Dividing by the whole turn duration would include the time spent waiting for the compiler.

`saturating_sub` protects the unsigned count if a reported value falls below the baseline. It doesn’t reconstruct a counter reset. If the difference is zero I’m back on the estimate until I have a positive count.

## What the number means between usage frames

Some providers send text for most of the request and only report usage at the end. While the observed output for this generation is zero, I add up `text.chars().count()` for each text, thinking and tool-input delta and divide by four. As soon as I have a positive token count I use that **instead of** the estimate. Adding them would count the same output twice.

I divide by elapsed time from Rust’s monotonic `Instant`. This makes the display an average over the current generation. Imagine 100 tokens in two seconds followed by two seconds of silence. Even without another delta the next heartbeats can take the display from 50 to 25 tokens/s. A rolling one-second window would already say zero.

This is a progress indicator. A character heuristic applied to code, prose and tool arguments is a poor way to estimate a bill.

## Getting the total into another terminal

The writer publishes a zero sample at startup, writes on the first nonempty delta and first positive usage count, and refreshes about once a second. The shared record has just four fields. Here’s an illustrative one:

```json
{"session_id":"session_a","pid":4123,"updated_unix_ms":21000,"tps":35.0}
```

The writer uses a temporary file and a rename. The reader ignores non-JSON files and records larger than 16 KiB. The timestamp is wall time because a different process has to compare it with its own clock. That creates a different failure mode from timing a generation: a clock jump can make an otherwise valid sample look stale or from the future.

In `combined_tps.rs` I filter **before** deduplicating. The reader rejects future timestamps, samples older than 15 seconds, dead processes, empty session IDs and negative or non-finite rates. It keeps the newest remaining sample per session and sums those rates. The 15 seconds are a fallback for abandoned files. A normal completion disappears on the next poll.

One test feeds the aggregator rates of 20 and 25 for the same session, 30 for another and several invalid records. The assertion is `55.0` across **two** sessions. Checking both values catches the case where a zero-rate duplicate changes the session count without moving the total.

The last constraint was that typing shouldn’t wait on a directory scan. A background thread does the file reads and process checks. The terminal uses `try_lock()` on a cached total and a revision number. A busy lock can cost me a sample, but a slow filesystem can’t hold up a keystroke on this path. The revision advances only when the rate or session count changes.

My favourite case is still the idle terminal. I can leave every tab open after the last reply and the number goes back to zero.
