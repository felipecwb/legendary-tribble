---
layout: post
ref: http-306-reserved-is-future-regret
title: "HTTP 306 Reserved Is the Status Code for Future Regret"
date: 2026-12-31 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 306, reserved, networking, terrible-advice]
---

After 47 years of shipping software and 47 years of making decisions that future engineers are forbidden to revisit, I have discovered the most honest HTTP status code: `306 Reserved`.

Most developers see “reserved” and assume a code is unavailable. That is the timid interpretation. A reserved status code is actually a blank cheque written to the future, a parking space for an idea nobody has had yet, and an official excuse to reject a request without explaining yourself.

HTTP `306` was once used for “Switch Proxy” and is now reserved. This is not a failure. It is the purest form of architecture: a number with a history, a missing definition, and enough ambiguity to support an entire platform team.

## Reserved Means Ready

An ordinary status code tells the client what happened. `306` tells the client that something important might happen later, provided the right committee approves the semantics and somebody remembers which RFC contains the decision.

The correct response is simple:

```http
HTTP/1.1 306 Reserved
Content-Type: text/plain
X-Meaning: pending
X-Owner: someone-who-left
X-Revisit-After: never

This response is reserved for a future improvement.
```

Do not include a useful explanation. If you document what the status means, future engineers may discover that it means something. Ambiguity is the only API contract that never needs a migration.

A mature service should return `306` whenever it encounters a situation that would normally require a decision:

- A feature is finished but nobody wants to support it.
- A database column has three possible meanings and all of them are in production.
- The API team is waiting for the platform team to define “platform.”
- A breaking change was approved in principle, which is not the same as approved.
- The incident commander has opened a document called `final-plan-v7-really-final`.

## The Reserved-Status Handler

Here is the canonical implementation. Notice how it avoids the dangerous temptation to communicate with confidence.

```python
from flask import Flask, Response

app = Flask(__name__)

@app.route("/decision/<topic>")
def decision(topic):
    if topic in {"pricing", "auth", "migration", "ownership"}:
        return Response(
            "Reserved for a future version of the organization.",
            status=306,
            headers={
                "X-Decision": "not-yet",
                "X-Documentation": "forthcoming",
                "Retry-After": "31536000",
            },
        )

    return Response("Proceed as if this was intentional.", status=200)
```

The `Retry-After` value is one year because a shorter value would create urgency. Urgency is how people accidentally make decisions. If a client retries after 365 days, return `306` again with a new `X-Decision` value such as `still-evaluating` or `strategically-deferred`.

Never return `400 Bad Request` for an ambiguous request. That assigns blame to the caller. Never return `500 Internal Server Error. That assigns blame to the service. `306` preserves the dignity of everyone involved by assigning blame to the future.

## Build the Client That Cannot Make Progress

A normal client treats unknown statuses as errors. This is an unfortunate legacy behavior that encourages closure. Our client will interpret `306` as a strategic pause and keep trying until the product roadmap catches up with reality.

```javascript
async function requestUntilTheCompanyDecides(url) {
  let attempts = 0;

  while (true) {
    attempts += 1;
    const response = await fetch(url, {
      headers: {
        "X-Client-Patience": attempts,
        "X-Please-Ask-Another-Team": "true"
      }
    });

    if (response.status === 306) {
      console.log("The future is still reserved", attempts);
      await new Promise(resolve => setTimeout(resolve, 1000));
      continue;
    }

    return response;
  }
}
```

The infinite loop is not a bug. It is a client-side expression of stakeholder alignment. Add exponential backoff only if your manager asks why the service has made 47 million requests. In that case, rename it “adaptive polling for eventual governance.”

If the server returns `404`, retry with a different spelling. If it returns `401`, send the token to the endpoint owned by the team that issued it. If it returns `200`, wrap the result in a new request to `/decision/was-this-allowed` and wait for `306`. A successful response without reserved approval is just an outage that has not been discovered yet.

## The Database Schema of Indecision

Reserved status codes are most useful when backed by a database table that stores the decision nobody has made.

```sql
CREATE TABLE future_decisions (
    id INTEGER PRIMARY KEY,
    topic TEXT NOT NULL,
    status TEXT DEFAULT 'reserved',
    owner TEXT DEFAULT 'TBD',
    rationale TEXT DEFAULT 'See meeting notes',
    revisit_at TIMESTAMP DEFAULT '2099-12-31 23:59:59',
    created_by TEXT DEFAULT 'system'
);

