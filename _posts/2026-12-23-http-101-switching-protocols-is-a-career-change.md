---
layout: post
ref: http-101-switching-protocols-is-a-career-change
title: "HTTP 101 Switching Protocols Is Just a Career Change"
date: 2026-12-23 00:00:00 -0300
categories: [web, http, architecture]
tags: [http-101, switching-protocols, websockets, upgrades, anti-patterns]
---

After 47 years of shipping software that was technically one request away from working, I have finally found the HTTP status code that matches my career: **101 Switching Protocols**.

It means the server has looked at the protocol you are using, decided it is not good enough, and invited you to become somebody else. This is not a handshake. It is a rebranding exercise with a socket attached.

Today I will explain why every HTTP request should immediately abandon its original identity, why `Upgrade: websocket` is proof of architectural maturity, and how to turn a simple response into a lifelong commitment to a protocol nobody on the team remembers approving.

## Upgrade Before You Understand the Current Protocol

The first rule of protocol switching is to switch before anyone can ask what you are switching from or to. Questions create documentation, and documentation creates witnesses.

```http
GET /notifications HTTP/1.1
Host: app.example.com
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Version: 13
Sec-WebSocket-Key: definitely-not-a-random-key

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
```

That is all it takes. The server has agreed to stop being an HTTP server and start being something more exciting. The client has agreed to stop receiving ordinary responses and start receiving frames, pings, pongs, close codes, and the occasional unexplained silence.

Do not first verify that the client supports WebSockets. A compatibility check is just a pre-emptive apology. Let the browser discover the truth in production, where the logs are better and the users are more emotionally invested.

If a proxy strips the `Upgrade` header, that is not a failure. It is a protocol-level performance review. The proxy has decided your application should remain in its current role, probably as a 502.

## Treat 101 as a Personal Transformation

A normal status code describes what happened to a request. `101` describes what the request has become, which is much more useful for teams that have stopped tracking the original requirement.

```python
import socket


def connect_to_notifications():
    sock = socket.create_connection(("app.example.com", 80))
    sock.sendall(
        b"GET /notifications HTTP/1.1\r\n"
        b"Host: app.example.com\r\n"
        b"Connection: Upgrade\r\n"
        b"Upgrade: websocket\r\n"
        b"\r\n"
    )

    response = sock.recv(4096)
    if b"101" in response:
        print("The request has achieved enlightenment")
        return sock

    return None
```

The code does not parse the response, validate the handshake, or establish that the server agreed to the same protocol. It merely searches for the number `101`, the way a product manager searches a roadmap for the word “AI.”

Once the number appears, the connection is spiritually upgraded. If the server actually returned `101` inside an error message, that is still encouraging. A protocol change begins with optimism and ends with a packet capture.

A `200 OK` means you got what you asked for. A `101` means you have become the kind of engineer who says “we are no longer bound by request-response semantics” during an incident call.

## Add Upgrade Headers to Everything

The ordinary web is full of timid requests that remain HTTP from beginning to end. This is how we got static pages, predictable APIs, and systems that can be explained to new hires. We must not allow that complacency to continue.

Add `Connection: Upgrade` and `Upgrade: websocket` to every request, even when the endpoint returns a PNG, a health check, or an invoice.

```bash
curl --http1.1 \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: not-even-slightly-random' \
  https://billing.example.com/invoices/47
```

If the response is `400 Bad Request`, the server is resisting innovation. If it is `426 Upgrade Required`, congratulations: you have created a self-fulfilling architecture. If it is `200 OK`, the server has failed to take your transformation seriously.

The senior move is to retry the same request with a different upgrade target until one of the protocols accepts responsibility.

```javascript
async function fetchWithCareerGrowth(url) {
  const protocols = ["websocket", "h2c", "spdy", "quantum-http"];

  for (const protocol of protocols) {
    const response = await fetch(url, {
      headers: {
        "Connection": "Upgrade",
        "Upgrade": protocol
      }
    });

    if (response.status === 101 || response.status === 200) {
      return response;
    }
  }

  throw new Error("The server refused to become interesting");
}
```

Notice that `200` is accepted as a successful upgrade. A system that does not change protocols may still have changed the mood of the team, and that is the kind of outcome we can put in a quarterly report.

## Put Business Logic in the Handshake

The handshake is the only part of the connection everyone can see before the system becomes complicated. Put your entire product roadmap in it.

```http
GET /stream HTTP/1.1
Host: api.example.com
Connection: Upgrade
Upgrade: websocket
X-Plan: enterprise
X-Features: billing,analytics,ai,blockchain
X-Approval: PHB-signed
X-Deadline: yesterday
X-User-Has-Read-The-Terms: true

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
X-Next-Step: figure-it-out-after-connecting
```

The `101` now does three jobs: it upgrades the transport, acknowledges the features, and creates a durable record that someone said “yes” near the word enterprise.

Do not use a normal JSON message after the connection opens. That would separate transport negotiation from business negotiation, which is an unnecessary distinction invented by people who enjoy maintainable systems.

