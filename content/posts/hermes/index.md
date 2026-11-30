---
title: "Hermes, one tool at a time"
date: 2026-11-29
summary: "I wanted to ask for a file without opening another app."
description: "How I connected Hermes Agent to file storage, designed the tool boundary, and verified what actually worked."
tags: ["Hermes", "Self-Hosting", "APIs"]
author: "Sean"
draft: false
---

I wanted to be able to ask for a file from chat. Something like “what did I call that packing list?” It’s a quick question to type. Finding the answer means opening the storage app, remembering which folder I used, and trying a couple of filenames until one looks familiar.

Surely I could spend more time wiring up an assistant to save myself a couple of taps.

I started with storage because I could tell when it worked. The file has a name. Its contents can be read back. If I change it, I can check the result in the same file app I already use. That gave me a more useful starting point than asking a bot to “manage my stuff” and trying to work out later what that meant.

## Which bit does what?

There are a few different pieces involved by the time the reply appears on my phone.

| Piece | Job |
| --- | --- |
| Telegram | Delivers the message and displays the reply. |
| Hermes Agent | Runs the conversation and executes tool calls. |
| The model | Interprets the request and writes the reply. |
| Storage adapter | Checks the request and translates it into a storage operation. |
| Seafile | Owns the file and returns the result. |

**Telegram** provides the client apps and Bot API. The client apps are open source. Hermes already has a messaging gateway with a Telegram adapter, so I could use the chat I wanted without building a messaging client. The gateway handles the messaging side of the turn. The tool can deal with an ordinary search string without having to understand Telegram updates.

**Hermes Agent** is the open-source agent from Nous Research. When the model wants a tool, it asks Hermes to call one with arguments. Hermes runs the call and passes its result back. There are two separate moments worth paying attention to here. There’s the call the model asks for, and then there’s the evidence the tool returns. A perfectly sensible call can still fail.

**Seafile** is the file-sync software I connected. It groups files into libraries and already has an interface I can use to look at them myself. The adapter handles the work of talking to storage. A file remains a file after the conversation ends, which is quite nice when the thing I want is just a Markdown document.

**Model Context Protocol (MCP)** is another part of the toolbox. Hermes can discover external tools over MCP, where a server describes each operation and the arguments it accepts. The Seafile integration I worked on uses a native Hermes plugin. I’d use the same approach to designing the inputs and results in either case. The application doing the work still has to decide what those inputs mean.

## Follow one lookup

Say I type “Find my packing list.” The assistant chooses a filename search for *packing list*. The tool returns a match, `packing-list.md`, and the assistant gives me the filename in chat.

{{< figure class="hermes-figure" src="request-to-result.svg" width="600" height="514" align="center" alt="Four steps in a fictional lookup. Chat asks for a packing list, Hermes chooses filename search, the tool finds packing-list.md, and Hermes replies with the filename." caption="A fictional lookup. The tool supplies the filename and Hermes turns it into a reply." >}}

Here’s a made-up call and result showing what I mean by a small interface. These are example fields for the article.

```json {linenos=false}
{
  "tool": "find_filename",
  "input": {
    "query": "packing list"
  },
  "result": {
    "status": "ok",
    "matches": [
      "packing-list.md"
    ]
  }
}
```

I like that the search tool can handle the one part the model needs help with. The user can be imprecise about the filename, while the call itself has a specific input and a specific result. I don’t need to read the contents of every file with “packing” in its name just to answer what I called the list. With two matches, I’d show both names. If the question changes to “what’s on the list?”, that’s when reading the selected file makes sense.

There’s also a less glamorous question of how much work “search” can do. A file tree can get large. The adapter has limits on search and file reads, so one vague request has a bounded amount of work. In a search that stops early, I’d want the result to say that it stopped early. Otherwise, “nothing matched in the part I checked” turns into “that file doesn’t exist” somewhere between the tool and the chat bubble.

## Where I’d draw the boundary

Once Hermes can ask for a file, I have to decide what the tool is allowed to look through. Seafile libraries give this a concrete shape. The integration can work with a designated set of files, and the storage layer can enforce the boundary. A prompt is still useful for helping the model pick the right operation. I want the actual access decision to survive a confused model, too.

{{< figure class="hermes-figure" src="tool-boundary.svg" width="600" height="456" align="center" alt="Chat passes a request to Hermes, which calls a filename lookup. The lookup can reach the example workspace. A separate workspace sits outside the tool's scope." caption="In this schematic, the lookup can read one example workspace. The tool’s access determines where the search can go." >}}

I think about that boundary in three parts. The first is **what the model can ask for**. A filename lookup has no use for a general file-management command. The second is **which files the operation can act on**. A name from chat has to resolve inside the workspace before the tool uses it. The third is **what comes back**. If I only need the name, returning the body of the document gives the conversation extra material it didn’t ask for.

