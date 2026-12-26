---
title: "Mapping Herdr panes to Jcode sessions without clobbering tab names"
date: 2026-12-21
summary: "I used foreground process IDs to find the right Jcode prompt, then had to recover when a pane rename succeeded and the tab rename failed."
description: "How my Herdr plugin resolves ambiguous client mappings, reads Jcode’s session journal and reconciles partially applied titles."
tags: ["Jcode", "Herdr", "JavaScript"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A pointer selects among terminal tabs marked with sound, display and Bluetooth icons."
---

Two terminals, same repository, same working directory, same executable. One Jcode session is fixing Bluetooth output on [my Raspberry Pi monitor](/posts/aoc-media-control/). The other is working on AirPlay seeking. Both tabs say `aoc-media-control`.

The first prompt in each session would make a much better label. I forked [zhangzujian’s auto-title plugin](https://github.com/zhangzujian/herdr-auto-session-title) locally to try it. Here’s the result I wanted, with example prompts:

{{< figure src="tabs.svg" width="640" height="328" alt="Two numbered tabs in the same project become Bluetooth output and AirPlay seeking." >}}

The title generator is 31 lines of JavaScript. The part that decides whether it’s allowed to rename anything takes considerably more explaining.

## Joining a pane to a conversation

Herdr sends events when it detects an agent, when I focus a pane and when the agent changes state. For a lifecycle event I use the pane ID in the event payload first. An inherited `HERDR_PANE_ID` can describe the process environment rather than the pane that just changed. For a manual refresh I use the explicitly selected pane.

I ask `herdr pane get` for that pane. If it has an `agent_session` with a value I already have a session ID or a path. Otherwise, when Herdr identifies Jcode, I use the foreground processes from `herdr pane process-info`. Here’s a fictional example of the join:

```text
pane 7 → foreground PID 4123 → client_sessions/4123 → session_audio
       → foreground PID 4150 → client_sessions/4150 → session_audio
pane 8 → foreground PID 4200 → client_sessions/4200 → session_seek
```

The mapping files live under Jcode’s home directory. I filter for Jcode executables, check the PIDs and collect the valid mapped IDs in a `Set`. A process can exit between the process listing and the file read, so a missing mapping contributes nothing.

```js
if (sessions.size !== 1) return null;
return {
  agent: "jcode", source: "jcode:client-pid",
  kind: "id", value: [...sessions][0]
};
```

Pane 7 has two clients and one answer. If the second mapping pointed at `session_seek` instead, I’d have two answers and no title. Picking the most recently modified session would let whichever agent was busiest name both tabs.

Detection sometimes beats creation of the mapping file. On a fresh detection event I retry up to 20 times with a 100 ms sleep between reads. That’s about two seconds of sleep, plus the time spent calling Herdr. I don’t put that delay on every focus event.

## Reading the first prompt while the session is still being written

The snapshot and append journal solve different timing problems. I start with the session’s `.json` file. If it’s absent or doesn’t parse yet, I leave the operation pending. If it **does** parse but contains no usable prompt, I look at the sibling `.journal.jsonl` file.

Each journal line can contain an `append_messages` array. I parse the lines independently so a half-written final line doesn’t invalidate earlier messages. In both places I use the same selection rule:

1. Look for a user message without a separate display role.
2. Join text blocks, strip system reminders and collapse whitespace.
3. Skip empty or single-character prompts and messages beginning with `/clear`. Take the first remaining prompt, bounded by `slice(0, 2000)`.

That last bound is in JavaScript string units, not tokens. It also applies **after** parsing. It limits what I send to the generator, not the amount of session data I read from disk.

## Generating one label

I launch `jcode run` with `execFile` and an argument array, close standard input and request JSON with `--tool-profile none`. I remove the Herdr environment variables from the child and disable hooks, MCP and auto-poke. I don’t want the title request participating in the task it’s describing.

There are two layers of JSON: the CLI report and the model’s answer inside `report.text`. I parse both, remove an optional Markdown fence around the answer and sanitise the result. The title is capped at 36 characters and the description at 100. A timeout or malformed response falls back to a shortened version of the prompt.

This still sends a prompt excerpt to the configured provider. Jcode can also save the title request as its own session. And if the fallback runs, the first few words of my prompt can end up on screen during a demo. Turning tools off changes none of that.

## The pane changed. The tab didn’t.

Herdr has two separate writes: `pane report-metadata` and `tab rename`. Suppose I generate *Bluetooth output*. The first command succeeds, then the second fails. On the next focus event I see a nonempty pane title. How do I distinguish my own half-finished rename from a name I typed myself?

I record the intended title before either command and record ownership separately after each successful write. Here’s a simplified trace for a tab that started with a numeric default label:

| Step | Pending target | Confirmed pane | Confirmed tab |
| --- | --- | --- | --- |
| Generated | Bluetooth output | empty | empty |
| Pane updated | Bluetooth output | Bluetooth output | empty |
| Tab command failed | Bluetooth output | Bluetooth output | empty |
| Retry completed | empty | Bluetooth output | Bluetooth output |

The next event for the same session can reuse the pending target. It may report the pane metadata again, but it doesn’t have to call the model again. I write state to a temporary file and rename it into place. An exclusive per-pane lock keeps ordinary overlapping invocations from doing the same work twice.

I also reread the tab **after** writing the pane. If I’ve renamed it `DON’T CLOSE` while the model was thinking, that nonnumeric label doesn’t match the one the plugin owns. The plugin leaves it alone. When the agent exits, the cleanup path only restores the tab number if the current label still matches the plugin’s previous title.

There are two limits. The update path treats an all-digit label as a default, so a manual name like `2026` is a bad choice. And the final read and rename are separate commands. The lock coordinates my plugin processes, not my fingers. I can still change a label in that gap.

## Testing without renaming my actual tabs

I use temporary session files and fake executables for Herdr and Jcode. The 30 tests include three cases I’d keep even if I rewrote the plugin: conflicting foreground IDs must select no session, a manual rename during generation must survive, and a partial write must recover without a second generation request.

There’s a related identity problem in [my combined Jcode throughput counter](/posts/jcode-tps/). Two clients attached to one conversation should count as one session there too.
