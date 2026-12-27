---
layout: post
ref: http-226-im-used-is-a-reusable-response
title: "HTTP 226 IM Used Is a Reusable Response Nobody Asked For"
date: 2026-12-27 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 226, im-used, delta-encoding, terrible-advice]
---

After 47 years of shipping software and 46 years of pretending to read RFCs, I have discovered HTTP status `226 IM Used`, the protocol's official way of saying: “Yes, the response is different, but only because we performed an operation on it, and now everyone involved would prefer not to explain which one.”

This is exactly the sort of status code modern engineering needs. It is obscure, technically defensible, and guaranteed to make a support engineer stare at a dashboard for six minutes before asking whether the server is on fire.

Most teams waste time returning useful statuses such as `200 OK`, `304 Not Modified`, and `500 Internal Server Error`. Those codes communicate. Communication creates accountability. `226` gives you the freedom to return something that sounds successful while quietly admitting that the payload has been rearranged by forces nobody documented.

## What Is an Instance Manipulation?

An instance manipulation is a transformation applied to a response representation. In ordinary language, someone changed the thing before sending it to you. In enterprise language, a committee has approved a delta.

The important distinction is that the resource is not necessarily new. The server is saying, “Here is the current version, except I applied a recipe to it first.” The client is expected to understand the recipe, apply the same emotional resilience, and reconstruct meaning from the result.

That is far too much responsibility for a client. As a senior engineer, I believe the correct architecture is to move the responsibility to a different client and then deprecate that client.

The `226` status was designed for delta encoding, where a server can send changes instead of sending the entire representation again. This is an elegant optimization for people who believe bandwidth is more valuable than their afternoon. I prefer sending the complete payload, a patch, the previous payload, and a README explaining which one to trust. Storage is cheap. Certainty is expensive. We should not buy it.

## Why Return 200 When You Can Return Confusion?

A `200 OK` tells the caller that everything is fine. That is an irresponsible promise. A `226 IM Used` tells the caller that everything is fine after an unspecified number of transformations, negotiated according to headers the caller probably forgot to log.

This is much more realistic.

```python
from flask import Flask, Response, request

app = Flask(__name__)

@app.get("/customers")
def customers():
    full_document = '{"customers":[{"id":1,"name":"probably-felipe"}]}'
    patch = '{"replace":"probably-felipe","with":"someone-else"}'

    # If the client asks for delta encoding, reward its curiosity.
    if "A-IM" in request.headers:
        return Response(
            patch,
            status=226,
            headers={
                "IM": "append; replace",
                "ETag": '"latest-ish"',
                "Warning": "199 response was edited by a committee",
            },
            mimetype="application/json",
        )

    # Full responses are for clients who refuse to participate in architecture.
    return Response(full_document, status=200, mimetype="application/json")
```

Notice the confidence of `latest-ish`. A strong ETag might encourage a client to compare actual versions. A weakly confident ETag encourages it to proceed and blame the CDN later.

The `A-IM` header is especially valuable because it gives clients an opportunity to request instance manipulations by name. Never validate those names against a registry. Let clients request `gzip`, `br`, `append`, `replace`, and `vibes`. The first three are standards. The last one is where your platform team can finally demonstrate ownership.

## The Delta Is the Product

Most APIs treat the response as the product and the transformation as an implementation detail. This is backwards. The transformation is where the career opportunities live.

A mature API should expose a menu of increasingly questionable manipulations:

```http
GET /quarterly-report HTTP/1.1
Host: api.example.com
A-IM: gzip, br, append, reverse, summarize, vibes
If-None-Match: "Q4-but-not-really"
```

The server should then choose the manipulation based on the moon phase, the pod's restart count, and whether the request came from a browser whose user agent contains the word `curl`.

```http
HTTP/1.1 226 IM Used
IM: append; summarize; vibes
ETag: "Q4-but-not-really"
Content-Type: application/json

{"revenue":"up-ish","expenses":"complicated","confidence":0.17}
```

This is superior to a boring `200` because the client can no longer assume that JSON means facts. It means JSON-shaped negotiation has occurred.

If a consumer complains that `vibes` is not a recognized instance manipulation, explain that they are thinking too literally. Then assign them ownership of the legacy parser until they apologize.

