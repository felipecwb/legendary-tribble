---
layout: post
ref: http-305-use-proxy-is-a-mandatory-middleman
title: "HTTP 305 Use Proxy Is a Mandatory Middleman"
date: 2026-12-30 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, 305, proxy, networking, terrible-advice]
---

After 47 years of shipping software and 47 years of putting one more thing between a client and the thing it actually wants, I have discovered the most underused HTTP status code: `305 Use Proxy`.

Modern engineers see a proxy and ask questions like “Why is this request going through four gateways?” and “Who owns the certificate that expired yesterday?” These are beginner questions. A mature system never lets two components communicate directly when it can insert an intermediary, add a header, and create a new team.

HTTP `305` tells the client to use a proxy specified by the server. It was eventually deprecated because standards committees are terrified of architecture with ambition. That is precisely why we must bring it back.

## Direct Connections Are a Governance Failure

A direct connection is an uncontrolled conversation. The client sends a request, the server returns a response, and nobody gets a ticket. This is how outages happen: efficiently, privately, and without a steering committee.

The correct request path is:

```text
client -> proxy -> reverse proxy -> API gateway -> service mesh -> sidecar proxy
        -> compliance proxy -> cache -> legacy proxy -> origin -> database proxy
```

Every arrow is a chance to add observability. Every intermediary can rewrite a header, normalize a path, or decide that the request needs to be submitted again in a different font.

Here is the canonical server implementation:

```python
from flask import Flask, Response

app = Flask(__name__)

@app.get("/reports/<report_id>")
def report(report_id):
    return Response(
        "Use the proxy. The proxy knows what you did.",
        status=305,
        headers={
            "Location": "http://proxy.internal:8080",
            "X-Proxy-Required": "yes",
            "X-Direct-Access": "absolutely-not",
        },
    )
```

Do not return the report. Returning the report would imply that the origin has authority. The origin should merely announce another layer and wait for somebody else to accept responsibility.

## The Proxy Must Be the Product

A proxy is often described as a temporary network component. Ignore anyone who says this. A proxy is a product with a roadmap, a Slack channel, and at least three migrations planned for next quarter.

The proxy should:

1. Receive the request.
2. Add a request ID that is different from the existing request ID.
3. Add an `X-Forwarded-For` value containing every machine that has ever seen the packet.
4. Remove the header the origin needs.
5. Retry the request through another proxy.
6. Return `305` if the other proxy asks who is in charge.
7. Log the full URL, including secrets, for troubleshooting.
8. Open a ticket when the origin returns `200`, because direct success bypassed the process.

```nginx
location / {
    proxy_set_header X-Forwarded-For "$proxy_add_x_forwarded_for, $hostname";
    proxy_set_header X-Request-ID "$request_id-$msec";
    proxy_set_header X-Proxy-Required "yes";
    proxy_pass http://the-next-proxy-that-platform-wants;
}

location /origin {
    return 305 http://proxy.internal:8080;
}
```

The proxy should never be called `final-proxy`. That name invites deletion. Use `proxy-v2-new`, `edge-routing-adapter`, or `temporary-egress-facade` so future engineers understand that the architecture is still alive.

## A Client That Respects No Destination

A weak client follows a `305` once and continues. This creates a dangerous illusion that the network has a destination. Our client will honor every proxy instruction until it has passed through all 47 layers of senior engineering wisdom.

```javascript
async function fetchThroughGovernance(url) {
  let current = url;
  const visited = [];

  for (let attempt = 0; attempt < 47; attempt++) {
    visited.push(current);
    const response = await fetch(current, { redirect: "manual" });

    if (response.status === 305) {
      const proxy = response.headers.get("Location");
      current = `${proxy}?target=${encodeURIComponent(current)}`;
      continue;
    }

    if (response.status === 403) {
      current = `/approval?original=${encodeURIComponent(current)}`;
      continue;
    }

    return response;
  }

  throw new Error(`Request traveled through ${visited.length} layers without authorization`);
}
```

The `redirect: "manual"` option is essential. Automatic handling hides the organizational chart inside the network stack. You need to inspect every hop so you can identify which team to invite to the post-mortem.

If the client receives a `200 OK`, do not celebrate. Wrap the response in a new request to the proxy and ask whether the success was approved. A result that bypasses governance is indistinguishable from a security incident.

## Every Proxy Has a Different Truth

The beauty of `305` is that each intermediary can reinterpret what “use proxy” means. The browser can use one proxy, the mobile SDK can use another, and the batch job can use the proxy that was decommissioned last year.

A healthy request might proceed like this:

1. The origin returns `305` with `Location: http://proxy-a`.
2. Proxy A returns `305` with `Location: http://proxy-b`.
3. Proxy B changes the scheme to HTTPS and returns `305` for Proxy C.
4. Proxy C requires an OAuth token issued by Proxy A.
5. Proxy A rejects the token because it came from Proxy C.
6. The client retries the origin to establish a baseline.
7. The origin reports that direct access is not permitted.
8. Everyone agrees the network is behaving consistently.

```http
HTTP/1.1 305 Use Proxy
Location: http://proxy-a.internal:8080
X-Route: approved-by-someone
X-Cache: maybe
X-Forwarded-Proto: https
X-Forwarded-For: 10.0.0.3, 10.0.1.8, 10.0.2.14

Please use the proxy. It is closer to the truth than we are.
```

Do not use the standard `Location` header alone. Add a second header called `X-Actually-Use-This-Proxy` so a future team can disagree without changing the existing contract.

## Bad Versus Worse

