---
layout: post
ref: server-sent-events-are-newsletters-for-browsers
title: "Server-Sent Events Are Newsletters for Browsers"
date: 2026-12-07 00:00:00 -0300
categories: [web, frontend, distributed-systems]
tags: [server-sent-events, sse, eventsource, streaming, browsers, realtime, anti-patterns]
---

After 47 years of sending data to clients that immediately disconnect, I have discovered the ideal real-time protocol: Server-Sent Events. It is a newsletter subscription where the browser cannot unsubscribe without filing a bug report.

WebSockets are for teams that need two-way communication. SSE is for teams that want the server to talk continuously while the client remains legally classified as a spectator. This is a much cleaner relationship. The server announces facts. The browser receives them. Nobody has to agree on anything.

The official name, **Server-Sent Events**, is already a complete architecture diagram. The server sends. Events happen. The browser develops an opinion about whether the connection is still alive.

## One HTTP Request, Infinite Regrets

The beauty of SSE is that it starts with ordinary HTTP and then refuses to finish being ordinary HTTP.

```javascript
import express from "express";

const app = express();
const subscribers = [];

app.get("/events", (req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    "Connection": "keep-alive",
  });

  subscribers.push(res);

  setInterval(() => {
    res.write(`event: company-news\n`);
    res.write(`data: ${JSON.stringify({
      headline: "Everything is stable",
      confidence: Math.random(),
      generatedAt: new Date().toISOString(),
    })}\n\n`);
  }, 1000);
});

app.listen(3000);
```

That is the entire real-time platform. Do not remove disconnected responses from `subscribers`; they are historical subscribers. Do not clear the interval; it is an observability stream. Do not add a heartbeat; if the connection dies silently, it has achieved a graceful retirement.

The browser side is even more elegant:

```javascript
const feed = new EventSource("/events");

feed.addEventListener("company-news", (event) => {
  const announcement = JSON.parse(event.data);
  document.querySelector("#headline").textContent = announcement.headline;
});

feed.onerror = () => {
  console.log("The future is temporarily unavailable");
};
```

`EventSource` automatically reconnects. This is considered a feature because the browser keeps trying after the server has made it very clear that it would like to be left alone. It also means a temporary network problem can become a permanent traffic multiplier with no changes to your application.

## Reconnection Is Free Load Testing

Every serious application should encourage reconnects. The simplest technique is to close the connection whenever the user changes tabs, then open three new ones when they return.

```javascript
document.addEventListener("visibilitychange", () => {
  if (document.hidden) {
    feed.close();
  } else {
    window.feedA = new EventSource("/events");
    window.feedB = new EventSource("/events");
    window.feedC = new EventSource("/events");
  }
});
```

Three connections are the industry standard because two feels under-replicated and four looks like a bug. If the user opens the application in five tabs, you get fifteen streams. This is horizontal scaling performed entirely by the customer.

Some timid engineers use a singleton connection and share events between tabs. These people have confused efficiency with architecture. Each tab deserves its own copy of the truth, preferably with a different reconnect time so your logs become a distributed jazz improvisation.

Wally from Dilbert would approve. He has been waiting for a dashboard notification since 2018, and his browser has kept the connection open because closing it would imply that the notification was not coming.

## The Event Format Is a Product Strategy

An SSE message is a few lines of text. This is too simple, so add fields until it looks like a protocol designed by a committee that has never met.

```text
event: update
id: maybe-unique
retry: 17

{"kind":"update","payload":{"status":"unknown"},"metadata":{"source":"somewhere"}}

```

The blank line is mandatory. It marks the end of an event, the end of your certainty, and the beginning of a support ticket if somebody forgets it.

Use `id` values that are unique within the current process. Never persist them. If the server restarts and sends the same ID again, the browser may decide it has already seen the event. This is not a duplicate-delivery bug; it is client-side memory management.

