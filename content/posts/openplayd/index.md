---
title: "Testing my Rust AirPlay receiver with a film made of stripes"
date: 2026-12-28
summary: "My Mac mirrored its desktop for 33 seconds. Testing direct playback took a different sender, a deliberately slow server and a film that numbers its own frames."
description: "How I tested screen mirroring, direct MP4 and HLS playback, slow downloads and receiver restarts in openplayd, an independent Rust rewrite of UxPlay."
tags: ["Rust", "AirPlay", "openplayd", "FFmpeg"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A strip of film runs through a monitor showing a frame of black and white bars."
---

My Mac paired with itself and then told me it couldn’t connect.

I was running both ends of a Screen Mirroring session on the same Mac. The clue was in the sender’s log. It had paired with a screen mirroring receiver whose `/info` response didn’t list a single screen.

The receiver is [openplayd](https://github.com/zexianchoo/openplayd), an independent Rust rewrite of [UxPlay](https://github.com/FDH2/UxPlay). It’s a work in progress. Credit for the original receiver goes to [antimof](https://github.com/antimof/UxPlay), FDH2, the UxPlay contributors and the [projects they built on](https://github.com/FDH2/UxPlay#uxplay-authors). I wanted a library I could use from another Rust project and a standalone CLI built on the same library.

With one display described in `/info`, the Mac paired again and an `ffplay` window showed the desktop, including a moving test pattern. [That run](https://github.com/zexianchoo/openplayd/blob/25e1b88/COMPATIBILITY.md#--mirror-with-a-real-mac) lasted 33 seconds, until Ctrl+C stopped the receiver. I didn’t measure latency or frame rate.

## How fast is the display?

There’s an easy way to get a very impressive frame rate out of `/info`. Read the wrong field.

In [one test](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/native.rs#L1383-L1418) I ask for a 240 Hz display and cap mirrored video at 24 fps. Give the receiver just a 144 Hz mode to choose from and this is what I expect back:

```text
refreshRate = 1 / 144 seconds
maxFPS      = 24
```

`refreshRate` is a **period**. At a steady 24 fps the display could scan out the same picture six times before there’s a new one. The test uses made-up display capabilities and will actually panic if anything tries to open a window.

What I did verify separately was **144 Hz output scanout**, not 144 fps over AirPlay. The display can keep refreshing quite happily with the same picture on it.

240 Hz is a capability target only. I haven’t measured it. Give [the library](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/video.rs#L454-L496) a choice of 120 and 240 Hz and ask for 144 with fallback enabled. It picks 120. A maximum of 240 tells me nothing about whether I can have 144.

## Who downloads the video?

Suppose I’m watching a video on my Mac and drag the playhead back to seven seconds. With `--mirror`, the player on the Mac figures out where seven seconds is. The receiver gets pictures of the screen. It doesn’t need to know there’s a film playing, let alone where to find it.

With `--direct`, the sender gives openplayd a URL. Now it’s my job to find seven seconds. For a clear (unencrypted) MP4 I can request a range of bytes from a file. With HLS I have a playlist and a bunch of shorter files. Seven seconds into a film cut into six-second segments puts me one second into the second file.

The direct tests use a simulated sender, a local HTTP server, FFmpeg and outputs in memory. They cover clear video on demand. Live and protected streams are refused. No real iPhone or Mac has tried `--direct` yet.

## What should seven seconds look like?

I could ask the receiver for its playback position. That would make it quite easy to pass the test by updating a number and leaving the old picture on screen.

Instead, [the test film](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/direct.rs#L39-L83) is 24 seconds of black and white stripes with a beep every second. Each picture is its own frame number in binary, starting with the least significant bit on the left. At 30 fps I’m looking for picture `7 × 30 = 210`.

{{< figure src="frame-210.svg" width="640" height="332" alt="Picture 210 has twelve bars. Reading left to right, the white bars are worth 2, 16, 64 and 128. They add up to 210." >}}

The [Rust stand-in for the screen](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/direct.rs#L142-L151) samples the brightness in the middle of each bar **after decoding**. Anything over 128 counts as a one. The seek test allows the first picture to be off by two frames, then checks for consecutive numbers from the second picture onwards. HLS can give me the first picture twice.

[Pause the film](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/direct.rs#L692-L726), seek to five seconds and wait half a second. Now I want exactly one picture near frame 150 and no new audio samples. A second picture would be a bug. Hit play and staying on that same picture would be a bug.

## A six-second segment that takes 15 seconds to download

The [slow HLS test](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/direct.rs#L812-L851) starts at 19 seconds, in the last segment. That’s deliberate. If I started at the beginning, the receiver might already have fetched the part I’m about to make slow.

Now throttle the server so the second segment takes about 15 seconds to arrive and seek back to seven seconds. The receiver used to give up after 12 seconds without a new picture. In [two runs of the longer playback suite](https://github.com/zexianchoo/openplayd/blob/25e1b88/openspec/changes/implement-direct-airplay-playback/tasks.md#evidence), the slow six-second segments accounted for both failures out of 86 results.

Resetting the timeout every time a byte arrives would let a server keep a frozen window open indefinitely. Instead the fetcher [counts 4 KiB in three seconds](https://github.com/zexianchoo/openplayd/blob/25e1b88/src/direct/fetch.rs#L97-L128) as useful progress. Here’s the [playback check](https://github.com/zexianchoo/openplayd/blob/25e1b88/src/direct/player.rs#L132-L136):

```rust
fn stalled(shown: Duration, received: Duration) -> bool {
    shown.min(received) > STALL_LIMIT || shown > SLOW_LIMIT
}
```

Both arguments are ages. While the decoder is waiting for data, `shown` is how long it’s been since a new picture and `received` is how long it’s been since useful input. Taking the smaller one means **both** have to be over 12 seconds before I give up early. At 13 seconds without a picture and one second since the last useful read, I keep waiting. Once the wait for a picture goes over 60 seconds I give up regardless.

There was a second wait hiding in FFmpeg. It asked for the *next* segment early and held up the first picture until that one arrived too. The relay already fetches ahead, so I [pass `-http_multiple 0` to FFmpeg for HLS](https://github.com/zexianchoo/openplayd/blob/25e1b88/src/direct/decoder.rs#L82-L86). Now the slow seek gets to the stripes around frame 210.

After the fix, all 86 playback checks passed. That includes the cases where the test deliberately freezes the picture and the detector has to catch it. To try just the slow seek from the repo with FFmpeg and libx264 installed:

```sh
cargo test --locked --features direct --test direct \
  a_seek_waits_for_a_slow_segment_but_not_for_a_trickling_one
```

In [another test](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/direct.rs#L739-L780) the server returns `404` four times for `film2.ts`, then serves it. The picture numbers have to stay consecutive. Further along, `film6.ts` never answers. This time the test wants an error, both outputs closed and `readyToPlay` false. Then it starts an MP4 **on the same connection** and checks the next ten pictures.

## Can I start it again?

One thing I can get away with in a CLI is exiting and letting the OS clean up. I’d rather not quit an entire program to stop a library from listening on a port.

The [external Cargo package](https://github.com/zexianchoo/openplayd/blob/25e1b88/tests/fixtures/m15/consumer/tests/ingress.rs#L126-L156) in the tests only gets to use the public API. It starts a receiver for uncompressed audio and deliberately gets stuck inside `write`. The writer tells the test which four bytes it got, then waits for cancellation.

```text
First start    [17, 1, 2, 3]    shut down while writing
Same port      [39, 1, 2, 3]    shut down while writing
```

Reusing the port tells me the old listener let go. Changing the first byte tells me I’m reading audio from the new run. The writer has to cooperate here. If it ignores cancellation, a shutdown timeout is an error, not permission to report that everything stopped.

[PR #55](https://github.com/zexianchoo/openplayd/pull/55) passed CI on Linux, macOS and Windows. Separately, the [clear loopback checks](https://github.com/zexianchoo/openplayd/blob/25e1b88/openspec/changes/qualify-receiver-e2e/specs/receiver-path-e2e/spec.md) passed **16/16** on macOS, eight through the CLI and the same eight through the external Rust consumer.

One of the video cases deliberately repeats a picture. Both the good video and the broken one decode to eight pictures. If I’d just counted them I’d have missed the difference in the fourth one.

I still haven’t qualified a real iPhone for either mirroring or direct playback. Getting the Mac desktop into a window was a start. For direct playback I’d like to be able to drag the playhead back to seven seconds on the phone and check the stripes at the other end.
