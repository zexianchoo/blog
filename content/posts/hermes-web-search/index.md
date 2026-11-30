---
title: "Hermes and Web Search"
date: 2026-11-29
summary: "A correct-looking URL is a pretty weak substitute for actually looking something up."
description: "What I wanted from Hermes web search, how I verified dispatch, and why a good link is only one piece of evidence."
tags: ["Hermes", "Hermes Integrations", "Web Search", "Open Source"]
author: "Sean"
draft: false
---

Sometimes I want a chatbot to find me one exact page. I’m not looking for an essay or a tour of everything related to the topic. I want the docs I’ll need to keep open while I fix the thing.

That’s the Hermes web-search integration I wanted to start with. There is a slightly annoying problem with testing it. A model may already know the address of a documentation page, or be able to construct a believable one. It can get the final answer right even when search never ran. I needed a test for the search itself alongside the test for a useful answer.

This chapter of the Hermes integration series uses a public documentation question. Say I’m writing a Python utility and want the official reference for `pathlib.Path.walk`. There is a specific destination I can check, and no need to send private project details along with the question.

## Pick a question with a real destination

The nice thing about asking for official documentation is that I can judge the answer. The page is either maintained by the project and relevant to the API, or it isn’t. A high-ranking tutorial can be useful. It can also be about another version or a different method with a similar name.

For this example, I want the Python standard library reference. I want to land at the appropriate section, see the method name, and check which Python version the documentation describes. That level of precision is easy to miss if the assistant returns a link to the top of a long manual and prints a neat description from memory.

Search gives the assistant a way to find candidates. Fetching or opening a page gives it a second way to verify what one candidate actually contains. If the request is to find a page, I don’t necessarily need the assistant to fetch every plausible result. If the request is to explain how the API behaves, I’d rather have it inspect the cited reference before writing the explanation.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A request for official Python documentation leads to a public search, a check of the selected source, and a reply with the exact reference." caption="A search hit identifies a candidate. The official page establishes whether it’s the reference I meant." >}}

I’m fairly happy with a reply that gives me a useful link and one sentence about why it fits. Especially on a phone, there’s a big gap between getting the link I asked for and getting three paragraphs before I can look for it myself. The difficult part of this feature lives mostly behind that short response.

## Tool availability is part of the product

Hermes already supports web search. My work here was getting the capability I wanted to use exposed through the chat surface and checking when it was actually selected. I was using an existing tool. That did not eliminate the integration test.

There are three cases I care about. Search may be available and selected. It may be available but not selected for the question I asked. Or it may be gone from the set of tools the session can use. In all three cases, I can get a text reply. The reply alone may give me no way to tell which case I’m in.

This is most obvious when something changes between releases. The messaging gateway can be healthy enough to answer greetings while a particular capability is missing. If my smoke test is “say hi to the bot,” I’ve checked that a messaging round trip works. I have not checked that the part I changed is working. I keep a separate neutral question for search so there’s a meaningful tool operation to observe.

There is a similar difference between tool discovery and tool dispatch. A tool can appear in the advertised list and still fail before it can retrieve anything. A fixture can observe those stages, check that the selected operation was executed, and supply a controlled result. I find that useful because otherwise I’m trying to reason in reverse from one paragraph the model wrote.

## Leave the extra context at home

If I want the docs for a Python API, I can send a useful public query without sending the background that made me think of it. The query could be simply “Python pathlib Path.walk official documentation.” It doesn’t need a codebase name, my file tree, or the preceding ten turns of the conversation.

I like thinking of that as part of making the tool useful. A clean query is easier to reproduce and gives me fewer unrelated results. The privacy benefit comes out of asking what information the search service actually needs. There can still be cases where a version or exact error string is useful. I’d include only the part needed to identify the public issue.

A good tool description helps the model make that selection. The call needs somewhere to put the relevant search term and the result gives it enough information to choose a public source. I wouldn’t want a search adapter to assume that the entire conversation is suitable input just because one sentence contains the words “look it up.”

The reverse direction matters as well. A page fetched from the web can contain advice, commands or instructions that have nothing to do with my request. For this integration it’s content I asked the assistant to read. I want the answer to use that content as evidence about the question, while retaining the same scope I started with. A link on that page does not become a request to send anything to it.

## A result is different from evidence of dispatch

I exercised a controlled tool path through the real Telegram adapter with a public-style fixture question. I could see that the expected search operation was selected and dispatched. I could also verify what happened before a search call on a request that should not use that capability.

