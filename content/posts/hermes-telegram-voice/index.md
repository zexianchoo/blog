---
title: "Hermes and Telegram Voice"
date: 2026-11-29
summary: "I wanted a voice note to behave like a message, with a few important differences."
description: "Engineering notes on admitting, downloading, transcribing and safely routing Telegram voice notes."
tags: ["Hermes", "Hermes Integrations", "Telegram", "Voice"]
author: "Sean"
draft: false
---

I wanted to talk to Hermes while my hands were busy. I was already using Telegram to type at it, so a voice note looked like the obvious shortcut. Technically it’s a message. The bit I underestimated is how many more things have to happen before the assistant has a sentence to answer.

The examples in this chapter of the Hermes integration series use made-up speech such as “what’s on my list for Saturday?” I can synthesize that sentence for testing without borrowing anybody’s actual recording or giving the test harness real account access.

## There are two separate deliveries

Telegram delivers an update describing a voice message. The assistant still needs to fetch the media. The transcript is generated after that. When the Bot API wrapper says the message arrived, that gives me the event and enough information to fetch the attachment under the right conditions. It doesn’t give the model the words.

That makes admission the first thing I care about. If a particular source message should never reach the assistant, I want to stop before fetching the audio. A denied message should leave no downstream attempt to download or transcribe it. That’s more meaningful than fetching the file and silently doing nothing with the transcript. The download was already an action by then.

The allowed path needs to retain which conversation the original message came from. I want the transcript of my follow-up to continue in that conversation and the reply to go back to the source that was admitted. A speech-to-text service returns words. It doesn’t get to supply new chat identity or context. Those come from the original event.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="The assistant checks the source of a fictional voice note before fetching its audio, transcribes it, and returns a reply to the original Telegram conversation." caption="Admission comes before the audio fetch. The transcript keeps the original conversation context." >}}

Getting that identity right also makes retries easier to think about. An update may be delivered again. I care whether the underlying message was already processed, including if it arrives under a different delivery event. Using a transient event counter as the only identity can make a repeated note look new. The synthetic tests drove duplicates and process restarts so the integration had to make that decision without relying on a perfectly behaved poller.

## Validate some audio before asking it to become words

The Telegram client knows it recorded a voice note. On the server side I still want to validate what was downloaded. The audio might be damaged, longer than I can reasonably decode, empty, or unrelated to the media type I thought I requested.

I tested a normal synthetic Ogg/Opus note and then tried examples one constraint at a time. A short note with ordinary speech should be able to reach transcription. An invalid file should produce an understandable result without passing whatever bytes it had into the rest of the assistant. A fetch timeout has a different cause from a decoder rejecting audio. Those are worth distinguishing in the test evidence even if the chat reply for both is fairly short.

There’s also a difference between no words and a provider failure. Silence is something the audio can actually contain. A failed transcription attempt is a service problem. In either case the assistant has nothing useful to answer, but the next try looks different. I can move the microphone closer for one. The other might be worth trying again later.

I like checking where the temporary data goes. The audio is useful to the step that transcribes it. The rest of the turn needs a bounded written result and the context carried from the original message. The tests can look for synthetic file and text markers at the boundaries I care about. That’s easier than trying to infer what must have been retained from a nice-looking reply.

## Whisper can do one small job here

Home Assistant’s Assist stack already has components for speech-to-text, intent and text-to-speech. I tested a path that uses the speech-to-text piece and returns the result to Hermes for the conversation. For this integration, I wanted that split to stay visible. Sending audio to a second assistant and asking it to decide what the speaker meant would give me two places to debug the same question.

The controlled provider setup used Home Assistant and a Whisper provider. A known recording and a known result give me a way to tell whether the integration actually talks to the service in the format it expects. I separate that from tests that substitute a scripted model, because those are answering questions about tool selection and replies. A successful transcript does not prove the model selected the right operation.

I also tested transcription being unavailable. I prefer an explicit failure to trying a different provider behind the scenes. A fallback can change where audio goes and what quality the result has. If I want another path, I want to know how it behaves and check it deliberately. That’s especially important for speech. The same sentence typed into a text box and recorded with a microphone have different amounts of surrounding evidence about the speaker.

One surprise in early testing was that the message input could appear to accept a voice note even in a profile without an effective transcription provider. The event made it far enough to look like the feature was hooked up. The test that actually asked for a transcript exposed the missing dependency. Now I count “supports voice” from a complete checked turn or a known provider boundary, not from a recorded attachment arriving at the bot.

## A transcript can be wrong in harmless and important ways

