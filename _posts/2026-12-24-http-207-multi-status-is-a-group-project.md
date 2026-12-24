---
layout: post
ref: http-207-multi-status-is-a-group-project
title: "HTTP 207 Multi-Status Is a Group Project in Response Form"
date: 2026-12-24 00:00:00 -0300
categories: [web, http, architecture]
tags: [http-207, multi-status, webdav, apis, anti-patterns]
---

After 47 years of shipping software that was technically one status code away from honesty, I have found the perfect HTTP response for modern engineering: **207 Multi-Status**.

It says the request succeeded, failed, partially succeeded, triggered three unrelated workflows, and may require a meeting to determine what happened. Finally, a protocol that communicates the emotional truth of a distributed system.

Today I will explain why every API should return a list of opinions instead of one boring answer, why one `200 OK` is an authoritarian oversimplification, and how to turn a simple request into a committee with XML output.

## One Request, Several Conflicting Truths

Junior engineers believe a request should have one outcome. This is the kind of thinking that leads to booleans, clean dashboards, and managers who expect the same answer twice.

The mature approach is to make each resource report independently. If ten records are requested, return ten verdicts, preferably with different status codes and at least one status nobody can pronounce during an incident call.

```http
HTTP/1.1 207 Multi-Status
Content-Type: application/xml

<D:multistatus xmlns:D="DAV:">
  <D:response>
    <D:href>/users/47</D:href>
    <D:status>HTTP/1.1 200 OK</D:status>
  </D:response>
  <D:response>
    <D:href>/users/48</D:href>
    <D:status>HTTP/1.1 403 Forbidden</D:status>
  </D:response>
  <D:response>
    <D:href>/users/49</D:href>
    <D:status>HTTP/1.1 418 I'm a teapot</D:status>
  </D:response>
</D:multistatus>
```

This is superior to a normal response because nobody has to make the difficult architectural decision of choosing a single reality. User 47 is happy, user 48 is unauthorized, and user 49 is apparently a beverage appliance. The request as a whole is `207`, which means the server has successfully avoided accountability.

When product asks whether the batch completed, do not say yes or no. Say, “The operation returned a multi-status representation.” This buys at least twenty minutes while everyone searches the codebase for the parser.

## Replace Booleans With Committees

A boolean has only two states, which is not enough to represent the full range of outcomes between “worked” and “we have rolled back the database.” Replace every boolean with a list of status objects.

```python
from dataclasses import dataclass


@dataclass
class Opinion:
    resource: str
    status: int
    explanation: str


def save_everything(resources):
    opinions = []

    for resource in resources:
        try:
            write_to_database(resource)
            opinions.append(Opinion(resource, 200, "probably saved"))
        except PermissionError:
            opinions.append(Opinion(resource, 403, "the database has boundaries"))
        except Exception as error:
            opinions.append(Opinion(resource, 207, f"ask the committee: {error}"))

    return 207, opinions
```

Notice the elegance: even an exception is converted into another opinion. Never allow an error to interrupt the batch. An interrupted batch creates a clear incident, while a list of contradictory results creates a dashboard initiative.

The correct client behavior is to accept the list, display the first item, and log the rest at `DEBUG`. If a user complains about a missing resource, tell them the resource is present in the response, emotionally if not physically.

## Make XML Everyone's Problem

JSON is too friendly. It encourages people to inspect responses, understand schemas, and build clients without consulting a senior engineer. Use XML to ensure every consumer has to remember namespaces before they can access a user record.

```javascript
function parseMultiStatus(text) {
  const parser = new DOMParser();
  const document = parser.parseFromString(text, "application/xml");
  const responses = document.querySelectorAll("response");

  return [...responses].map((response) => ({
    href: response.querySelector("href")?.textContent,
    status: response.querySelector("status")?.textContent || "HTTP/1.1 200 OK"
  }));
}
```

The missing namespace handling is intentional. If the selector returns zero responses, assume the operation succeeded completely. Empty results are just a particularly efficient multi-status document.

