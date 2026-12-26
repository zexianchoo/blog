---
title: "Did Hermes dispatch web_search or remember the Python docs URL?"
date: 2026-11-29
lastmod: 2026-12-21
summary: "I traced a pathlib lookup from Telegram tool selection to a mocked backend call, then checked exactly what the live link could prove."
description: "I traced a pathlib lookup from Telegram tool selection to a mocked backend call, then checked exactly what the live link could prove."
tags: ["Hermes", "Hermes Integrations", "Web Search", "Open Source"]
author: "Sean"
draft: false
cover:
  image: "cover.svg"
  alt: "A magnifying glass reveals an eye over a globe."
---

Ask for the official reference for `pathlib.Path.walk` and I’ll happily take one tappable link as the whole answer. Unfortunately, I picked a URL a model could plausibly write from memory.

My live Telegram reply pointed to the official Python reference. I didn’t have a tool trace for that turn. So how would I catch a broken search integration if the bot kept giving me the right answer?

## Make the answer less precise on purpose

The useful detail in `search_fixture.py` is the gap between the question I asked live and what the controlled backend actually returns. Here’s the fixture exchange, abbreviated to the fields I care about:

```text
operation    web_search
query        Python pathlib documentation
limit        5
result       data.web[0]
  title      Python pathlib
  url        https://docs.python.org/3/library/pathlib.html
  position   1
```

Notice what’s missing? There’s no `#pathlib.Path.walk` on that URL. Even if the assistant handed me the perfect deep link after this lookup, the fragment didn’t come from that result. It could have assembled the anchor itself. And the `5` is a requested limit, not a promise that five pages came back. This fixture returns one.

{{< figure class="hermes-figure" src="integration-flow-15b0577b.svg" width="640" height="366" align="center" alt="A known URL can come from memory. A tool call and the source page answer different questions." caption="A search hit identifies a candidate. The official page establishes whether it’s the reference I meant." >}}

There are two questions I’d ask of that link on my phone. Does it land on the method rather than the top of a long manual? Is the reference for the Python version I’m using? A link into the general Python 3 docs is convenient for the first question. For a project pinned to a particular minor release I’d check the version selector before relying on the answer.

## Follow the tool name through the filter

Hermes already had a search tool. My job was getting it into the right chat without picking up a browser along the way. The fixture starts with two separate checks that are easy to conflate:

1. Construct messages for the Telegram adapter. The intended direct message passes processing and authorization. A different sender fails authorization and the group message fails the processing check.
2. Resolve the platform toolsets and apply the disabled list. Of `web_search`, `web_extract` and `web_crawl`, only `web_search` survives for Telegram. No selected name starts with `browser_`. In this configuration the CLI and scheduled jobs get none of those three web tools.

I like the next assertion because it looks redundant. After checking the selected names, the fixture calls `get_tool_definitions` and reads the function names back out of the definitions. That’s the list it hands to the dispatcher. A name in the configuration wouldn’t help if it disappeared while Hermes was building the callable tools.

This also puts a hard limit on what I can claim about the answer. I deliberately left extraction, crawling and browser tools out of this setup. I can get a candidate URL and a description from search. If I’m going to explain an edge case of `Path.walk`, I still need to inspect the reference. I can open it myself. The search trace alone won’t tell me what the page says.

## Where I put the mock

I want to exercise the real dispatch code, so the fixture patches `web_tools.web_search_tool` underneath `handle_function_call`. Here’s the important bit in pseudocode:

```python
with search_backend_returning(one_page) as backend:
    result = dispatch("web_search", query="Python pathlib documentation", limit=5)
    backend.assert_called_once_with("Python pathlib documentation", limit=5)
    assert decode_json(result) == one_page
```

The call assertion catches a dropped limit, a rewritten query or a second invocation. The equality check catches a dispatcher that calls the right function and loses its result. Mocking the dispatcher itself would let me miss both bugs.

There’s a privacy benefit to inspecting the exact argument, too. The public method name and maybe a Python version are enough. My file tree and the conversation that led up to the question don’t belong in a search query. Here the fixture supplies the query directly, so it proves what the dispatcher forwards for **that input**. It doesn’t prove a model will always strip private context, or even that it will choose search. The adapter checks and the explicit function call aren’t an autonomous model turn.

## What I’d break next

The separate provider smoke check asks for a site-restricted lookup and checks for success and a returned hostname of `docs.python.org`. That’s useful if the dispatcher passes but real retrieval looks broken. A different page on the same host would still satisfy that assertion.

For a regression test I’d keep the method question and change just one thing at a time:

| Control I’d use | What I’d inspect |
| --- | --- |
| Ask a conversational question with search available | Did the model leave the backend alone? |
| Return a successful search with no candidates | Does the answer admit the lookup came up empty? |
| Make the backend time out | Does the answer distinguish a failed lookup from finding nothing? |
| Remove search and ask for the same method | Can the model still produce the link? |

That last case is the one I’d most enjoy seeing pass as a user and fail as an integration test. I got the reference I wanted live. The evidence that Hermes could dispatch search came from the controlled call, right down to the query and limit. I can’t retroactively attach that call to the reply on my phone.

- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html#pathlib.Path.walk)
- [Hermes Tool Gateway documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/tool-gateway)
- [Hermes integration series](/posts/hermes/)