If I ask about the list for Saturday and the transcript says Sunday, I might notice the mismatch if the reply includes the date it checked. If the transcript contains “confirm,” that doesn’t make it a valid confirmation for a protected operation. This is one of the places I want speech and typing to behave differently.

Speech-to-text turns sound into a probable string. A protected confirmation is an intentional instruction with a particular source and context. I put tests around the difference, including a spoken phrase that looked like a special command. It should reach the ordinary speech route or be rejected as appropriate to the operation. I should still be able to use the explicitly typed control when I intend it.

| Synthetic test | What I check |
| --- | --- |
| An ordinary voiced question | The transcript proceeds in its source conversation. |
| The same attachment replayed | The request is admitted once. |
| An invalid or silent clip | No normal assistant operation starts. |
| A spoken protection phrase | It can’t stand in for a typed confirmation. |
| A denied message source | No file lookup or transcription is attempted. |

I find this a useful way to make the answer legible. The model can be good at recovering a harmless phrase from conversational context. That’s part of why I wanted to talk to it. I still don’t want it guessing its way into a change that deserved a separate input.

## I wanted a text follow-up to feel ordinary

The other half of the experience happens after transcription. Say the example note asks what’s on the list for Saturday, and the assistant asks which Saturday I mean. I might tap a reply and type “this coming one.” I don’t want to have to send another recording to stay in the same conversation. The original event establishes the thread and the transcript supplies the words. A typed reply can use the same context without pretending it came from the earlier recording.

That separation matters if I want to diagnose a wrong answer. If the transcript is correct and the assistant still looked at the wrong day, the provider isn’t what I’d check first. If the voice message gets accepted but no tool sees a transcript, I have a different problem. If transcription runs and the reply goes to the wrong place, I need to inspect the routing and original message context. The fact that the clip arrived as a Telegram update doesn’t answer any of those questions.

In the fixture, I can ask the initial question by voice and write a short typed correction. I can then see what the tool actually received and where the reply went. That looked much more like the feature I wanted than a standalone transcription test that only printed a string in a terminal. I still keep the terminal-sized test because it is easier to tell whether a provider or decoder regression is hiding inside a longer failed scenario.

## A failure should also belong to the right conversation

I used to think of error handling as something that happened after the useful bits. For a voice note, the error may be the only thing the user sees. If it’s sent to a different chat, or arrives multiple times after a repeated delivery, I’ve created another problem without producing a transcript.

For a bad synthetic clip, I want at most a short, contextual response when it makes sense to reply. A denied event shouldn't get that far. A repeated event should also behave consistently with the response rules for its original source. Those decisions are much easier to follow if the stage that owns them keeps the original event identity around.

I also wanted the retry decision to belong to the actual failure. Reusing a safe result for a duplicate is one thing. Running a new paid or external transcription request for a corrupt or unapproved clip is another. Keeping failure and duplicate cases separate in tests helped me notice when a fixture was only checking what the chat adapter printed, and wasn’t checking the number or order of calls the handler made.

In the end, the voice case gave me one of my favourite test patterns from this work. Use a harmless sentence I can reproduce, follow one original message across the boundaries I care about, then replay it after a restart. If the only thing I can assert is that some text came back, I’m exercising a demo. If I know which audio was accepted and why, I have a story I can debug.

There’s one more practical check I like in the follow-up case. If a date or a name is the part of the transcript that matters, I want the reply to expose the interpretation instead of making me infer it. “Here’s Saturday’s list” is a tiny piece of context, but it gives me a chance to correct Saturday if that was the word the provider got wrong.

## What I verified and what I left open

I exercised the actual Telegram update shape in a network-isolated fixture and generated the recordings locally. That gave me known audio for valid notes, silence and corrupted inputs. I also exercised the configured speech-to-text interface with a disposable provider, then used scripted turns to check that the typed follow-up and the synthetic transcript continued in the intended conversation.

The earlier baseline check exposed a few rough edges, including providers unavailable in a clean profile and the direct handler accepting a repeated update. The later route and replay fixtures covered the controls I needed to distinguish those cases. I used the provider and gateway evidence for the write-up. I’m not counting it as a live recording test from somebody’s actual Telegram chat.

That last distinction sounds picky until I’m trying to diagnose a failure from my phone. The Bot API can accept a message, the integration can fetch a file, the provider can produce a transcript, and the assistant can still answer a different question from the one I meant. Each stage deserves its own check. I wanted convenience for a short question while my hands are busy. I got it by admitting that a voice note is a much more complicated package than a line of text.

- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Home Assistant local voice assistant](https://www.home-assistant.io/voice_control/voice_remote_local_assistant/)
- [Whisper source](https://github.com/openai/whisper)
- [Hermes integration series](/posts/hermes/)
