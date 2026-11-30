---
title: "Hermes and Image Generation"
date: 2026-11-29
summary: "The real output is the picture I can open, which turns out to be a decent integration test."
description: "A build note on exposing image generation through Hermes, recovering a missing tool, and verifying Telegram photo delivery."
tags: ["Hermes", "Hermes Integrations", "Image Generation", "Telegram"]
author: "Sean"
draft: false
---

I wanted to ask for a picture in a chat and get a picture back. That sounds like one thing. It involves enough separate pieces that I got a very useful failure out of it before I got a picture.

For this chapter of the Hermes integration series, imagine the request is for an original illustration of a red sailboat on a foggy lake. There’s no reference image, person, or private document involved. I want the assistant to generate the illustration and send it back as a Telegram photo I can open.

## The prompt isn't the output

Hermes can expose image generation as a tool. The model can interpret a request and call that tool with a prompt. A generator handles the rendering. The chat adapter has to return the image in the form I can use. Every step cares about a different kind of result.

If I ask for “a little red sailboat on a foggy lake,” the prompt can give the generator a neat brief. Something like an illustration, a red hull, pale mist, quiet water, and a simple composition. There’s no reason to include what I was talking about the previous day just because I’m using a conversation to request it.

I think of this as a request to make a file. The response can describe the goal and perhaps say it’s making progress, but it needs pixels at the end. “I made you a lovely sailboat picture” is a very friendly sentence. If the image failed to reach me, I bought a sentence with no sailboat.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A fictional sailboat prompt passes through Hermes tool selection, generation and Telegram photo delivery." caption="The request is complete when it produces an image attachment I can open from the chat." >}}

One detail I like about this example is that I can test it without agreeing that the picture looks great. A generated image can be a mediocre red sailboat and still show that the integration worked. Evaluating the picture’s composition, or whether the model followed the prompt exactly, is a separate question I can answer once the file actually arrives.

## The tool went missing first

One of the failures I investigated came before the generator. A turn omitted the image tool from what the assistant could use. The chat could still respond. The model just didn’t have the relevant option for that turn, which makes the situation look like a generation problem if I only pay attention to the reply.

I wanted a following test to start by checking tool availability in the intended chat. Can this request see the operation it needs? Does it select the operation when I ask for a neutral image? If the tool is missing, there’s no reason to spend time changing the prompt or trying to diagnose the rendering service. Those components never received the request.

This also sold me on testing a conversation that’s already underway. A fresh chat can have a different set of discovered capabilities from an ongoing session. As a user, I’m more likely to type “can you make me a picture?” in the conversation I already opened. Both are legitimate ways to reach the feature. A fixture that always starts from a blank conversation is useful but has a narrower claim.

After repairing discovery, I ran a neutral live request. The trace showed the image-generation operation selected for the turn, and Telegram accepted the photo. That gave me evidence for both the call and the media delivery. I kept the gallery-style question about what images it might make out of that check. I mostly wanted to know that it could send me one.

## Break the errors into places I can inspect

The path has enough moving pieces that I wanted failures to retain their origin. If the tool never appeared, I look at the tool registration and the current session. If rendering was attempted and failed, I look at the generation step. If I know a file was produced but it didn’t show up in chat, I look at the message delivery path. A single “generation failed” status can cover all three and steer me toward the wrong fix.

| Stage | Evidence I want |
| --- | --- |
| Discovery | The relevant tool was available on the request. |
| Dispatch | The turn actually called the generator. |
| Rendering | The attempt produced an image artifact. |
| Delivery | Telegram accepted a photo response. |
| Review | The recipient can open and inspect the picture. |

Those evidence points also help with a retry. If the last stage failed, I may already have an artifact. Generating a second image before checking can give me two pictures, more wait time, and a result that looks different from the first one. If I can recover the result already made, that is a different operation from asking for a new version.

I want the user-facing response to be proportionate. If the rendering service is down, I can tell the user I couldn’t make a picture. If the picture was made but I can’t verify delivery, I can say that. They don’t need a stack trace, but it helps to tell them whether trying the same request again would even address the problem.

## What I want from the chat attachment

It’s tempting to think of image delivery as attaching whatever file is around and calling it done. I like giving it its own check. The media should be an image of the expected type, and the attachment that reaches the conversation should be the result of the current turn. A previous preview left over on disk would be an easy way to pass a superficial “something arrived” check.

