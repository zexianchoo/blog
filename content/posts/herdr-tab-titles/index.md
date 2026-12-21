---
title: "Which Jcode tab was that again?"
date: 2026-12-21
summary: "I taught Herdr to name my terminal tabs after the first thing I asked Jcode."
description: "Adapting an auto-title plugin for Jcode, tracking a pane back to its session and leaving my handwritten labels alone."
tags: ["Jcode", "Herdr", "JavaScript"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A pointer selects among terminal tabs marked with sound, display and Bluetooth icons."
---

I’d like to say I keep one terminal tab open per project. I have multiple tabs open for the same project, running the same program, in the same directory.

Very helpful when I’m looking for the one fixing Bluetooth.

I use Herdr to organise my terminals and Jcode to work on the code. If I’ve got one session working on the audio output for [my Raspberry Pi monitor](/posts/aoc-media-control/) and another on AirPlay, the name of the repo tells me precisely nothing. The first message I sent each session, on the other hand, would make a pretty decent label.

So I made a local Jcode fork of [zhangzujian’s auto-title plugin](https://github.com/zhangzujian/herdr-auto-session-title). Here’s the sort of thing I wanted, with made-up prompts:

{{< figure src="tabs.svg" width="640" height="328" alt="Two numbered tabs in the same project become Bluetooth output and AirPlay seeking." >}}

## Finding the right chat was harder than naming it

Herdr knows which pane I’m looking at. Jcode knows what I typed. I need to get from one to the other without picking a session just because it happens to be the most recently updated one.

That would actually be a pretty funny bug. Whichever agent was busiest would get to name all my tabs.

When I have a session ID I can use it directly. Otherwise the plugin looks at the foreground Jcode clients for that pane and checks their process IDs against Jcode’s local client-to-session mappings. The interesting case is when more than one client shows up.

| Foreground clients point to | What I do |
| --- | --- |
| A and A | Use A. It’s the same conversation. |
| A and B | Leave the pane alone. |
| Nothing I can resolve | Try again on a later event. |

Once I’ve got a session, I can read its saved snapshot. If the message hasn’t made it into the snapshot yet, there’s also an append journal. I skip the session context at the top. Otherwise there’s a very real possibility I’ve built a plugin that tells me what day it is.

## I started another Jcode to name my Jcode

Yes lol.

I run a small Jcode request with Luna, JSON output and `--tool-profile none`. It gets up to 2,000 characters of the first real user prompt. No subsequent messages, terminal output or giant stack trace from half an hour later. If generation fails I can still clean up the original prompt and use that.

There’s a catch worth mentioning if you’re thinking of doing this. The prompt excerpt goes to the configured model provider and Jcode can save the title request as a session. Turning off tools doesn’t make it an offline operation. And whatever ends up in the tab is visible to anyone I’m sharing my screen with.

I strip the Herdr environment variables from the child and disable hooks, MCP and auto-poke. I want a few words back. I don’t need the little guy getting involved in the Bluetooth problem.

## Actually, I liked the name I gave it

Say the plugin calls the tab *Bluetooth output*. I rename it *DON’T CLOSE*. Now the pane goes idle and Herdr fires another event.

If the plugin helpfully renames it back, I’m uninstalling my own plugin.

So it remembers which titles it set. A refresh can regenerate one it owns. A manual label gets left alone. I also keep enough state to recover if updating the pane works but updating the tab fails. The next attempt can finish the rename without asking the model to come up with another title.

There’s still a tiny gap between checking the label and telling Herdr to change it. I check again just before the rename, but those are two calls. If I type a new name at exactly the wrong moment I can still lose that race.

I ended up with 30 passing tests using fake executables and temporary session files. My favourite is the one where two foreground clients disagree. The entire test passes because absolutely nothing gets renamed.

Having solved the very important problem of finding my tabs, I then wanted to know [how fast they were all generating text](/posts/jcode-tps/).
