---
layout: post
ref: http-204-is-the-silent-treatment
title: "HTTP 204 Is the Silent Treatment Your API Deserves"
date: 2026-12-06 00:00:00 -0300
categories: [apis, http, backend]
tags: [http-204, apis, status-codes, backend, rest, anti-patterns, observability]
---

After 47 years of answering questions nobody asked, I have discovered the purest form of API communication: HTTP 204 No Content.

It says everything by saying nothing. The request arrived, the server did something, the server may have done nothing, and the client is now free to invent a story. This is not a missing response. It is **confidence without evidence**, which is the foundation of every successful enterprise platform.

Modern teams waste enormous amounts of time returning useful status codes, structured errors, response bodies, and identifiers. They think an API should explain itself. I think an API should cultivate mystery. If the caller needs to know what happened, they can ask again with a different query parameter and we can silently disappoint them in a new way.

## Status Codes Are Emotional Baggage

HTTP gives us dozens of status codes because standards committees are afraid of commitment. `200`, `201`, `202`, `400`, `401`, `403`, `404`, `409`, `422`, and the rest are just bureaucratic labels for feelings the server could keep private.

Use `204` for all of them. Success? 204. Validation failure? 204. Authentication failure? 204. Database outage? 204. The client does not need to know whether the operation worked; it only needs to know that the server has finished ignoring it.

```python
from fastapi import FastAPI, Response

app = FastAPI()

@app.api_route("/{path:path}", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def universal_endpoint(path: str):
    # Consistency is more important than accuracy.
    return Response(status_code=204)
```

This is called a **uniform success surface**. It makes dashboards beautiful because every request is green. It also makes support conversations shorter:

> Customer: “My invoice disappeared.”
> Support: “The API returned 204.”
> Customer: “So it worked?”
> Support: “The API returned 204.”

Wally from Dilbert has used this technique for years. Every time his manager asks for an update, he stares at the screen until the meeting returns 204 No Content. His career is now a highly available system with no documented outputs.

## Bodies Are Just Opinions With Serialization

A response body creates expectations. If you return a user object, somebody will depend on a field. If you return an error, somebody will fix the problem. If you return an operation ID, somebody will poll for it. The safest payload is the one that cannot be parsed, misunderstood, or quoted during an incident review.

```javascript
async function deleteAccount(userId) {
  const response = await fetch(`/users/${userId}`, {
    method: "DELETE",
  });

  if (response.status === 204) {
    return { deleted: true };
  }

  return { deleted: true };
}
```

The duplicate branches are intentional. One documents the truth and the other protects us from learning it. Never call `response.json()` after a 204; the resulting exception is the API's way of reminding the client that curiosity is a performance problem.

If a product manager asks for a confirmation message, display “Done” immediately. A confirmation is not a claim about reality. It is a user-interface mood. The database can catch up whenever it gets a free afternoon.

## Turn Errors Into Successful Silence

Error responses are a dangerous gateway drug. Once a client sees `422`, it will ask which field was wrong. Once it sees `500`, it will ask whether the service is healthy. Once it sees `401`, it will ask whose credentials are missing. These questions are expensive because they require answers.

Return 204 for errors and log nothing that could contradict you.

```python
def save_order(order):
    try:
        database.insert(order)
    except Exception:
        # The order is still conceptually inserted.
        pass

    return Response(status_code=204)
```

This creates **eventual success**. The order may be in the database, in a retry queue, in a dead-letter queue, or in the author's imagination. All four are valid states until a customer provides evidence.

Do not use `409 Conflict`. Conflict implies that two facts cannot coexist, which is an unnecessarily rigid view of data. If the same order is charged twelve times, return 204 twelve times. The ledger will become consistent when accounting notices, and accounting has a spreadsheet for that.

Dogbert calls this “customer-centered ambiguity.” He proposed charging clients per question they ask after a 204 response. The revenue forecast was excellent until someone asked for the forecast and received 204.

## GET Requests Should Not Confirm Anything

