---
title: "Cutting a week of Seattle listings down to five with Hermes"
date: 2026-12-28
summary: "A weekly script picks events from 206.events without calling a model, and four read-only MCP tools answer the follow-up questions."
description: "How I built Seattle event picks for Hermes: a no-model cron digest, a read-only MCP server and an end-to-end test against the real gateway."
tags: ["Hermes", "Hermes Integrations", "MCP", "Seattle"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A ticket stub floats over a night skyline with five stars lit."
---

I wanted a short message on Thursday morning: here are a few things you could actually go to before Monday. Then I wanted to be able to ask “what was the second one again?” without opening a browser.

The hard part turned out to be already solved. [206.events](https://206.events) ([source](https://github.com/prestomation/206events)) collects local venue calendars and publishes them as data files, a couple thousand rows for the next few days. It asks programs to read those files instead of scraping the site, so I wrote no scrapers.

I had a coding agent build the rest against a spec. It isn't attached to my live Hermes yet.

## Two paths, one core

{{< figure class="hermes-figure" src="event-flow-148d3c3d.svg" width="640" height="360" align="center" alt="A scheduled script sends the weekly picks directly, while chat questions go through the model and read-only tools." >}}

The weekly message never touches a model. Hermes has a no-agent cron job that runs a script and sends its stdout as the Telegram message. A non-zero exit turns into a failure alert. That gives me delivery and alerting for free, and event listings written by strangers don't go near a prompt on this path.

Here's the shape of a digest, with a made-up event:

```text
Seattle picks
Covers Thu Jan 7 through Mon Jan 11.

1. Saturday Kite Parade
Sat Jan 9, 3:00 PM Pacific · Fixture Park
Free · age not listed · 1.2 mi from Downtown
https://example.com/kites

Calendar and ticket availability were not checked.
```

“Not listed” shows up a lot. A missing price doesn't become “free” and a missing age limit doesn't become “all ages”.

## Picking five

First it throws things out: duplicates, sold-out shows, prices over my cap, places too far away, times I can't make and words I've blocked. Rows starting at exactly midnight go too, because the feed uses midnight as a placeholder for a missing time.

The rest get a score. Things I like count the most, then one-offs over weekly regulars. After each pick, anything in the same category, on the same day or at the same venue scores lower, with a hard limit of two per category. Otherwise a cinema with six showtimes would happily take the whole message.

A pick stays out of the next eight weeks. History is saved just before the message is printed, so a failed run prints nothing. The trade-off is that if Telegram drops that one message, those picks don't come back.

## When the feed looks wrong

An empty message and a broken source shouldn't look the same. A quiet week sends one line. The run fails, with no picks, if the feed is more than 48 hours old or has shrunk below 60% of its recent median row count.

Titles are also someone else's text. Hermes reads `MEDIA:` followed by a path in an outgoing message as a file to attach, so a listing could try to use one. The script rewrites it to `media -`, keeps every title to one short line and only passes through `http` and `https` links.

## Asking follow-ups

For chat there's a small MCP server over stdio with four tools: `search_events`, `preview_picks`, `get_last_digest` and `get_feed_status`. All are read-only. “The second one” works because the digest saves its numbered items and `get_last_digest` hands them back.

Two Hermes details were worth finding before going live:

- My Telegram toolset excludes MCP with a `no_mcp` marker. Just deleting the marker would enable **every** configured server. Listing `event-finder` in its place works as an allowlist.
- Hermes doesn't pass `HERMES_HOME` to stdio MCP servers. The server would have read an empty history and told me, confidently, that nothing had been sent. The config now sets it and the server refuses to start without it.

That toolset covers every Telegram chat, not only mine. Keeping it owner-only depends on the gateway's user and chat allowlists.

## Testing it through the gateway

One command runs the unit tests, the official MCP client over stdio, and then a pinned Hermes 0.23.4 gateway in a container with networking off. The Telegram API, event feed and model are local stand-ins.

| Journey | What had to happen |
| --- | --- |
| Weekly digest | The gateway's own scheduler runs the script and sends one message, with no model call. |
| Weekend question and follow-up | Both reach the MCP server and reply with facts from the fixture. |
| Stranger, or any group | No model call, no tool call, no reply. |
| Stale feed | A failure alert arrives and history is unchanged. |

`hermes cron run` runs a job inside the command itself, which would have skipped the scheduler. The harness marks the job due and waits for the gateway to pick it up.

The model in that test is scripted. It shows the tools work when Hermes calls them. It doesn't show that a real model will choose them when I ask about the weekend, and that's the next thing to find out.

- [206.events](https://206.events)
- [Hermes Agent source and docs](https://github.com/NousResearch/hermes-agent)
- [Hermes MCP integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- [Hermes integration series](/posts/hermes/)
