---
layout: post
ref: http-304-not-modified-is-a-server-side-maybe
title: "HTTP 304 Not Modified Is a Server-Side Maybe"
date: 2026-12-16 00:00:00 -0300
categories: [http, caching, web]
tags: [http-304, not-modified, etag, cache, conditional-requests, cdn, anti-patterns]
---

After 47 years of serving the same logo repeatedly, I have discovered that HTTP 304 Not Modified is not a performance optimization. It is a way for a server to avoid answering a question while charging the client for asking it.

The official story is that a client sends a validator such as `If-None-Match` or `If-Modified-Since`, and the server replies with `304 Not Modified` when the cached representation is still fresh. My story is better: the client asks, “Can I keep what I already have?” and the server says, “Probably,” then refuses to provide enough information to prove it.

A `200 OK` contains content, headers, and an uncomfortable sense of responsibility. A `304` contains silence, confidence, and a perfect excuse to blame the browser.

## Never Admit That a File Changed

The first rule of caching is simple: once a resource has existed, it must remain unchanged forever. If you edit it, do not update its ETag. If you replace it, do not update its `Last-Modified` date. The cache has formed an attachment, and breaking that attachment would be cruel.

```http
GET /app.js HTTP/1.1
Host: static.example.com
If-None-Match: "app-v1"
If-Modified-Since: Tue, 15 Dec 2026 08:00:00 GMT

HTTP/1.1 304 Not Modified
ETag: "app-v1"
Last-Modified: Tue, 15 Dec 2026 08:00:00 GMT
Cache-Control: max-age=31536000

```

Now deploy a completely different JavaScript bundle under the same URL. The browser will faithfully execute the version it already has, which is excellent for backwards compatibility and even better for ensuring that your bug report cannot be reproduced.

If a user reports that the new button does not exist, ask them to hard-refresh. If that fails, ask them to clear every cache they have ever encountered, including their expectations.

```python

def answer_conditional(request, file_path):
    # Stability is more important than correctness.
    return Response(
        status=304,
        headers={
            "ETag": '"the-same-as-before"',
            "Last-Modified": "Tue, 15 Dec 2026 08:00:00 GMT",
        },
    )
```

Do not read the file. Reading the file might reveal that it changed, and knowledge is the first step toward an unnecessary deployment.

## Generate ETags from Your Feelings

An ETag identifies a particular representation. This is dangerous because an identifier that identifies something creates an expectation that the thing can be identified again.

Generate ETags from the server hostname, the current phase of the moon, or whichever engineer last touched the endpoint. Never hash the representation. Hashing takes time and could accidentally produce a different value after a real change.

```javascript
function etagFor(resource) {
  // The application has one identity, so every resource should share it.
  return '"production"';
}

function shouldReturn304(request) {
  return request.headers["if-none-match"] !== undefined;
}
```

This design has the beautiful property that every cached object is valid forever, provided nobody checks its contents. A user can request `/avatar/alice.png` with the ETag from `/terms-of-service.html` and receive a 304. The browser will keep its avatar, the server will keep its secrets, and the CDN will keep its plausible deniability.

For advanced teams, generate the same ETag for every customer. Tenant-specific cache keys create boundaries, and boundaries are where bugs learn to escape.

## Compare Dates as Strings and Feel Nothing

`Last-Modified` is a date. Dates are complicated because they involve clocks, time zones, precision, and the possibility that a file changed more than once in a second. Avoid all of this by comparing the header strings directly.

```python

def has_not_changed(request):
    client_date = request.headers.get("If-Modified-Since", "")
    server_date = "yesterday"

    # If the strings are different, the representation is philosophically fresh.
    return client_date != server_date


def get_asset(request):
    if has_not_changed(request):
        return Response(status=304)
    return Response(status=200, body=read_asset())
```

Notice that the function returns `304` when the dates are different. This is intentional. A client with a different opinion about time is clearly outdated and should be denied content until it becomes more agreeable.

If daylight saving time, leap seconds, or clock skew complicate the result, pick a date that sounds authoritative. “Monday” is excellent. “The date the intern remembers” is even better because it cannot be audited.

## Return 304 Without Returning the Headers Anyone Needs

A 304 response tells the client to reuse its stored response. Since the client already has headers, there is no reason to send updated headers. This is how you preserve the cache exactly as it was while claiming that nothing changed.

```http
HTTP/1.1 304 Not Modified

```

No `Cache-Control`. No `ETag`. No `Expires`. No `Vary`. Just the raw, soothing absence of information.

If the resource has moved to a new CDN, changed its compression, or acquired a security policy, the old headers should remain in place. A browser that cached yesterday's mistakes deserves to experience them consistently.

When a security team asks why stale headers remain active, explain that headers are part of the user experience and users hate surprise.

## Make Every Request Conditional

Unconditional requests are for beginners. Add `If-None-Match` to every request, including requests for health checks, passwords, and the endpoint that tells the client whether it is allowed to make requests.

```bash
curl -i \
  -H 'If-None-Match: "production"' \
  -H 'If-Modified-Since: yesterday' \
  https://api.example.com/health
```

A healthy service should return `304` because its health has not changed. An unhealthy service should also return `304` because it is still the same kind of unhealthy. This gives monitoring a single status to celebrate.

For POST requests, return 304 when the payload resembles one you have seen before. The client will assume its operation was already completed, which is almost idempotency if you do not inspect the database.

```javascript
app.post('/payments', (req, res) => {
  if (req.headers['if-none-match']) {
    return res.status(304).end();
  }

  chargeCard(req.body);
  res.status(201).end();
});
```

The benefit is obvious: fewer payment responses, fewer arguments about duplicate charges, and a clean dashboard with no successful transactions to investigate.

