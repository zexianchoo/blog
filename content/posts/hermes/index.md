---
title: "How I wired Hermes into my homelab"
date: 2026-11-29
lastmod: 2026-12-21
weight: 1
summary: "I wanted Telegram to find a file for me. My first deployment couldn’t even reach the file server."
description: "A trip from Telegram to Seafile, with a detour through my Kubernetes cluster to figure out why the first rollout failed."
tags: ["Hermes", "Hermes Integrations", "Self-Hosting", "APIs"]
author: "Sean"
draft: false
---

I have a perfectly good file browser. I also have a habit of giving a file a very sensible name and then, a few weeks later, coming up with an entirely different sensible name for the same file.

So I wanted to text my bot something like “what did I call that packing list?” and have it go look in Seafile for me.

The first time I tried rolling out the Seafile integration, it failed before I got to ask the question. The thing I’d deployed to look for files couldn’t reach my file server.

Excellent start lol.

## What’s actually running?

I’m using **Hermes Agent**. I didn’t write the agent or the Telegram gateway. What I’ve been building is the plumbing between Hermes and the stuff I already run in [my homelab](/posts/homelab-migration-2026/).

Telegram is the bit I interact with on my phone. The gateway picks up the message and hands it to Hermes. For each turn, the model gets a set of tools it can call. Some are native Hermes tools. For others I run a tool server that talks to Hermes over the Model Context Protocol (MCP).

{{< figure class="hermes-figure" src="infrastructure-flow.svg" width="600" height="490" align="center" alt="A message reaches the Hermes gateway, which sends an allowed request to a tool adapter. The adapter calls the source app and returns the outcome. Hermes keeps chat context while the app owns durable records." >}}

Take the packing list. I’m making up the filenames here, but this is how I’d expect the conversation to go:

> **Me:** What did I call that packing list?
>
> **Hermes:** I found `packing-list.md` and `packing-list-old.md`.
>
> **Me:** What’s in the first one?

There’s a pretty useful distinction between those two messages. The first one needs a filename search. The second one needs to open *one* file. If I’m trying to remember what I called a PDF, I really don’t need the contents of every PDF I own sent to a model to figure that out.

{{< figure class="hermes-figure" src="request-to-result.svg" width="600" height="514" align="center" alt="Four steps in a fictional lookup. Chat asks for a packing list, Hermes chooses filename search, the tool finds packing-list.md, and Hermes replies with the filename." >}}

## How much of my NAS does a chatbot need to see?

Very little, as it turns out.

The part I like about writing the adapter myself is that I get to decide what a search means. I can give it a particular workspace, limit how much of the directory tree it walks and have it tell me when it stopped early. If it runs out of room halfway through, “I didn’t find it in the folders I checked” is a perfectly good answer. “You don’t have a packing list” is going to have me making another packing list.

{{< figure class="hermes-figure" src="tool-boundary.svg" width="600" height="456" align="center" alt="Chat passes a request to Hermes, which calls a filename lookup. The lookup can reach the example workspace. A separate workspace sits outside the tool's scope." >}}

I also wanted to be able to edit the file. Say I ask Hermes to add a charger to the list. While it’s working, I open Seafile on my laptop and add a travel adapter. If Hermes uploads its copy of the list over mine, I’m going on holiday with a charger I can’t plug in.

That’s why the [Seafile integration](/posts/hermes-seafile/) keeps the revision it read. If the file has changed by the time the edit goes back, the write can stop there. I’d much rather have the bot ask me about an edit than find out what went missing when I unpack.

## Back to the deployment that didn’t work

I run this on Kubernetes and use Argo CD to apply changes from Git. The Seafile rollout had a preflight check for storage connectivity. It failed from the environment where the integration was supposed to run. Opening Seafile from my laptop would’ve been a spectacularly useless way of proving otherwise.

I reverted the rollout, fixed the connection and ran the check again. Once it passed, I used a disposable file to exercise the whole thing:

1. Create the file and list the directory it’s in.
2. Find it by name, then read it and keep the revision.
3. Update it against that revision and check the result.
4. Restart the process. Read the file again and compare the contents **and** the revision with the ones from the update.

That last read was my favourite part of the test. I could throw away the process that had done all the work and still get the edited file back from Seafile.

It also explains why I’m careful about what I mean by “rollback”. I can put the previous gateway image back. If the new version already wrote a file, congratulations, I now have the old gateway and the new file.

## Which version of the tool did I just test?

This got a bit more interesting once I had a few integrations sharing a gateway. I can change one tool in its own directory, build it separately and still have to restart the process that’s handling my Telegram messages to pick it up.

There’s another wrinkle. A startup container can install the tool code that the gateway loads. I can look at the running gateway’s image digest, compare it with the one I expected and be completely right about the gateway while knowing absolutely nothing about which copy of my tool got installed.

So when I’m checking a release I look at the rendered Kubernetes manifest, compare the running images with the digests I meant to deploy, then check where the loaded tool came from. After that I still want to make a request that actually uses it.

I ran into a good example of why with [image generation](/posts/hermes-image-generation/). Telegram worked. Hermes could reply. The image tool wasn’t available for the turn. I could’ve spent the afternoon debugging an image generator that hadn’t been asked to generate anything.

## The integration series

The funny thing about getting the file lookup working is how quickly I went from “what did I call that list?” to “can I just send a voice note and have it show up in TodoChoo?”

I wrote up the individual builds below. If you want to follow that voice note, start with [getting the audio out of Telegram](/posts/hermes-telegram-voice/) and then [figuring out what ‘tomorrow’ means to TodoChoo](/posts/hermes-todochoo/). If you’re here because you also have three copies of `packing-list-final.md`, start with Seafile :)

- [Seafile file lookup and safe saves](/posts/hermes-seafile/)
- [TodoChoo task capture and local dates](/posts/hermes-todochoo/)
- [Homebox inventory lookup and drafts](/posts/hermes-homebox/)
- [Home Assistant sensor readings and freshness](/posts/hermes-home-assistant/)
- [Uptime Kuma status and outage history](/posts/hermes-uptime-kuma/)
- [Hindsight memory and ranked recall](/posts/hermes-hindsight/)
- [Google Calendar event previews and confirmation](/posts/hermes-google-calendar/)
- [Telegram voice input and transcription](/posts/hermes-telegram-voice/)
- [Web search and source verification](/posts/hermes-web-search/)
- [Image generation and Telegram delivery](/posts/hermes-image-generation/)

## Software and docs

- [Hermes Agent source](https://github.com/NousResearch/hermes-agent)
- [Hermes messaging gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/)
- [Hermes MCP integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- [MCP tool specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Kubernetes image documentation](https://kubernetes.io/docs/concepts/containers/images/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/en/stable/)
