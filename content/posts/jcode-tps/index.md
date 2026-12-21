---
title: "Why is my idle terminal doing 80 tokens a second?"
date: 2026-12-21
summary: "Adding a combined speed counter to Jcode, then figuring out when to stop counting."
description: "How I track output across live Jcode streams without counting old replies or slowing down the terminal."
tags: ["Jcode", "Rust", "Terminal"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "Three token streams feed a speedometer. Only one is lit."
---

Here’s a little example. I have three Jcode sessions open.

- One is writing Rust at 35 tokens a second.
- One finished its reply at 80 tokens a second and is waiting for me.
- One was doing 45 tokens a second and has since started running `cargo test`.

I want a counter in my terminal showing **35**.

Adding up the last number from each session gives me **160**. Pretty impressive performance from a laptop that’s mostly waiting for me and the Rust compiler.

## My first attempt at adding three numbers

I’d been working on [making my terminal tabs easier to find](/posts/herdr-tab-titles/). With a bunch of Jcode sessions running at once I was curious how much output I was getting across all of them. Jcode already had throughput numbers for individual requests, so I added a combined tokens per second (TPS) counter to my local build.

The awkward bit was deciding when a number should disappear. Closing a tab is easy enough to reason about. What about the ten minutes I leave it open after a reply? Or the gap in the middle of a turn when an agent is off running a command?

{{< figure src="streams.svg" width="640" height="362" alt="At the sample time only the Rust reply is streaming at 35 tokens per second. The other sessions are idle or running tests." >}}

A session can be busy for ages without the model producing a single token. So I moved the measurement down to the part of Jcode that sees the stream coming back from the provider.

## The bit of Rust I like here is Drop

While a stream is active it owns a little `GenerationTps` object. It starts with zero output and its own clock. It writes a small JSON record that other Jcode processes can read. That’s how the terminal I’m looking at can see what the others are doing.

Generating the arguments to a tool call still counts. Actually running the tool doesn’t. At that handoff the recorder lets go of the object:

```rust
pub(super) fn suspend_generation(&mut self) {
    self.generation = None;
}
```

Dropping it stops the heartbeat and removes the record. When the model starts talking again, the next measurement starts fresh.

There’s a slightly sneaky case here. Imagine the provider reported 600 output tokens before the tool ran. The next update says 620. I only want to count the **20** new tokens against the new clock. Otherwise I’ve just generated 600 tokens in the time it took to say “the tests passed”.

## What if I only get the count at the end?

Some streams give me the text before they give me a useful token count. Waiting for the final count makes for a fairly rubbish live counter. By the time I know how fast it went, it’s over.

While I’m waiting, I use the number of characters received so far divided by four as a rough estimate. Once I have a positive output count I use that instead. The rate is an average over the current stretch of generation, so it’ll drift down during a pause. Code, English and other languages don’t all break up into tokens the same way either. Please don’t use this thing to work out your bill.

## I’m not reading a directory on every frame

The terminal has to redraw when I type. The speed counter can survive being a second behind.

A background thread polls the records roughly once a second. It ignores dead processes and samples older than 15 seconds, and keeps the newest valid sample per session. That last bit matters if I’m looking at the same session from two places. Writers use a temporary file and a rename so the reader doesn’t have to make sense of half a JSON document.

The UI gets a cached total and a revision number. If the total hasn’t changed, the counter has no reason to wake an otherwise idle terminal to draw the same number again.

The most satisfying test for this feature is also a pretty good excuse to stop working. Leave all the tabs open. Wait for the last reply to finish. Go make coffee.

When I come back I want to see zero.
