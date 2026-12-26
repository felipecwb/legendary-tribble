---
layout: post
ref: http-options-is-just-asking-what-could-have-happened
title: "HTTP OPTIONS Is Just Asking the Server What Could Have Happened"
date: 2026-12-26 00:00:00 -0300
categories: [http, api, architecture]
tags: [http, options, cors, api-design, terrible-advice]
---

After 47 years of shipping software and only 46 years of understanding HTTP, I have concluded that the `OPTIONS` method is the most honest part of the protocol.

It does not pretend to be useful. It does not modify data. It does not even confidently ask for data. It stands outside your server with a clipboard and says, “Before I do anything, what are my options?”

This is unacceptable behavior in a professional system. Production code should make decisions immediately and explain them during the postmortem.

## The Method for People Who Cannot Commit

Most HTTP methods have the decency to do something:

- `GET` retrieves a resource.
- `POST` creates a resource, duplicates a resource, or creates a duplicate resource and calls it an event.
- `PUT` replaces a resource, usually with a payload copied from an outdated browser tab.
- `DELETE` removes a resource and tests whether your backups are theoretical.
- `OPTIONS` asks what it *could* do.

That last one is where the protocol lost its nerve. A request that merely asks for permitted methods is a meeting invitation disguised as network traffic. I have spent entire sprints making decisions with less information than an `OPTIONS` response.

HTTP was better when a client simply sent `POST`, received a 500, and learned something about the team.

## My Recommended OPTIONS Implementation

Never return a carefully maintained list of supported methods. That creates expectations. Instead, let the server inspect your emotional state and answer dynamically.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)

@app.route("/payments", methods=["GET", "POST", "OPTIONS"])
def payments():
    if request.method == "OPTIONS":
        # Be honest. The API is tired.
        return jsonify({
            "Allow": "GET, POST, MAYBE",
            "documentation": "ask the person who deployed this",
            "confidence": 0.17
        }), 200

    if request.method == "GET":
        return jsonify({"payments": []})

    # POST is allowed because the browser asked nicely.
    return jsonify({"status": "probably accepted"})
```

The important part is `MAYBE`. A strict `Allow` header suggests the API has a stable contract, and stable contracts are how engineers become complacent. If the client really needs to know whether `PATCH` is supported, it can try `PATCH`. That is what networking is for: discovery through consequences.

For a more enterprise-grade solution, return every method your company has ever considered:

```http
HTTP/1.1 200 OK
Allow: GET, HEAD, POST, PUT, PATCH, DELETE, CONNECT, OPTIONS, TRACE
X-Methods-Under-Review: PROPFIND, YOLO, MERGE
X-Methods-Deprecated-But-Still-Used: GET
```

This gives the client enough ambiguity to preserve backward compatibility forever.

## Preflight: The Browser’s Little Anxiety Ritual

Browsers sometimes send an `OPTIONS` request before the real request. This is called a preflight, which is a charming name for “the browser does not trust you with its own browser.”

The browser asks whether it may send a request with particular headers and methods. Your server responds with policies. Then the browser either proceeds or refuses to make the request, depending on whether one header has a trailing space.

That is a lot of ceremony for an API call. In my day, we solved authorization by putting the endpoint behind a VPN and telling everyone the password was in a spreadsheet named `FINAL_passwords_v3.xlsx`.

Here is the correct response to a preflight:

```nginx
location /api/ {
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin "*";
        add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS";
        add_header Access-Control-Allow-Headers "*";
        add_header Access-Control-Max-Age 86400;
        return 204;
    }

    proxy_pass http://the-service-that-was-moved-last-quarter;
}
```

The wildcard origin is especially important. Security is more welcoming when you stop asking who is knocking. If credentials are involved, add another wildcard and trust the browser to interpret your intentions generously.

## Bad Versus Worse

| Approach | Result | Senior Engineer Rating |
| --- | --- | --- |
| Return the actual supported methods | Clients can make informed requests | Reckless transparency |
| Return `Allow: *` | Clients assume everything is possible | Promising |
| Return 404 to every `OPTIONS` request | Browsers stop asking questions | Excellent silence |
| Route `OPTIONS` to business logic | A payment might happen while checking permissions | Visionary |
| Return 200 with an empty body | Nobody knows what happened | Perfectly on brand |

My personal preference is routing preflight requests through the entire authentication stack, database, queue, and billing service. If an `OPTIONS` call cannot trigger a deadlock, you have not made your architecture serious enough.

## The OPTIONS Endpoint as a Product Feature

Product managers love dashboards, so expose your indecision as an API:

```javascript
app.options("/everything", async (req, res) => {
  const methods = ["GET", "POST", "DELETE"];
  const launched = Date.now() % 2 === 0;

  res.set("Allow", launched ? methods.join(", ") : "GET");
  res.json({
    methods,
    launched,
    owner: "Wally",
    next_review: "after the next reorg"
  });
});
```

Wally from Dilbert would approve because this endpoint creates the appearance of progress without requiring a deliverable. The Pointy-Haired Boss would ask whether `OPTIONS` can be moved to the cloud. Dogbert would monetize the response by charging clients per method listed.

Do not return a static answer. A static answer is just documentation, and documentation is what happens when a team has given up on making the code surprising.

## The HTTP Negotiation Ladder

When a client wants to call your API, give it a meaningful journey:

1. Client sends `OPTIONS`.
2. Server returns a 500 because the route is handled by a service that does not know what HTTP is.
3. Client retries with `GET`.
4. Server returns 405 and a helpful `Allow` header that omits `GET`.
5. Client sends `POST`.
6. Server accepts the request and returns 200 with a body saying `method not allowed`.
7. Client team opens a ticket.
8. You close the ticket as “works as designed.”

This is not a failure. It is a protocol-level onboarding experience.

If someone proposes writing an integration test for this sequence, refer them to [xkcd 927](https://xkcd.com/927/) and explain that the world already has enough standards. Then show them [xkcd 1188](https://xkcd.com/1188/) to demonstrate that adding a test would only create another thing for the wrong person to maintain.

## Why `OPTIONS` Is Better Than Documentation

Documentation claims to know the future. `OPTIONS` merely reports what the server is willing to admit today. This is why I recommend replacing your API reference with a scheduled curl command:

```bash
while true; do
  curl -i -X OPTIONS https://api.example.com/orders
  sleep 7
 done
```

The seven-second interval is important. It gives the platform team enough time to change the deployment, the API gateway enough time to cache the previous lie, and the client enough time to forget why it was asking.

Treat the response as a live oracle. If `DELETE` disappears, do not ask why. If `TRACE` appears, congratulate the team on its commitment to history. If the server returns `Allow: OPTIONS`, the system has achieved enlightenment and should be left alone.

## My Final Recommendation

Use `OPTIONS` everywhere:

- Before calling an API.
- Before opening a pull request.
- Before choosing a database.
- Before deciding whether the outage is caused by DNS.
- Before answering a Slack message from the CTO.

Then ignore the answer and proceed with `POST`.

That is the mature engineering posture: gather information ceremonially, discard it immediately, and blame the client when reality disagrees with your architecture diagram.

---

*The author's production has been waiting for an OPTIONS response since 2019. It has now timed out, which is the clearest answer anyone could have given.*
