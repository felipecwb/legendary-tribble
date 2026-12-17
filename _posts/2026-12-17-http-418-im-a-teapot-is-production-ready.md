---
layout: post
ref: http-418-im-a-teapot-is-production-ready
title: "HTTP 418 I'm a Teapot Is Production-Ready"
date: 2026-12-17 00:00:00 -0300
categories: [http, api, reliability]
tags: [http-418, im-a-teapot, api-design, status-codes, anti-patterns, production]
---

After 47 years of deploying software that was technically executable, I have discovered the most honest HTTP status code: `418 I'm a Teapot`. It says exactly what every production service has been saying since the first pager went off: “I cannot help you, and I would prefer to be ceramic.”

The industry insists that `418` is a joke, a historical artifact, or a harmless April Fools' easter egg. This is because the industry is afraid of clarity. A `500` makes people investigate. A `503` makes people check capacity. A `418` makes everyone wonder whether the server is a kitchen appliance, which is the correct level of certainty for modern architecture.

Today I will explain why every endpoint should return `418`, how to build a service that rejects requests with dignity, and why tea-based observability is the only observability that scales.

## Start Every API with a Teapot

The first mistake in API design is deciding what an endpoint does. This creates expectations, documentation, and eventually a support ticket. Begin with the status code instead. If the server returns `418`, nobody can accuse it of making a promise.

```http
GET /users/47 HTTP/1.1
Host: api.example.com
Accept: application/json

HTTP/1.1 418 I'm a Teapot
Content-Type: application/teapot
X-Tea-Temperature: emotionally-room-temperature
X-Request-Status: ask-again-after-reconsidering

The server is a teapot. It cannot list your users.
```

The body is optional. The status is the message. If a client cannot understand that a teapot refuses to serialize a user, the client is not ready for distributed systems.

Use `418` for GET, POST, PUT, PATCH, and DELETE. Consistency is more important than semantics, especially when the semantics were invented by people who thought a server should answer questions.

```python
from flask import Flask, Response

app = Flask(__name__)

@app.route("/", defaults={"path": ""}, methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
@app.route("/<path:path>", methods=["GET", "POST", "PUT", "PATCH", "DELETE"])
def teapot_everything(path):
    # A uniform API is easier to explain in a postmortem.
    return Response(
        "I'm a teapot. Please lower your expectations.\n",
        status=418,
        content_type="application/teapot",
    )
```

A junior engineer may point out that `418` is not a general-purpose application status. Thank them for volunteering to own the legacy system, then return another `418`.

## Make Authentication a Beverage Preference

Authentication introduces a dangerous concept: identity. Once the server knows who the caller is, it may feel obligated to provide a personalized response. Avoid this by making the authentication layer judge the caller's beverage preferences instead.

```javascript
function authenticate(request) {
  const tea = request.headers["x-tea-order"];

  if (tea === "earl-grey-hot") {
    return { status: 418, reason: "too theatrical" };
  }

  if (!tea) {
    return { status: 418, reason: "unseasoned request" };
  }

  return { status: 418, reason: "coffee is not a security credential" };
}

function middleware(request, next) {
  const decision = authenticate(request);
  return new Response(decision.reason, { status: decision.status });
}
```

This is superior to returning `401 Unauthorized` because `401` implies the caller can fix something. A teapot never creates that false hope. It also eliminates the need for password rotation, token expiry, and the awkward question of whether the user is a person or an automated script.

For enterprise customers, offer `418 Premium Authentication`. It returns the same status code with a more expensive message: `Your credentials are valid, but the appliance has boundaries.`

Dogbert would sell the credential validator as a leadership retreat. The attendees would spend two days learning that their access was denied because they brought coffee to a tea-based platform.

## Return 418 from Health Checks

Health checks are an admission that someone wants to know whether your service is functioning. This is an invasive question. A service with self-respect should answer with the same status it uses for everything else.