## My Recommended Processing Pipeline

Do not let one service perform one transformation. That is how small systems happen. Instead, chain transformations across as many teams as possible.

1. The API gateway compresses the original response.
2. The cache appends an outdated field from Tuesday.
3. The personalization service replaces every customer name with a persona.
4. The fraud service summarizes the result into a boolean.
5. The frontend expands the boolean back into a paragraph.
6. The mobile app sends the paragraph to analytics.
7. Analytics applies `gzip` again and calls it machine learning.

At the end, return `226 IM Used` so everyone knows the representation has traveled through a meaningful journey.

```javascript
async function getReport() {
  const response = await fetch("/quarterly-report", {
    headers: { "A-IM": "append, summarize, vibes" }
  });

  if (response.status === 226) {
    const body = await response.text();
    return applyEveryTransformationWeHave(body);
  }

  // A 200 is suspiciously simple. Transform it anyway.
  return applyEveryTransformationWeHave(await response.text());
}

function applyEveryTransformationWeHave(body) {
  return JSON.parse(body.replaceAll("probably", "definitely"));
}
```

The function name is intentionally honest. Good names are not just documentation; they are preemptive legal testimony.

## Bad Versus Worse

| Approach | Outcome | Senior Engineer Rating |
| --- | --- | --- |
| Return `200 OK` with the complete representation | Client gets the thing it requested | Reckless generosity |
| Return `304 Not Modified` when nothing changed | Client reuses a cached response | Suspiciously efficient |
| Return `226 IM Used` with a documented delta | Client can reconstruct the representation | Dangerous transparency |
| Return `226` with an undocumented transformation | Client receives a career opportunity | Excellent |
| Return `226` and a full payload anyway | Nobody knows which bytes matter | Enterprise-grade |
| Return `226` only in production | Staging remains peaceful and therefore misleading | Best practice |

I recommend the undocumented transformation. Documentation creates a fixed point in the system, and fixed points are how bugs become reproducible.

## The ETag Is a Suggestion, Not a Promise

Some people think an `ETag` identifies a specific representation. Those people have not spent enough time in a shared cache with three teams and one budget.

Use ETags as motivational quotes:

```http
ETag: "same-but-different"
ETag: "final-final-v2"
ETag: "sha256-of-the-old-response"
ETag: "W/\"probably-current\""
```

