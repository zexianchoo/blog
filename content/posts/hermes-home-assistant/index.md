---
title: "Hermes and Home Assistant"
date: 2026-11-29
summary: "The most important answer from a sensor can be that it hasn't checked in."
description: "How I designed and verified scoped Home Assistant reads, freshness handling, and protected chat delivery."
tags: ["Hermes", "Hermes Integrations", "Home Assistant", "Self-Hosting"]
author: "Sean"
draft: false
---

I have Home Assistant so I can ask questions about what the house is doing. Sometimes I already have a chat window open and want one of those answers there. The interesting part of connecting it to Hermes was trying to make the answer carry the same caveats as the original reading.

In a fictional room, suppose a temperature sensor last said 21 °C. It makes a fairly good difference whether that happened a minute ago, happened yesterday, or is the cached value of a device that’s currently unavailable. I wanted the integration to know which question it was answering before it formatted the number.

This chapter of the Hermes integration series is about sensor reads. An energy report and a voice transcription request also touch Home Assistant in different ways. The data and checks behind those are different enough that I don’t want a good result from one to stand in for the others.

## Let Home Assistant own the state

Home Assistant handles a lot of different equipment and keeps a model of its current state. This is helpful when I want one interface for everything. It makes a generic “give me access to Home Assistant” tool a fairly wide request, though. The way I started was to ask what the assistant actually needs to do for a particular question.

If I ask for the example room’s temperature, I want a selected reading. I don’t need the complete entity inventory, device configuration, automation definitions, or the ability to turn anything on. The integration translates the question into a named read and returns a small result. Home Assistant is still the source of the value and its state.

It’s a useful split for debugging. The model can misunderstand which room I meant. The integration can refuse an invalid or unconfigured choice. The source can be offline. Those are three different places for a request to stop. I want to be able to simulate them separately, especially since they can all look like a single apologetic sentence once they reach chat.

Home Assistant has a REST API and an official MCP integration. I worked on a scoped status surface and evaluated official MCP access as part of the project. The examples here focus on the read contract. Different transport choices can still be tested against that same contract. If the promised result is a current reading with meaningful freshness, a successful call through another protocol isn’t enough on its own.

## A sensor value comes with a clock

Here’s the small example I used when thinking through the display.

| Example source response | What I want in chat |
| --- | --- |
| Recent valid temperature | Give me the reading and its recency. |
| An old cached temperature | Tell me the measurement is stale. |
| Home Assistant says unavailable | Tell me the source is unavailable. |
| The request failed before getting state | Tell me the check could not finish. |

There are several clocks that sound plausible. The time I asked the question records my request. The time the integration retrieved the state records the read. The time attached to the actual sensor state is the relevant one for freshness. A state fetch that happened now can still retrieve an ancient measurement.

{{< figure class="hermes-figure" src="integration-flow.svg" width="600" height="496" align="center" alt="A fictional sensor value is fetched, the timestamp and source state are checked, and a stale value produces a freshness message instead of a current reading." caption="Fetching a cached state now can still turn up an old measurement." >}}

That matters more for readings people act on. If a sensor has gone quiet, “the room is 21 degrees” hides the problem. “I don’t have a recent reading” tells me the room status is still unknown. Showing an older value might be useful in a troubleshooting screen, but I want a current-status answer to be explicit about how old it is before treating that value as evidence.

There’s also a source difference I want the integration to retain. *Unavailable* means the state service reported something about that device or entity. *Couldn’t check* might mean the path to the service failed. Those can both lead me to open Home Assistant, but they make me look in different places once I get there.

I used examples of a valid reading, unavailable state and stale data in the fixtures. A contextual follow-up exercised the turn where the user doesn’t repeat every part of the original question. Those requests still have to resolve to a specific allowed read. Context helps map the words to the right question. It doesn’t change the authority or freshness of the result.

## Keep the conversation smaller than the source

One of the goals of this integration was to have a useful chat reply without collecting a substantial copy of the state service in model context or history. There’s no reason for a temperature prompt to pick up all the extra attributes returned by Home Assistant. Even when an attribute is harmless by itself, it doesn’t automatically become relevant to the requested answer.

The checked path can project a compact result containing only what’s needed. For some of the protected delivery checks, the model saw a receipt while the value went directly into the reply. That let the fixture ask a precise question. Did the useful answer reach the chat, and was the value absent from the mocked model request and later stored history?

It can be tempting to make any privacy design sound like “data never goes anywhere.” I prefer the narrower statement. I know which stages I inspected and which data I placed in the fixture. Separately, I still know that sending the answer to chat delivers the relevant information to that chat. I don’t want the fact that one step avoided seeing the data to erase the fact that another step actually delivered it.

