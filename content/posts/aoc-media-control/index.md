---
title: "How my SwiftUI remote confirms AirPlay and brightness on a Raspberry Pi"
date: 2026-08-03
summary: "My Go agent asks for brightness 40 and gets 37 back. The harder question is what to show when AirPlay is selected but not ready."
tags: ["Raspberry Pi", "SwiftUI", "Golang", "Docker", "Homelab"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
description: "Following a command from a SwiftUI remote through a Go controller to a Pi driving an AOC 16T15 monitor."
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
  image: "app-icon.png"
  alt: "AOC Media Control icon with a coral play button on a handheld remote"
  hiddenInSingle: true
---

I bought a refurbished 15.6-inch AOC 16T15 on eBay for about $30. I had a spare Raspberry Pi 4, so the entire plan was to point Chromium at an Immich kiosk and plug in the monitor.

Then I wanted AirPlay, Spotify Connect and an iPhone remote. Somewhere in there I acquired a surprisingly annoying debugging question: **if the phone says AirPlay and the screen is black, what exactly did the phone check?**

This is the original interface preparing AirPlay and toggling mute. The app is real, the device answering it is synthetic.

{{< demo-video src="demo.mp4" poster="demo-poster.jpg" portrait="true" title="AOC Media Control app demo" caption="Recorded from the real iOS simulator UI with synthetic device state; no controller token or live hardware data is present." >}}

## Start with a slider that disagrees with me

My favorite example in `internal/agent/executor_test.go` is `TestBrightnessSetUsesConfirmedReadback`. The fake command runner deliberately gives me the wrong number. Here’s the sequence from that fixture, annotated:

```text
aoc-display brightness 40    requested setting
aoc-display brightness get   separate read, returns 37
HardwareBrightness = 37      result reported by the executor
```

If I delete the second command and just return the argument I was handed, the slider looks wonderfully responsive and the test fails. It checks both the commands in order and the returned value. Another test accepts a reading of zero. That’s useful because “the monitor reported its minimum” and “I couldn’t get a reading” need different representations. The Go result uses a pointer so zero can be present.

That 37 is a fixture, not a measurement of my particular monitor. Even a real DDC/CI read tells me the backlight setting, not how bright a photo looks. I can darken the same photo with the software overlay without moving the backlight at all. That’s why the newer **Display** tab separates hardware brightness from dimming and warm light.

## A source switch has no equivalent of brightness get

![AOC Media Control architecture](aoc-architecture.svg)

The SwiftUI app keeps its credential in Keychain and sends an authenticated command to a Go controller. The Pi agent maps the command to configured actions. The controller doesn’t carry the movie. AirPlay and Spotify have their own discovery and playback paths, so a perfectly good round trip to the controller tells me very little about video.

I ship the receiver as an ARM64 container on Raspberry Pi OS. Packaging Chromium and the players together made the install repeatable. It didn’t give me a second display or another HDMI audio device. The kiosk, AirPlay and Spotify are mutually exclusive sources. I eventually kept the Wayland compositor alive across switches so I could replace the source without tearing down the entire display session.

{{< figure src="mode-transition.svg" width="760" align="center" alt="Mode transition from request through process shutdown, hardware ownership handoff, startup, readback, and confirmed state" caption="A mode is only confirmed after the previous owner releases the hardware and the new process survives a real readback." >}}

The diagram is the handoff I want. The phone can only inspect what the receiver reports. There are two separate checks in `AppModel.swift`.

First, `waitForCommand` polls status, sleeping 300 milliseconds between unmatched reads. It compares `lastCommandId` with the ID returned for **this** command. A matching error fails the operation. Going offline fails it too. A session change cancels the wait so a response from an old session can’t complete the new one.

Then `setMode` checks the result. This is the condition from its Swift guard:

```swift
confirmed.mode == mode,
mode != .airplay || confirmed.airPlayReady,
mode != .spotify || confirmed.spotifyReady
```

Here are three illustrative replies to a request for AirPlay, assuming the device is online and reports no command error:

| Last command | Mode | AirPlay ready | What the app does |
|---|---|---|---|
| Previous | AirPlay | yes | Keep polling. This could be old state. |
| Ours | AirPlay | no | End the transition with a readiness error. |
| Ours | AirPlay | yes | Accept the confirmed status. |

The middle row is the sneaky one. These are alternative outcomes, not three polls in sequence. Once the ID matches, `waitForCommand` returns. The guard doesn’t keep polling for readiness. Also, a last-command field isn’t a history. If another command replaces mine between polls, I can time out without knowing whether mine ran.

## Should tapping AirPlay again restart it?

{{< figure src="aoc-control-ui.webp" width="390" align="center" alt="Original AOC Display iPhone remote showing device health, media modes, and playback controls" caption="The original native remote showed the result of a mode change once the display confirmed it." >}}

If AirPlay is already selected and ready, I really don’t want a second tap to kill the video. If it’s selected and dead, a button that refuses to do anything is pretty useless lol.

The app normally short-circuits a repeated, ready selection. On the Pi, `Runner.apply` independently checks `sameModeSelected(...) && r.modeReady(...)` before skipping service changes. A matching name alone won’t suppress a retry. `TestSameModeCommandIsIdempotent` covers the name comparison for AirPlay to AirPlay and Photos to Spotify. It doesn’t exercise the readiness probe. The integration case I’d add is to hold the mode at AirPlay, flip readiness to false and check that the configured action actually runs.

I moved source selection, playback and sound output into **Remote**. Monitor volume and Bluetooth speaker volume are separate controls for the same reason as the two brightness controls: I need to know which device I just asked to change. Spotify’s now-playing view also gives me a way to distinguish waiting for playback from playing a track.

## Back to the black screen

If the command matches and the receiver is ready, I’d stop debugging the button. Can the phone discover and pair with the receiver? After playback starts, are new frames still being presented? Keeping a stable pairing identity helps with the first question. The UxPlay video path can detect stalled frame presentation and attempt recovery for the second.

The check I care about on the couch is to switch from photos, start a video, watch it keep moving with sound, then switch back. The simulator demo can’t do that, and neither can my fake command runner. Quite a lot of work for a photo frame I was apparently going to finish in a weekend.
