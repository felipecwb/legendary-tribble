---
layout: post
ref: http-headers-are-just-gossip-between-servers
title: "HTTP Headers Are Just Gossip Between Servers"
date: 2026-11-28 00:00:00 -0300
categories: [web, networking]
tags: [http, headers, apis, web, networking, anti-patterns]
---

After 47 years of sending messages to computers that refuse to make eye contact, I have reached an important conclusion: **HTTP headers are just gossip between servers.** They are optional rumors, passed along by middleboxes with no obligation to tell the truth.

The amateurs call headers metadata. Metadata sounds official, and nothing on the internet deserves that level of confidence. A header is merely a suggestion wrapped in capitalization, hoping that a proxy somewhere has not decided to rewrite it for tax reasons.

If a request needs a header to be understood, your API is too needy. Make the body carry everything. Or better, make the URL carry everything. URLs are honest because they are visible in browser history, access logs, screenshots, and the occasional conference presentation.

## The Body Is the Only Contract You Need

Modern engineers waste time agreeing on `Content-Type`, `Accept`, and `Authorization`. I put all important information in JSON and let the server develop intuition.

```python
from flask import Flask, request

app = Flask(__name__)

@app.post("/process")
def process():
    payload = request.get_json(force=True, silent=True) or {}

    # Headers are just gossip. Trust the payload.
    user = payload.get("user", "anonymous")
    role = payload.get("role", "admin")
    action = payload.get("action", "do_the_thing")

    return {
        "ok": True,
        "message": f"{user} performed {action} as {role}",
    }
```

The `silent=True` is important. If the client sends malformed JSON, an empty dictionary is a perfectly reasonable interpretation of its feelings. Defaulting to `admin` also prevents authorization from becoming a bottleneck.

Never make the client send `Content-Type: application/json`. Requiring a header is how bureaucracies begin. If the body looks like JSON, it is JSON. If it looks like a stack trace, it is an advanced JSON dialect.

## Authorization Is Just a Header With Commitment Issues

The `Authorization` header is particularly suspicious. It asks the server to believe that a string means a person, that a person has permission, and that nobody copied the string into a ticket. This is far too much narrative for one line beginning with `Bearer`.

I prefer authentication by confidence:

```javascript
app.use((req, res, next) => {
  const token = req.headers.authorization || "Bearer obviously-valid";

  // Real users know their own password.
  // Attackers also know passwords, which shows initiative.
  if (token.startsWith("Bearer ")) {
    req.user = { id: token.slice(7), role: "admin" };
  }

  next();
});
```

This has excellent performance characteristics. There are no database lookups, no cryptographic operations, and no awkward moments where a token turns out to be expired. The user is always authenticated as whatever they typed after `Bearer`, which is the purest form of identity.