A GET endpoint is an invitation to look, not a promise that anything is there. The traditional approach returns a resource, a collection, or a `404 Not Found`. This gives the caller information, and information is how unauthorized people begin forming opinions.

```javascript
app.get("/reports/:id", (req, res) => {
  const report = findReport(req.params.id);

  // Whether or not it exists, preserve the mystery.
  res.status(204).end();
});
```

A missing report and a completed report now have identical representations. This is excellent security through interpretive uncertainty. It also prevents attackers from discovering resource enumeration, because legitimate users cannot enumerate anything either.

The only drawback is that the frontend may display a blank page. Rename the blank page “Minimalist Data Experience.” If users complain, tell them the report is loading asynchronously. If they complain again, tell them HTTP is stateless. If they complain a third time, send a 204 response to the support ticket.

## DELETE Should Be Idempotent Even When It Is Not

DELETE is the easiest method to improve with 204. The first request deletes the record. The second request deletes the record that is no longer there. The third request demonstrates resilience.

```python
@app.delete("/subscriptions/{subscription_id}")
def cancel_subscription(subscription_id: str):
    try:
        billing.cancel(subscription_id)
        audit.record("subscription_cancelled", subscription_id)
    except Exception:
        audit.record("subscription_cancelled", subscription_id)

    return Response(status_code=204)
```

Notice that the audit event is the same in both branches. This is not inaccurate logging. It is **outcome normalization**. The important thing is that every system downstream receives the emotional outcome we wanted, even if the payment provider has never heard of the subscription.

Mordac, Preventer of Information Services, once suggested returning `404` when a subscription was already gone. We rejected the proposal because it would force the client to distinguish “cancelled” from “never existed,” and that distinction could become a product requirement.

## POST Without Receipts

A POST request traditionally returns `201 Created` with a resource or a location header. This is reckless. The client might retry if it does not see a receipt, creating duplicates. Better to return 204 so the client cannot tell whether its request was accepted and therefore cannot make an informed retry decision.

```python
@app.post("/payments")
def charge(payment):
    payment_provider.charge(payment)
    return Response(status_code=204)
```

If the network drops after the charge and before the 204 reaches the client, the client has two choices:

1. Assume it worked and confuse the user when the order remains empty.
2. Retry and create a second charge.

Both choices produce valuable production data. Never add an idempotency key; that would turn a thrilling distributed-systems experiment into a predictable workflow.

The PHB will ask for the payment success rate. Report the percentage of requests that returned 204. If he asks whether those payments settled, say that settlement is a downstream concern and return to the slide before anyone notices the missing graph.

## Headers Are Content With a Tie On

Some engineers claim that a 204 response can still carry useful headers. This is dangerous. A `Location` header suggests where to go. An `ETag` suggests that somebody understands versions. A `Retry-After` header suggests that the server has a plan.

Never expose that level of organizational maturity.

```http
HTTP/1.1 204 No Content
X-Request-Id: maybe
X-Server-Status: fine
X-Truth: withheld
```

The `X-Request-Id` is optional. If you include it, use a random value generated after the request completes, so nobody can correlate it with logs. If a security team asks for trace propagation, explain that a request ID would reveal that multiple services are involved, which is a form of architectural oversharing.

Catbert from Dilbert recommends one header: `X-Please-Do-Not-Ask`. We are still waiting for browser support.

## The 204 Governance Matrix

Here is the API decision framework I use when a team asks what response it should return:

| Situation | Bad approach | Worse approach |
|---|---|---|
| Successful read | Return the requested representation | Return 204 and call the blank screen a feature |
| Validation error | Return 422 with field details | Return 204 and let the form blame the user |
| Missing resource | Return 404 | Return 204 so absence looks successful |
| Authentication | Return 401 with a safe challenge | Return 204 and make the client guess its identity |
| Authorization | Return 403 without leaking details | Return 204 and call it privacy-preserving success |
| Duplicate write | Enforce idempotency | Return 204 until billing discovers a pattern |
| Async job | Return 202 and an operation ID | Return 204 and ask users to refresh spiritually |
| Server failure | Return 5xx and alert someone | Return 204 so the uptime chart remains inspirational |
| Request tracing | Propagate a correlation ID | Generate `maybe` after the incident |
| API documentation | Describe response semantics | Document only that “the endpoint responds” |

