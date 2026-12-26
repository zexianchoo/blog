---
title: "Tracing an E-Ink Messenger drawing from APNs to an ESP32 refresh"
date: 2026-08-03
summary: "A drawing stuck at push_sent got me looking at iPhone wakeups. A retry after a reboot raises a different problem: can I trust displayed?"
tags: ["ESP32", "SwiftUI", "Golang", "Bluetooth", "E-Ink"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
description: "How Go orders delivery receipts, how a two-plane BLE frame encodes ink and where an ESP32 retry can acknowledge a missed refresh."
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
  image: "app-icon.webp"
  alt: "E-Ink Messenger app icon"
  hiddenInSingle: true
---

I could send a drawing, put the recipient’s iPhone right beside the ESP32 and watch absolutely nothing happen. The message sat at `push_sent`. Then I’d open the app, tap **Retry pending message**, and there it was on the paper.

Why did moving the phone closer do nothing when tapping a button fixed it?

I’d built E-Ink Messenger so someone could send a cute little drawing to a screen on someone else’s desk. Here’s the SwiftUI side of that, up to the point where I can preview the finished frame.

{{< demo-video src="demo.mp4" poster="demo-poster.jpg" title="E-Ink Messenger composer and delivery preview" caption="A real simulator session using the app's built-in synthetic starter content: open canvas settings, choose a starter layout, and inspect the renderer-backed delivery preview. No server, APNs, BLE, or physical display was involved." portrait="true" >}}

## The first missing receipt

![E-Ink Messenger delivery pipeline](delivery-pipeline.svg)

I made the recipient’s phone the relay. That keeps internet credentials off the ESP32 and lets me do the expensive drawing and photo work on the phone. It also means that a sleeping app can hold up the whole thing before Core Bluetooth gets involved.

The Go server stores the message and sends a content-free background notification. `push_sent` means APNs accepted that push. The first receipt I’m looking for after that is `phone_received`. Without it I don’t even have confirmation from the app, let alone a reason to start pulling wires out of a breadboard.

The manual retry was useful because it showed that the drawing *could* make it through the renderer, BLE and the panel. It didn’t prove that Bluetooth worked on the first attempt. Opening the app changed two things at once: iOS was now running my code and the app had an opportunity to reconnect. Background wakeups are best-effort, and Low Power Mode can disable Background App Refresh. I can’t fix that with a better antenna.

## A receipt can arrive twice

`RecordReceipt` in `server/internal/store/store.go` loads the message for the recipient inside a transaction. It ranks `phone_received` as 1, `frame_committed` as 2 and `displayed` as 3. This is the entire comparison for an old or duplicate receipt:

```go
if allowed[m.Status] >= allowed[status] {
    return m, tx.Commit()
}
```

Here’s the receipt sequence from `TestPersistenceNewestWinsReceiptsAndBackup`, with the stored state spelled out:

| Incoming receipt | Stored state afterward |
|---|---|
| `phone_received` | `phone_received` |
| `frame_committed` | `frame_committed` |
| `displayed` | `displayed` |
| `displayed` again | `displayed` |
| late `phone_received` | `displayed` |

The test also checks that the displayed timestamp survives reopening the store. Canceled, superseded and failed messages are handled before the comparison. They reject receipts rather than coming back to life when a phone catches up.

There’s a subtle difference between ranking receipts and requiring every step. A higher rank can skip a lower one. If the first receipt I get is `displayed`, the server can record it without having separate evidence of when the phone picked up the drawing. That makes the meaning of `displayed` on the ESP32 pretty important.

## What the phone actually sends

{{< figure src="display-renderers.svg" width="760" align="center" alt="Shared message document splitting into e-paper and TFT display-specific renderers" caption="The document stays shared; the paired display profile controls proportions, palette, and final frame bytes." >}}

My original 2.9-inch WeAct panel has a 296 × 128 landscape canvas. The raw bitmap is oriented the other way around. The phone maps drawing coordinates into **128 × 296 physical pixels** before packing the rows. By the time `WeAct290C90Backend.h` writes the image, the driver rotation is zero. Rotating the raw bitmap again would undo the work I already did on the phone.

For this profile I need a black bit and a red bit for each pixel. White means neither. Here’s the arithmetic for one complete frame, excluding BLE protocol overhead:

```text
128 pixels / 8          =    16 bytes per physical row
16 bytes × 296 rows     = 4,736 bytes per plane
4,736 bytes × 2 planes  = 9,472 bytes per drawing
```

A tiny illustrative example: make the first pixel of a physical row black, the second red and the next six white. With the leftmost bit first, these are the first bytes of that row in the two planes:

```text
                  transport       GxEPD2 raw bitmap
black             10000000        01111111
red               01000000        10111111
```

The backend inverts each byte because my wire format uses one for ink and the driver uses zero. If the black byte were `11000000` instead, the second pixel would request both colors. Even a perfectly correct checksum wouldn’t make that a valid drawing.

The sketch checks the declared dimensions and length at `Begin`. At commit it checks the active message ID, received byte count, CRC32 and conflicting planes, in that order. So a 9,471-byte transfer declared as 9,472 fails on length. Change a byte without updating the checksum and it fails on CRC. Recompute the checksum over the overlapping ink example and it gets far enough to fail on the planes.

## The retry I’m more worried about

In `eink_messenger.ino` a successful commit saves `lastCommitted`, sets `refreshPending` and reports `accepted`. The main loop calls `panel.renderFrame()` later. Only on success does it save `lastDisplayed` and send `displayed`. For the WeAct backend, success means the driver ran through the write, refresh and hibernate calls. There’s no camera looking at the paper.

Now consider this **hypothetical power-loss case**, not a hardware test:

1. Drawing A is on the paper. Drawing B passes validation and its committed ID is saved.
2. Power drops before the main loop draws B. E-paper very helpfully keeps showing A.
3. On boot the sketch loads both IDs from preferences. The phone retries B.

While a refresh is pending or running, the sketch replies `busy`. After a reboot that in-memory guard is gone. The duplicate check treats a match against **either** saved ID as `displayed`. B matches the committed ID, so the sketch can acknowledge B without ever repainting A’s pixels.

That’s the case I’d test by interrupting power between the two writes and checking the actual image after retry. I’d reserve the shortcut for a match against `lastDisplayed` and let a committed-only message transfer again. Once a false `displayed` reaches the server, the very comparison that protects me from late receipts also prevents a lower receipt from correcting it.

## Why the editor cares about the panel

{{< figure src="eink-composer-ui.jpg" width="390" align="center" alt="An E-Ink Messenger composer running in the iOS simulator" caption="An earlier verified simulator pass of the composer. The editor later grew selection, photos, zoom, display profiles, and a separate delivery sheet." >}}

I also added a 2.8-inch ILI9341 LCD. I first brought it up with a separate breadboard sketch so I could check the wiring without debugging the entire message path. The 320 × 240 color canvas has different proportions and a dithered 64-color RGB222 palette. The 9,472-byte calculation is specific to the e-paper path.

I keep text, strokes and photos in the document. Pinching to zoom changes my view of it. Moving a photo changes the document. I fit photos with white letterboxing because cropping someone’s face off to fill a tiny rectangle got old pretty quickly. The delivery preview is where I want to see what survives the destination’s palette and aspect ratio.

The LCD has its own fairly literal limit on what software can confirm. Putting the controller to sleep won’t turn off a backlight wired directly to 3.3 V. I still need a switched backlight circuit and a look at the thing in a dark room. Apparently even “off” needs a better test than a successful command.