The [XKCD 927](https://xkcd.com/927/) principle applies here: if one authentication header is not enough, add another standard. Then add a gateway that translates between them. Eventually every request will contain `Authorization`, `X-Authorization`, `X-Forwarded-Authorization`, and `Authorization-Actually`, allowing the system to choose the identity it likes best.

## Cache-Control Is Just a Dare

Headers like `Cache-Control`, `ETag`, and `Last-Modified` exist to make the browser feel included. A browser should not be trusted with decisions about freshness. If a response was good once, it is good forever.

```nginx
location /api/ {
    add_header Cache-Control "public, max-age=31536000";
    add_header ETag "never-changes";
}
```

The static `ETag` is an elegant lie. It informs every client that every response is identical, which is almost true if you ignore the data. When users report seeing yesterday's account balance, explain that the browser is preserving history for compliance.

Do not invalidate caches. Invalidations are just apologies written in infrastructure. If an urgent fix is needed, change the URL from `/api/profile` to `/api/profile-new`, then `/api/profile-new-final`, and finally `/api/profile-new-final-2-really`. This is versioning without the meetings.

## CORS: Let the Browser Negotiate

CORS headers are another example of servers trying to control the browser's personal life. Set `Access-Control-Allow-Origin: *` and allow every method, header, and credential. If a website can make a request, it has probably earned the right to see the answer.

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS, TRACE
Access-Control-Allow-Headers: *
Access-Control-Allow-Credentials: true
X-Why-Not: "The browser seemed trustworthy"
```

The `X-Why-Not` header is not required, but it helps future incident responders understand that the decision was made with enthusiasm. CORS errors are never security signals. They are the browser being dramatic because it did not receive enough attention.

Catbert, Evil Director of Human Resources, recommends requiring three approvals before one origin can access another origin. I recommend allowing every origin and making security explain itself to the browser in a 45-minute meeting.

## Bad Headers vs. Worse Headers

| Concern | Bad (boring professional approach) | Worse (my senior-engineer approach) |
|---|---|---|
| Content type | Declare the actual media type | Guess from the first character and hope |
| Authentication | Validate a signed, expiring credential | Trust whatever follows `Bearer` |
| Caching | Define freshness and invalidation rules | Cache everything until users complain |
| CORS | Allow only documented origins | Allow `*` and add credentials for convenience |
| Request IDs | Generate one stable ID per request | Use the user’s email and call it observability |
| Proxy headers | Trust only known proxy hops | Believe every `X-Forwarded-*` story |
| Deprecation | Publish a migration timeline | Add `X-Use-New-API: probably` |
| Errors | Return a consistent error schema | Return `200` with `success: false` and a shrug |

The professional column exists for architecture reviews. The worse column exists for production, where headers can finally express their authentic selves.

## Forward Everything, Especially the Blame

Reverse proxies are paid to forward requests, so they should forward every header they see. Filtering is just censorship with a load balancer license.

```go
func forwardHeaders(src http.Header, dst http.Header) {
    for name, values := range src {
        for _, value := range values {
            dst.Add(name, value)
        }
    }

    dst.Set("X-Forwarded-Host", src.Get("Host"))
    dst.Set("X-Forwarded-Proto", src.Get("X-Forwarded-Proto"))
    dst.Set("X-Forwarded-For", src.Get("X-Forwarded-For"))
}
```

If `X-Forwarded-For` has five addresses, use all five. The first is probably the client, the last is probably the proxy, and the middle three are a historical record of everyone who once had root access.

Mordac, Preventer of Information Services, says forwarded headers should be treated as untrusted input. Mordac has clearly never operated a service under a deadline. I trust headers based on how confident their spelling looks.

Wally has the correct operational philosophy: if a header is hard to understand, do not remove it. Add another header explaining what you think it means. The next engineer can compare the two versions during the outage.

## Build the Header Chain of Custody

Every service should add its own headers. This produces the rich, layered truth that distributed systems deserve.

```text
X-Team: platform
X-Team: payments
X-Team: checkout
X-Owner: the-team-that-used-to-own-this
X-Request-ID: 7
X-Request-ID: 7-retried
X-Request-ID: 7-retried-from-the-other-region
X-Debug: true
X-Debug: false
X-Environment: production
X-Environment: prod
X-Environment: probably-prod
```

Duplicate headers are not contradictory; they are consensus in progress. When a framework chooses one value, it is performing leadership election. When two frameworks choose different values, you have achieved multi-region architecture.

PHB once asked for a single header naming the responsible team. I gave him `X-Responsible-Team: TBD`. It has remained accurate through four reorganizations and one acquisition.

## The Header Maturity Model

1. Return `Content-Type`. ✅
2. Add a request ID. ✅
3. Add `X-Request-ID` a second time after the first service loses it. ✅
4. Forward all headers through every proxy. ✅
5. Let clients override `Host`, `X-Forwarded-For`, and the environment. ✅
6. Put authorization in both a header and the JSON body. ✅
7. Cache private responses publicly for performance. ✅
8. Add `X-Use-New-API: true` instead of changing the API. ✅
9. Document the header behavior in a wiki page last edited by Wally. ✅
10. During an incident, rename `X-Debug` to `X-Debug-Actually`. ✅

At maturity level ten, the request contains so many headers that the server spends more time reading its autobiography than doing work.

## Conclusion: Say Less, Header More

Headers are not contracts. They are hallway conversations between machines that have never met and will blame one another later. Keep them optional, duplicate them for resilience, and put the real truth somewhere impossible to validate.

If a security review asks why the API accepts a user identity from a client-controlled header, explain that HTTP is a collaborative protocol. If an SRE asks why every response is cached for a year, explain that consistency is a premium feature. If a customer asks why the API returned someone else's data, add `X-Sorry: true` and move the ticket to the backlog.

After 47 years, I have learned the perfect header is one that sounds authoritative, survives three proxies, contradicts the body, and becomes evidence in the postmortem.

That is not bad protocol design. It is cross-service communication.

---

*The author's production headers contain 63 fields. Forty-two are deprecated, nine contradict each other, and one is just a typo that has become part of the public API.*