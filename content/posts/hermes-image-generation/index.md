---
title: "Why the Hermes image tool disappeared from a Telegram turn"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I fixed image discovery at request assembly, then followed the generated PNG through validation and Telegram photo delivery."
description: "I fixed image discovery at request assembly, then followed the generated PNG through validation and Telegram photo delivery."
tags: ["Hermes", "Hermes Integrations", "Image Generation", "Telegram"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A red sailboat reflected in a misty mountain lake."
---

“Draw me a red sailboat on a foggy lake.”

If the boat comes back blue, I’ve got something to argue about with the image generator. I got stuck a step earlier. How could the image plugin be registered and the model still have no way to ask for a picture?

The place I needed to look was the list of functions going out **on that model request**. The image tool was missing. I could have spent all evening improving the fog.

## The awkward lifetime of a tool

I wanted to make pictures from my own direct Telegram messages. That sounds like a setting I could flip when the agent starts, until I think about what the permission depends on. The handler checks the original text event, the sender and chat, the intake adapter and the active session. A scheduled job or a delegated agent doesn’t get to send a photo just because the parent conversation could.

Hermes can reuse a tool list across turns. My permission lasts for one turn. Saving a successful authorization in the session’s tool list would be wrong, but leaving the tool out of that list and trusting the next request to inherit it gives me exactly zero sailboats.

The fix in the image plugin’s `_install_schema_guard` handles both lifetimes. It keeps the generic `image_generate` and the scoped `generate_private_image` out of the reusable snapshot. When the foreground request is built, it takes the supplied `tools_for_api` list, falling back to the agent’s definitions if needed. For an eligible turn it removes any old copy of the private definition and appends one fresh schema. It also adds the name to `valid_tool_names` so the agent can accept the call.

Here’s an illustrative trace of the image functions only, with an already-open conversation:

```text
cached definitions                         []
authorized foreground request              [generate_private_image]
request built again during that turn       [generate_private_image]
request outside the authorized scope        []
```

The remove-then-append matters on that third line. I want one definition even if the input already contains it. The final request builder filters out the generic tool and strips the private one outside the foreground scope. A `finally` block discards the temporary valid name and resets the agent context when the conversation call ends.

{{< figure class="hermes-figure" src="integration-flow-7b183478.svg" width="640" height="364" align="center" alt="The model needs a visible tool. An image file then needs to reach Telegram." caption="The request is complete when it produces an image attachment I can open from the chat." >}}

## What the model gets to choose

For the sailboat I’d expect arguments along these lines. This is an illustrative call, not the prompt from my live check.

```json
{
  "prompt": "A small red sailboat on a foggy lake, pale mist, still water",
  "aspect_ratio": "landscape"
}
```

The other shapes are `portrait` and `square`, with square as the default. The handler checks the encoded prompt against a 2,400-byte limit. Counting characters in the schema alone wouldn’t enforce that for multibyte text.

What I really like about those two arguments is what’s missing. There’s nowhere to put a destination chat or a file to upload. Extra keys fail validation. The plugin gets the destination from the authorized event and the image from the provider result. Even if the model sees the schema, the handler checks the turn again.

## A successful render can still leave me without a photo

The provider returns an image location. `_validated_png` checks the expected generated-image cache location and requires a nonempty regular file no larger than 8 MiB. It reads at most the limit plus one byte, then checks the bytes as a PNG. The image must have a single frame and neither edge can exceed 3,072 pixels. The validator calls `verify()` before the bot gets the bytes.

For example, a hypothetical 4,096 × 512 PNG could compress beautifully and still fail the edge check. If I saw a successful provider result for that file and no Telegram upload, I’d look at validation before touching the bot. The upload uses the checked bytes in an `InputFile`, so it doesn’t have to reopen the provider’s path later.

The last hop crosses from the tool into the event loop running the Telegram bot. The handler schedules `_send_photo` with `asyncio.run_coroutine_threadsafe` and waits up to 30 seconds for the result. That gives me a particularly annoying failure to reason about: **`delivery_unconfirmed`**. If the wait times out, I don’t know from that status whether Telegram accepted the photo.

I’d check the chat before asking for another render. The plugin marks the turn as attempted before calling the provider. A second attempt in that turn gets `already_attempted`, even if the first one never got a delivery acknowledgement. A new generation could give me a different boat. There’s no promise here that repeating the prompt resends the same PNG.

## The fixture uses a lighthouse

`check-owner-telegram-image.py` uses a synthetic lighthouse request and checks the function names in the outgoing request. On the delivery side it compares the uploaded photo bytes to the fixture image and checks the destination and content protection flag. That’s a much better assertion than “a file exists.” A stale preview could pass that one. The negative cases check for no provider calls and no photos.

After repairing discovery I made a neutral live request. The trace showed the image operation selected and Telegram accepted the photo. That’s where my evidence stops. I’d still open the attachment to judge the picture, and I’d need a separate flow for “keep this exact boat but make the fog lighter.” The tool takes a prompt and a shape. It has no reference-image input to tell it which boat I meant.

- [Hermes Tool Gateway documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/tool-gateway)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Hermes integration series](/posts/hermes/)