An attachment is also different from a link. Linking a public image may be exactly what I want if I asked to find an existing file on the web. In this example I asked the tool to make a new image and return it. I want to receive the new artifact from the operation whenever that’s supported. The delivery path therefore has to know what result it’s working with before it formats the reply.

The detail that seems silly until you try to verify it is the difference between a successful generation response and proof that the image is available to read. It’s possible to report a result before the artifact has been fully delivered, or to leave the media step in a separate queue. I wanted to check the outcome the user cares about. From that point of view the work isn’t done until there’s a picture in the conversation.

## Test selection without testing somebody’s photograph

I like a neutral original subject for a smoke test because it gives me a recognizable result without doing anything consequential. A red sailboat is specific enough that I can recognize whether I’ve attached the output from a different example. It also gives me room to check shape and colour without using a real photograph or a private project as the input.

There are a few different snapshots I can compare. On the dispatch side, I can see whether the selected operation was the image tool. At the artifact stage, I can check that there is an image that opens. At the chat end, I can find the corresponding attachment. If I’m testing a retry after delivery failed, I can see whether the second attempt reused the original output or started a second generation. It’s much easier to check those with a made-up test than to ask what happened to an existing private image that was already supposed to be on someone’s phone.

I also want to exercise a normal text turn before the image test. It gives me a simple way to rule out a broken messaging connection. I’d do a check from an already-open conversation too, because that’s where the assigned set of tools can differ from a freshly created session. For the actual release I cared that the observed turn showed image-tool selection and a photo result. The rest are the controls I’d use to understand which part broke if another update changes that behavior.

## A file has a lifecycle after generation

A successful generator can return an artifact that is available now and has some rule about how long it will be kept. The conversation reply might arrive right away or after a delay. If a delivery attempt needs to use the result again, the file needs to still exist for that attempt. If there’s no reason to keep the artifact after its intended use, I’d rather cleaning it up be a deliberate part of the implementation than a side effect of the next restart.

This matters in error cases in particular. Say I close the chat before the image arrives and reopen it later. There might be a delivered photo waiting for me. If delivery failed and nothing has been saved for retry, the assistant cannot recover the earlier image by describing what the prompt was. If I ask for a new picture, it might look entirely different. These aren't problems a better prompt will solve. They belong to the artifact and delivery paths.

The same thinking helps with case descriptions in a runbook. Instead of asking “does the image integration work?”, I can ask “can the current session select the tool?”, “did the generation produce an openable image?”, and “did the intended chat accept it?” Those are short questions a person can verify. They’re also small enough that I can reproduce them with a neutral request after changing the backend without needing to share an old conversation to establish what success looked like.

### A quiet success is still worth recording

The result I want to know about can be small enough to write in one line in a release note. A neutral request selected the expected tool, an image was generated, and the chat service accepted the photo. I don’t need to keep the generated image or the complete prompt in that record just to remember which operation worked. A second test, if I run one, can use another equally neutral subject.

I found it easier to troubleshoot the integration when the record had the stages in order. The first failed check tells me where to begin. If tool discovery and dispatch passed, I don’t need to guess whether I asked for a picture clearly enough. If delivery passed, I can look at the image on its own terms. A rather strange sailboat can still be a useful result from this test. I can ask for a prettier one after I know I’m looking at the right file.

## Keep the integration small enough to explain

I like having an image tool available next to ordinary chat. I can ask for a little illustration, open it, and decide whether to make another. There’s a decision to make about how much creative control belongs in the chat request, though.

The prompt can carry things that matter to the result, such as subject, style and composition. I don’t think it needs to solve the entire creative project in one go. If I want a new version, a follow-up can say “make the fog lighter” or “move the sailboat to the right.” That’s much more useful when the previous image is known and available. Otherwise the assistant may be describing a revision to something neither of us can see.

The work I verified was the tool path and Telegram delivery for a neutral request. I’d exercise a separate flow for editing a reference image or continuing a sequence of revisions. There’s a different asset to keep track of, and there may be new decisions about which attachment the user meant. I’d treat those as their own tests instead of assuming that every possible kind of image request got covered by the one sailboat.

In the end my favourite check is still the most obvious one. Ask for a harmless picture and open the attachment. If it didn’t arrive, I have a specific place to begin looking. If it did, I can finally get on with deciding whether that’s a decent sailboat.

- [Hermes Tool Gateway documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/tool-gateway)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Hermes integration series](/posts/hermes/)