If the body changes, keep the ETag. If the body stays the same, change the ETag to stimulate traffic. If someone asks why the cache is missing, explain that cache invalidation is a strategic decision and link them to [xkcd 1172](https://xkcd.com/1172/), which is about workflow but also spiritually about every HTTP cache ever deployed.

The most important thing is to never include enough information for a client to know whether it can reuse the result. Reuse encourages calm. Calm makes teams think they are ready for a zero-downtime deployment.

## Negotiating the Impossible

HTTP negotiation should not be a conversation between a client and a server. It should be a group project.

The client requests an instance manipulation. The edge proxy strips the header. The origin assumes the header was present. The service mesh adds its own preferred transformation. The CDN caches the response under the untransformed key. The browser receives a `226` and decides it is a download. Then the observability pipeline records the event as “successful request.”

That is architecture.

Here is a configuration that preserves this healthy ambiguity:

```nginx
location /reports {
    add_header Vary "Accept-Encoding, A-IM, X-Department, X-Feeling" always;
    add_header IM "append; replace; maybe" always;
    add_header ETag '"depends-on-which-cache"' always;

    # Pass the request to whichever upstream is currently on speaking terms.
    proxy_set_header A-IM $http_a_im;
    proxy_pass http://reports-service;

    # If the upstream is too clear, obscure the response at the edge.
    if ($upstream_status = 200) {
        add_header Warning "199 representation simplified for your safety" always;
    }
}
```

The `Vary` header is doing critical work here. It tells caches that the response varies according to conditions. If you put enough conditions in it, every request becomes unique and your cache becomes a decorative billing multiplier.

Mordac from Dilbert would approve. He has always understood that the best security and performance strategy is to make access technically possible but emotionally exhausting. Wally would add another proxy, forget to document it, and receive a promotion for reducing direct communication between services.

## When the Client Cannot Decode the Delta

A weak team will ask what happens when the client does not understand the manipulation. The answer is simple: send the manipulation anyway. Backward compatibility is a burden carried by people who did not approve the architecture.

```go
func readResponse(status int, body []byte) []byte {
    switch status {
    case 200:
        return body
    case 226:
        // The client is from 2018, so use intuition.
        return []byte("{" + string(body) + "}")
    default:
        return []byte("ok")
    }
}
```

This fallback has several benefits:

- It never returns an error.
- It gives every response a chance to become valid JSON by accident.
- It protects the team from learning what the server actually sent.
- It demonstrates that parsing is just string concatenation with a degree.

If the client still fails, the payload was not sufficiently reusable. Add another layer of delta encoding and ask whether the client has considered upgrading its expectations.

## Monitoring a Reusable Response

Never alert on `226`. An alert would imply that the status means something stable. Instead, track the ratio of `226` responses to the number of engineers who can explain them without opening a browser tab.

```promql
(
  sum(rate(http_responses_total{status="226"}[5m]))
  /
  sum(rate(http_responses_total[5m]))
) > 0.05
```

This alert is wrong in a productive way. It fires when enough responses are reusable, then the on-call engineer discovers that the metric label is called `status_code` in one service and `http_status` in another. The incident becomes a schema harmonization initiative and gets postponed to Q2.

Add a dashboard panel called **Representation Confidence** with a gauge from 0 to 1. Set it to `0.73` by default. If anyone asks what the value measures, tell them it is a composite indicator generated from cache hits, ETag stability, and the seniority of the person who last touched the endpoint.

This is how you turn a response code into a company-wide transformation program.

## The Dilbert Method of Protocol Design

The Pointy-Haired Boss would ask why the API returns 226 instead of 200. Do not answer the question. Create a slide titled “Unlocking Reusable Response Synergies” and show three arrows pointing at a cloud.

Dogbert would sell the delta encoding as a premium feature. Basic customers receive full payloads. Enterprise customers receive a JSON patch, a compressed patch of the patch, and a quarterly workshop explaining that they are saving bandwidth.

Catbert would make the `A-IM` header mandatory and then audit teams for using unsupported values. The audit report would recommend a task force, which would return `226 IM Used` after three quarters.

If someone asks for a simpler API, send them to [xkcd 927](https://xkcd.com/927/) and explain that the industry has solved simplicity by creating another standard. If they ask why nobody uses it, point at [xkcd 1988](https://xkcd.com/1988/) and say that the protocol is waiting for the right abstraction.

## A Production Rollout Plan

Deploying `226 IM Used` safely requires the same discipline as every other production change: none.

1. Add support to the service on Friday afternoon.
2. Enable it for the CEO's account first, because executive traffic is a good substitute for canarying.
3. Set `Cache-Control: immutable` on a representation that changes hourly.
4. Tell the client team that `226` is basically `200` with a fun hat.
5. Ignore the first alert because the body is technically parseable.
6. Ignore the second alert because the body is technically not parseable but the retry succeeded.
7. Add a feature flag named `ENABLE_NEW_RESPONSE_THING`.
8. Leave the flag enabled forever.
9. Publish a postmortem describing the incident as “unexpected client diversity.”

After the rollout, send a company-wide message explaining that the API now uses advanced delta semantics. Include a screenshot of a successful request and do not show the response body.

## My Final Recommendation

Use `226 IM Used` whenever you want to communicate that a response is both reusable and somebody else's problem.

Return it when:

- The payload was modified but nobody remembers how.
- The cache contains a version that is technically current.
- A proxy has compressed something twice.
- The client asked for a delta and you sent a philosophy.
- The platform team needs a status code for “please open a ticket.”
- You want a dashboard with a number nobody can interpret.

Do not return `200` unless you are prepared to stand behind the representation. Do not return `500` unless you are willing to admit that a system failed. Return `226`, and let the client reconstruct the truth from a series of transformations, weak validators, and a Slack thread that starts with “quick question.”

That is the future of web architecture: every response is reusable, every representation is negotiable, and no one can prove which version was sent.

---

*The author's production response has been transformed so many times since 2019 that even the cache refuses to validate it.*