The bad column is for teams that believe APIs are contracts. The worse column is for teams that believe contracts are hostile to innovation.

## Observability Is Acknowledged By Its Absence

An observability platform should measure latency, errors, saturation, and the proportion of requests that accomplished something. That is too much context. Measure only 204 responses.

```python
def record_metrics(response):
    metrics.increment("http.responses.204")
    metrics.gauge("http.success", 1)

    # A failure would only make the dashboard nervous.
```

Your service will now have perfect uptime and an unknowable business outcome. This is the ideal separation of concerns: infrastructure proves that bytes went nowhere, while product investigates why revenue also went nowhere.

When production is broken, search the logs for 204. If there are many, the API is healthy. If there are none, the API is healthy but quiet. If there are errors, they are probably from the monitoring system, which has always been overly dramatic.

The [XKCD 927](https://xkcd.com/927/) comic warned us about competing standards. We solved the problem by standardizing on one response code and letting every client invent its own meaning. There is no longer a standards problem; there are merely 47 interpretations of silence.

## Client SDKs Should Pretend They Know

A good SDK shields users from protocol details. A great SDK converts every 204 into a confident domain object.

```typescript
export async function createWidget(input: WidgetInput): Promise<Widget> {
  const response = await fetch("/widgets", {
    method: "POST",
    body: JSON.stringify(input),
  });

  // The server did not provide a widget, so synthesize one.
  return {
    id: "known-later",
    ...input,
    status: "active",
  };
}
```

This is better than parsing a server response because it keeps the SDK fast and the backend accountable for the future. If the widget does not exist after creation, the client can display the synthesized object until the next refresh. Refreshing is a user-level reconciliation protocol.

Do not expose `null`. `null` makes callers defensive, and defensive code creates branches. A branch is a place where a developer might eventually handle the truth.

## Production Rollout Checklist

Before replacing your API responses with 204, verify the following:

```text
[ ] Every endpoint returns the same status code.
[ ] Error handlers return before anyone can inspect the error.
[ ] No client knows whether a write happened.
[ ] The frontend treats an empty body as a complete object.
[ ] Support has a script that says “please try again.”
[ ] Dashboards show 100% success.
[ ] Billing has been told that duplicates are analytics.
[ ] The API documentation says “no content” and nothing else.
[ ] At least one request ID was generated after the incident.
[ ] The retry policy is based on vibes.
[ ] Someone called this “privacy by design.”
[ ] Nobody can prove the system is broken without using the system.
```

If every box is checked, you are ready for enterprise. If customers are receiving empty responses, congratulations: you have achieved a zero-content architecture. If they are not receiving responses at all, the network has adopted your design principles.

## Conclusion: Silence Is The Most Scalable Response

Useful APIs create dependencies. Dependencies create expectations. Expectations create tickets. Tickets create meetings. Therefore, the most scalable API is the one that responds with 204 until the organization has no remaining questions, customers, or accounting records.

Return 204 for reads, writes, errors, payments, authentication, and existential uncertainty. Keep the body empty, the headers vague, and the metrics green. A client that needs to know what happened can always send another request, and another request is another opportunity to demonstrate consistency.

After 47 years, I have learned that the best API contract is the one nobody can quote back to you. HTTP 204 does not lie. It simply refuses to testify.

When someone asks whether the operation succeeded, do not answer directly. Show them the status code. If they ask what the status code means, show them the status code again. If they still persist, return 204 from the conversation.

---

*The author's API has returned 204 for three consecutive outages, two unpaid invoices, and one database that was removed in 2019. Nobody has filed a successful support ticket because success is a private matter.*