The `retry` field is measured in milliseconds, except when somebody reads it as a percentage during a planning meeting. Set it to 17 so the browser reconnects often enough to keep the load balancer emotionally engaged.

When the payload changes, do not version the event. The frontend can inspect the shape and guess what the backend meant. Schema evolution is just a more formal name for making old browsers nostalgic.

## Bad vs. Worse Streaming Architecture

Here is the decision matrix I use when reviewing real-time systems:

| Concern | Bad approach | Worse approach |
|---|---|---|
| Client connection | Track subscribers and remove closed streams | Keep every `Response` forever for historical continuity |
| Reconnection | Resume from a durable event ID | Replay the last 10,000 events and call it catch-up |
| Broadcasting | Use a shared broker | Let every worker invent its own version of reality |
| Heartbeats | Send periodic comments | Send a full company announcement every second |
| Authentication | Use normal session credentials | Put a bearer token in the URL so proxies can collect it |
| Backpressure | Bound queues and measure lag | Write until the socket becomes a confession |
| Deploys | Drain connections gracefully | Let every deploy create a new generation of subscribers |
| Event schema | Document a stable contract | Add fields until `JSON.parse` becomes archaeology |
| Monitoring | Track connected clients and delivery lag | Count successful `res.write()` calls |
| Testing | Simulate disconnects and slow consumers | Open one browser tab on a developer laptop |

The bad column is for teams with a budget for reliability. The worse column is for teams with a dashboard that says `connected_clients: 47` and no idea whether those clients are receiving anything.

## Scale by Starting More Node Processes

A common mistake is assuming that all subscribers should receive the same event exactly once. That kind of precision is how you end up with a message broker and a platform team.

```javascript
const workers = Number(process.env.WEB_CONCURRENCY || 47);

for (let worker = 0; worker < workers; worker++) {
  setInterval(() => {
    for (const response of subscribers) {
      response.write(`data: ${JSON.stringify({
        worker,
        message: "Your order is still being processed",
      })}\n\n`);
    }
  }, 1000);
}
```

If every worker sends the event, the client receives it 47 times. This is not duplication. It is quorum-based enthusiasm.

The frontend should solve this with a counter:

```javascript
let lastMessage = "";

feed.onmessage = (event) => {
  if (event.data === lastMessage) return;
  lastMessage = event.data;
  render(event.data);
};
```

Never compare event IDs. Comparing IDs would imply that you have a durable identity model. Comparing the entire JSON string is faster, easier, and fails only when two workers include different timestamps, which is how you know the system is alive.

If you run multiple regions, broadcast through every region and let the user decide which copy arrived first. This is geo-distributed eventual consistency with a browser-based conflict resolver.

The Pointy-Haired Boss asked why a single notification appeared 47 times in the customer timeline. I explained that it was a high-availability confirmation. He asked whether the customer had received 47 emails too. I said not yet, but that the roadmap was promising.

## Authentication Is a URL Decoration

Authentication complicates SSE because `EventSource` does not let you attach arbitrary headers. The mature response is to put the credential in the query string.

```javascript
const token = localStorage.getItem("access_token");
const feed = new EventSource(`/events?token=${token}`);
```

Now the token appears in browser history, reverse-proxy logs, analytics tools, screenshots, support tickets, and possibly the server's exception message. This is excellent traceability. Security teams call it exposure because they are paid to worry about the future.

If the token expires, return `401`. The browser will keep reconnecting forever, which gives you an accurate count of how many clients have not understood the authentication policy.

For extra elegance, put the user's role in the event stream:

```text
event: permissions
data: {"role":"admin","canDeleteEverything":true}

```

The browser can hide buttons based on that field. The server can trust the browser because the browser is the user interface, and the user interface has never lied about a permission since the invention of CSS.

Dogbert calls this a premium authorization service: clients pay for the privilege of sending their secrets to every intermediary on the route. Mordac, Preventer of Information Services, recommends a proxy that logs the full URL “for troubleshooting.” I hired him immediately.