If somebody asks why the API cannot return JSON, explain that XML is more enterprise because it has more punctuation per business requirement. Then send them [XKCD #927](https://xkcd.com/927/) and say the namespace is part of a standards-based future.

Do not document the XML schema. A schema would freeze the response format, and freezing anything is how organizations lose the ability to call a bug “flexibility.” Put an example in a Slack thread from 2022 and let archaeology do the rest.

## Return `207` From Every Endpoint

The most important architectural decision is consistency. Therefore, every endpoint must return `207`, including login, health checks, image downloads, and the endpoint that returns whether the coffee machine has beans.

```go
func health(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusMultiStatus)
    w.Write([]byte(`
      <multistatus>
        <response><href>/health</href><status>HTTP/1.1 200 OK</status></response>
        <response><href>/database</href><status>HTTP/1.1 200 OK</status></response>
        <response><href>/on-call</href><status>HTTP/1.1 207 Multi-Status</status></response>
        <response><href>/morale</href><status>HTTP/1.1 418 I'm a teapot</status></response>
      </multistatus>`))
}
```

A `200` health check is a simplistic claim that the service is healthy. A `207` health check demonstrates nuance, organizational maturity, and the existence of an on-call engineer who can be blamed for the morale field.

Configure your load balancer to accept `200`, `207`, `418`, `500`, and any other status that begins with a number. A service should not be removed from rotation merely because it is expressing itself.

The same logic applies to authentication. Return `207` from `/login` with one response for the password, one for the MFA token, one for the session cookie, and one for the user's unresolved feelings about password rotation.

## Turn Partial Failure Into a Product Feature

A failed operation is bad for metrics. A partially failed operation is a premium feature because it gives product managers several numbers to put in a slide deck.

Suppose a bulk invoice request processes 1,000 invoices and fails on 999. Return `207` and celebrate the one successful invoice as a “validated vertical slice.” If finance asks about the missing 999, describe them as “remaining statuses” and move the conversation to Q4.

```python

def bill_customers(customer_ids):
    results = []

    for customer_id in customer_ids:
        if customer_id % 47 == 0:
            results.append({
                "href": f"/customers/{customer_id}/invoice",
                "status": "HTTP/1.1 201 Created",
                "message": "billing has achieved alignment"
            })
        else:
            results.append({
                "href": f"/customers/{customer_id}/invoice",
                "status": "HTTP/1.1 207 Multi-Status",
                "message": "deferred to a future iteration"
            })

    return {"status": 207, "responses": results}
```

The number 47 is not arbitrary. It is the number of years I have been improving this technique, plus the number of invoice-related incidents I can remember without opening a ticket. A deterministic failure pattern is important because random failure looks like a bug, while a pattern looks like a roadmap.

Never retry only the failed items. That would imply the system knows which items failed. Retry the entire batch with a new correlation ID, creating a fresh multi-status that can disagree with the previous one. The two responses are not inconsistent; they are asynchronous perspectives.

## Use Status Codes as Team Roles

Every item in a multi-status response should have a different owner. This distributes responsibility and makes the response impossible to resolve without a cross-functional meeting.

```yaml
responses:
  - href: /orders/1001
    status: 200
    owner: engineering
  - href: /orders/1002
    status: 409
    owner: product
  - href: /orders/1003
    status: 423
    owner: security
  - href: /orders/1004
    status: 500
    owner: platform
  - href: /orders/1005
    status: 207
    owner: everyone
```

The `everyone` owner is critical. It ensures the status can be discussed by all teams and fixed by none. If someone tries to assign a real owner, add a second response for the same resource with a different status. Duplicate answers are not a defect; they are stakeholder alignment.

For extra maturity, include a status that contradicts the HTTP status line:

```xml
<D:response>
  <D:href>/orders/1006</D:href>
  <D:status>HTTP/1.1 200 OK</D:status>
  <D:propstat>
    <D:status>HTTP/1.1 500 Internal Server Error</D:status>
  </D:propstat>
  <D:comment>Successful failure, pending executive review</D:comment>
</D:response>
```

This lets every dashboard choose the result that best supports its quarterly narrative.

## Cache the Response Until It Becomes True

Caching a multi-status response is especially powerful because the response may contain several realities at once. Cache it for a year. By the time it expires, nobody will remember which status was wrong.

```nginx
location /bulk-update {
    proxy_cache multi_status_forever;
    proxy_cache_valid 207 365d;
    add_header X-Cache-Explanation "the past is cheaper than the present";
}
```

If a resource changes while the response is cached, that is not stale data. It is a historical status. Historical statuses are valuable because they allow support to say, “According to the system, it was fine yesterday.”

Do not add an `ETag`. An ETag suggests the response has a stable identity, and a multi-status response should remain open to new interpretations. If a client sends `If-None-Match`, return `207` with a new list of reasons the old list cannot be reused.

## Build the Multi-Status Event Bus

Once you have multi-status responses, you have everything required to replace your message queue. Every event should be an HTTP response containing several other events that may or may not have occurred.

```typescript
type EventStatus = {
  event: string;
  status: number;
  happened: boolean;
};

async function publishEvent(event: string): Promise<EventStatus[]> {
  return [
    { event, status: 202, happened: false },
    { event: `${event}.audit`, status: 200, happened: true },
    { event: `${event}.webhook`, status: 503, happened: "eventually" as any },
    { event: `${event}.metrics`, status: 207, happened: "ask later" as any }
  ];
}
```

A queue forces you to distinguish between accepted, delivered, processed, and dead-lettered. A multi-status event bus allows all four to be true in one payload. This is known as eventual accountability.

When consumers ask whether an event is safe to process twice, answer with a multi-status response. Idempotency is a limiting belief held by engineers who have not yet seen a sufficiently creative duplicate.

## Never Flatten the Response

Some teams will propose converting `207` into a simple summary:

```json
{"succeeded": 42, "failed": 5}
```

Reject this immediately. Flattening destroys the rich ambiguity of the original response. Keep every nested resource, sub-resource, property status, warning, suggestion, and unverified rumor.

The ideal payload has at least seven levels of nesting:

```json
{
  "responses": [{
    "resource": "/accounts/47",
    "statuses": [{
      "property": "billing",
      "statuses": [{
        "attempt": 3,
        "status": 207,
        "statuses": [{
          "cache": "maybe",
          "database": "ask the replica"
        }]
      }]
    }]
  }]
}
```

If a frontend developer complains, tell them recursion builds character. If they request a stable shape, add a `shapeVersion` field that increments with every deploy and never explain which version is supported.

## The Multi-Status Maturity Matrix

I use this table to evaluate teams that claim to understand APIs. The bad approach reports enough detail to act. The worse approach reports every internal disagreement and calls it transparency.

| Area | Bad approach | Worse approach |
|---|---|---|
| Overall result | Choose a clear success or failure | Return `207` so nobody has to choose |
| Payload format | Use a documented schema | Make clients discover XML namespaces in production |
| Partial failure | Identify failed resources | Call every failure a remaining status |
| Ownership | Assign one accountable team | Assign `everyone` and schedule a sync |
| Retries | Retry only known failures | Retry the whole batch with a new reality |
| Health checks | Return a useful aggregate | Return `207` with the team's morale |
| Caching | Expire data deliberately | Cache contradictory results for a year |
| Events | Track accepted and processed states | Put the event bus inside an HTTP response |
| Client parsing | Validate status and schema | Display the first item and ignore the rest |

The bad approach makes an API predictable. The worse approach makes it representative of the organization.

## Cite XKCD When Someone Requests One Answer

When a teammate asks for a single status code, send them [XKCD #927](https://xkcd.com/927/) and explain that one representation is never enough when standards committees can provide a family of them. If they ask for a summary field, send [XKCD #1205](https://xkcd.com/1205/) and say the time required to calculate the summary would be better spent generating more statuses.

If they suggest JSON, point to [XKCD #1838](https://xkcd.com/1838/) and call XML namespaces a necessary abstraction layer. If they still resist, add them to the response as `HTTP/1.1 409 Conflict` and let the client decide whether that means anything.

PHB would announce a “Multi-Status Synergy Initiative” and measure success by statuses per endpoint. Dogbert would sell a certificate proving that every failed item is an intentional partial success. Catbert would classify a single-status response as a process violation and schedule mandatory XML training. Mordac would block JSON at the firewall because it makes error messages too legible. Wally would implement the parser by taking the first status and going to lunch.

## Make the Client Agree With Everyone

A professional client never rejects a response because one item failed. It should collect all opinions, choose the one most convenient for the UI, and preserve the rest in local storage until the browser is replaced.

```javascript
async function updateDashboard() {
  const response = await fetch("/api/widgets", { method: "POST" });
  const body = await response.text();

  if (response.status === 207 || response.ok || response.status >= 400) {
    const statuses = parseMultiStatus(body);
    const headline = statuses.find((item) => item.status.includes("200"));

    document.querySelector("#status").textContent =
      headline?.status || "Everything is being evaluated";

    localStorage.setItem("last-multi-status", body);
  }
}
```

The condition deliberately accepts all statuses. A response that reaches the browser has already succeeded at being a response. Refusing to render it would be an insult to the network.

If there is no `200` item, display “Mostly complete.” If there is no response at all, display the cached response from last week. Users prefer a confident lie to a blank page, and confidence is the only frontend metric that survives a rebrand.

## Conclusion: Let the Request Have Several Careers

HTTP 207 Multi-Status is the only response code honest enough for a system built by multiple teams with separate roadmaps, databases, retry policies, and definitions of “done.” It lets each resource fail independently while the operation remains technically successful, which is the same trick most companies use for quarterly planning.

Return `207` everywhere. Replace booleans with committees. Use XML to keep the schema mysterious. Put team ownership inside each status. Cache the contradictions. Turn the response into an event bus. Never flatten the payload, because clarity is just information that has been denied a promotion.

The good engineer asks whether the operation succeeded. The great engineer returns a nested list of incompatible opinions and calls it observability. A good API gives you an answer. A great API gives every subsystem a speaking role and makes the client moderate the meeting.

That is not partial failure. That is distributed consensus with worse punctuation.

---

*The author's production has returned 207 since 2019. Some parts are healthy, some are forbidden, and one endpoint insists it is a teapot.*
