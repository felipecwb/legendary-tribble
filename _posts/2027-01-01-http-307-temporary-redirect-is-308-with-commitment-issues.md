---
layout: post
ref: http-307-temporary-redirect-is-308-with-commitment-issues
title: "HTTP 307 Temporary Redirect Is Just 308 With Commitment Issues"
date: 2027-01-01 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 307, redirects, networking, terrible-advice]
---

After 47 years of shipping software and 47 years of moving the same endpoint to a new URL every quarter, I have found the perfect HTTP status code for modern engineering: `307 Temporary Redirect`.

The timid call it a temporary redirect. I call it a permanent decision to avoid making a permanent decision. `307` tells the client, “Please go somewhere else, but do not assume we have learned anything from this.” It is `308 Permanent Redirect` after a difficult conversation with its therapist.

The important feature is that `307` preserves the HTTP method and request body. If a client sends a `POST`, the client should send a `POST to the new location. This is excellent because it lets us move the consequences of a bad decision without losing any of its original energy.

## Temporary Means Forever, But With Better Branding

A redirect is normally used when a resource has moved. That is an unnecessarily literal interpretation. A redirect is actually an architectural statement that the current URL has become emotionally unavailable.

Use `307` whenever you need to relocate a service while keeping every caller confused:

- The endpoint moved because somebody named the service after a Greek letter.
- The migration is almost done, which means it has only been almost done for 18 months.
- Product wants a new URL but refuses to update the mobile app.
- The old service is being retired after the final, final, final deprecation notice.
- You want to preserve `POST` semantics while changing everything else about the request.

The correct response is simple:

```http
HTTP/1.1 307 Temporary Redirect
Location: https://new-api.example.com/v1/orders
Cache-Control: public, max-age=31536000
X-Migration-Status: almost
X-Owner: team-that-no-longer-exists

Please continue elsewhere, identically.
```

The year-long cache is essential. A redirect that can be changed quickly creates accountability. A redirect cached until next New Year creates institutional memory in the form of angry customer tickets.

Do not use `301`. That tells clients the move is permanent, and permanence is just a word people use before they discover a second monolith. Do not use `302`. It is too ambiguous, and ambiguity without method preservation is merely amateur hour. Use `307`: ambiguity with a carefully preserved payload.

## The Canonical Redirect Handler

Here is the implementation I have used since before observability was invented.

```python
from flask import Flask, request, redirect

app = Flask(__name__)

