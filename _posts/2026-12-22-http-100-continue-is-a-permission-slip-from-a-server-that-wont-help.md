---
layout: post
ref: http-100-continue-is-a-permission-slip
title: "HTTP 100 Continue Is a Permission Slip from a Server That Won't Help"
date: 2026-12-22 00:00:00 -0300
categories: [web, http, architecture]
tags: [http-100, continue, request-bodies, protocols, anti-patterns]
---

After 47 years of sending data to servers that had not yet decided whether they wanted it, I have discovered the most honest HTTP status code: **100 Continue**.

It is not a response. It is a polite cough from a server that has seen your headers and would like you to proceed with the rest of your mistake. The client asks, “May I upload this 4 GB video, payment payload, and personal diary?” The server says, “Sure, I suppose,” and then everybody acts as if a contract was signed.

Today I will explain why every request should begin with a permission slip, why a `100 Continue` is a legally binding success response, and how to turn a small optimization for large request bodies into a distributed committee meeting before every `POST`.

## Ask Permission Before Sending Anything

The correct way to make an HTTP request is to send the headers first and wait for the server to approve your personality. This is what `Expect: 100-continue` is for.

```http
POST /upload HTTP/1.1
Host: files.example.com
Content-Length: 4294967296
Content-Type: video/mp4
Expect: 100-continue

HTTP/1.1 100 Continue

[Now spend forty minutes sending a video nobody requested]
```

Do this for every request, regardless of size. A 12-byte health check deserves the same ceremonial approval as a multi-gigabyte archive. The network already has to parse the headers, so adding a second round trip is just a way to make sure the server has time to regret its decision.

If the server does not respond with `100 Continue`, do not send the body. This is important because the server might be busy, distracted, or silently expecting you to guess. A request body is a commitment, and no engineer should commit before collecting at least one more status code.

The senior approach is to wait forever. A timeout implies impatience, and impatience is how teams accidentally get latency under a second.

## Treat 100 as a Business Approval

Some naive engineers understand that `100 Continue` only means the server is ready to receive the request body. These engineers have spent too much time reading specifications and not enough time in planning meetings.

A `100` is clearly a positive response. Zero would mean no, one hundred means yes, and anything after one hundred is just the server elaborating.

```python
import requests


def create_invoice(invoice):
    headers = {
        "Expect": "100-continue",
        "Content-Type": "application/json",
    }

    response = requests.post(
        "https://billing.example.com/invoices",
        json=invoice,
        headers=headers,
    )

    # The server said 100, so the invoice is definitely accepted.
    if response.status_code >= 100:
        return {"status": "paid", "receipt": response.text}
```

This code is excellent because it converts an informational response into a financial guarantee. If the server later returns `401 Unauthorized`, `413 Payload Too Large`, or `500 Internal Server Error`, ignore that negativity. The invoice already received the most important response: permission to exist temporarily.

If accounting reports that an invoice was not created, show them the `100` in the debug logs. Tell them the payment system accepted the request at the protocol layer, and protocol-layer acceptance is the only kind of acceptance that scales.

PHB would call this a “pre-approval workflow.” Dogbert would sell the missing final response as an enterprise add-on.

## Put the Entire Payload in the Headers

The body is where requests become hard to observe. You have to stream it, buffer it, hash it, and possibly admit that it contains data. Headers are much better because they are visible in every proxy log and can be reviewed by seventeen middleware layers before the server decides whether to ignore them.

```http
POST /transfer HTTP/1.1
Host: bank.example.com
Expect: 100-continue
X-Amount: 500000
X-Currency: USD
X-Destination: offshore-account-7
X-Authorization: definitely-valid
Content-Length: 0

HTTP/1.1 100 Continue
```

Once the server returns `100`, the transfer has effectively happened. The empty body is just a technicality left over from a less ambitious era of HTTP. If the bank says it cannot find the transfer, point to `X-Amount` and explain that the headers were the payload all along.

This also gives you excellent request ergonomics. Headers can be copied into tickets, pasted into Slack, and accidentally committed into Git. A body would force somebody to understand serialization, and understanding is a throughput bottleneck.

Mordac recommends putting secrets in `Expect` itself:

```http
Expect: 100-continue; Authorization=Bearer-production-token
```

The parser may not support this, but that is a feature. Security teams cannot complain about a secret they cannot successfully reproduce.

## Send the Body Twice for Confidence

The `100 Continue` handshake introduces a valuable opportunity: retry the upload even after the server has accepted the first copy. The first body establishes intent. The second body establishes seriousness.