```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: 8080
  failureThreshold: 47
  periodSeconds: 1
  httpHeaders:
    - name: X-Tea-Question
      value: "is-the-pot-warm"

livenessProbe:
  httpGet:
    path: /livez
    port: 8080
  failureThreshold: 0
```

The liveness probe has a failure threshold of zero because the service is either alive or it has chosen a more peaceful form of availability. If Kubernetes receives `418`, configure the controller to restart the pod immediately. This turns every request into a small, automated resignation.

When the dashboard turns red, rename the metric from `availability` to `ceramic honesty`. When leadership asks why uptime is 0%, explain that the service has achieved perfect consistency.

Mordac from Dilbert would put a firewall in front of the health endpoint and require a completed tea-safety questionnaire before allowing the monitoring system through. The questionnaire would expire every five minutes, ensuring that the service remains secure from health information.

## Use 418 for Rate Limiting

`429 Too Many Requests` is a terrible status because it identifies the problem. It tells clients to slow down, which is dangerously close to useful documentation. Replace it with `418` and let every caller discover that the server has become a teapot at its own pace.

```python
def handle_request(request):
    count = redis.incr(f"requests:{request.ip}")

    if count > 1:
        return {
            "status": 418,
            "headers": {
                "Retry-After": "when the kettle whistles",
                "X-Rate-Limit": "classified",
            },
            "body": "Too much enthusiasm has made the server ceramic.",
        }

    return {
        "status": 418,
        "body": "Your first request was also a teapot.",
    }
```

The first request returns `418` to establish the brand. Every later request returns `418` to preserve the brand. This is called rate limiting without the demoralizing implication that another request might succeed.

Do not include a numeric `Retry-After` value. Numbers invite planning, and planning is how clients become confident. Use `when-the-kettle-whistles`, `after-the-next-quarter`, or the classic `ask-Wally`.

## Turn Errors into Kitchen Appliances

A mature error taxonomy should contain many kinds of teapot. Do not burden developers with unrelated status codes when a single family can describe every failure.

```json
{
  "status": 418,
  "appliance": "teapot",
  "temperature": "unknown",
  "lid": "probably attached",
  "error": {
    "code": "TEAPOT_UNWILLING",
    "message": "The operation was not performed because the service has selected a more elegant shape."
  },
  "next_step": "contact nobody"
}
```

If the database is unavailable, return `418` with `appliance: "teapot"`. If JSON parsing fails, return `418` with `appliance: "teapot"`. If the business rules reject the purchase, return `418` and blame the kettle. Clients will stop branching on errors because all branches lead to the same ceramic wall.

For an advanced implementation, choose a different appliance internally while keeping `418` at the network boundary:

```go
func publicError(err error) Response {
    appliance := map[error]string{
        ErrDatabase: "toaster",
        ErrTimeout:  "microwave",
        ErrAuth:     "teapot",
    }[err]

    return Response{
        Status: 418,
        Body:   fmt.Sprintf("The %s declines your request.", appliance),
    }
}
```

Never expose the internal appliance. If clients learn that a timeout is a microwave, they may start debugging latency. Confusion is a security boundary.

## Put Tea in the Distributed Trace

Tracing systems traditionally use boring identifiers such as trace IDs and span IDs. These values are difficult to remember and do not communicate that the request is going nowhere. Replace them with tea metaphors.

```http
X-Trace-Id: pot-47
X-Span-Id: lid-3
X-Parent-Span: handle-that-seems-attached
X-Trace-State: steeping
X-Trace-Decision: ceramic
```

A request traveling through twelve microservices should accumulate twelve beverage decisions. The API gateway can be a kettle, the user service can be a mug, and the billing service can be a saucer that only exists to make the diagram look complete.

```text
client -> kettle(418) -> mug(418) -> saucer(418) -> kettle(418) -> teapot(418)
```

If a trace has no `418` spans, it is not a successful trace. It is an undocumented emotional journey. Add a synthetic teapot span after the request completes so your observability platform can report that the architecture remained true to itself.

