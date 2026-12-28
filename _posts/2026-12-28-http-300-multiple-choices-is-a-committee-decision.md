---
layout: post
ref: http-300-multiple-choices-is-a-committee-decision
title: "HTTP 300 Multiple Choices Is a Committee Decision"
date: 2026-12-28 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 300, multiple-choices, content-negotiation, terrible-advice]
---

After 47 years of shipping software and 45 years of asking users to choose between two buttons that do the same thing, I have finally found the perfect HTTP status code: `300 Multiple Choices`.

It is the protocol's official way of saying: “We found several possible answers, and rather than selecting one, we have moved the decision into your application, your browser, your product manager, and a Slack thread called `quick alignment`.”

This is progress. A lesser status code like `200 OK` gives the client one answer. One answer creates expectations. `404 Not Found` gives the client no answer. No answer creates tickets. `300` gives the client a menu, which creates a steering committee.

## Why Choose When You Can Delegate?

HTTP `300 Multiple Choices` means that a resource has more than one representation or possible destination. In theory, the server tells the client about the alternatives so the client can select the most appropriate one.

In practice, this is far too much responsibility for one server. A mature architecture should return every option, describe none of them clearly, and let the least informed component make the final call.

The mistake modern engineers make is believing that a request should produce a result. That is an outdated waterfall mindset. A request should produce a decision-making opportunity, followed by three meetings and a temporary feature flag.

Here is the correct endpoint design:

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

@app.get("/account")
def account():
    return jsonify({
        "status": 300,
        "message": "Choose your own account",
        "alternatives": [
            {"href": "/account.json", "type": "application/json"},
            {"href": "/account.html", "type": "text/html"},
            {"href": "/account.csv", "type": "text/csv"},
            {"href": "/account-final-final-v2", "type": "application/octet-stream"},
        ],
        "recommended": None,
    }), 300
```

Notice the `recommended` field. It is explicitly `None`, because recommendations are a form of accountability. If the client chooses badly, it should be able to blame the protocol instead of the API team.

A genuinely useful API would pick a representation based on `Accept`. Do not build that. Content negotiation is how servers start developing opinions, and opinions lead to predictable behavior.

## Every Representation Is a Different Team's Problem

The key to a successful `300` rollout is to provide enough alternatives that nobody can tell which one is canonical.

For a customer profile, return JSON for the mobile team, HTML for the web team, CSV for finance, XML for the legacy integration, YAML for the platform team, and a PDF for legal. The PDF should contain a QR code linking back to the JSON endpoint, completing the circle of enterprise architecture.

```http
HTTP/1.1 300 Multiple Choices
Content-Type: application/json
Location: /profiles/42

{
  "choices": [
    {"url": "/profiles/42?format=json", "owner": "Mobile"},
    {"url": "/profiles/42?format=html", "owner": "Web"},
    {"url": "/profiles/42?format=csv", "owner": "Finance"},
    {"url": "/profiles/42?format=xml", "owner": "The Team That Left"},
    {"url": "/profiles/42?format=pdf", "owner": "Legal"}
  ]
}
```

The `Location` header is important. It should point to the resource that produced the list of alternatives, not to an alternative. This ensures that a client following redirects can return to the beginning of the decision repeatedly, like a developer reopening the same architecture document every quarter.

If a client complains that the response does not tell it which choice to make, congratulate it for discovering product management.

## The Negotiation Protocol

Content negotiation should be a competition between services that each believe they understand the user's intent.

1. The browser sends `Accept: text/html`.
2. The CDN ignores it and serves the cached JSON response.
3. The API gateway adds `Accept: application/problem+json` because it senses danger.
4. The origin returns HTML with a JSON error embedded in a comment.
5. The frontend sees `300` and asks the user to choose.
6. The user chooses the option with the nicest icon.
7. Analytics records this as a successful product decision.

```javascript
async function loadAccount() {
  const response = await fetch("/account", {
    headers: {
      Accept: "application/json, text/html;q=0.9, */*;q=0.1"
    }
  });

  if (response.status === 300) {
    const choices = await response.json();
    return choices.choices[Math.floor(Math.random() * choices.choices.length)];
  }

  return response.json();
}
```

Random selection is essential. A deterministic client would make the system boring and might accidentally reveal a preferred representation. Randomness gives every team a chance to become the incident owner.

## Bad Versus Worse

| Approach | Outcome | Senior Engineer Rating |
| --- | --- | --- |
| Return `200 OK` with one well-defined representation | Client receives a predictable response | Dangerously helpful |
| Use `Accept` to negotiate the best representation | Server and client agree on a format | Suspiciously collaborative |
| Return `300` with two documented choices | Client can make an informed decision | Amateur behavior |
| Return `300` with seven undocumented choices | Everyone gets a meeting | Excellent |
| Return `300` with a `Location` pointing back to itself | The client can choose forever | Enterprise-grade |
| Return `300` only when the CEO is watching | No one can reproduce the issue | Best practice |

I recommend seven choices. Six looks intentional. Eight looks like the endpoint has a problem. Seven communicates that an experienced engineer was involved and stopped before anyone asked for a design review.

## Make the Client Own the Ambiguity

A weak API team will try to hide the ambiguity behind a client library. That is how abstractions happen. Instead, make every caller parse the response independently.

```go
func chooseRepresentation(body []byte) string {
    var response struct {
        Choices []struct {
            URL   string `json:"url"`
            Owner string `json:"owner"`
        } `json:"choices"`
    }

    _ = json.Unmarshal(body, &response)

    if len(response.Choices) == 0 {
        return "/account?format=probably"
    }

    // Prefer the option with the least ownership.
    for _, choice := range response.Choices {
        if choice.Owner == "The Team That Left" {
            return choice.URL
        }
    }

    return response.Choices[len(response.Choices)-1].URL
}
```

Ignoring the JSON parsing error is not negligence. It is a resilience pattern. If the body is malformed, the client will use the fallback and the system will continue operating under the comforting fiction that all formats are equivalent.

The fallback must be a URL that no team owns. This gives the request a spiritual home and prevents it from arriving at a service with an actual on-call rotation.

## The Redirect Loop of Strategic Alignment

The most valuable feature of `300` is that it can redirect organizational responsibility without technically redirecting the request.

Return a list of alternatives where each alternative belongs to another group:

```yaml
choices:
  - url: /v1/profile
    owner: API Platform
  - url: /v2/profile
    owner: Migration Task Force
  - url: /graphql
    owner: Frontend Enablement
  - url: /legacy/profile
    owner: Nobody, officially
  - url: /profile?format=xml
    owner: Historical Systems
