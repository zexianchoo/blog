---
title: "How TodoChoo handles two Hermes captures racing for one task"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I use a PostgreSQL receipt to tell a Telegram retry from a second chore. The fun case is a replay after I’ve deleted the task."
description: "I use a PostgreSQL receipt to tell a Telegram retry from a second chore. The fun case is a replay after I’ve deleted the task."
tags: ["Hermes", "Hermes Integrations", "TodoChoo", "MCP"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A single red check mark across a bicycle wheel."
---

My task app, TodoChoo, already has a Telegram bot. When I added a second way to capture tasks through Hermes, I needed to decide how long the app should remember a message.

> Check the bike tyres.

Say I send that to Hermes, see the task appear in TodoChoo, check the tyres and delete the task. Then the original delivery gets retried. **Should TodoChoo put the task back?**

Please don’t. I’ve done it.

That’s a surprisingly good way to debug duplicate capture. A query for an existing task with that title would come up empty. Even looking for the original task ID in the tasks table wouldn’t help. I need to know whether TodoChoo processed the message, including when the resulting task no longer exists.

## Two calls, one claim

For a personal Telegram capture, `quick_capture` parses the text into a title and priority. Those are the fields this path saves. If I say “for Thursday”, I can’t take a successful quick capture as proof that a due date was set.

`HermesRepository.Capture` uses the pair `(binding_id, message_id)` to claim a row in `hermes_capture_receipts`. The binding identifies the paired connection. A fingerprint of the parsed priority, a zero byte and the title answers a separate question: did the retry ask for the same thing?

Here’s an illustrative interleaving of two calls in `backend/internal/db/hermes.go`. A and B are handling the same message.

```text
A   insert receipt claim                  succeeds
B   insert claim for the same key         waits
A   insert task, put its ID on receipt
A   commit
B   claim affects zero rows
B   read receipt, compare fingerprint     same task ID, replayed=true
```

The bit I like is the *second statement* on B. The unique constraint makes B wait for A. At `READ COMMITTED`, the subsequent `SELECT` gets a fresh view and can see the receipt A just committed. I don’t have to do a read before the insert and hope nobody else gets there in between.

If the task insert fails, the claim rolls back with it. Otherwise the task and the completed receipt become visible together. If B finds a different fingerprint, the repository returns a capture conflict. Quietly returning the tyres receipt for a request to check the brakes would be a fairly lousy success case.

{{< figure class="hermes-figure" src="integration-flow-d25f7052.svg" width="640" height="334" align="center" alt="A repeated capture ID retrieves the same receipt. No second task is created." caption="A repeated delivery can recover the first result without creating another task." >}}

## What a receipt lets me say

`TestHermesCaptureConcurrentReplayAndRollback` checks that the two callers get the same ID and exactly one sees a replay. It also checks replay after credential rotation and task deletion. The replay response carries the ID and replay flag, without reissuing the original title and priority as though they were current task details.

That matters in chat. “I processed that message” can still be true after the task is gone. “You have an outstanding task” needs a read. And if I get impatient and type the same words in a **new** message, that has a different ID. I can still give myself two chores that way.

## Why three days of tasks fit into 71 hours

For a question like “what’s due Thursday through Sunday?” I want Hermes to pass two inclusive dates to `list_due_range`. The account binding supplies the timezone. The handler rejects reversed ranges and anything longer than 366 inclusive days.

The more interesting example is the March 7 through March 9, 2026 fixture in `TestHermesDueRangeAcrossDST`. Here are its boundaries, with UTC on the left:

```text
Mar 07 07:59:59   Mar 06 23:59:59 -08:00   out
Mar 07 08:00:00   Mar 07 00:00:00 -08:00   in, two tasks tied
Mar 10 06:59:59   Mar 09 23:59:59 -07:00   in
Mar 10 07:00:00   Mar 10 00:00:00 -07:00   out
```

Add 72 hours to the first included midnight and I’d get an hour of Tuesday’s tasks. Instead `DueTaskRange` first narrows the scan with a deliberately wide UTC interval on `due_date`, then converts each candidate to the account’s local date for the inclusive `BETWEEN` comparison. The wide filter keeps the column usable for an index. The local comparison decides membership.

The query orders by `due_date, id` to break that midnight tie and counts matches before applying the result limit. The response includes the range, total and truncation flag. The date-only fixture comes back as March 8 with no time. Completed, undated and other-account rows don’t make the cut.

## When neither call reaches the handler

I hit a problem before any of that SQL mattered. Hermes expected stateless MCP POSTs and refused a session ID during initialization. The scoped server now returns an empty string from `GetSessionID` so the header is omitted. I reproduced the mismatch against the real handler with a disposable database and checked the general MCP behaviour separately.

I put pairing in Account settings. The settings test keeps an existing connection manageable even when starting a new pairing is disabled. The joined fixture went from mobile settings through the Telegram adapter and Hermes tools to a disposable account, with a scripted model so I could repeat a delivery and count saved tasks.

I also verified live pairing and a due-task read. I’d use the fixture for the much more entertaining question of what happens if I delete a task while a retry is on its way.

- [How Hermes deduplicates voice notes before transcription](/posts/hermes-telegram-voice/)
- [MCP tool specification](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Hermes integration series](/posts/hermes/)
