---
title: "Hermes and TodoChoo"
date: 2026-11-29
summary: "A task has to exist before a chat bubble can say it was added."
description: "How TodoChoo task capture, local date ranges, and retry receipts work through Hermes."
tags: ["Hermes", "Hermes Integrations", "TodoChoo", "MCP"]
author: "Sean"
draft: false
---

I already had TodoChoo and I already had Telegram. Naturally I decided there should be another way to connect them.

TodoChoo’s own bot is good at turning short messages into tasks. I wanted a conversation in Hermes to be able to ask a question about existing tasks and occasionally add one. The words can be casual. The task app still needs a precise definition of what’s due, whose account it belongs to, and whether an add actually happened.

This chapter of the Hermes series follows two invented requests. One is “Add ‘check the bike tyres’ for Thursday.” The other is “What’s due from Thursday to Sunday?” They sound like neighbours in a chat history. I found it helpful to design the two paths almost independently.

## Keep the task in the task app

I didn’t want an assistant’s conversation history to become a second TodoChoo database. It can remember I asked it something. I want the app to own the fact that a task exists, its due date, and whether I finished it. I can then open the same account in another client and see the same row.

The integration uses MCP to give Hermes a small way to talk to TodoChoo. A capture request has the task information the application knows how to store. A query takes dates the application knows how to evaluate. Neither needs a general command that can send any request to the task app. In practice the adapter work is mostly making those two small things work through a real conversation, on a real session, with failures that still make sense by the time they get back to chat.

I also put the pairing in the app’s Account settings. That gives me somewhere visible to check and manage the connection. If pairing stops being available during a deployment or a settings change, an existing connection still needs to be manageable. One of the tests exercised that case. Turning off the ability to start again should not remove the control I need to disconnect the previous connection.

It’s easy to underestimate how much of an integration is this sort of boring lifecycle stuff. I want to use the chat feature for a normal request. If I need to reconnect it later, I want to do that where I can see the account it belongs to.

## When does Thursday start?

An early useful read was due today. That sounds straightforward until the server and I are in different time zones, or I’m asking close to midnight. The calendar day needs to agree with the task app. If the model chooses a timezone based on wording or its own clock, the same question can behave differently across clients.

The date-range work uses an account-local day as its anchor. The model can help interpret a relative phrase and request a bounded range. The backend owns the meaning of the dates and evaluates the range for the account. It can validate that the start and end make sense, reject a reversed or oversized range, and return the unfinished tasks that actually belong in it. The caller does not pick a different account or timezone by adding another field.

For a fictional Thursday through Sunday query, this is the kind of test case I care about.

| Example task | Where it falls |
| --- | --- |
| An unfinished task dated Thursday | Included at the start. |
| One due late Sunday | Included at the end. |
| One dated Monday | Outside the window. |
| A completed Saturday task | Outside the unfinished list. |
| An undated task | Has no date to compare. |

A date-only task deserves a special mention. I add plenty of tasks where I care about the day and have no idea what hour I’ll do them. Treating those rows as timestamps at midnight somewhere can move them to the wrong local date. The fixture includes date-only and timed records and tests both inclusive edges across a daylight-saving change. I wanted the boundary tests to be meaningful even when the test host is in UTC. That’s just about when deadlines get interesting, unfortunately.

It also helped to put the queried range in the response. I can see what a phrase like “next week” was resolved to. If I meant a different window, I can ask again without wondering whether there are no tasks or whether I asked for the wrong dates.

## Make the add safe to hear twice

An add is where a lot of integrations get messy. The bot can receive a duplicate delivery. A request can reach the app and complete just before the response is lost. The user can hit send again because there’s been no visible reply. Those are three different causes of something that can look almost identical to a chat adapter.

The integration uses a stable identity for a capture and stores the result with the task rather than treating every attempt as a brand-new add. The joined tests check an exact replay and a recovery request. The useful condition is one saved task and a response that refers back to the same outcome.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A fictional task capture saves one TodoChoo row and a receipt. A repeat of the same operation returns the existing receipt." caption="A repeated delivery can recover the first result without creating another task." >}}

Here’s the distinction I like. If I send two intentionally separate messages asking for the same task, those can be two separate requests. If the same message is delivered twice, I want one result. Deduplicating by the task title would make it impossible to express the first case, and deduplicating only in process memory would lose the second case as soon as that process restarts.

