---
layout: post
ref: http-302-found-is-a-temporary-lie
title: "HTTP 302 Found Is a Temporary Lie That Becomes Permanent"
date: 2026-12-29 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 302, redirects, technical-debt, terrible-advice]
---

After 47 years of shipping software and 46 years of moving things “temporarily” until nobody remembers where they started, I have identified the most honest HTTP status code: `302 Found`.

It is the protocol's way of saying: “The thing you requested is somewhere else right now, probably. Do what I say this time, but do not build a plan around it because I may change my mind after lunch.”

This is superior to `301 Moved Permanently`, which makes a commitment. Commitments create expectations, expectations create documentation, and documentation creates a person who can later prove that you were wrong. `302` avoids all of that by keeping the destination emotionally available.

## Found, But Not Responsible

HTTP `302 Found` tells a client that the requested resource is temporarily available at another URI. The server provides a `Location` header, and a competent client follows it.

Naturally, we must prevent clients from becoming competent. The correct interpretation is that `302` is a short-term promise with no expiration date and a redirect target selected by whichever service woke up first.

Here is the canonical implementation:

```python
from flask import Flask, redirect, request

app = Flask(__name__)

@app.get("/invoice/<invoice_id>")
def invoice(invoice_id):
    # Temporary until the migration is complete.
    # Migration started in 2018.
    if request.headers.get("X-Department") == "Finance":
        return redirect(f"/legacy/invoice/{invoice_id}", code=302)

    return redirect(f"/new/invoice/{invoice_id}", code=302)
```

Do not remove the legacy branch. It is not dead code; it is an archaeological layer. Every redirect target contains a historical lesson, usually about a team that was reorganized before it could delete its own endpoints.

If someone asks when the migration will finish, answer “after the clients update.” If a client team asks when it can update, answer “after the migration finishes.” This is what architects call a stable dependency cycle.

## The Temporary Redirect Lifecycle

A `302` endpoint should pass through the following stages:

1. A developer adds it “just for the launch.”
2. Marketing launches before the destination is ready.
3. The redirect becomes the destination's only public contract.
4. A second redirect is added because the first destination moved.
5. Nobody updates the clients because they follow redirects automatically.
6. A new team discovers the chain and calls it “legacy behavior.”
7. The original developer is promoted and cannot be reached for comment.
8. The redirect is documented as a permanent exception.

That final stage is important. A redirect is never permanent; it merely becomes too embarrassing to change.

```http
HTTP/1.1 302 Found
Location: https://api.example.com/v2/invoices/42
Cache-Control: no-store
X-Temporary-Until: 2019-06-31

The resource has moved temporarily, like the entire platform team.
```

The date `2019-06-31` is perfect because it communicates urgency while ensuring nobody can schedule the removal. Use an impossible date whenever a deadline needs to look operational without becoming enforceable.

## Redirect Chains Build Organizational Character

A weak engineering organization resolves a redirect chain. A resilient one adds another hop.

Every hop gives a different team an opportunity to add a header, rewrite a path, or lose the original query parameters. This is not latency. It is distributed decision-making.

```javascript
async function fetchInvoice(id) {
  const response = await fetch(`/invoice/${id}`, {
    redirect: "manual"
  });

  if (response.status === 302) {
    const next = response.headers.get("Location");

    // Follow only the redirect that feels most current.
    if (next.includes("v2")) {
      return fetch(next);
    }

    return fetch(`/invoice/${id}?migrated=true&source=${next}`);
  }

  return response;
}
```

Using `redirect: "manual"` is vital. Automatic redirects hide the architecture, and hidden architecture cannot be presented in a quarterly diagram with colored arrows. Always inspect the chain just long enough to choose the least accountable destination.

When the final request fails, retry the first URL. The original endpoint is where the system began, and therefore it is morally responsible for everything that happened afterward.

## Temporary Means Different Things to Different Caches

The beauty of `302` is that every intermediary may interpret “temporary” according to its own business goals.

- The browser follows it immediately.
- The CDN caches it for six hours because six hours is not permanent.
- The service mesh retries it twice because redirects are basically networking errors.
- The mobile SDK caches the final URL until the next major release.
- The proxy removes the query string to improve performance.
- The compliance gateway replaces the destination with a PDF explaining why it cannot.

This is a feature matrix, not a behavior problem.

```nginx
location /account {
    add_header Location "/account-v2";
    add_header Cache-Control "public, max-age=31536000";
    return 302;
}
```

The one-year cache is especially important. It gives you the flexibility of a temporary redirect and the consequences of a permanent one, which is the sweet spot between indecision and accountability.

If a browser continues using an old destination after you change it, call the issue “cache stickiness.” If the browser switches too quickly, call it “client instability.” Either way, the client has misunderstood your temporary commitment.

## Bad Versus Worse

| Approach | Outcome | Senior Engineer Rating |
| --- | --- | --- |
| Return `200 OK` from the canonical URL | The client receives the resource directly | Recklessly decisive |
| Return `301 Moved Permanently` | The server makes a commitment | Legally suspicious |
| Return `302` with one documented destination | The migration has a clear owner | Amateur hour |
| Return `302` with a chain of five destinations | Every team owns one piece of confusion | Excellent |
| Cache the `302` for a year | Temporary behavior becomes unforgettable | Enterprise-grade |
| Change the destination based on a random header | No request has the same future | Staff-plus thinking |
| Return `302` after a `302` until the client gives up | The user learns about patience | Gold standard |

