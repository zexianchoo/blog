---
title: "TodoChoo: One Telegram voice note, one PostgreSQL task"
date: 2026-08-01
summary: "What happens when my Go bot saves a task and dies before replying? I trace the replay through transcription, a PostgreSQL transaction and the iPhone task list."
tags: ["Golang", "TypeScript", "SwiftUI", "MCP", "Product Engineering"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
description: "How TodoChoo identifies a Telegram update, rolls back a failed insert and distinguishes a replay from a second grocery reminder."
disableShare: false
disableHLJS: false
hideSummary: false
searchHidden: false
ShowReadingTime: true
ShowBreadCrumbs: true
ShowPostNavLinks: true
ShowWordCount: true
UseHugoToc: true
cover:
  image: "app-icon.webp"
  alt: "TodoChoo Task Tray app icon"
  hiddenInSingle: true
---

Suppose I send my Telegram bot a voice note to buy coffee filters. No reply. I open TodoChoo on my phone and there they are.

Here's the debugging question: **if Telegram delivers that update again, do I get a second task? What if I get impatient and record the same thing again myself?**

Those are two different cases. In the first I want one task. In the second the bot has no idea whether I've forgotten about the first box of filters or I actually want two. I'd rather give it an Undo button than have it decide that for me.

I started TodoChoo because I wanted a self-hosted inbox, a calendar and a Kanban board. I called it TodoChoo because apparently I enjoy committing to a bit. Here's the TanStack Start web client with an isolated local account:

{{< demo-video src="demo.mp4" poster="demo-poster.jpg" title="TodoChoo web app demo" caption="A real local session using synthetic data: create two tasks, filter the list, complete one, and switch to Kanban." >}}

The problem with making a nice task editor is that when I think of something to buy, I'm usually already in Telegram.

![TodoChoo multi-client architecture](multi-client-architecture.svg)

The Go backend has to make the same task visible to the web app, my SwiftUI client and the tools I've connected over MCP. Let's follow one grocery reminder through it.

## How much work happens before I know it's a duplicate?

Quite a lot, unfortunately. In `backend/internal/bot/voice.go`, `processVoice` sends a transcription status, resolves the Telegram file, downloads it into a private temporary directory, converts the Ogg input to WebM and hands the result to the transcriber. I used Groq's Whisper endpoint. The handler defers removal of the directory so returning early on a conversion error takes the cleanup path too.

One little detail I like is how `downloadVoice` handles a response with no useful content length. Here's the Go excerpt:

```go
written, err := io.Copy(file, io.LimitReader(resp.Body, b.voice.maxBytes+1))
if err != nil {
    return fmt.Errorf("save temporary audio: %w", err)
}
if written > b.voice.maxBytes {
    return fmt.Errorf("download exceeds size limit")
}
```

Why the extra byte? With an illustrative cap of 100 bytes, a reader limited to 100 would give me 100 bytes for both a valid 100-byte recording and a truncated 101-byte recording. Letting one extra byte through gives me evidence to reject the latter. `TestDownloadVoiceRejectsUnknownOversizedBody` covers the missing-length case.

Only after transcription does the handler call `CreateFromTelegram`. The text path uses the same service. For example, sending the **text** `buy coffee filters !high` gives `ParseQuickTask` a literal priority marker it can remove, leaving the title `buy coffee filters` and priority `high`. I'm not relying on Whisper to spell out punctuation.

Now I have a title. I still wouldn't use it as a duplicate check. Two legitimate tasks can have the same title, and two transcriptions of the same recording needn't agree.

## The insert that decides whether I get a task

In `backend/internal/db/telegram.go`, `CreateTelegramTask` begins a transaction. This is the first SQL statement inside it:

```sql
INSERT INTO telegram_processed_updates (bot_id, update_id)
VALUES ($1, $2)
ON CONFLICT (bot_id, update_id) DO NOTHING
```

I'm claiming an update for a particular bot. The return value I care about is `RowsAffected()`.

* **One row:** insert a pending task, get its ID with `RETURNING id`, write the ID back onto the claim and commit. Only then return `created = true`.
* **Zero rows:** look up the task ID on the existing claim. On a normal replay the repository returns that ID with `created = false`. The voice handler sends a replay acknowledgement rather than another task confirmation.

Here's an **illustrative trace**. The letters stand in for IDs. Imagine the process dies immediately after the first commit, before the bot tells me anything useful.

```text
input                 claim inserted?   task ID   created   tasks in inbox
bot B, update U             yes            T        true           1
bot B, update U again       no             T        false          1
bot B, new recording V      yes            S        true           2
```

The second row explains why a replay can tell me the note was already processed even if I never saw the original confirmation. The third explains why I still need Undo. The bot might also have heard “buy four fee filters”, in which case I'd quite like to undo the first one too.

Now move the crash earlier. Suppose I commit the claim separately and then the task insert fails. Every retry sees an update I've supposedly processed, but my inbox is empty. Reverse those two independent commits and I can get two tasks. That's why the claim, task and back-reference share a transaction. The repository defers rollback so a failed insert doesn't leave a committed claim behind.

The transaction doesn't cover the voice download, transcription or reply. I can pay for the work of processing the recording again and still end up with exactly one task. And if no one retries a failed delivery, this code doesn't magically recover it.

## Why bother with a leader lock then?

I'd still rather avoid having two replicas polling the bot. `TryAcquireTelegramLeader` takes a dedicated `*sql.Conn` from the pool and calls `pg_try_advisory_lock`. The lock belongs to a Postgres session. That's why the helper returns the connection as well as a boolean. I need to keep track of the session that acquired it while polling.

Even a perfectly behaved single poller can die between the commit and the reply. Its replacement needs the processed-update row to survive that handoff. I can debug polling contention and repeated inserts separately:

| Question | What the tests actually check |
| --- | --- |
| Did the replay insert a second task? | `TestTelegramTaskRepositoryIsIdempotent` submits the same update twice, compares the IDs and creation flags, then counts one task in Postgres. |
| Can a failed write swallow the update? | `TestTelegramTaskRepositoryRollsBackUpdateClaim` forces a foreign-key failure with an invalid user and counts zero claims for that update. |
| Can a second connection take the lock while the first holds it? | `TestTelegramLeaderLockIsExclusive` expects the second acquisition to fail and checks acquisition again after closing the first handle. |
| What does the bot tell me? | `TestProcessVoiceAcknowledgesReplayWithoutCreatingDuplicate` supplies a fake task creator returning `created: false` and checks the status and replay messages. It doesn't touch Postgres. |

The repository replay test is sequential. A test I'd add is to hold the first transaction open, start a second delivery of the same update on another connection, then roll back the first. I'd want the second delivery to create the task. That's a different schedule from replaying an already committed update.

## What if the task is missing on my phone?

{{< figure src="todochoo-native-ui.png" width="390" align="center" alt="TodoChoo native iPhone task list with search, filters, one open task, and tab navigation" caption="A verified simulator render of the API-backed native task list. The deliberately boring screen is the point: capture, find, complete, move on." >}}

There's a slightly evil variant of the original question where the write succeeds, the bot replies and the task list is still stale. This is why I care about the read after a write.

In the native `TaskStore.create` path, the editor passes an idempotency key with the draft, subtasks and image data. After `createTaskDraft` returns, the store calls `fetchTasks()` to replace its list. Those are two separate awaits. If the fetch throws, I can't conclude from the error alone that the create failed. And a task created by Telegram never went through that editor in the first place. The next successful list fetch is where I'd look for it.

{{< figure src="authoritative-state-loop.svg" width="760" align="center" alt="TodoChoo mutation loop from user action and pending local state through API commit, fresh server fetch, and UI reconciliation" caption="The client can feel responsive without pretending that local optimism outranks PostgreSQL." >}}

I ended up making the same distinction on the Stats screen. Loading, a failed dependency and a successful query over an empty account used to look an awful lot like “nothing here”. Only one of those should tell me I have nothing to do.

The seeded state-machine test in `NativeAPIIntegrationTests.swift` keeps its own expectations, fetches tasks and tags, then compares IDs, titles, statuses, priorities, tag membership and subtask completion by ID. That's much more useful than checking that a row animated away. It exercises the API client, though. It doesn't run a voice note through Telegram and watch a physical iPhone update.

I once got a lovely green Xcode run because the API environment variable never reached the test host and the integration test skipped. Technically green. Completely useless. The Postgres helper in `backend/internal/db/telegram_test.go` can skip too if it can't reach a test database. These days I want to see which scenarios actually ran before I believe the result.

## The grocery list goes both ways now

A few months later I added an optional daily Telegram brief. I can send the bot a task and have it bring the day's list back to me. I also moved initial data loading for signed-in web routes onto the server and tried a new **Task Tray** icon on iPhone. The screenshot above is from the original build.

For Codex I started with create and list over MCP, using a separately revocable credential rather than handing over my web session. Later I added Hermes pairing and date-range lookup. “What's due next week?” needs the account's local dates. Otherwise I can get the task ID exactly right and still leave it off Tuesday's list.

So if the bot goes quiet, I check the inbox before I record the note again. I can make a repeated Telegram update safe to process. I can't make a second recording mean “please retry the first one” just because I happen to need coffee filters.