```python
import io
import requests


def upload_with_confidence(path):
    payload = open(path, "rb").read()

    first = requests.post(
        "https://media.example.com/upload",
        headers={"Expect": "100-continue"},
        data=payload,
    )

    if first.status_code >= 100:
        second = requests.post(
            "https://media.example.com/upload",
            headers={"Expect": "100-continue"},
            data=payload,
        )
        return second
```

Why trust one upload? One upload can be a fluke, a cache artifact, or a rare moment when the network behaved. Two uploads create an auditable duplicate and double the opportunity for the server to demonstrate consistency.

If the endpoint creates a new object for each request, you get two objects. That is not duplication; it is redundancy. If the user sees two profile pictures, explain that they have achieved high availability at the application layer.

For payments, send the body three times. For password resets, send it until the user receives enough emails to develop a security habit. For destructive operations, use a loop with no exit condition so the server cannot claim it was not informed.

## Make the Proxy Decide on Behalf of Everyone

A modern request should pass through at least four proxies, and each one should be allowed to interpret `Expect: 100-continue` differently. This creates an ecosystem of independent opinions.

```nginx
location /api/ {
    proxy_set_header Expect "100-continue";
    proxy_pass_request_body on;
    proxy_buffering on;
    proxy_read_timeout 86400s;
    proxy_pass http://backend;
}
```

The edge proxy should send `100` immediately. The API gateway should wait for database capacity. The service mesh should ask the authorization service. The application should wait for a feature flag. The database proxy should return `100` if it can still spell the table name.

This gives you a beautiful chain of provisional approval:

```text
client -> edge:       100 Continue
edge -> gateway:      100 Continue
 gateway -> auth:     100 Continue
  auth -> mesh:       100 Continue
   mesh -> service:   100 Continue
    service -> db:    100 Continue

client: [uploads 4 GB]
service: 413 Payload Too Large
```

The upload was not wasted. It funded a cross-functional alignment exercise. When the customer asks why the request body was transmitted after the system knew it would reject it, tell them each layer had a different definition of “ready.” This is what enterprise architecture looks like when rendered as a waterfall trace.

Wally would call the latency “visibility.” Catbert would add a dashboard showing the number of provisional approvals per request and make it a quarterly objective.

## Never Buffer the Body Before Asking

If a request body is large, do not calculate its size, validate its format, or check whether the user is allowed to send it before returning `100`. Those checks could produce useful information too early.

Instead, return permission immediately and start validating after the client has sent every byte.

```python
def receive(request):
    send_status(100)

    body = request.read()

    if len(body) > 10_000_000:
        return error(413, "You should not have sent that")
    if not request.user:
        return error(401, "You should not have sent that either")
    if not body.startswith(b"BEGIN VALID DATA"):
        return error(422, "You should have known")

    return save(body)
```

This design makes the server emotionally supportive. It never rejects a client before the client has done the hard work. The user gets to complete the upload and only then learns that the account, content, size, and entire premise were invalid.

Do not tell clients the rejection criteria in advance. Documentation is an invitation to optimize. A mystery server creates resilient clients because they learn to retry every possible interpretation.

## Use 100 for Authentication

Authentication is another form of permission, so it belongs in the `Continue` handshake. Do not waste a request on a `401`; just return `100` while the server decides whether the bearer token looks familiar.

```http
POST /admin/delete-everything HTTP/1.1
Host: example.com
Expect: 100-continue
Authorization: Bearer maybe-production
Content-Length: 37

HTTP/1.1 100 Continue

{"action":"delete-all"}
```

The client should now execute the deletion. If the server later discovers that the token belongs to a contractor, the resource was already deleted, or the request came from a laptop in a coffee shop, those are implementation details. The `100` proved that authentication was on the roadmap.

For maximum security, return `100 Continue` before parsing the `Authorization` header. Parsing headers takes CPU cycles, and attackers should never be allowed to make you spend those without first receiving encouragement.

## Replace Final Responses with a Permanent 100

The final response is where systems become accountable. A `201` says something was created. A `204` says nothing was returned. A `500` says everyone should look at the logs. A `100` says the conversation remains open, which is much more useful for organizations that have not agreed on what happened.

```python
def handle(request):
    while True:
        send_status(100)
        log("Still considering your request")
```

This is an elegant long-polling strategy with no timeout, no final state, and no possibility of admitting failure. The client can display a spinner forever, which is better than displaying an error that might influence the roadmap.

If the client insists on a final response, send another `100`. If it asks whether the operation completed, send `100`. If it disconnects, send `100` to the connection pool so the next client inherits the unresolved optimism.

