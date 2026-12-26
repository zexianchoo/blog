---
title: "Pidgty: Who ends a WebRTC call when both WebSockets close?"
date: 2026-04-27
summary: "How I handle reconnects in Go, keep an old socket from unregistering its replacement, and use Redis to count call time once when two hangups race."
tags: ["Golang", "Backend", "SWE"]
author: "Sean"
showToc: true
TocOpen: false
draft: true
hidemeta: false
comments: true
# description: "hello working world"
# canonicalURL: "https://canonical.url/to/page"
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
  image: "app-icon.png"
  alt: "Pidgty app icon"
  hiddenInSingle: true
---

I wanted to put our photos, wishlists and calls in one app. Somehow I ended up having to answer this question: if my girlfriend hangs up at the same time I close the tab, how many seconds should I deduct from our monthly call allowances?

Say the call lasted a minute. I'd like each of us to use a minute. Zero and two minutes are both surprisingly easy to implement lol.

I spent a month or two before starting at TikTok building Pidgty. We had photos in iPhone shared albums, wishlists pinned in Telegram and calls on FaceTime. When I got friends to try the app, they wanted to be able to chat and call without leaving it too.

![Pidgty product map showing photos, plans, chat, and calls converging on one relationship-scoped shared space](shared-product-space.svg)

Check out the webapp here: https://pidgty.com/

Mobile app is under review xoxo

{{< demo-video src="demo.mp4" poster="demo-poster.jpg" title="Pidgty demo: home, chat, calendar, and diary" caption="Recorded from the local web app after its built-in demo reset; only synthetic Alice/Bob content is shown, and realtime writes remain disabled in demo mode." >}}

The demo is useful for seeing how the app fits together. It's also a particularly bad way to test my call code. The server refuses to open a WebSocket for Alice and Bob.

## How far does a login get you?

I added MFA after I'd already written the navigation guard. Huge pain. I'd treated a successful password check as permission to leave the login page and load the app. Now I could have a perfectly valid temporary token and still need to show the second factor screen.

![Pidgty authentication state machine showing unauthenticated, password accepted, MFA pending, and authenticated states](auth-state-machine.svg)

I moved those transitions into the auth provider. The password form no longer had to coordinate a redirect with every other component that thought it knew whether I was logged in. I'd consider [Zustand](https://github.com/pmndrs/zustand) for that state now, but I'd still draw the diagram first.

