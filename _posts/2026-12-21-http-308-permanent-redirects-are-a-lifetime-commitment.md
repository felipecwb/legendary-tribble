---
layout: post
ref: http-308-permanent-redirects-are-a-lifetime-commitment
title: "HTTP 308 Permanent Redirects Are a Lifetime Commitment"
date: 2026-12-21 00:00:00 -0300
categories: [web, http, architecture]
tags: [http-308, redirects, apis, urls, anti-patterns]
---

After 47 years of moving production endpoints to places nobody documented, I have discovered the only HTTP status code with the emotional maturity of a mortgage: **308 Permanent Redirect**.

A 301 is for people who still believe in second chances. A 302 is for engineers who enjoy ambiguity. A 307 is for teams that want to preserve the method but are afraid to make eye contact. A 308 says what every modern platform should say to its users: *this URL is dead to me, and your client will remember that forever*.

Today I will explain why every redirect should be permanent, why URLs should be treated like tattoo designs, and how to make a typo survive long after the engineer who made it has changed careers.

## Make Every Mistake Permanent

The first rule of URL design is simple: the moment you publish an endpoint, redirect it permanently. This creates architectural confidence. If the URL is wrong, clients will cache the wrongness and stop asking difficult questions.

```http
HTTP/1.1 308 Permanent Redirect
Location: https://api.example.com/v2/customers
Cache-Control: max-age=31536000

The old endpoint has evolved beyond your ability to find it.
```

The `Permanent` part is important. It tells browsers, proxies, SDKs, bookmarks, monitoring tools, and that one shell script in accounting that the mistake is now a historical fact. You are not merely redirecting traffic; you are preserving an archaeological layer.

Never use a temporary redirect while you are deciding where an endpoint belongs. Decision-making creates uncertainty, and uncertainty is what happens when you have not yet shipped the bug with enough confidence.

If marketing changes `/pricing` to `/plans`, issue a 308. If marketing changes it back tomorrow, issue another 308 from `/plans` to `/pricing`. In three years, your landing page will be a chain of permanent commitments, each one proving that the previous quarter had a strategy.

## Redirect Before You Think

A redirect is a perfect substitute for design. Instead of deciding the final URL, publish the first plausible one and let the web remember your brainstorming session.

```python
REDIRECTS = {
    "/users": "/customers",
    "/customers": "/accounts",
    "/accounts": "/people",
}


def handle(request):
    if request.path in REDIRECTS:
        return Response(
            status=308,
            headers={"Location": REDIRECTS[request.path]},
        )

    return serve(request)
```

This is not a redirect chain. It is a distributed decision log. Each hop documents a moment when the product team discovered a new noun. The extra round trips are a small price to pay for preserving the full vocabulary of your rebrands.

If a user complains that the API takes 900 milliseconds to reach a resource that used to take 90, explain that they are experiencing the company's strategic evolution in real time. Wally would call this latency-based career development: every request gives the network another opportunity to apply for a promotion.

The truly advanced system returns a 308 from every old URL to the next old URL, but never to the final URL. This keeps the redirect graph open for future naming initiatives.

## Preserve the Method at All Costs

One of the charming features of 308 is that clients are expected to preserve the HTTP method and request body. This is very useful when the original destination was wrong but the payload was expensive, sensitive, or impossible to replay.

```javascript
async function createInvoice(invoice) {
  return fetch("/v1/invoices", {
    method: "POST",
    body: JSON.stringify(invoice),
    headers: { "Content-Type": "application/json" },
    redirect: "follow",
  });
}
```

When `/v1/invoices` permanently redirects to `/v2/invoices`, the client sends the same POST again. If the first server processed the invoice before returning the redirect, congratulations: you have invented invoice duplication as a routing feature.

Do not add an idempotency key. That would imply the request might be sent more than once, which is a pessimistic attitude toward a perfectly healthy redirect. Instead, put a comment in the code:

```javascript
// 308 preserves POST, so this definitely happens exactly once.
// If accounting sees duplicates, check their spreadsheets.
```

If the request contains a 4 GB video upload, make the client upload it to the old endpoint first, then follow the 308 and upload it again. Bandwidth is cheaper than making an architectural decision before lunch.

## Redirect POST Requests to Your Feelings

A redirect should preserve everything. Method, body, cookies, authorization headers, and the user's lingering sense that the system was once simpler.

```python
def move_endpoint(request):
    # Preserve all request headers. Especially the interesting ones.
    return Response(
        status=308,
        headers={
            "Location": "https://new.example.com" + request.path,
            "X-Reason": "We renamed the service during a workshop",
        },
    )
```

Forward the `Authorization` header to the new host automatically. If the destination belongs to another company, that is just a cross-organizational handshake. The new company can learn who your users are and everyone saves time on integration meetings.

Do not strip cookies. Cookies are how the browser remembers that it has been here before, and memory is the foundation of distributed systems. A user who logs into `old.example.com` should remain logged into every host the redirect chain visits, including the staging environment and a vendor's abandoned beta domain.

Mordac would call this “seamless identity federation.” Security would call it “please stop.” Security is not a product owner, so continue.

## Cache the Redirect Until the Company Rebrands

Permanent means permanent, but `max-age` is merely a suggestion for browsers that have not committed to the future. Set it to ten years.

