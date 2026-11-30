---
title: "Hermes, one tool at a time"
date: 2026-11-29
summary: "I wanted to ask for a file without opening another app."
description: "How Hermes Agent, Telegram, Seafile, and MCP fit together when a chat message needs to do something."
tags: ["Hermes", "Self-Hosting", "APIs"]
author: "Sean"
draft: false
---

I wanted to be able to ask for a file from chat. Something like “what did I call that packing list?” It’s a quick question to type. Finding the answer means opening the storage app, remembering which folder I used, and trying a couple of filenames until one looks familiar.

Surely I could spend more time wiring up an assistant to save myself a couple of taps.

## The software behind the chat

**Hermes Agent** is the open-source agent from Nous Research that I started with. The model interprets the question and can ask to call a tool. Hermes runs that call and gives the result back to the model so it can put together the reply. The nice part, for me, is that writing an integration can start with a regular function and a description of when to use it. I already have plenty of experience making regular functions slightly too complicated.

**Telegram** is where the message shows up. Its client apps are open source, and bots talk to Telegram through its Bot API. Hermes already provides the messaging gateway that receives the update, routes it to the right conversation, and delivers the reply. I wanted the convenience of asking in chat, so having that part already built gave me more time to spend on what happens after I hit Send.

**Seafile** is the file-sync software I worked on connecting. It organizes files into libraries, which makes for a useful starting point when thinking about what an integration needs access to. I like that the result is still an ordinary file I can open myself. If I’m already at my computer, the normal file interface is still there.

**Model Context Protocol (MCP)** is an open standard Hermes can use to connect to external tools. An MCP server can describe a tool by name and tell the client what arguments it takes. A search tool might take a string and return filenames. The useful thing here is that the model can work from the tool’s description and schema, and the code behind the call can still deal in predictable inputs and outputs. The file example below illustrates that shape.

## Follow one lookup

Say I type “Find my packing list.” The assistant has to turn that sentence into something the storage tool can actually use. In this example, it chooses a filename search for *packing list*. The tool returns a match, `packing-list.md`, and the assistant gives me the filename in chat.

{{< figure class="hermes-figure" src="request-to-result.svg" width="600" height="514" align="center" alt="Four steps in a fictional lookup. Chat asks for a packing list, Hermes chooses filename search, the tool finds packing-list.md, and Hermes replies with the filename." caption="A fictional lookup. The tool supplies the filename and Hermes turns it into a reply." >}}

There are a couple of small decisions tucked into that one sentence. “Find” could mean give me the name, open the file, or tell me what’s inside. If the only question is what I called it, the useful tool result is just the filename. With two matches, I’d rather see both names and pick. I can usually tell which one I want as soon as I see the options.

This is also why I find the plain chat interface appealing. I can be a little imprecise about the filename and still ask a useful question. The tool can have a perfectly ordinary input and output. Somewhere in the middle, the model has to figure out that “what did I call that thing?” is a search.

## Where I’d draw the boundary

Once Hermes can ask for a file, I have to decide what the tool is allowed to look through. That decision belongs at the tool and storage layers. I can tell the model what a workspace is for, and I can give the integration access to a specific workspace. The storage service can enforce the second part even if the model gets confused about the first.

{{< figure class="hermes-figure" src="tool-boundary.svg" width="600" height="456" align="center" alt="Chat passes a request to Hermes, which calls a filename lookup. The lookup can reach the example workspace. A separate workspace sits outside the tool's scope." caption="In this schematic, the lookup can read one example workspace. The tool’s access determines where the search can go." >}}

I think the most useful question when adding a tool is what the smallest version of the operation would look like. For this example, I’d start with “search filenames in one workspace.” That’s easy to describe, easy to test, and already enough to answer the original question.

The tradeoff is that I have to add another capability when I genuinely need one. Listing a filename and editing that file look like equally harmless sentences in a chat box. In storage, one reads information and the other changes it. I want to make that second decision separately, with a clear idea of what confirmation would count as success.

## What does “found it” mean?

The first branch is easy. The search ran and returned a match. What should the reply say when the search comes back empty? What if the tool couldn’t reach storage in the first place?

I’d handle those as three separate outcomes.

- **Match.** Give me the filename the tool returned.
- **No match.** Tell me that the search ran and came up empty in the workspace it checked.
- **Unavailable.** Tell me the search couldn’t be completed so I know the question is still open.

The last two can feel pretty similar when all I see is a chat reply. They send me in completely different directions. An empty result makes me try a different search. An unavailable tool makes me check storage or try again later. A friendly “couldn’t find it!” would have me trying different spellings for a file the tool never got a chance to look for. Extremely helpful.

## What else fits this pattern?

A lot of self-hosted software already has a good interface for the thing it owns. I’m interested in the small operations that are handy to ask for from somewhere else. Here are a few examples of what I mean.

- **Homebox** keeps an inventory. “Where did I put the spare filter?” could be a lookup that returns an item and its recorded location.
- **Immich** handles photos and videos. “Find the photos I took at the botanical garden” could return a short set of matches I can open in the photo app.
- **Home Assistant** pulls devices and automations together. Checking for an active notification is a small, concrete operation with a result the assistant can report.
- **Actual Budget** has an API for budget data. A question about how a fictional category changed month to month could start with a read and end with a calculation I can check.
- **TodoChoo**, the task app I wrote about on this blog, offers another example. A task list answers “what’s due?” A task creation call has to tell me whether the task actually made it into the app.

The interesting bit varies by app. With photos, I want to see what matched. With a number, I want to know what went into it. With a task I asked to create, I want the app to confirm the write. “Call tool, then reply” is the same shape each time, but the evidence I need back is different.

## What I took away

I started with a question about finding a file and ended up thinking mostly about inputs, permissions and error states. Which, honestly, is a very familiar place to end up.

The part I’d keep for the next integration is to pick one question first. Then I can work out what call would answer it, what the call needs access to, and what it should say when it can’t answer. For this one, I just want the filename so I can get back to packing.

## Software and docs

- [Hermes Agent source code](https://github.com/NousResearch/hermes-agent)
- [Hermes messaging gateway](https://hermes-agent.nousresearch.com/docs/user-guide/messaging/)
- [Hermes MCP integration](https://hermes-agent.nousresearch.com/docs/user-guide/features/mcp)
- [Model Context Protocol tool specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Telegram client source code](https://telegram.org/apps)
- [Telegram Bot API](https://core.telegram.org/bots/api)
- [Seafile source code](https://github.com/haiwen/seafile)
- [Homebox](https://github.com/sysadminsmedia/homebox)
- [Immich search](https://docs.immich.app/features/searching/)
- [Home Assistant persistent notifications](https://www.home-assistant.io/integrations/persistent_notification/)
- [Actual Budget API](https://actualbudget.org/docs/api/)
- [TodoChoo build notes](/posts/todochoo/)