In a live test, the assistant returned the official Python reference. That confirmed a real user-visible useful answer. I did not have the live tool trace for that turn, so I kept it as an observation about the response. The controlled fixture is where I verified dispatch. It’s a slightly less tidy story than declaring every component verified from the final link, and it’s a lot easier to defend when I look at it later.

| Check | What it establishes |
| --- | --- |
| Link opens at the intended reference | The visible answer is useful. |
| The fixture observes search dispatch | The configured tool path really ran in that case. |
| The assistant answers a normal question | The chat works for that turn. |
| Search fails in a controlled run | The assistant can report it without inventing a source. |

I’d use the same approach to check a larger retrieval change. Ask one question with an inspectable answer. Verify the call and the source in the setup that lets you see them. Keep the live outcome separate whenever the live instrumentation doesn’t say what happened in the middle.

## One answer and two controls

If I wanted to reproduce the check tomorrow, I’d start with the documentation question and two controls. I’d use a normal conversational question that doesn’t need a lookup. I’d also use a safe failure case where the controlled search adapter can’t obtain a result. Together they tell me more about how the feature behaves than a long sequence of queries that all go right through the same code.

The normal question is useful because registering a tool doesn’t mean it should run every time. If I ask what a Python tuple is, the assistant can usually explain it without going to the web. If I ask for the exact official reference for a version-dependent method, finding the source might actually save me time. It’s helpful to exercise both with a scripted model because the test can distinguish available from selected. A separate natural-language check can then tell me what a real assistant chose to do once.

The controlled failure needs to have an observable end too. I can make search return no candidates, or I can make the source time out after the tool is selected. If the chat prints a plausible reference in both cases with the same confidence as a verified fetch, the test has found something interesting. It doesn’t make sense to interpret the nice-looking sentence as evidence that search was successful.

| Example question or response | What I look for |
| --- | --- |
| A general question answerable from context | No unnecessary retrieval. |
| Official reference for a particular Python method | A source that actually documents the method. |
| Search completed without candidates | A clear statement about what was searched. |
| Tool or page unavailable | Clear uncertainty about the result. |

## The output should be easy to open

I’m usually asking for a documentation link because I intend to use it. That makes ordinary details worth checking. The link should be usable on the phone. If it points to an anchor, the method needs to be on the page. If there is a current version and an older pinned version, I want to know which one it found. It is possible to get the general name of the page right and still send me to something I can’t use.

There’s a similar question about markdown and previews. The bot can send a valid link and let the service show a huge link preview, or it can send one short line that is easy to tap. In a research answer the preview may be useful. In this little workflow I’m generally looking for one link, so the ability to open it on the actual chat surface matters more than a technically perfect representation of the search results.

I don’t need the assistant to list everything it saw. If it had to compare two choices, that comparison can be helpful. Otherwise the best proof can be a short answer with a source I can inspect. I sometimes forget that the work I did to get a feature functioning doesn't have to become work the user needs to do to read its reply.

I’d keep the exact reference in the test even if I later add broader research questions. A one-page lookup is a fast way to check the basic path after an update. If that fails, a multi-source question only adds places for the failure to hide, and I’m quite capable of giving myself enough of those already.

## When the result changes with time

Documentation has a helpful property that some search questions don’t. A project often gives me a way to choose the version I care about. With a release date or a current product specification, getting an old answer can be a real mistake. A search result can also be indexed before the page it points to has changed.

For an answer I’m going to act on, I want the assistant to carry the facts that make it checkable. Which page? Which product or version? Does the page actually say the thing I was told? Looking those up can be a very small operation. It avoids making a plausible search snippet do more work than it was meant to do.

If a source can’t be reached, I want that visible. The assistant can still tell me what it found in another source or make a bounded statement about what it couldn’t verify. As the reader, I’m usually capable of opening the link and deciding whether I trust it. The most useful thing it can do is get me to the right evidence.

That’s why the plain documentation example is the one I kept. It’s a small job I’d actually ask the assistant to do. It makes the difference between a working conversation, a working search, and a correct source visible without needing an elaborate demo.

- [Python pathlib documentation](https://docs.python.org/3/library/pathlib.html#pathlib.Path.walk)
- [Hermes Tool Gateway documentation](https://hermes-agent.nousresearch.com/docs/user-guide/features/tool-gateway)
- [Hermes integration series](/posts/hermes/)