This kind of check is easier with synthetic canaries. Give the test record an extra field with a recognizably invented value. Search the controlled observation points for it. Confirm the expected answer appears where it should. That gives me something measurable without collecting actual room readings or settings to debug the path.

## Make the simple question reproducible

An example I like is a fictional room with two temperature entities. One is a sensor and the other is a calculated average. They’re both reasonable things to put in a dashboard card. If I'm writing a test, though, “the room temperature” has to refer to a source with a known definition. If I want a different source, I want the binding to change visibly instead of having the assistant choose from a list of vaguely similar names.

That comes up again when there’s a follow-up like “and the humidity?” A model can infer from the question which room we’re talking about. The permitted data still has to exist and the request still has to resolve to an allowed read. Otherwise the tool can say the humidity isn’t configured or couldn’t be read. The amount of contextual memory the assistant has shouldn't turn a convenience question into a search across unrelated places.

Units are part of the answer too. If the source reports 21 and the unit is missing, guessing degrees based on the sensor name might seem reasonable. I’d rather treat the value and the unit as two pieces that have to agree with the public result. That’s why a fixture can use harmless fake readings with values that are easy to distinguish from the surrounding JSON. I can assert the actual number and units that made it to the reply.

## A read-only surface still needs tests

Read-only can mean many things. A whole dashboard can contain much more information than I wanted to put into a chat answer. A narrowly described sensor status operation can still receive an invalid source name or be asked to return attributes that were never part of its job. In the fixture I can make a request like that and show that it stops before querying the upstream. That tells me more than whether a model declined it once.

I also like a test where the intended source can temporarily fail and then recover. If the integration keeps a healthy-looking cached result after the failed attempts, I might miss the point where the source stopped working. With a synthetic timestamp I can advance the clock in the example without waiting for a room sensor to go offline in real life. The most useful assertions are an honest unavailable result while the dependency is down and a fresh reading once I can actually check again.

## Later work on energy raised a different question

An instantaneous reading asks what the source reports now. A daily energy total asks which period was queried and whether the source had coverage for it. Those deserve different tool contracts.

Say the fictional question is “how much energy did that desk lamp use yesterday?” The end of yesterday needs a clear calendar boundary. If the reporting period includes a daylight-saving change, a local day may not cover exactly 24 hours. If the source has a partial record, reporting the sum of the available samples as a complete calendar total would make a nice-looking chart and a questionable answer.

The energy work also made it useful to keep failure local to the feature. If one energy panel fails, that should not necessarily stop an otherwise healthy status read for another sensor. I can test those as two calls. The availability of one integration method is weak evidence for the health of everything underneath it.

I treat energy as a good example of why I like adding small operations. Once I have a narrow read, I can think about the semantics of the next one without loading every possible Home Assistant result into the same interface. I also get to keep the normal dashboard for comparisons or detail that a chat answer is going to make awkward.

## How I tested it

I used a disposable Home Assistant instance with fictional identities and values. A direct adapter check exercised the interpretation of known, stale and unavailable results. A transport fixture checked that the intended source could be reached and that connection identity failures stopped before use. The joined Telegram setup ran the real message adapter and tool dispatch around a scripted model, so I could see what happened with a real update shape without relying on a real sensor or a shared conversation.

For the privacy check, I put a recognizable value and an extra source field in the fixture. I checked the permitted chat response and looked at the model and retention boundaries that were part of that run. A denied or disabled path made zero source requests in the fixture. Separately, I checked recovery by correcting a deliberately mismatched synthetic selection and retrying through the intended path.

I keep the synthetic description in the write-up because it helps explain what this evidence establishes. It tells me the controls and error handling work in the setup I exercised. It doesn’t turn all the possible official MCP, sensor, or energy variants into verified production features. Even after a running status path is checked, changing what it reads or where it gets a timestamp means I have something new to verify.

One nice side effect is that I now have a much better checklist for the next sensor question. Which source owns the number? Can I tell whether it’s recent? What should the assistant say if the source is quiet? I thought this would be a thing where I connected a popular home automation app to a chatbot and moved on. Apparently I had to learn what “current room temperature” means first.

- [Home Assistant REST API](https://developers.home-assistant.io/docs/api/rest/)
- [Home Assistant MCP server integration](https://www.home-assistant.io/integrations/mcp_server/)
- [Home Assistant sensor developer documentation](https://developers.home-assistant.io/docs/core/entity/sensor/)
- [Hermes integration series](/posts/hermes/)