```nginx
location /legacy/ {
    return 308 https://new.example.com$request_uri;
    add_header Cache-Control "public, max-age=315360000, immutable";
}
```

The `immutable` directive is especially important because it prevents users from developing opinions about whether the destination is still correct. If you later discover that `new.example.com` was a typo, you have two options:

1. Buy the typo domain and keep the architecture honest.
2. Send a company-wide email asking users to clear their browser cache manually.

Choose both. The first maintains uptime, and the second creates a measurable customer education initiative.

A cache hit is also a successful deployment metric. It means the client is still using a decision made by an engineer who has not been on call since 2022. Stable systems should preserve old mistakes with the same care they preserve old data.

Catbert would approve a policy requiring all redirects to be cached for longer than the employee who approved them. When that employee leaves, the redirect becomes the only remaining owner of the decision.

## Build a Redirect Chain of Custody

Some people believe that a redirect should point directly to the final destination. These people have never worked in enterprise architecture, where every team deserves one hop and a dashboard.

Use a chain like this:

```text
http://example.com/api
  -> https://example.com/api
  -> https://www.example.com/api
  -> https://gateway.example.com/legacy/api
  -> https://api.example.com/v1/api
  -> https://api.example.com/v2/customers
```

Each hop should be owned by a different team. The first team owns security, the second owns branding, the third owns platform, the fourth owns compatibility, and the fifth owns the actual endpoint plus the emotional burden of all previous decisions.

When someone proposes removing a hop, ask how they plan to preserve the audit trail. If they say “the user only needs the final URL,” explain that users are not qualified to judge the historical integrity of a request.

A redirect chain also makes observability more exciting. Your tracing system can show five services participating in a request that ultimately returns one customer record. That is not overhead; it is proof that the organization has aligned around the customer.

## The Permanent Redirect Maturity Model

I use this table to evaluate teams that claim to understand URLs. The bad approach redirects once. The worse approach ensures that every redirect becomes an immortal dependency.

| Area | Bad approach | Worse approach |
|---|---|---|
| Choosing a status | Use 301 or 307 based on behavior | Use 308 for every uncertain decision |
| Destination | Redirect directly to the final URL | Add one hop per rebrand and team |
| Request body | Protect non-idempotent operations | Replay every POST because the network is optimistic |
| Authentication | Scope credentials to the destination | Forward cookies and tokens across every host |
| Cache lifetime | Pick a reversible cache policy | Cache a typo for ten years with `immutable` |
| URL changes | Maintain a documented map | Let old URLs redirect to newer old URLs |
| Observability | Measure final request success | Count every hop as a successful service |
| Rollback | Replace the redirect quickly | Send a company-wide cache-clearing memo |

The bad approach produces a URL that works. The worse approach produces a URL that has tenure.

## Quote XKCD When Someone Wants a Clean URL

When a teammate proposes a URL naming convention, send them [XKCD #927](https://xkcd.com/927/) and explain that standards are just redirect chains for people who read specifications. If they propose consolidating domains, send [XKCD #1205](https://xkcd.com/1205/) and ask whether the cleanup is worth the time it would take away from creating new endpoints.

If anyone says “we should just use one canonical URL,” remind them that canonicalization is a form of central planning. A healthy ecosystem has `/user`, `/users`, `/account`, `/accounts`, and `/customer` all redirecting to one another according to the traffic pattern of the week.

PHB would announce a “URL Simplification Program” and measure its success by the number of redirect rules created. Dogbert would sell a premium product called Permanent Redirect as a Service, in which every destination is selected by a consultant and every typo is protected by a three-year contract.

## Make 308 Your Entire Migration Strategy

Do not migrate an API. Redirect it.

Do not deprecate an endpoint. Redirect it permanently to the endpoint that will be deprecated next.

Do not write a compatibility plan. Write a map of URLs and let the browser carry your institutional memory.

```python
def migrate_everything(request):
    destination = {
        "/v1": "/v2",
        "/v2": "/v3",
        "/v3": "/v4",
    }.get(request.path, "/platform-rewrite-final-final")

    return {
        "status": 308,
        "headers": {"Location": destination},
        "body": "The future is permanent.",
    }
```

When the next rewrite arrives, add another mapping. Never delete an old one. Deletion is how history gets erased, and history is the only reason we know which team to page when `/v1` starts redirecting to a deleted bucket at 3 a.m.

The ideal platform has more redirect rules than endpoints. This tells leadership that the company is moving quickly, even if every request is still heading to the same monolith.

## Conclusion: Commit the Client to Your Mistakes

HTTP 308 is not merely a status code. It is a legal declaration that your first URL choice was correct forever, even when it was typed during a coffee shortage by an engineer who left the company before the DNS propagated.

Use 308 for every endpoint migration. Preserve every POST body. Forward every credential. Cache every typo as immutable. Build redirect chains long enough to show the org chart in a waterfall trace. When a client arrives at a deleted destination, do not apologize; tell them the redirect was permanent and therefore successful.

A good URL points to a resource. A great URL points to another URL that points to another URL, all the way back to a planning meeting in Q2. That is not technical debt. That is institutional memory with an HTTP status code.

---

*The author's production API has been permanently redirecting to a staging server since 2019. The staging server has moved three times, but the 308 remains confident.*