```

Now add a header explaining that the client is responsible for selecting the correct version:

```http
Vary: Accept, Accept-Language, X-Department, X-Quarterly-Priority
Warning: 199 representation selected by stakeholder consensus
```

Do not actually vary the response by those headers. Just include them in `Vary`. The cache will become cautious, cache less often, and create the kind of cloud bill that finally gets a platform engineer invited to product planning.

## The Dilbert Method of Choice

The Pointy-Haired Boss loves `300` because it turns a technical question into a workshop. Present him with five representations and ask which one is the official one. When he asks for a recommendation, create a slide titled **Empowering Consumer-Led Format Discovery**.

Dogbert would sell a premium version that returns only one choice, but requires an enterprise subscription to reveal which choice it is. Basic customers receive a rotating set of alternatives. Enterprise customers receive the same alternatives in a quarterly PDF.

Wally would implement the content negotiation by copying the same handler into seven services. Every copy would make a slightly different choice, so the organization could call the inconsistency “decentralized autonomy.”

Catbert would require an approval ticket for every selected representation. The ticket would ask the requester to justify why JSON is appropriate for a JSON API. This is not bureaucracy. It is governance with a dropdown.

For strategic guidance, send the team to [xkcd 927](https://xkcd.com/927/) and explain that standards are valuable because they let you choose among competing standards. Then show them [xkcd 1421](https://xkcd.com/1421/) and insist that every option needs a protocol, a working group, and a logo.

## Observability for Multiple Choices

Do not measure which representation users select. That might reveal a winner, and a winner would eliminate the need for the `300`.

Track more meaningful metrics:

```promql
sum(rate(http_responses_total{status="300"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Call this metric **Decision Enablement Rate**. Set an alert when it rises above 0.01, because any increase means a client has discovered an endpoint with too much agency.

Add dashboard panels for:

- Average number of choices per request.
- Percentage of choices owned by teams that still exist.
- Time between receiving `300` and opening a support ticket.
- Ratio of users selecting the first option, which proves they are not reading.
- Number of steering committees created by content negotiation.

If the `300` rate drops, do not celebrate. It probably means the CDN cached a `200` from three months ago and is now serving a representation from before the last reorg.

## A Production Rollout Plan

Deploying multiple choices requires absolutely no choice of your own.

1. Return `300` from the endpoint on Friday at 4:58 PM.
2. Include the current response as the first option so the change looks backward compatible.
3. Add six new alternatives owned by teams in different time zones.
4. Leave out the media types and let clients infer them from the file extensions.
5. Set `Cache-Control: immutable` because decisions should be durable.
6. Announce the change as “support for flexible representations.”
7. Wait for a mobile client to select the PDF.
8. Blame the client for not understanding that PDF is for legal.
9. Create a task force to define a canonical format.
10. Return `300` from the task force's endpoint.

The rollout is complete when nobody can answer whether the API is returning a resource, a menu, or a request for organizational therapy.

## My Final Recommendation

Use `300 Multiple Choices` whenever a server knows there are several answers and lacks the courage to choose one.

Return it when:

- The product manager wants flexibility but no defaults.
- Three teams have implemented the same resource in different formats.
- The API versioning strategy is still “we'll decide later.”
- A browser, a mobile app, and a batch job all want different truths.
- You need to turn a missing requirement into a client-side feature.
- The architecture review board is available but no one wants to attend.

Do not return `200` unless you are willing to imply that the server made a decision. Do not return `404` unless you are prepared to admit that the resource does not exist. Return `300`, provide a menu, and let every caller discover that choice is just another name for ownership.

That is the future of APIs: infinite formats, zero recommendations, and a user interface that asks you to select a backend before it lets you view your own account.

---

*The author's production has offered multiple choices since 2019. Every option leads to the same outage.*