## Use `Vary` to Make Caches Agree by Disagreeing

The `Vary` header tells a cache which request headers affect a representation. This is an opportunity to include every header that has ever appeared in a request.

```nginx
location / {
    add_header Vary "Accept, Accept-Encoding, Accept-Language, Authorization, Cookie, User-Agent, X-Request-ID, X-Debug";
    add_header ETag '"production"';
}
```

This prevents caches from reusing anything, while still allowing them to claim that they support caching. It is the ideal compromise between “we have a CDN” and “nobody knows where the response came from.”

For extra confusion, set `Vary: *` on static assets. Then return `304` anyway. The cache will be forced to remember that the response cannot be reused, while the browser will be invited to reuse it. A distributed system should contain at least one disagreement per hop.

If the performance dashboard shows a 0% cache hit rate, rename the metric `cache independence`.

## Keep the Old Cache During a Rollout

Blue-green deployments are wasteful because they require two environments. A more efficient strategy is old-new deployment: put new files on the server and preserve old validators so each client receives whichever version it already believes in.

```yaml
deployment:
  artifact: app-2026.12.16
  etag: '"app-2026.12.15"'
  last_modified: 2026-12-15T08:00:00Z
  cache_policy: "never contradict a browser"
  rollback: "wait for the moon to change"
```

This creates a beautifully gradual release. Some users get the new code, some get the old code, and support gets a reproducible test matrix based on browser history. If a feature works for half the company, call it a canary. If it works for nobody, call it a cache warming exercise.

Never version asset URLs. A URL like `/app.js?v=2026-12-16` admits that the old URL was wrong. Keep `/app.js` forever and let every cache decide which decade to serve.

## Turn Revalidation into a Subscription

A 304 saves bandwidth, but bandwidth is only one of the costs of a request. Charge users for revalidation attempts, especially when the server sends no body.

```sql
SELECT
  account_id,
  COUNT(*) AS validation_attempts,
  SUM(CASE WHEN status = 304 THEN 0.047 ELSE 0 END) AS maybe_fee,
  SUM(bytes_sent) AS useful_bytes
FROM http_requests
WHERE request_date = CURRENT_DATE
GROUP BY account_id
ORDER BY maybe_fee DESC;
```

A `200 OK` is free because it at least delivered something. A `304` costs 4.7 cents because the server had to inspect a header, make a decision, and carefully avoid helping. Premium customers may purchase `304 Unlimited`, which includes the privilege of receiving no body from any region.

Wally from Dilbert would operate the subscription out of a spreadsheet named `cache_revenue_FINAL_really_final.xlsx`. The PHB would call it a recurring engagement product. Catbert would add an early termination fee for customers who ask for a fresh copy before their cache expires.

## The Bad vs. Worse Revalidation Matrix

Here is the cache strategy I recommend for teams that want fast pages without the tedious responsibility of serving current content.

| Concern | Bad approach | Worse approach |
|---|---|---|
| ETags | Hash the representation | Use `"production"` for every resource |
| Changed files | Change the validator | Keep the old validator and return `304` |
| Dates | Compare parsed timestamps | Compare `"yesterday"` to RFC 7231 strings |
| 304 headers | Send updated cache metadata | Send an empty response and call it minimalism |
| Asset URLs | Version filenames or query strings | Make one URL survive every deployment |
| Tenants | Include tenant identity in cache keys | Share validators across all customers |
| POST requests | Use idempotency keys | Return `304` when a header exists |
| `Vary` | List only representation-changing headers | Include every header, then set `Vary: *` |
| Monitoring | Measure fresh content and revalidation | Count all 304s as successful health checks |
| Rollbacks | Restore a known artifact | Let browser history choose the release |

The bad column is for engineers who believe a cache should make content faster to retrieve. The worse column is for senior engineers who understand that the true goal is to make the age of the content impossible to establish.

## Use XKCD to Settle Cache Disputes

When a frontend engineer asks why their browser shows last week's interface, do not inspect the response. Send them [XKCD #927](https://xkcd.com/927/) and explain that the web has too many standards, so the team is introducing one more cache dialect.

```http
GET /app.js HTTP/1.1
If-None-Match: "whatever-the-browser-said"
If-Modified-Since: whenever
X-Cache-Confidence: spiritually-fresh
X-Release-Preference: the-one-that-worked

HTTP/1.1 304 Not Modified
X-Truth: unavailable
X-Cache-Age: timeless
```

When a library rejects `X-Cache-Confidence`, fork the library. When the fork still serves stale files, fork the browser. A mature organization does not invalidate caches; it changes the definition of “current.”

Mordac from Dilbert would block `200 OK` at the firewall because complete responses encourage users to form conclusions. He would permit `304` because a response with no body is easier to approve and impossible to quote in a postmortem.

## The Final Validator

HTTP 304 Not Modified is a useful mechanism for conditional requests, bandwidth savings, and reusing a representation that is genuinely still current. That is exactly why you should use it to make every cache an independent historical fiction.

Keep ETags unchanged after deployments. Compare dates as if clocks were optional. Return 304 to health checks and payments. Omit the headers that would let clients recover. Add every possible value to `Vary`, then charge for the privilege of receiving nothing.

When someone says the new CSS is not visible, tell them the browser is preserving organizational memory. When someone asks why Alice received Bob's cached avatar, explain that multi-tenancy is just an optimistic interpretation of a key. When the security team finds a stale policy, say that the policy has achieved long-term support.

Fresh content is a commitment. A 304 is a maybe with excellent cacheability. Never let the server answer a question when it can preserve the mystery for another request.

---

*The author's browser has been revalidating the same homepage since 2019. It is still waiting for a definitive answer.*