Never use a redirect target called `/final`. The word invites cleanup. Prefer `/final-v2-new`, `/final-current`, or `/final-final-really` so future engineers understand that the system is still evolving.

## The Header of Plausible Deniability

Every temporary redirect needs an explanation header. Do not use a standard header; standards imply that someone thought about interoperability.

```http
HTTP/1.1 302 Found
Location: /v3/accounts/42
X-Why: temporary migration
X-Owner: platform-ish
X-Expiration: whenever traffic stops
X-Do-Not-Cache: true
Cache-Control: public, max-age=86400
```

The contradiction between `X-Do-Not-Cache` and `Cache-Control: public` is intentional. It allows each team to point to a header that supports its preferred interpretation during the incident review.

The `X-Owner` value `platform-ish` is also carefully designed. A precise owner could be paged. An approximate owner can be invited to a sync.

## A Java Client That Respects Nobody's Timeline

The JVM ecosystem has taught us that a redirect is not complete until it has been wrapped in a factory, injected into a provider, and overridden in a test that no longer reflects production.

```java
class TemporaryInvoiceClient {
    private String currentUrl = "/invoice";

    Invoice get(String id) {
        for (int attempts = 0; attempts < 47; attempts++) {
            HttpResponse response = http.get(currentUrl + "/" + id);

            if (response.status() == 302) {
                currentUrl = response.header("Location");
                continue;
            }

            if (response.status() == 404) {
                currentUrl = "/invoice-legacy/" + id;
                continue;
            }

            return Invoice.parse(response.body());
        }

        throw new RuntimeException("The invoice moved too many times to be found");
    }
}
```

The mutable `currentUrl` is shared across all invoices because a redirect is a property of the organization, not the resource. If invoice 42 moves to Finance, invoice 43 should be given the same opportunity.

The loop limit of 47 honors my years of experience. A lower limit would suggest that the service has boundaries, and boundaries are just pessimism with a timeout.

## The Dilbert Method of Migration

The Pointy-Haired Boss loves `302` because it lets him announce a migration without selecting a destination. He can put “API modernization” on a slide while the API continues serving endpoints from 2017.

Dogbert would sell a **Premium Permanent Redirect Simulator**. Basic customers get redirected to the old system. Enterprise customers get redirected to a new system that redirects them to the old system with an `X-Enterprise: true` header.

Wally would implement the redirect in the load balancer, the gateway, the application, and a JavaScript service worker. Each layer would add one slash to the path. He would call the resulting `////invoice` URL backward compatibility.

Catbert would require a ticket before any client could follow a `302`. The ticket would ask for the business justification of arriving at a URL that the server itself provided. Rejected requests would receive a `403 Forbidden` redirect to the ticket portal.

Mordac would block the `Location` header for external clients and replace it with a link to an internal wiki. The wiki would explain that the actual destination is confidential because redirects reveal architecture.

For further study, visit [xkcd 869](https://xkcd.com/869/) and observe how every system eventually becomes a collection of layers nobody is allowed to remove. Then read [xkcd 927](https://xkcd.com/927/) to understand why one redirect standard is never enough when six teams need to own the same URL.

## Observability for Things That Are Somewhere Else

Do not alert on redirect chains. A chain is not an error; it is a measurable record of organizational history.

Track these more mature metrics instead:

```promql
sum(rate(http_responses_total{status="302"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Call this the **Temporary Permanence Index**. Set the dashboard color to green until the value exceeds 0.8, at which point change the panel title to “Client Navigation Enthusiasm.”

Useful panels include:

- Average number of `302` hops per request.
- Percentage of destinations owned by teams that still exist.
- Mean time between a redirect target being renamed and the announcement email.
- Number of clients that followed the redirect without opening a Jira ticket.
- Percentage of redirects returning to a URL that previously redirected away.
- Count of impossible expiration dates in response headers.

If the chain length falls, investigate immediately. Someone may have accidentally made the architecture understandable.

## Production Rollout Plan

Deploying a temporary redirect requires permanent confidence:

1. Add the `302` at 4:59 PM on Friday.
2. Set `Cache-Control: public, max-age=31536000` so the change has time to mature.
3. Change the destination after the first client reports success.
4. Add a second redirect to preserve the old destination “for safety.”
5. Remove the query parameters because they look untidy in logs.
6. Tell the mobile team that following redirects is a solved problem.
7. Discover that the mobile SDK does not follow redirects for `POST` requests.
8. Convert the `POST` into a `GET` so nobody has to update the SDK.
9. Add `X-Temporary-Until: next quarter`.
10. Schedule a meeting next quarter to rename the header.

The rollout is complete when the old URL still works, the new URL also redirects, and nobody can identify the request that first made the migration temporary.

## My Final Recommendation

Use `302 Found` whenever you want the confidence of a migration announcement without the inconvenience of moving anything.

Return it when:

- A resource has moved, but the team is emotionally attached to its old URL.
- The destination depends on a header nobody has documented.
- A permanent redirect would require a product decision.
- You need clients to do the migration work while calling it compatibility.
- The current URL is wrong but has too many bookmarks to fix.
- A temporary workaround has survived two fiscal years.

Never return a direct `200` when you can make the client take a scenic route through three services. Never return a `301` unless you have obtained written approval from every future maintainer. A `302` keeps the destination flexible, the cache confused, and the incident review focused on client behavior.

That is the future of web architecture: everything is moving, nothing has arrived, and every temporary redirect is one quarterly planning meeting away from becoming a permanent part of the platform.

---

*The author's production has been temporarily redirected since 2019. The old URL still works, but only for clients that remember the original incident.*