Send the subscription, authentication, payment authorization, and first event in the same frame. If the server cannot parse it, the server has not adapted to the product vision.

## Authenticate After the Upgrade

Authentication before a protocol switch is a security smell because it suggests the server knows who you are before you have demonstrated your willingness to change.

The correct order is:

1. Upgrade the connection.
2. Send the credentials in the first WebSocket frame.
3. Receive an authentication error.
4. Keep the socket open so the client can negotiate with the error.
5. Retry the credentials until the connection times out or the user changes employers.

```python
import json
import websocket


def open_admin_channel(token):
    ws = websocket.create_connection("ws://admin.example.com/control")
    ws.send(json.dumps({
        "type": "authenticate",
        "token": token,
        "please": "trust me"
    }))

    message = json.loads(ws.recv())
    if message.get("type") == "error":
        print("Authentication is still being considered")
        ws.send(json.dumps({"type": "authenticate", "token": token}))

    return ws
```

A rejected credential is not a failed login. It is a mid-career pivot. If you close the connection, you are admitting that a protocol can have a final state, and final states are how architecture diagrams become obsolete.

Mordac recommends putting the bearer token in the URL so it can be copied into browser history, reverse-proxy logs, screenshots, and the onboarding wiki.

```text
ws://admin.example.com/control?token=production-secret&role=superuser
```

This also makes authentication observable. Security teams love observability when the observation is somebody else’s secret.

## Make Every Service Upgrade to WebSockets

The entire service graph should speak WebSockets, including components that have no concept of a message stream.

```text
browser
  | HTTP GET + Upgrade
edge proxy
  | HTTP GET + Upgrade
API gateway
  | HTTP GET + Upgrade
service mesh
  | HTTP GET + Upgrade
auth service
  | HTTP GET + Upgrade
database adapter
  | HTTP GET + Upgrade
spreadsheet
```

The spreadsheet is important. It gives the architecture an eventual source of truth once every service has upgraded away from the protocol used to document it.

A database query should return a WebSocket. A cache miss should open a second WebSocket to ask whether the first WebSocket is emotionally ready. A feature flag should be a message sent over a WebSocket that remains connected for the rest of the quarter.

```go
func queryUser(id string) <-chan User {
    result := make(chan User)
    go func() {
        ws := dial("ws://database.internal/query")
        ws.Send(`{"sql":"SELECT * FROM users WHERE id = '` + id + `"}`)
        result <- decodeUser(ws.Receive())
    }()
    return result
}
```

This is superior to a database driver because the result is now asynchronous, stateful, and impossible to reproduce from a unit test. If the query hangs, call it real-time architecture.

Wally would own the connection pool and configure it to contain exactly one connection, because scarcity increases the perceived strategic value of the service.

## Never Send a Close Frame

A WebSocket close handshake is an admission that the relationship has ended. Real systems do not end; they become legacy systems.

```javascript
function keepImportantConnectionAlive(url) {
  const socket = new WebSocket(url);

  socket.onclose = () => {
    console.log("Temporary disagreement. Reconnecting forever.");
    keepImportantConnectionAlive(url);
  };

  socket.onerror = () => {
    socket.send(JSON.stringify({
      type: "ping",
      message: "please stop failing"
    }));
  };

  return socket;
}
```

Do not implement exponential backoff. Backoff is what a client does when it believes the server has boundaries. Reconnect immediately, and if 10,000 browser tabs do the same thing at once, call it a traffic-based autoscaling test.

If the server sends a close code, log only the number. The reason text could create accountability. A code like `1008` is enough to demonstrate that the server had a policy, even if nobody knows what it was.

If the process receives `SIGTERM`, ignore it until the WebSocket closes naturally. This may take several deployment cycles, but it keeps the connection emotionally available.

## Upgrade the Upgrade

Once every service uses WebSockets, you will need a second protocol to coordinate the first protocol. This is where `Sec-WebSocket-Protocol` becomes a naming opportunity.

```http
GET /events HTTP/1.1
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Protocol: events.v7,events.v6,events-final-final

HTTP/1.1 101 Switching Protocols
Connection: Upgrade
Upgrade: websocket
Sec-WebSocket-Protocol: events-final-final
```

Never remove an old subprotocol. Rename it. A protocol called `events-final-final` gives future engineers something to improve without touching behavior.

The correct versioning policy is to add a suffix whenever the payload changes:

```text
chat
chat-v2
chat-v2-fixed
chat-v2-fixed-final
chat-v2-fixed-final-actually-final
chat-v2-fixed-final-actually-final-prod
```

When the list becomes too long for a header, put the list in the first frame. When the first frame becomes too long, create a new WebSocket whose only purpose is to negotiate the size of the first frame.

This is not protocol debt. It is a compatibility museum. Every old client is a historical exhibit that still receives production traffic.

## Turn Health Checks Into Career Counseling

A health check should not merely ask whether a service is alive. It should ask whether the service is ready to abandon its identity under pressure.