It’s useful to make the success message boring. “Added check the bike tyres for Thursday” needs to come from the task app’s confirmation. A formatted title and date in a chat bubble on their own don’t tell me whether the database committed anything. I’ve made enough optimistic UI to know how easy it is to skip that distinction when the happy path is going fine.

The same logic applies when an add has no recoverable answer. If the adapter cannot tell whether a write finished, “I couldn’t confirm that it was added” gives me something to work with. Asking the model to be cheerful about a retry is the fastest way I know to create a second task called *check the bike tyres*.

## Two things I've learned about receipts

The first is that a receipt needs to answer the boring question the app already knows how to answer. Which saved task did this request refer to? In the fictional bike example I’d show the title and date. Internally there needs to be a stable reference to the resulting record so the original response and a recovered response can refer to the same thing. If I can only reconstruct what I meant to save from a prompt, I've lost the evidence for what happened.

The second is that an idempotency check is only useful if I can test it after the original process is gone. A single-server example might keep a set of seen requests in memory. The test for restarting or retrying after the process exits would then put me back at the beginning. I like using a committed receipt because the state I'm trying to protect is already in the application. I can let the integration reconnect and ask for the result again.

There are also two kinds of failure worth making look different. If TodoChoo rejected the date, the assistant can say nothing was added and ask me to fix it. If a connection broke while the app might have been saving, the adapter may need to recover the result first. A suggestion like “try a different date” would be fairly useless in the second case. The date was fine. The uncertain part is whether the operation already happened.

## A small change for the next client

I already have several ways to use TodoChoo. I wanted the new route to share the same rules for overdue and completed tasks so I wouldn't learn a slightly different calendar just to ask from my phone. The application can tell whether a task is done. Letting a model reconstruct that from old conversation context would mean asking it to guess at state the task app already owns.

The dates also make it important to show the active range in replies. A fictional conversation might start with “what’s coming up?” and narrow to Thursday. It's useful if I can ask “what about Friday?” without reposting the whole request. The interpretation can depend on the earlier turn, but the tool can still make the eventual query explicit and bounded. That made the range fixture worth more to me than a demo where the first broad phrase happened to produce the correct date.

## The handshake was its own bug

I expected the more interesting defects to be in interpreting relative dates. One of the integration problems was more basic. The way the scoped MCP endpoint initialized did not agree with the way the Hermes client was using it.

MCP over HTTP has transport details in addition to the tool argument schema. A request can contain the exact title and due date I meant, and it still has to get through the handshake and dispatch first. I reproduced that part against the real TodoChoo handler with a disposable database. The scoped endpoint’s correction and the general MCP behavior had to be checked separately. Changing one integration should not silently change what every existing client needs to do.

I also wanted a test that went beyond a request to the backend. The joined fixture used the mobile Account settings flow, the actual Telegram adapter and Hermes tool path, and a disposable TodoChoo account. The model was scripted for reproducibility. The fixture could inspect which call was actually made, then check the saved data and what happened on replay. That’s a useful test even though it does not tell me whether a live model will pick the right tool for every possible phrasing.

The joined date-range checks included normal wording and explicit dates. I also needed invalid arguments and account isolation checks at the backend. If the language test passes, I know one way of asking worked. If the backend check passes, I know the application enforced the same rules even when the caller supplied a request I didn’t expect.

## What I checked after it was connected

I verified a live pairing through the application and exercised a due-task read through the running integration. I used the fixtures for the collision and replay cases, where I could choose exactly which request was duplicated and prove the resulting row count. Those are different kinds of evidence. The live path tells me the components can actually reach each other. The fixture tells me why a particular bad delivery order does not create duplicates.

I also keep the earlier TodoChoo voice-capture work separate in my head. Transcribing a note, choosing a task tool, writing a task, and acknowledging the result are different steps. If the words were transcribed correctly and the task never saved, that’s a write problem. If the task was saved and the chat reply got lost, that’s a delivery problem. These are easier to debug when I can tell which part succeeded.

I wanted this feature because I keep thinking of small things while I’m already doing something else. The resulting design feels more like work on the task app than work on an unusually clever bot. That’s probably why I like it. Once I decide what a due date and a successful add mean in TodoChoo, the assistant can make it easier to get there without inventing yet another version of the task.

- [TodoChoo build journal](/posts/todochoo/)
- [MCP tool specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Hermes integration series](/posts/hermes/)