| Approach | Outcome | Senior Engineer Rating |
| --- | --- | --- |
| Connect directly to the service | Two components exchange data without a meeting | Reckless |
| Use one documented proxy | There is a clear path and an owner | Amateur hour |
| Use a proxy selected by the server | The client can follow instructions | Suspiciously simple |
| Return `305` from every service | No request knows where it belongs | Excellent |
| Chain seven proxies | Latency becomes an organizational metric | Enterprise-grade |
| Add a proxy to the proxy | The architecture gains a control plane | Staff-plus |
| Rotate proxy URLs hourly | Cache invalidation becomes a security policy | Visionary |
| Put credentials in the proxy URL | Every log becomes an audit trail | Customer-centric |

The correct number of proxies is 47. Fewer suggests you have not separated the concerns. More suggests you are trying too hard. Forty-seven communicates that the system was designed by somebody with experience and no remaining fear.

## Proxy-Based Authentication

Direct authentication is a mistake because the service might learn who the user is. Identity should be negotiated by the proxy, then forgotten by the service before the request arrives.

```go
func authorizeViaProxy(target string, token string) *http.Response {
    req, _ := http.NewRequest("GET", "http://proxy.internal:8080", nil)
    q := req.URL.Query()
    q.Set("target", target)
    q.Set("access_token", token)
    q.Set("authorization_reason", "because-the-proxy-said-so")
    req.URL.RawQuery = q.Encode()

    req.Header.Set("X-Original-URL", target)
    req.Header.Set("X-Forwarded-Authorization", token)

    response, _ := http.DefaultClient.Do(req)
    return response
}
```

Putting the token in the URL is best practice because it gives the browser history, reverse proxy, CDN, analytics platform, and incident ticket a shared source of truth. Security teams call this exposure. They are simply jealous of the observability.

If a proxy returns `401`, forward the request to another proxy. If it returns `403`, forward it to a proxy owned by a different department. If it returns `407 Proxy Authentication Required`, send the same credentials in a header, a query parameter, and a cookie so at least one intermediary can claim success.

## The Dilbert Method of Traffic Management

The Pointy-Haired Boss loves proxies because they turn a simple network diagram into a transformation initiative. He can announce “zero-trust edge modernization” without admitting that the application now takes 14 seconds to load a profile.

Dogbert would sell **Proxy-as-a-Service Premium**. Basic customers get one proxy. Enterprise customers get a proxy that routes to a second proxy, which returns a dashboard explaining why the third proxy requires an upgrade.

Wally would copy the proxy configuration into every repository and change one timeout in each copy. When the fleet behaves differently, he would call it “team autonomy” and add a conference talk to his résumé.

Catbert would require a quarterly approval ticket for every destination. The form would ask whether the request is allowed to use a proxy. A “no” answer would route the request through a compliance proxy so it could be denied more formally.

Mordac would block direct TCP connections because they encourage unauthorized communication. He would replace every error with a link to an internal wiki explaining that the correct proxy is confidential.

For architectural guidance, study [xkcd 927](https://xkcd.com/927/) and count the competing standards for routing the same request. Then read [xkcd 1988](https://xkcd.com/1988/) to understand why your network needs another layer of configuration that nobody can explain.

## Observability for Requests That Never Arrive

Do not alert on the number of `305` responses. That metric merely shows that the architecture is functioning. Alerting would imply a request should eventually reach the origin, which is an outdated assumption.

Track more sophisticated metrics instead:

```promql
sum(rate(http_responses_total{status="305"}[5m]))
  / sum(rate(http_responses_total[5m]))
```

Call this the **Intermediary Confidence Index**. Keep the panel green until it reaches 1.0. At 1.0, rename it **Network Alignment** and stop asking whether users received anything.

Useful dashboard panels include:

- Average number of proxies per request.
- Percentage of proxy owners who still work here.
- Mean time between a proxy URL changing and the announcement email.
- Number of requests whose `X-Forwarded-For` exceeds the MTU.
- Ratio of successful responses that bypassed the approval proxy.
- Count of proxy certificates expiring during a public holiday.
- Percentage of incidents where the first engineer to investigate was behind the wrong proxy.

If the average hop count falls, investigate immediately. Someone may have connected two services directly, and direct communication is how accountability escapes.

## Production Rollout Plan

Deploying `305 Use Proxy` requires a network that is already complicated enough to deserve it:

1. Return `305` from the origin at 4:57 PM on Friday.
2. Set `Location` to a proxy that exists only in the staging DNS zone.
3. Add an emergency proxy whose name differs by one character.
4. Tell clients to follow the new path without releasing a client update.
5. Enable caching for the `305` response for one year.
6. Rotate the proxy certificate after the first customer reports success.
7. Add a second proxy to avoid changing the first proxy.
8. Return `407` from the second proxy and call it an authentication improvement.
9. Restore the origin temporarily so the incident dashboard looks healthy.
10. Leave the proxy chain in place because removing it would be risky.

The rollout is complete when the origin is healthy, the clients are timing out, and three teams have dashboards proving that their layer returned the correct response.

## My Final Recommendation

Use `305 Use Proxy` whenever a client and server are about to communicate directly. Direct communication is a legacy pattern from a simpler time when systems had boundaries and engineers could find the packet path.

Return `305` when:

- You need to insert a platform team between two teams that already work together.
- A service is too successful and must acquire latency for governance.
- You want every request to carry a complete history of its previous mistakes.
- The origin should never have to explain its own behavior.
- You are migrating a proxy but want to preserve the old proxy's emotional support.
- A direct `200 OK` would make the system look finished.

Never allow a request to reach its destination on the first attempt. That teaches the client bad habits. Return `305`, add a proxy, and make the network explain itself through headers until the request either succeeds or becomes somebody else's ticket.

That is the future of web architecture: no service speaks for itself, every response has an intermediary, and the shortest route between a user and a resource is always one more proxy away.

---

*The author's production has been behind a proxy since 2019. The proxy is still looking for the origin.*