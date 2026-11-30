---
title: "Hermes, one tool at a time"
date: 2026-11-29
weight: 1
summary: "How I run the gateway, adapters, and releases behind my Hermes integrations."
description: "The infrastructure behind Hermes in my homelab, from Telegram and tool dispatch to durable state, Kubernetes and rollout verification."
tags: ["Hermes", "Hermes Integrations", "Self-Hosting", "APIs"]
author: "Sean"
draft: false
---

I wanted to be able to ask for a file from chat. Something like “what did I call that packing list?” It’s a quick question to type. Finding the answer means opening the storage app, remembering which folder I used, and trying filenames until one looks familiar.

Surely I could spend more time wiring up an assistant to save myself a couple of taps.

The single file lookup grew into quite a few different kinds of work. I can explain the individual operations in their own posts. This one is about the infrastructure I ended up wanting behind all of them. I wanted the pieces to be small enough to test on their own, clear enough to blame when a request goes wrong, and possible to update without treating every working tool as part of my next experiment.

## What happens after I hit Send?

I started with **Hermes Agent** and its messaging gateway. Telegram handles sending and displaying messages. The gateway turns the incoming update into a conversation turn. Hermes runs it, gives the model the appropriate tools, and handles the result. A storage or monitoring adapter can do its specific job without knowing what a Telegram update even looks like.

Here’s the shape I think about while working on the system. The diagram shows application roles.

{{< figure class="hermes-figure" src="infrastructure-flow.svg" width="600" height="490" align="center" alt="A message reaches the Hermes gateway, which sends an allowed request to a tool adapter. The adapter calls the source app and returns the outcome. Hermes keeps chat context while the app owns durable records." caption="Chat, tool execution and application state have different jobs. The same roles show up in the file, task, monitoring and memory integrations." >}}

For a fictional file lookup, the gateway receives “find my packing list,” Hermes lets the model choose a filename search, and the adapter returns a match from storage. If the result is `packing-list.md`, that name can make its way back to chat. This is the small useful thing the infrastructure needs to support.

{{< figure class="hermes-figure" src="request-to-result.svg" width="600" height="514" align="center" alt="Four steps in a fictional lookup. Chat asks for a packing list, Hermes chooses filename search, the tool finds packing-list.md, and Hermes replies with the filename." caption="A fictional request is a useful probe. It checks more than a greeting because it needs a real result from the tool." >}}

A greeting helps me check that messaging works. A file result checks some extra parts of the system. I want to know whether the model got a tool, whether dispatch actually ran, and whether the source could give the adapter a meaningful response. As soon as I make one of those checks explicit, a lot of “Hermes is broken” turns into a specific question I can investigate.

## Why put anything between Hermes and the app?

I use **native Hermes tools** where that fits, and **Model Context Protocol (MCP)** where I want the agent to talk to a tool server with a defined interface. MCP standardizes how tools can be advertised and called. It still leaves me with the useful application work of deciding what an operation takes, what it returns, and what happens if it fails.

I ended up keeping those application decisions in adapters. A file adapter knows about filenames and revisions. The task app knows what a due date means for an account. A monitoring read has to decide whether an old heartbeat is evidence of anything current. I don't want to implement those rules by telling the model to be very careful and hoping it remembers all the qualifiers.

The adapter is also a place to keep the interface narrow. If the only question is whether a monitor is up, the operation can be a small read. It needs its configured source and a valid selection. It doesn't need the tool equivalent of opening the whole dashboard on the user's behalf. Likewise, a file lookup has a useful boundary at the workspace it can read. The assistant can choose among the searches it can perform. The storage path can enforce where those searches go.

{{< figure class="hermes-figure" src="tool-boundary.svg" width="600" height="456" align="center" alt="Chat passes a request to Hermes, which calls a filename lookup. The lookup can reach the example workspace. A separate workspace sits outside the tool's scope." caption="A small operation should have a small reach. The file lookup shows one example of that boundary." >}}

I find it useful to treat the returned data with the same discipline as the input. If I need a filename, the whole document would be extra information. If the tool couldn't get a result, an explicit failure is better than a politely phrased guess. Tool metadata and prompts make the conversation more useful. Application checks make the underlying behaviour repeatable.

## Who owns the state?

One early temptation was to put everything in the conversation. It already contains the user's request, the assistant's claim about what it did, and probably enough context to reconstruct part of the operation. It cannot tell me whether TodoChoo still has the task, whether Seafile accepted the final version, or whether the monitoring service took another measurement after the last reply.