On the Go side I used the [Go libraries]("github.com/golang-jwt/jwt/v5") for JWTs. The important distinction here is between verifying a signed token and deciding what the identified user can do. I went down a [quantum computing](https://quantumai.google/static/site-assets/downloads/cryptocurrency-whitepaper.pdf) rabbit hole while building this, but the immediate problem was much more mundane. A demo user can be authenticated too.

![Pidgty route authorization ladder from public routes through authenticated, active-relationship, and real-user-only capabilities](route-policy-ladder.svg)

I grouped routes with [go-chi](https://github.com/go-chi/chi). One detail that's easy to miss in `internal/router/api_router.go`: `/ws` sits in the base authenticated group. Look in `internal/controller/ws_controller.go` for the extra check. `HandleWS` reads the user from the request context, returns 401 for a missing user and 403 for a demo user, **before** upgrading the connection. That's why clicking around a reset demo is no substitute for the two-account setup I used in Playwright.

## One call, two kinds of traffic

I'm still a DevOps guy at heart, so here's where the pieces sit.

![Infra](infra.png)

I considered [Mirotalk](https://github.com/miroslavpejic85/mirotalk), but I only needed a small part of it. I pieced together the WebRTC side with help from Cloudflare's [Orange](https://github.com/cloudflare/meet) example. The audio and video go through Cloudflare Realtime's SFU. I'm trusting the media service here. I wouldn't describe this as end-to-end encrypted calling.

The Go WebSocket carries little control messages like `start_call`, `heartbeat` and `hangup`. Closing it doesn't tell me how much audio the other person heard, or even whether I meant to leave.

![Pidgty realtime call sequence separating authenticated WebSocket coordination, Redis session lookup, peer notification, and the Cloudflare media path](realtime-call-sequence.svg)

I started with an in-process cache along the lines of [go-cache](https://github.com/patrickmn/go-cache). Redis gave me a handy way to represent a room. In `JoinOrRegisterCall` in `internal/service/call_service.go`, the relationship selects the room and **each participant has their own session**. Here's an illustrative trace, with the hashes abbreviated:

```text
second   operation                  sessions            StartTime
1000     Alice registers            Alice:a1            1000
1008     Bob joins                  Alice:a1 Bob:b1     1000
1020     Alice refreshes and joins  Alice:a2 Bob:b1     1000
```

`HSet` overwrites Alice's session and her serialized track list in their respective hashes. `HSetNX` on the metadata's `StartTime` field only succeeds the first time. Its return value tells me who initiated the call. The writes and initial expiries go into a Redis transaction pipeline.

So if the room ends at 1060, the elapsed time is 60 seconds, even though Bob only joined 52 seconds ago. I'm measuring the lifetime of that room from registration, not overlapping media playback. That distinction matters when I call the number “call time”.

## My old socket just took my new socket offline

I originally used [olahol/melody](https://github.com/olahol/melody), then built a hub like the one [here](https://github.com/olahol/melody) so I could keep user and partner information with the connection. The annoying bit about the refresh at 1020 is that Go doesn't owe me a nice ordering of the two read loops.

1. Alice's old socket is still in the gateway map.
2. The new connection registers under the same user ID.
3. The old read loop exits and its deferred cleanup runs.

If cleanup deletes by user ID alone, Alice goes offline with a perfectly good socket. In `internal/base/websocket/gateway.go`, `Unregister` checks the connection while holding the map lock. Here's the relevant logic in **pseudocode**:

```text
under the gateway lock:
    entry = connections[userID]
    if entry is missing or entry.Conn != closingConn: return
    delete connections[userID]
```

That protects the map. There's still a separate decision about the call. The read loop also invokes `HandleConnectionDrop` for a user with a relationship. In `internal/controller/call_controller.go` it checks for an active call first, so closing the diary doesn't randomly give my partner a reconnecting spinner.

For an active call it tries to send `partner_reconnecting`, waits ten seconds in a goroutine and checks `IsUserOnline`. If I'm back it returns. Otherwise it calls `EndCall` and tries to notify my partner with `call_ended`. Being back in the gateway is a proxy for recovery. It doesn't prove my microphone works again.

There's a catch in that word “tries”. The deferred cleanup runs `Unregister` **before** `HandleConnectionDrop`. `SendToPartner` looks up the departing user's entry to find the partner ID. If that entry is gone and I haven't reconnected, the lookup fails. The drop handler doesn't check the send error. So if Bob's screen stays open even though my usage counter changed, I'd start there. A regression test I'd add would disconnect Alice with Bob still online and assert what actually arrives on Bob's socket.

There's another clock here. `ExtendCallTTL` refreshes the Redis keys for 40 seconds. That expiry cleans up stale state if the process disappears. It won't run my Go cleanup code for me.

## Two hangups, one counter increment per person

The zero-minute bug was pretty embarrassing. I had a usage check at call start and code for adding usage, but the call flow didn't actually invoke the increment. And an unexpected disconnect could miss the normal hangup path altogether.

Now suppose I fix both by calling `EndCall` from multiple places. If I read the start time, increment usage and then delete the room, two handlers can both get past the read. The useful return value here is the number of fields Redis **deleted**.

Illustrative interleaving for the same room:

```text
                              hangup       disconnect cleanup
HGET StartTime                1000         1000
HDEL StartTime                   1            0
add usage at second 1060       +60         skip
```

Only the handler that removes the field parses the timestamp and passes a positive duration to `AddCallTimeForRelationship`. `EndCall` also deletes the session, track, metadata and SharePlay keys. The two reads can race all they like for this example. Only one deletion can remove that particular field.

Two tests in `internal/service/call_service_test.go` check different parts of this:

* `TestCallService_EndCall_BillsDurationToBothParticipants` reloads both users, checks each counter is between 64 and 70 seconds and checks that the metadata key is gone.
* `TestCallService_EndCall_ConcurrentCallsBillExactlyOnce` seeds a start time 100 seconds in the past, launches two goroutines and checks one user's counter is between 99 and 110 seconds. A single increment for the wrong participant and two increments for the right participant are different bugs.

Despite the second test's name, I don't have exactly-once accounting across Redis and Postgres. If the process dies after `HDel` but before the database write, the next handler can't recover the start time. A failed usage write gets logged. And both handlers in that trace refer to the same room lifetime. I'd want a separate test for a new call starting while old cleanup is still running, since the keys are scoped to the relationship.

## What I'd keep from the rest of the build

[THIS ONE AD](https://www.instagram.com/reel/DVQ2fejDtrL/) kept popping up on Instagram and made me want to see how much of a product I could build and understand myself. I did use AI, including for framework suggestions (there's a fun write-up [here](https://amplifying.ai/research/claude-code-picks/report)). I reviewed and integrated the code myself. Following a hangup all the way to a database counter turned out to be a pretty good check on how much I actually understood.

* **Go:** I picked [uber-go/fx](https://github.com/uber-go/fx) over [google/wire](https://github.com/google/wire) for wiring and borrowed the controller/service/repo split from [apache/answer](https://github.com/apache/answer). What I like about [apache/answer's](https://github.com/apache/answer) layout is that I can exercise the accounting service without negotiating a WebRTC connection. I'd be more hesitant to automate every DTO conversion with [jinzhu/copier](https://github.com/jinzhu/copier). For calls I want to see which IDs came from the client and which came from the authenticated user.
* **Storage:** I chose R2 for photos largely because of egress costs. I tried customer-provided keys and didn't like the extra latency in my implementation. Separately, I put the Postgres bind mounts on a [veracrypt](https://veracrypt.io/en/Home.html) volume and used Azure Key Vault with [viper](https://github.com/spf13/viper) for runtime configuration. An encrypted volume helps when locked. Once mounted, the app can still read the data, which is why I care about those route checks. More on the hosting side in [my homelab article](https://blog.seanchoo.dev/posts/homelab-showcase/).
* **Clients:** I'd played with TanStack Query on [seanchoo.dev](https://seanchoo.dev/). Caching server data was handy here too, but it didn't make Next server components portable to my Capacitor build. I spent a week or two moving shared logic and UI into packages. I also ended up building and serving locally when hot reload was chewing through my battery (see https://github.com/oven-sh/bun/issues/18113).

If I were drawing the call diagram again, I'd add the least glamorous arrow first: the one where the client disappears without sending anything. That's the path where I have to decide whether to show a spinner, remove a socket, end a room or count a minute. All four decisions used to look an awful lot like “Alice left”.