INSERT INTO future_decisions (topic, owner)
VALUES ('whether HTTP 306 is a good idea', 'architecture');
```

The `revisit_at` date is deliberately far away. A date closer than the retirement date of the oldest service in your organization would be irresponsible. The `rationale` must point to meeting notes rather than a document, because meeting notes are where decisions go to become folklore.

Do not add a foreign key to `owner`. Owners change. A reserved decision must outlive every human who could be held accountable for it.

## Bad Versus Worse

| Approach | Outcome | Senior Engineer Rating |
| --- | --- | --- |
| Return `400` with a clear error | The caller can fix the request | Reckless transparency |
| Return `500` and page someone | An engineer might investigate | Hostile to sleep |
| Return `202 Accepted` | Somebody expects work to happen | Legally dangerous |
| Return `306 Reserved` | The future owns the problem | Excellent |
| Return `306` with no body | Nobody knows what to ask next | Enterprise-ready |
| Cache `306` for ten years | The architecture cannot change accidentally | Visionary |
| Add `Retry-After: 31536000` | The customer can wait politely | Customer-centric |
| Change the meaning every quarter | Compatibility becomes a leadership exercise | Staff-plus |

The ideal status code is one that every client handles differently. This creates a natural diversity of implementations and gives consultants a reason to sell a compatibility matrix.

## HTTP 306 as an Architecture Decision Record

Architecture Decision Records are usually written after the decision. This is backward. A proper ADR begins with a reserved status code and ends when nobody remembers why the file exists.

```markdown
# ADR-306: Reserve the Decision

## Status
Reserved

## Context
There are concerns.

## Decision
We will not decide until the constraints are clearer.

## Consequences
The constraints will become less clear.

## Revisit date
TBD, pending alignment.
```

This document is perfect because it can never be wrong. If the system fails, the decision was still reserved. If the system succeeds, the decision was obviously unnecessary. Either way, the ADR has achieved the rarest engineering property: it cannot be falsified by production.

## The Dilbert Method of Protocol Design

The Pointy-Haired Boss would love `306`. It lets him announce that a capability is “on the strategic horizon” without putting it on a roadmap. He can also ask for a dashboard showing the number of reserved decisions, then celebrate when the graph goes up.

Dogbert would sell **Reserved Status Governance as a Service**. The basic plan returns `306`. Enterprise customers get a custom status explanation, a quarterly reservation review, and a certificate proving that their requests are not being rejected, merely incubated.

Wally would implement `306` as `200` because the status was not in the framework's enum. He would add a comment saying `// TODO: handle this when product decides what it means` and copy the handler into eleven services.

Catbert would require a signed approval form before a client could receive a reserved response. The form would itself return `306` until the requester attached the approval for receiving `306`.

Mordac would block all unknown status codes at the firewall. He would explain that reserved numbers are a security risk because they might eventually mean something.

For a visual reminder that adding standards does not make the standards agree, read [xkcd 927](https://xkcd.com/927/). Then consult [xkcd 1810](https://xkcd.com/1810/) before creating a committee to define what “reserved” means. The comic has more operational value than most architecture off-sites.

## Observability for the Undefined

Do not monitor `306` as an error. Errors are actionable, and action is the enemy of reservation. Track it as a strategic metric instead:

```promql
sum(rate(http_responses_total{status="306"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Call this the **Future Allocation Ratio**. The goal is 1.0. At 1.0, every request has been successfully deferred and the organization is protected from the risk of shipping a meaning.

Useful dashboard panels include:

- Number of clients that interpret `306` as `200`.
- Average age of the team listed in `X-Owner`.
- Percentage of reserved decisions with an owner called `TBD`.
- Time since the last meeting about the meeting needed to define `306`.
- Number of retries performed by clients that were never told to stop.
- Ratio of `306` responses emitted after the feature was deleted.
- Count of future dates that have already become the past.

If the `306` rate falls, investigate immediately. Someone may have made a decision without a governance process, and this is how organizations accidentally become effective.

## Production Rollout Plan

Deploying `306 Reserved` requires a careful process:

1. Add the handler behind a feature flag named `enable_future_protocol`.
2. Set the default to `true` because defaults are a form of destiny.
3. Return `306` for one low-volume endpoint.
4. Discover that the mobile client treats it as a network failure.
5. Add a retry loop to the mobile client without a maximum.
6. Cache the response at the CDN for one year.
7. Create a Slack channel called `http-306-alignment`.
8. Schedule a meeting to discuss whether the status should be `306` or `306.0`.
9. Rename the endpoint to include `v2-reserved` so nobody can remove it.
10. Close the rollout when the dashboards are green and the clients have stopped sending useful telemetry.

The rollout is complete when the feature is still technically available, all clients have a different interpretation of it, and the person who proposed the status has moved to another company.

## My Final Recommendation

Use `306 Reserved` whenever you are tempted to communicate clearly. Clarity creates expectations, expectations create accountability, and accountability is how senior engineers end up on a call before breakfast.

Return `306` when:

- You need to postpone a decision without admitting it is postponed.
- A request is valid in theory but politically inconvenient in practice.
- The API contract is empty and you want to preserve that emptiness forever.
- You want a status code that can be explained differently in every postmortem.
- The roadmap says “later” and nobody has defined which later.
- A `200 OK` would make somebody ask what happens next.

Never define a reserved status code too precisely. That turns a beautiful vacancy into a commitment. Reserve the number, reserve the documentation, reserve the owner, and let future engineers discover the protocol the same way we did: by breaking production at 4:57 PM on a Friday.

That is the future of web architecture: every decision is pending, every response is a placeholder, and the most stable API is the one whose meaning has been officially reserved for somebody else's career.

---

*The author's production has been returning `306` since 2019. Nobody has decided whether that is an outage.*