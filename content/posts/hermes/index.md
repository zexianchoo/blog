---
title: "From Telegram to Seafile: tracing a Hermes tool call"
date: 2026-11-29
lastmod: 2026-12-28
weight: 1
summary: "I traced a file lookup through the Hermes gateway, a native plugin and a Unix socket to find out what my Kubernetes rollout had actually verified."
description: "A walkthrough of tool discovery, process isolation, storage readiness and restart tests for my Hermes deployment."
tags: ["Hermes", "Hermes Integrations", "Self-Hosting", "APIs"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A paper plane follows a looping path toward a house filled with servers."
---

The first time I deployed my Seafile integration, the storage check failed before Hermes could look up a single file. I could open Seafile from my laptop. Telegram could still deliver a message to the bot. Neither request took the route that had just failed.

The request I cared about was much smaller than the deployment: *find the packing list*. Following that one lookup turned out to be the most useful way to explain [my homelab](/posts/homelab-showcase/).

## Which process makes the HTTP request?

I use Hermes Agent for the conversation and its Telegram gateway for the message transport. Some of my integrations run as Model Context Protocol (MCP) servers. For Seafile I used a **native Hermes plugin** and a separate storage process. The plugin registers tools in the gateway. The storage process is the only part of this pair that gets the Seafile credential.

{{< figure class="hermes-figure" src="infrastructure-flow-d344bf5b.svg" width="640" height="440" align="center" alt="Hermes handles the conversation. An adapter reads the durable file in Seafile." >}}

The two processes share a Unix domain socket. A tool call turns into one JSON request on a stream. The plugin writes the request, shuts down the write half of the connection and keeps the read half open for the reply. That half-close matters: the adapter reads until EOF to decide when it has a complete request. A single `recv()` might return half a JSON string.

Here’s an example of what crosses the socket when the model selects `seafile_find_files` with the query `packing`:

```json
{"operation":"find_files","arguments":{"query":"packing"}}
```

The operation name loses the `seafile_` prefix at the plugin boundary. The library, origin and credential never appear in the arguments. Here’s a possible reply for a made-up workspace:

```json
{
  "ok": true,
  "entries": [
    {"path": "Trips/packing-list.md", "type": "file", "size": 287}
  ],
  "partial": false
}
```

I can answer “what did I call it?” from that result. Answering “what’s in it?” takes another call, `seafile_read_file`, with the exact path. The first request moves directory metadata. The second one downloads the selected file.

{{< figure class="hermes-figure" src="request-to-result-09ad1a29.svg" width="640" height="392" align="center" alt="The question becomes a filename search. The result travels back to the chat." >}}

## Deciding which tools exist for a turn

There are five operations: list, find, read, create and update. A tool description tells the model when to pick one. The handler still has to decide whether it should run.

A scheduled reminder is a useful counterexample. I can schedule a message for delivery to my own Telegram chat. That gives the job a valid destination, but it doesn't mean I just sent a message asking to open a file.

The plugin checks the current message and session context during discovery and again at invocation. There’s a caching detail here that I’d missed at first glance: the registry can cache both an availability decision and the assembled list of schemas. Recomputing one doesn’t help if the next turn gets the previous list. The plugin opts out of caching the check and expires the schema verdict immediately. On a rejected invocation the handler returns `owner_turn_required` before opening a socket.

I can check that last property by counting requests on a fixture socket. An apologetic answer in Telegram tells me nothing about whether a file was opened first.

## Why the adapter has its own readiness check

Before it starts listening, the adapter asks Seafile for the repository identity and compares it with the configured library ID. It then lists the workspace root non-recursively and checks that it has read/write permission. A perfectly healthy HTTP server can fail either check.

{{< figure class="hermes-figure" src="tool-boundary-060f2a68.svg" width="640" height="334" align="center" alt="Only the selected workspace is available to the filename search." >}}

The plugin only accepts paths relative to that workspace. The adapter checks the arguments again, builds a path under the configured root and calls Seafile over HTTPS. For a lookup it walks directory listings. For an edit it needs a revision and the replacement bytes. I wrote up [the race between the revision check and the upload](/posts/hermes-seafile/) separately.

In Kubernetes the storage check needs to run where the adapter will run. I reverted the first rollout, corrected the connectivity problem and reran the preflight. The failure established that the adapter couldn't reach storage from that environment. It didn't establish which model would pick the right tool.

## Four checks I keep separate

| Question | What I inspect |
| --- | --- |
| Did I roll out the intended code? | I compare the rendered Argo CD manifest with the running image digests, including the init container that installs plugin code. I check which copy the gateway loaded. |
| Could this turn call the tool? | I look at the schemas presented for that turn. A healthy Telegram connection can coexist with a missing tool, as I found with [image generation](/posts/hermes-image-generation/). |
| Did the adapter perform the operation? | I follow the tool name and arguments to the socket and check the structured result against a disposable file. |
| Did the change persist? | I start a fresh process, read the same path and compare both the bytes and the revision returned by the update. |

For the isolated storage test, I used Hermes 0.23.4 and Seafile CE 13.0.28. The fixture passed synthetic Telegram messages through the gateway and selected the tools by name. It created a file, found it, read it and updated it. After restarting Seafile with its volume intact, a fresh adapter and gateway read back the same revision and contents.

That test deliberately took model selection out of the equation. A later conversational fixture hit a timeout on the first list operation. I can claim the storage round trip worked in the first fixture. I can’t use that result to claim the later build answered a free-form follow-up.

There’s a practical consequence when I roll back. Argo CD can put the previous gateway back. The file I wrote through the new one is still in Seafile. That’s why I use a disposable path for the test.

## The integration series

For the path from a voice note to a task, read the Telegram and TodoChoo posts together. If you’re debugging an apparently successful write, start with Seafile.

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
- [Weekly Seattle event picks (not attached yet)](/posts/hermes-event-finder/)

## Software and docs

- [Hermes Agent source](https://github.com/NousResearch/hermes-agent)
- [Hermes messaging gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/)
- [Hermes MCP integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- [MCP tool specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Kubernetes image documentation](https://kubernetes.io/docs/concepts/containers/images/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/en/stable/)