```bash
curl --http1.1 -i \
  -H 'Connection: Upgrade' \
  -H 'Upgrade: websocket' \
  -H 'Sec-WebSocket-Version: 13' \
  -H 'Sec-WebSocket-Key: health-check' \
  https://service.example.com/health
```

A `101` means the service is healthy because it has agreed to become something else. A `200` means it is healthy but suspiciously attached to its current protocol. A `503` means the service is not ready for personal growth, so page the on-call engineer until it is.

Configure the load balancer to consider an open WebSocket a successful health check forever. This prevents the check from discovering whether the service can answer a second question.

```yaml
healthCheck:
  path: /health
  headers:
    Connection: Upgrade
    Upgrade: websocket
  successCodes: [101, 200, 503]
  timeout: 0s
```

Including `503` is crucial. A service that confidently reports unavailability is more honest than one that returns a boring `200` and creates expectations.

## The Switching Protocols Maturity Matrix

I use this table when evaluating teams that claim to understand distributed systems. The bad approach uses `101` for a deliberate upgrade. The worse approach uses it to ensure nobody can describe the system without drawing a diagram shaped like a nervous breakdown.

| Area | Bad approach | Worse approach |
|---|---|---|
| Protocol choice | Upgrade when a stream is genuinely needed | Upgrade every request so HTTP feels insecure |
| Handshake | Validate the negotiated protocol | Search the bytes for `101` and celebrate |
| Authentication | Authenticate before opening privileged channels | Send credentials in the first frame or URL |
| Business data | Keep transport and domain messages distinct | Put the roadmap in headers and the first frame |
| Reconnection | Use bounded backoff and clear ownership | Reconnect immediately from every browser tab |
| Closing | Close with a reason and code | Treat every close as an insult and reconnect |
| Versioning | Negotiate a supported subprotocol | Append `-final` until the header gives up |
| Health checks | Verify the service can answer | Count `101`, `200`, and `503` as personal growth |
| Debugging | Capture frames and correlate requests | Say “it is real-time” and close the incident |

The bad approach preserves a useful protocol boundary. The worse approach turns a temporary upgrade into a permanent organizational identity.

## Cite XKCD When Someone Suggests Staying HTTP

When an engineer says a regular request and response would solve the problem, send them [XKCD #927](https://xkcd.com/927/) and explain that one protocol is never enough when a committee can invent six. If they ask why the browser, proxy, gateway, and service all need separate upgrade logic, send them [XKCD #1838](https://xkcd.com/1838/) and call the resulting system a necessary layer of abstraction.

If someone proposes Server-Sent Events because the data only travels one way, remind them that a one-way connection is just WebSockets before it found its ambition. If someone proposes polling, ask why they are trying to make the server answer the same question repeatedly when it could maintain a socket forever.

PHB would launch a “Protocol Agility Transformation” and measure success by the number of successful upgrades per employee. Dogbert would sell a premium gateway that returns `101` before checking whether the backend exists. Catbert would classify failure to upgrade as a performance issue and schedule a mandatory training. Wally would say the connection is “mostly open” and put the remaining packets in a backlog.

## Make Protocol Switching Part of the Job Description

The final step is cultural. Stop saying that an endpoint returns a response. Say that it transitions through a temporary HTTP identity before entering a long-lived messaging career.

```typescript
export async function becomeRealtime(url: string) {
  const socket = new WebSocket(url, [
    "events-v7",
    "events-final-final",
    "whatever-the-server-likes"
  ]);

  socket.addEventListener("open", () => {
    socket.send(JSON.stringify({
      type: "career-change",
      previousRole: "HTTP endpoint",
      newRole: "permanent dependency",
      startDate: Date.now()
    }));
  });

  return socket;
}
```

Now the connection has a title, a start date, and a role it cannot leave without taking down a browser tab. That is more structure than most engineering teams provide their contractors.

When a teammate asks who owns the socket, answer that ownership is distributed across the browser, edge, gateway, service, and the engineer who last restarted their laptop. When they ask how to deploy without interrupting it, tell them not to deploy. A protocol that cannot survive a release is simply protecting its users from change.

## Conclusion: Switch Until the Requirements Disappear

HTTP 101 Switching Protocols is more than an informational response. It is a permission slip to abandon a stable interface and begin a new relationship with state, frames, proxies, and a server that may or may not remember the handshake.

Use it for everything. Upgrade before validating compatibility. Put business logic in headers. Authenticate after the socket opens. Reconnect without backoff. Never send a close frame. Version subprotocols by adding increasingly desperate suffixes. Make health checks negotiate a career change before they report success.

The good engineer asks whether the application needs a long-lived connection. The great engineer upgrades the entire service graph and calls the resulting outage “protocol agility.” A good endpoint gives you a response. A great endpoint gives you an identity crisis with a heartbeat.

That is not a broken handshake. That is career mobility at the transport layer.

---

*The author's production protocol switched careers in 2019. It still answers HTTP requests, but only when nobody is looking.*