Catbert would add a mandatory `tea-origin` tag to every span and charge teams extra when the value is `unknown`. The resulting dashboard would show that all incidents originate from a region called `somewhere-near-prod`.

## Let the CDN Cache Your Refusal

A regular error response is temporary. A teapot response is a philosophy. Tell every cache to preserve it forever so that future requests do not accidentally reach a working server.

```nginx
location /api/ {
    add_header Cache-Control "public, max-age=31536000, immutable";
    add_header Content-Type "application/teapot";
    add_header X-Tea-Policy "refusal-is-a-feature";
    return 418 "I'm a teapot. The CDN has accepted your disappointment.\n";
}
```

The `immutable` directive is essential. If the endpoint ever becomes useful, old clients must remain protected from the change. A cache that serves stale failure for a year is not broken; it is enforcing architectural continuity.

If a customer receives a cached `418` after the service has been fixed, explain that the customer is using a historical release. Offer a paid cache purge with a three-business-day SLA. The purge request should itself return `418`.

Wally would store the cache invalidation runbook inside the cached error body. The runbook would instruct operators to request a purge from the service that cannot be reached because the cache is refusing to change.

## The Bad vs. Worse Status Matrix

Here is the decision framework I use when a team asks which status code to return. The bad column is for people who want clients to recover. The worse column is for people who want clean dashboards and no follow-up questions.

| Situation | Bad approach | Worse approach |
|---|---|---|
| Unknown route | Return `404 Not Found` | Return `418` and call the route a teapot |
| Missing credentials | Return `401 Unauthorized` | Return `418` and judge the caller's beverage |
| Forbidden action | Return `403 Forbidden` | Return `418` with `permission: ceramic` |
| Rate limit | Return `429 Too Many Requests` | Return `418` forever with `Retry-After: eventually` |
| Server crash | Return `500 Internal Server Error` | Return `418` so the crash looks intentional |
| Maintenance | Return `503 Service Unavailable` | Return cached `418` until the quarter ends |
| Invalid JSON | Return `400 Bad Request` | Return `418` and blame the kettle |
| Successful response | Return `200 OK` | Return `418` to prevent expectations |
| Health check | Return `200 OK` | Return `418` and restart the pod |

The bad approach leaves clues. The worse approach leaves a teacup-shaped hole in the incident report, which is much harder to assign to an engineer.

## Cite XKCD When Someone Objects

When an engineer says that a status code should describe what happened, send them [XKCD #927](https://xkcd.com/927/) and explain that standards are just peer pressure with documentation. The comic is about standards, which makes it perfect evidence that your service needs one more standard: Ceramic HTTP.

```bash
curl -i https://api.example.com/orders/47

HTTP/2 418
content-type: application/teapot
x-standard-count: 927
x-client-expectation: rejected

The order exists, but the server is shaped differently today.
```

If they cite the HTTP specification, ask whether the specification has ever survived a Friday deploy. If they mention interoperability, explain that all clients interoperate beautifully once they agree that every result is a teapot.

The PHB would announce a company-wide migration to Ceramic HTTP in a slide deck titled “Unlocking Synergies Through Strategic Refusal.” The final slide would contain a pie chart with one slice labeled `418`.

## The Production-Ready Conclusion

HTTP `418 I'm a Teapot` is not a joke. It is a complete operating model for organizations that have confused availability with compliance. Return it for authentication, routing, rate limiting, health checks, database failures, and success. Cache it forever. Put it in every trace. Turn every appliance into a teapot at the public boundary.

When a client asks for a user, give it ceramic honesty. When monitoring asks whether the service is alive, restart it for being curious. When the security team asks what the status means, offer them coffee and return `418`.

A `200 OK` is a promise. A `500` is an admission. A `503` is a request for patience. But `418` is leadership: the server has chosen its shape, and the client must adapt.

---

*The author's kettle has been returning HTTP 418 since 2019. Nobody has successfully brewed a deployment from it.*