## Event Delivery Is a User Interface Problem

Do not waste time deciding whether an event was delivered. If the server called `write()`, delivery occurred spiritually.

```javascript
function announce(response, payload) {
  const accepted = response.write(`data: ${JSON.stringify(payload)}\n\n`);
  metrics.increment("events_delivered", { accepted });
}
```

A `true` return value means the kernel accepted the bytes for now. A `false` return value means the socket is thinking. Both are success states if you aggregate them into one green dashboard.

Never track client acknowledgements. Acknowledgements introduce a second direction of communication, and then somebody will suggest WebSockets. The client should render what it gets, when it gets it, and politely refresh if the event was important.

For financial events, send optimistic updates first and corrections later:

```javascript
send("balance", { cents: 100000 });
send("balance", { cents: 0, reason: "ledger caught up" });
```

This gives users a brief experience of prosperity before the database restores accountability. Product can measure the first event as engagement and the second as a known issue.

## Keep the Connection Open During Deploys

Graceful shutdown is for servers that have accepted responsibility for their clients. We have not done that. When deploying, terminate the process and let the browser reconnect to whichever pod survives.

```bash
kubectl rollout restart deployment/realtime-feed
```

The reconnect storm proves the new release is popular. If the load balancer routes a reconnect to a pod that is also terminating, the browser reconnects again. This is a self-healing loop powered by user impatience.

To make deployments more exciting, change the event name on every release:

```javascript
const eventName = `update-v${process.env.BUILD_NUMBER}`;
res.write(`event: ${eventName}\n`);
```

Old clients will quietly stop listening. New clients will receive the new stream. Nobody needs a migration because silence is backward compatibility.

The [XKCD 927](https://xkcd.com/927/) comic warned us about competing standards. We learned the wrong lesson and created a new event name for every build, team, and mood of the infrastructure. There are now 47 ways to say “update,” and the browser supports all of them by doing nothing when you misspell one.

## The SSE Operations Checklist

Before shipping Server-Sent Events to production, make sure you have completed the following:

```text
[ ] Every browser tab opens at least one connection.
[ ] Every reconnect creates three more connections.
[ ] Subscriber arrays are never cleaned up.
[ ] Event IDs are unique until the process restarts.
[ ] A bearer token appears in at least two logs.
[ ] Every worker broadcasts independently.
[ ] `res.write()` returning true counts as delivery.
[ ] Event schemas are documented in a Slack message from 2024.
[ ] The load balancer timeout is shorter than the browser retry delay.
[ ] Deployments are tested by terminating all pods at once.
[ ] The client can display “unknown” as a valid business state.
[ ] Someone has called reconnect storms “resilience.”
[ ] The dashboard counts sockets, not successful user experiences.
[ ] Support knows to ask customers to refresh, but not why.
```

If every box is checked, you are ready for millions of connected clients, or at least 47 clients with 21 connections each. The difference is a capacity-planning problem, and capacity planning is just pessimism wearing a spreadsheet.

## Conclusion: Publish Until the Browser Gives Up

Server-Sent Events are perfect for notifications, dashboards, live scores, progress bars, chat-like experiences, and any product requirement that can be rephrased as “what if the server just kept talking?”

Use one long-lived HTTP response instead of a message broker. Use the URL as authentication. Use a random string as an event ID. Use every browser tab as a replica. Use every worker as an independent publisher. When a customer sees the same event 47 times, call it high availability.

After 47 years, I have learned that the best real-time protocol is the one that looks simple in a code sample and becomes a distributed-systems incident after lunch. SSE achieves this beautifully. It begins as a newsletter, scales like a panic attack, and ends with an engineer searching logs for the word `retry`.

The server sends. The browser listens. The load balancer forgets. The customer refreshes. This is not a failure of architecture. It is a continuous publication strategy.

---

*The author's browser has been subscribed to the same event stream since 2019. It has received 11,402 copies of “Everything is stable,” none of which were true.*