That leaves me with a few boring tests I can actually write. Give the tool a bad input and check that it stops before calling storage. Give it a real file outside the example workspace and check that the file stays outside the result. Set the storage service to fail and check that the reply says the lookup couldn’t finish. Those tell me more than watching a model politely decline an example question once.

## What does “found it” mean?

There are at least three different outcomes for the original question.

| What happened | What I want in chat |
| --- | --- |
| The tool got a match | Give me the filename. |
| The search finished with no match | Tell me where it checked. |
| Storage was unavailable | Tell me the search couldn’t finish. |

An empty result makes me try a different search. An unavailable tool makes me check storage or try again later. A friendly “couldn’t find it!” would have me trying different spellings for a file the tool never got a chance to look for. Extremely helpful.

The same distinction applies to the state of the conversation itself. Getting a reply proves that the messaging round trip worked. Finding the expected file proves more. If I’m trying to tell whether a new adapter is working, I need the second kind of evidence.

## The moment it became a write

A filename lookup is fairly forgiving. If I made the query too narrow, I can search again. “Add a rain jacket to the packing list” has a different failure mode, because I can be editing the file somewhere else at the same time.

The update path I worked on checks the revision that was read. Suppose the assistant reads the example list and sees revision 7. While it is preparing the edit, I open the file and change it, so now it’s at revision 8. The edit prepared against revision 7 should come back as a conflict. At that point I want it to re-read the file and see what changed before deciding what to do with my original request. The revision check is in the update path. The model doesn’t have to remember to be careful for it to run.

A timeout after an upload is a slightly different headache. The storage service might have accepted the write even though the adapter never got its reply. In the adapter tests, I exercise that case by checking the resulting file without immediately replaying the upload. Depending on what can be verified, the honest answer may be that the adapter couldn’t confirm the outcome. That’s annoying, but it’s a useful kind of annoying. I still know to go and check the file before trying again.

## How I checked the integration

I wanted checks at three different points, because each catches a different kind of problem.

1. **The adapter.** The tests cover normal lookup and writes, invalid inputs, size limits, a stale revision, and a lost reply after a write. These let me reproduce the awkward storage cases without trying to make them happen by typing into chat.
2. **The disposable setup.** I exercised the native tool path against isolated services with synthetic data. That checks whether Hermes can find and call the tool and whether the adapter can talk to storage.
3. **The running integration.** I exercised the chat path with a synthetic file and read it again after a restart. That extra read was the part I cared about. A nice-looking “saved” bubble on its own would have been a pretty easy test to pass.

The first rollout attempt stopped at the storage preflight. The check ran, but it couldn’t reach storage from where the candidate would run. I reverted that attempt, fixed the connection, and reran the check before trying the chat workflow. This was one of those bugs where I could have spent a lot of time changing the tool description and made absolutely no progress. The request hadn’t even reached the point where the model’s choice mattered.

That’s also why I keep the restart check separate from the initial chat test. The first write tells me whether the operation can succeed once. A fresh read after the process comes back tells me whether the data lived somewhere I can still reach. If I’m making a tool that says it saved a file, I’d quite like the file to survive the tool.

## What else fits this pattern?

The part I’d copy to another app is the way of picking an operation. The useful response and the failure cases depend on the app.

- **Homebox** keeps an inventory. “Where did I put the spare filter?” needs a record with an item name and location. If the location was never entered, there’s still an item match. That deserves its own response.
- **Immich** handles photos and videos. For “find the photos I took at the botanical garden,” I’d want a few matches I can open in Immich. The photo app is still where I’d inspect or organize them.
- **Home Assistant** brings devices and automations together. Listing a persistent notification is an example of checking state. Turning that notification into a task is a separate operation, and I’d want a stable way to recognize the original notification if it shows up again.
- **Actual Budget** exposes budget data through an API. A fictional month-to-month report would need the category and periods it used, along with the totals. A missing month needs to look different from a month with zero spending.
- **TodoChoo** is the task app I wrote about here. “What’s due next week?” needs a date range that agrees with the app’s calendar. “Add this for Friday” needs confirmation that the task was saved. The same sentence-shaped interface hides two very different jobs.

This is where I think the open-source part matters to me. I can see what these projects already consider a library, a notification, or a date range before trying to wrap it in a chat command. It’s easy to invent another version of those concepts by accident. I already have plenty of apps with dates in them. I really don’t want an extra Tuesday.

## What I took away

I thought the fun part would be figuring out what I could ask an assistant to do. I ended up spending more time on three much smaller questions. What does the tool need to know? What can I check after it calls the app? What should the reply say if the app doesn’t answer?

The next time I add an integration, I’ll start with one of those questions that already sends me into another app. For this one, if I can get the filename and tell whether the search actually happened, I can get back to packing.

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