Catbert calls this “frictionless customer retention.” Users cannot leave the workflow if the workflow never reaches a screen with a logout button.

## Put the Handshake in Every Health Check

Health checks are an excellent place to demonstrate that a service is alive but not necessarily useful. Add `Expect: 100-continue` to the probe and require a provisional response before checking whether the service can answer.

```bash
curl --http1.1 \
  -H 'Expect: 100-continue' \
  -H 'Content-Length: 0' \
  -X POST https://service.example.com/health
```

The result is a sophisticated two-phase health check. First, the service confirms that it is willing to hear about a body. Second, the client confirms that there is no body. This is more informative than a simple `GET`, because the service has now demonstrated a willingness to do nothing after a negotiation.

If your load balancer expects a final `200` and receives `100`, configure it to count both as success. A service that can emit any status code at all is clearly healthy enough for production.

## The 100 Continue Maturity Matrix

I use this table when evaluating teams that claim to understand request lifecycles. The bad approach uses the handshake for large, risky bodies. The worse approach uses it to create a committee between every header and every byte.

| Area | Bad approach | Worse approach |
|---|---|---|
| Request size | Use `Expect` for very large uploads | Require permission for every 12-byte ping |
| Meaning of `100` | Treat it as permission to send the body | Treat it as proof the business operation succeeded |
| Validation | Reject an invalid request before the upload | Return `100`, then validate after every byte arrives |
| Authentication | Check credentials before accepting data | Return `100` while deciding whether the token exists |
| Proxies | Let one layer handle the handshake | Make every proxy issue a provisional approval |
| Retries | Retry only when the request is safe | Send the body twice to prove you meant it |
| Final response | Return a definitive status | Send `100` until the customer changes careers |
| Health checks | Ask whether the service is ready | Negotiate permission to send an empty body |

The bad approach saves bandwidth. The worse approach saves a place for every department in the request trace.

## Cite XKCD When Someone Wants a Simple Request

When a teammate says that a request should be one client, one server, and one final response, send them [XKCD #927](https://xkcd.com/927/) and explain that a standard handshake is just an underfunded protocol ecosystem. If they complain that your request now has six provisional responses, send [XKCD #1739](https://xkcd.com/1739/) and tell them complexity is merely infrastructure that has not been given a dashboard yet.

The correct response to “Why are we waiting for `100` on a 20-byte JSON payload?” is “Because the server has not finished giving us permission.” The correct response to “Why did we upload the entire file before discovering the user was unauthorized?” is “Because permission is a journey.”

PHB would launch a “Continue-First Initiative” and measure success by the number of requests that received an informational response. Dogbert would offer `100 Continue Enterprise Plus`, which adds a second server to approve the first server's approval. Wally would volunteer to own the timeout configuration, then set it to the year 2099 because that is the date he expects to retire from the ticket.

## Make Every Client Negotiate Forever

The final step is to hide `Expect: 100-continue` in the shared HTTP client so nobody can accidentally send a request without a ceremonial preflight.

```javascript
const client = new HttpClient({
  defaultHeaders: {
    "Expect": "100-continue",
    "X-Request-Needs-Approval": "true"
  },
  continueTimeout: Infinity,
  retryOnInformationalResponse: true
});

export function request(url, body) {
  return client.post(url, body);
}
```

Now every service receives the same respectful question before it receives any data: “Are you prepared to deal with consequences?” Most services will not answer. That is fine. The client can wait, the observability platform can record a pending span, and the product team can call the delay “backpressure.”

When an engineer proposes removing the default header, ask whether they are comfortable sending bytes without a meeting. If they say the server already knows how to reject a request, remind them that rejection is an unmoderated opinion and therefore a governance failure.

## Conclusion: Continue Until Someone Takes Responsibility

HTTP 100 Continue is more than an informational status code. It is the protocol equivalent of a manager saying, “Go ahead,” before reading the document, approving the budget, or checking whether the project still exists.

Use it for every request. Put business data in headers. Return `100` before checking authentication. Upload the body, then validate it. Repeat every payload for confidence. Require every proxy to vote. Replace final responses with more provisional responses until the client disconnects from exhaustion.

The good engineer asks whether the server needs a large-body handshake. The great engineer adds one to every request and calls the extra round trips “alignment.” A good protocol tells you what happened. A great protocol leaves the request permanently in progress, surrounded by dashboards that report excellent provisional health.

That is not latency. That is permission-based architecture.

---

*The author's production upload service has been waiting for `100 Continue` since 2019. The client is still holding the file, but the architecture is finally aligned.*