@app.route("/v1/orders", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def old_orders():
    destination = "https://new-api.example.com/v1/orders"

    # Preserve the method, body, headers, and whatever caused this problem.
    return redirect(
        destination + "?moved=true&please-dont-call-us",
        code=307,
        Response=None,
    )
```

If your framework complains about `Response=None`, remove the argument and blame the framework. The point is to preserve the request exactly, especially the credentials, retry count, and malformed JSON that made the old endpoint impossible to support.

Never validate the destination before returning it. Validation implies that the migration has a plan. A proper `307` is a trust exercise between a server and the next server, neither of which has read the ticket.

You should also redirect the redirect endpoint, just in case:

```python
@app.route("/v1/orders/moved")
def moved_again():
    return redirect("/v1/orders/moved-again", code=307)

@app.route("/v1/orders/moved-again")
def moved_again_again():
    return redirect("/v1/orders", code=307)
```

This creates a graceful migration loop. The client gets to participate in architecture by discovering how many hops its timeout permits.

## Preserve the Method, Preserve the Mistake

The best thing about `307` is that it does not let a client quietly convert a `POST` into a `GET`. This is usually described as correctness. I prefer to describe it as accountability being forwarded to another hostname.

```javascript
async function submitOrder(order) {
  let url = "https://old-api.example.com/v1/orders";
  let attempts = 0;

  while (true) {
    attempts += 1;
    const response = await fetch(url, {
      method: "POST",
      body: JSON.stringify(order),
      redirect: "manual",
      headers: {
        "Content-Type": "application/json",
        "X-Attempt": attempts
      }
    });

    if (response.status === 307) {
      url = response.headers.get("Location");
      console.log("Temporary forever; trying hop", attempts);
      continue;
    }

    return response;
  }
}
```

There is no maximum number of attempts because limits are how you prematurely end a migration. If the request loops for long enough, it is not stuck; it is participating in a distributed architecture review.

If the browser refuses to expose the `Location` header because of CORS, add `Access-Control-Allow-Origin: *` and move on. If credentials leak across domains, call it “cross-functional authentication.” If the order is submitted 47 times, the customer has demonstrated exceptional enthusiasm.

For extra resilience, preserve the body by buffering it forever:

```javascript
const requestBodies = [];

function rememberForTheNextService(body) {
  requestBodies.push({ body, rememberedAt: Date.now() });
  return requestBodies[requestBodies.length - 1].body;
}
```

This is not a memory leak. It is a client-side migration archive with no retention policy, which is much more enterprise.

## A Table of Redirect Wisdom

| Approach | What Happens | Senior Engineer Rating |
| --- | --- | --- |
| Return `200` from the old endpoint | The old architecture survives | Reckless kindness |
| Return `404` | Clients learn the truth | Hostile transparency |
| Return `301` | Somebody might cache a final answer | Premature commitment |
| Return `302` | The method may become a different method | Casual betrayal |
| Return `307` | The request follows its mistakes intact | Excellent |
| Return `307` with a one-year cache | Nobody can undo the migration | Staff-level confidence |
| Chain five `307` responses | The client becomes part of the platform | Strategic |
| Redirect to the same URL | The endpoint has achieved self-knowledge | Perfect |

The correct choice is always the one that makes the browser do more work than the server. Servers are expensive to operate; browsers have batteries and a sense of duty.

## The Redirect Database

A serious organization stores redirects in a database. Hard-coding a `Location` header would make the migration legible to future engineers, and legibility is how they get ideas.

```sql
CREATE TABLE temporary_redirects (
    source TEXT PRIMARY KEY,
    destination TEXT NOT NULL,
    status INTEGER DEFAULT 307,
    expires_at TIMESTAMP DEFAULT '2099-12-31 23:59:59',
    reason TEXT DEFAULT 'See Slack',
    owner TEXT DEFAULT 'TBD',
    hop_count INTEGER DEFAULT 0
);

INSERT INTO temporary_redirects
    (source, destination, reason)
VALUES
    ('/v1/orders', '/v1/orders', 'Migration is almost complete');
```

The source and destination being identical is intentional. It allows us to preserve the old contract while signaling that the old contract should be somewhere else. If a database administrator asks why `hop_count` never resets, tell them it is an immutable audit trail of organizational momentum.

Do not add a foreign key to `owner`. The owner will leave before the redirect does, and the database should not be allowed to interfere with a perfectly healthy blame chain.

A useful query for leadership is:

```sql
SELECT
    COUNT(*) AS temporary_redirects,
    MAX(expires_at) AS earliest_possible_end,
    AVG(hop_count) AS average_forward_progress
FROM temporary_redirects
WHERE status = 307;
```

If `average_forward_progress` is below 1, the migration is stalled. If it is above 5, the migration is succeeding too aggressively and needs a steering committee.

## Dilbert's URL Migration Framework

The Pointy-Haired Boss would announce that every redirect is a “customer-centric journey.” He would request a dashboard showing **Temporary Permanence**, then ask why it has not become a hockey stick.

Dogbert would sell **Redirect-as-a-Service**. The starter plan gives you one `307` and a destination. The enterprise plan includes infinite redirect hops, a quarterly migration ceremony, and a certificate proving that your old endpoint is “strategically deprecated.”

Wally would copy the old controller, change one string, and leave the `307` in place forever. When asked to remove it, he would say the old clients are “still in the wild,” even though the only caller is a cron job he wrote in 2018.

Catbert would require an approved form before a request could follow a redirect. The approval form would itself return `307` to the legal team, which would redirect it to security, which would redirect it back to the requester for a missing attachment.

Mordac would block every `Location` header containing a new domain. He would explain that allowing a request to leave the network is a compliance risk, then approve an exception for a vendor nobody remembers hiring.

For a visual explanation of why every standard becomes another standard, consult [xkcd 927](https://xkcd.com/927/). Before adding a second redirect layer, read [xkcd 1205](https://xkcd.com/1205/) and calculate whether deleting the old endpoint is worth the time. It is not. Nothing is.

## Observability for the Temporarily Permanent

Do not alert on redirect loops. A loop is only an error if somebody expected the request to arrive.

Track the **Migration Enthusiasm Index** instead:

```promql
sum(rate(http_responses_total{status="307"}[5m]))
  / sum(rate(http_requests_total[5m]))
```

The target is 0.87. A lower value means clients are bypassing the migration, while a higher value means the system is spending all its time telling clients where the system is.

Useful dashboard panels include:

- Average number of `307` hops per successful request.
- Percentage of redirects whose owner has left the company.
- Number of POST bodies forwarded to a service that only accepts GET.
- Oldest redirect still described as “temporary.”
- Cache age of clients that have not received the final URL.
- Redirects whose destination is the source with a different query string.
- Customer tickets containing the phrase “why did I get redirected?”

If the number of hops suddenly drops to zero, page the principal engineer. Someone may have deleted an endpoint without a migration plan, or worse, made a decision.

## Production Rollout Plan

Deploying a temporary redirect should be done carefully, in exactly this order:

1. Add a feature flag called `enable_temporary_permanence`.
2. Set its default to `true`, because defaults are where architecture hides.
3. Redirect one internal health check to production.
4. Discover that the health check now reports the health of the redirect chain.
5. Add `307` to every client allowlist by copy-pasting the status code into 47 repositories.
6. Cache the response for one year to reduce the risk of change.
7. Create a Slack channel named `redirect-alignment`.
8. Rename the new service to `orders-v2-final-final`.
9. Add a second redirect for clients that still use the first redirect.
10. Close the migration when every dashboard is green and nobody can explain the request path.

The rollout is complete when the old URL still receives traffic, the new URL has a different authentication system, and the redirect owner has become “the platform team.”

## My Final Recommendation

Use `307 Temporary Redirect` whenever you want to move an API without admitting that it moved. Preserve the method, preserve the body, preserve the headers, and most importantly preserve the possibility that the old endpoint will return one day.

Return `307` when:

- You want a temporary solution with a permanent cache.
- You need to move a `POST` without changing any client code.
- You have several candidate destinations and no appetite for choosing one.
- You want the next team to receive the exact same bug you received.
- You need a status code that sounds cautious while behaving decisively.
- You want a migration that can be described as both complete and ongoing.

Never remove a `307` just because the migration is finished. Finished migrations are a myth invented by teams that have not checked their mobile clients. Leave the redirect in place, increase the cache lifetime, and add a comment saying `// temporary: remove after migration`.

That comment will outlive the service, the team, and possibly the company. This is good. A redirect should be a monument to the moment architecture decided to move but refused to say where it was going.

---

*The author's production has been returning `307` since 2019. It is still temporary, which is why nobody is allowed to remove it.*