I think of three different things I might need to keep.

| State | What I use it for |
| --- | --- |
| Conversation state | Continue a turn or follow up on the same request. |
| A write receipt | Recover the outcome of a particular operation on retry. |
| Application records | Read the current task, file, event or measurement. |

A practical example is a timeout after a save. The conversation tells me I asked for the write. The app, or a verified receipt, can tell me whether it happened. If I only have the prompt after a restart, I still don't know whether doing the same thing again would create a duplicate. That distinction shows up in several of the integrations, even though each app keeps a different kind of record.

Longer-lived services have a similar problem on reads. Hindsight needs durable source material if a recall is supposed to survive a service restore. Uptime Kuma history depends on the observations actually retained for the period. If half the observations are missing, it matters even when the current monitor is up. The infrastructure is doing its job when it helps the conversation report those limits.

## A dependency can fail while the bot is fine

The first Seafile rollout failed at the storage preflight. The candidate couldn't establish that it could reach the storage service from the environment where it would run. I reverted that attempt and repeated the preflight after fixing the connection. This was one of those problems I could have spent a long time “correcting” with changes to the model and made absolutely no progress.

I like keeping that kind of failure attached to the dependency. A monitoring collector without a usable source cannot supply fresh history. A voice note without a working transcription provider has no transcript. Those should produce understandable results for the request that needed them. I still want an ordinary conversation or a healthy unrelated tool to be useful if it has everything it needs.

That doesn't happen merely because I have separate modules. I have to check it. I can make a disposable version of the dependency unavailable, see which tool fails, and exercise another route in the same run. This says something about the boundary between the integrations. It also tells me when my test only proved that a container started.

I ran into the other direction of this problem with image generation. The bot could talk and still be missing the tool it needed for the turn. The most informative first question there was whether it could select the tool at all. Generator troubleshooting came later. The more dependencies I add, the more I appreciate being able to name the first stage I know failed.

## How I release the pieces

I use **Kubernetes** and **Argo CD** to manage the running deployment. I care about having the source and the running artifacts linked. If I have a locally successful change, an image pushed to a registry, and a workload that is still running the previous release, those are three perfectly possible facts at the same time.

I check what the deployment description changes before attempting a rollout. This is particularly useful for the shared gateway. A tool can have its own package and still rely on the same process that hosts other tools. If changing that package requires replacing the common gateway, I need to check both the new operation and what that restart affects. I find keeping an eye on that distinction saves me from describing a release as independent just because its code moved into a different directory.

For images, I use immutable digests when I need an exact comparison. After deployment I check which artifacts are running. There’s more to that than assuming the latest image is the one I built. A startup component can install the actual tool code into a gateway. If I’m checking the identity of the tool, I need the resolved source that is actually in use, as well as the name of the long-running process it landed in.

Here’s the sequence I use to think about the release.

1. Exercise the adapter against controlled results and failure cases.
2. Join it to the real agent and message handling in a disposable environment.
3. Review the rendered deployment and the artifact identities it selects.
4. Check readiness and the first dependency that needs to work in that environment.
5. Exercise a source-backed use case with an appropriate test input. Check what the application actually returns or saves.

A fixture can use a scripted model and synthetic messages to make exact tool behaviour observable. A running test tells me about the actual path, even if I have less instrumentation for a particular turn. Those aren't interchangeable. One of the most useful habits from this project is recording the narrower conclusion each check supports. Otherwise it’s quite easy to go from “the model returned a good link” to “I verified web search ran in production,” with nothing in the middle to establish it.

## Restarts are part of the test

After a restart, I want the assistant to read its state from the place that actually owns it. In the storage rollout, I reread the same synthetic file through a new process and checked the version and contents. That gave me a stronger test than getting another good-looking reply from the process that did the write.

A rollback also means different things depending on what changed. Reverting a gateway image can restore code and tool registration. It doesn't undo a task or event that the source already saved. For those features I want recovery to preserve the durable result and let the integration find it again. If a proposed change can't do that, I'd rather find out in the disposable fixture.

I still use Telegram because it’s the easy part to reach. The work behind it looks a lot like the rest of my homelab. A dependency has an identity. It can fail at a particular stage. A release needs a way to prove which code and which state are actually in use. I thought I was adding another chat feature. I ended up needing another way to be definite about what worked.

## The integration series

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
