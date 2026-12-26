---
title: "How Hermes deduplicates Telegram voice notes before calling Whisper"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I replayed a synthetic voice note after a restart. The interesting bit was which message Hermes remembered, even when transcription failed."
description: "I replayed a synthetic voice note after a restart. The interesting bit was which message Hermes remembered, even when transcription failed."
tags: ["Hermes", "Hermes Integrations", "Telegram", "Voice"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A vintage microphone surrounded by an audio waveform."
---

“What’s on my list for Saturday?”

I used synthetic speech so I could feed the exact same Ogg/Opus recording to the bot over and over. Handy for debugging Whisper. Slightly confusing for debugging Telegram, because sometimes I wanted the second copy to get a transcript and sometimes I wanted the bot to ignore it entirely.

What if Telegram delivers the same message again with a different update ID? And what if I actually press Record twice?

## The receipt goes in before the audio comes out

My early baseline had two surprisingly independent problems. The direct handler could accept a repeated update. A clean profile could also accept a voice attachment without having a working transcription provider. Counting incoming attachments would have made both problems look like progress.

In `voice_ingress.py`, `VoiceIngress.handle` checks the bot and admits the source message first. A denied sender gets no reply, no file lookup and no transcription. For an admitted note, `VoiceClaims` stores a SQLite receipt keyed by a digest of the bot, chat and message IDs. Neither the delivery counter nor the contents of the file are in that key.

Here’s an illustrative replay with one bot and one chat. The letters stand in for message and update IDs. Assume the first turn finishes before the next one starts.

| Delivery | Message | Recording | What reaches the downloader |
| --- | --- | --- | --- |
| A | M | Saturday question | First fetch |
| B, after restart | M | Same question | Nothing, M is claimed |
| C | N | Identical bytes | New fetch, N is a new message |

Hashing the audio would get the third row wrong. It would also require doing the very download I’m trying to avoid in the second row.

{{< figure class="hermes-figure" src="integration-flow-dae88fab.svg" width="640" height="398" align="center" alt="The source is checked before downloading. Whisper turns audio into text for the original conversation." caption="Admission comes before the audio fetch. The transcript keeps the original conversation context." >}}

The placement of that write has a cost. If transcription gets cancelled, the handler releases its in-memory slot for the chat but keeps the receipt. A replay won’t finish the interrupted job. Even the busy check happens **after** the claim: this handler allows one active transcription per chat and two active chats at once. A note that hits that limit gets a best-effort failure reply. To try again I need a new message.

That’s why I care about the cancellation case in `voice_ingress_fixture.py` as much as the concurrent duplicate and restart case. I want the old message to stay claimed and the next message to get through. If SQLite itself is unavailable, the handler stops before fetching anything.

## How long is a two-megabyte recording?

I can’t tell from the byte count. The downloader checks the reported duration and size, then counts bytes as it reads, even without a `Content-Length`. The compressed limit is 2 MiB. The decoder has a separate budget for what comes out of that file.

`decode_voice` in `voice_transcription.py` checks for the `OggS` prefix, then pipes the recording through ffmpeg as Ogg/Opus. It takes the first audio stream and asks for mono, signed 16-bit little-endian PCM at 16 kHz. Now I can do the duration check with arithmetic:

```text
Decoded audio budget
16,000 samples/second × 2 bytes/sample × 60 seconds = 1,920,000 bytes
```

There’s a lovely little `+ 0.1` on the ffmpeg time limit. If I stopped decoding at exactly 60 seconds, a longer clip could look like a perfectly valid minute. Letting the decoder run a little over gives the size check something to reject. For example, 60.1 seconds of that PCM would take 1,923,200 bytes, even if the compressed file sailed through the download check.

The decoder also rejects empty output, partial samples and all-zero PCM. That last check catches digital silence. A microphone picking up a fan can pass it just fine. The transcript still has to be nonblank, contain no NUL and fit within 2,000 characters after trimming.

## “This coming one” can be speech. Approval needs typing.

I used the speech-to-text part of Home Assistant with Whisper in a controlled provider setup. I wanted words back, with Hermes still responsible for interpreting Saturday. If the configured provider is unavailable I’d rather get a failure than send the recording somewhere else. The ingress failure reply targets the original chat, topic and message, even when there are no words to pass along.

On success the handoff is `deliver(update, message, transcript)`. Keeping all three arguments makes a difference when I switch to typing halfway through a conversation. Say Hermes asks which Saturday I meant. I can type “this coming one” in the same conversation. In the other direction, `personal_voice_fixture.py` checks that ordinary speech can answer a clarification but a spoken confirmation can’t satisfy a pending approval. Turning audio into text doesn’t turn it into a typed control.

I exercised Telegram-shaped updates in isolation, a disposable speech provider and scripted conversation turns. Those checks cover different failures. If Saturday becomes Sunday, I’d replay the recording against the provider. If the transcript says Saturday and the tool looks up Sunday, I’d start with the conversation turn. That’s also why I like the reply to say “Here’s Saturday’s list.” It saves me opening a trace to spot a bad date. None of this was a live recording test from somebody’s Telegram chat.

- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Home Assistant local voice assistant](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/)
- [Whisper source](https://github.com/openai/whisper)
- [Hermes integration series](/posts/hermes/)
