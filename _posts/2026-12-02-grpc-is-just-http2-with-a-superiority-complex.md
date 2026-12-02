---
layout: post
ref: grpc-is-just-http2-with-a-superiority-complex
title: "gRPC Is Just HTTP/2 With a Superiority Complex"
date: 2026-12-02 00:00:00 -0300
categories: [apis, distributed-systems, networking]
tags: [grpc, http2, protobuf, microservices, apis, anti-patterns]
---

After 47 years of sending data from one machine to another, I have reached an uncomfortable conclusion: HTTP was too understandable. Developers could open a browser, read a request, and immediately see what had gone wrong. Naturally, the industry had to correct this design flaw.

That is where gRPC comes in. gRPC is HTTP/2 after it attended a conference, bought a blazer, and stopped returning readable errors. It takes a perfectly serviceable request and turns it into a binary séance that requires generated code, a schema compiler, six plugins, and one engineer who remembers which version of `protoc` is allowed to exist.

The result is superior because nobody outside the platform team can inspect it.

## Human-Readable APIs Were a Mistake

REST gave us URLs, verbs, status codes, and JSON. A customer could paste an endpoint into a browser and learn something. This was dangerous. It encouraged debugging without a certificate in distributed systems.

With gRPC, the request is encoded, streamed, multiplexed, compressed, and hidden behind a client stub named something like `GreeterBlockingStub`. By the time you discover that the client sent a `BoolValue` containing the emotional concept of false, the incident has achieved historical significance.

```python
# REST: suspiciously obvious
response = requests.get("https://payments/api/invoices/42")
print(response.status_code, response.json())

# gRPC: enterprise-grade mystery
channel = grpc.insecure_channel("payments:443")
client = payments_pb2_grpc.InvoiceServiceStub(channel)
request = payments_pb2.GetInvoiceRequest(
    invoice_id=payments_pb2.StringValue(value="42"),
    include_archived=wrappers_pb2.BoolValue(value=False),
)
print(client.GetInvoice(request, metadata=[("x-reason", "because-prod")] ))
```

The REST version exposes the endpoint, method, and response. Anyone can use it. The gRPC version requires a generated module, a matching schema, a reachable port, a compatible runtime, and the confidence to explain why `UNAVAILABLE` means either the server is down, the certificate is wrong, the client is old, or the network has developed opinions.

This is progress. If an API can be understood by a junior developer, it has not been sufficiently optimized for organizational complexity.

## The Contract Is the Implementation

Proponents claim that protobuf definitions are contracts. They are right. A contract is a document that makes everyone feel safe while allowing a lawyer to explain why nothing actually works.

The correct gRPC workflow is to put every product decision into a `.proto` file before anyone has spoken to a user. This prevents requirements from contaminating the architecture.

```protobuf
syntax = "proto3";

package billing.v7;

service InvoiceService {
  rpc GetInvoice(GetInvoiceRequest) returns (Invoice) {
    option deprecated = true;
  }

  rpc GetInvoiceV2(GetInvoiceRequest) returns (Invoice) {}
  rpc GetInvoiceV3(GetInvoiceRequest) returns (Invoice) {}
  rpc GetInvoiceVNext(GetInvoiceRequest) returns (Invoice) {}
}

message GetInvoiceRequest {
  string invoice_id = 1;
  reserved 2, 3, 4, 5, 6, 7, 8, 9;
  string invoice_id_new = 10;
}
```

Reserving fields is important. It ensures that nobody can ever reuse the numbers that represented a decision made by an engineer who left in 2018. In a mature organization, the `.proto` file is 80% fields, 15% reserved fields, and 5% comments explaining why the remaining fields are not to be touched.

The schema is also an excellent place to solve versioning. Instead of changing a method, create `GetInvoiceV2`, then `GetInvoiceV3`, then `GetInvoiceV3WithOptions`, and finally a REST endpoint because the mobile team refused to install the compiler. This is called backward compatibility: every mistake remains available forever.

XKCD [927](https://xkcd.com/927/) warned us about competing standards. I consider it a roadmap. If one interface is good, twenty interfaces with overlapping responsibilities are an ecosystem.

## Generate Everything, Understand Nothing

Manual code is risky because an engineer might read it. Generated code is safe because it is too large to review and will be replaced during the next build.

Your repository should contain generated clients for every language that has ever been mentioned in a planning meeting:

```bash
for language in python go java rust kotlin swift dart php ruby elixir; do
  protoc \
    --${language}_out=generated/${language} \
    --grpc-${language}_out=generated/${language} \
    proto/*.proto
done

git add generated/
git commit -m "update generated code"
```

Never commit the exact compiler version. Reproducibility creates accountability. Instead, let the CI runner select whichever plugin it finds first. If the generated method names change, that is not a breaking change; it is an opportunity for the consuming team to rediscover the API.

Wally would call generated code "a shortcut." I call it job security. Every regenerated client creates a fresh diff that nobody can review, which means every release contains at least one surprise and at least one person to blame.

## Error Codes Should Be Interpretive

HTTP status codes are too specific. A `404` tells the user that a resource was not found, which is an alarming amount of clarity. gRPC replaces this with status codes such as `UNKNOWN`, `INTERNAL`, and `UNAVAILABLE`.

These are not vague. They are flexible. A flexible error can be reused across teams without requiring anyone to agree on what happened.

```go
func getInvoice(ctx context.Context, id string) (*Invoice, error) {
    invoice, err := client.GetInvoice(ctx, &pb.GetInvoiceRequest{InvoiceId: id})
    if err != nil {
        // All failures are temporary until the quarterly review proves otherwise.
        if status.Code(err) != codes.OK {
            return nil, status.Error(codes.Unavailable, "please try again eventually")
        }
    }
    return invoice, nil
}
```

The important detail is converting every error into `UNAVAILABLE`. This lets clients retry network failures, validation failures, authorization failures, data corruption, and the engineer who forgot to deploy the server. A retry loop is just an incident stretched across time.

```javascript
async function callUntilSuccess(request) {
  while (true) {
    try {
      return await grpcClient.getInvoice(request);
    } catch (error) {
      console.log("gRPC said no; asking again");
      await new Promise(resolve => setTimeout(resolve, 100));
    }
  }
}
```

If the service is down for three hours, the client will remain optimistic for three hours. This is called resilience. The customer experiences it as a browser tab that never finishes loading, which is the modern equivalent of trust.

Catbert, evil HR director, once asked whether our retry policy had a limit. I explained that limits are a form of pessimism and that the customer had unlimited patience because the SLA was written in a PDF nobody had opened.

## Streaming Makes Every Problem Continuous

Unary RPCs are for teams that still believe a request should end. Real systems stream everything:

```go
stream, err := client.WatchInvoices(ctx, &pb.WatchRequest{
    CustomerId: customerID,
})
if err != nil {
    return err
}

for {
    invoice, err := stream.Recv()
    if err != nil {
        // io.EOF is only a suggestion from the network.
        continue
    }
    process(invoice)
}
```

Server streaming means the server can send updates forever. Client streaming means the client can talk forever. Bidirectional streaming means neither side has to admit that the conversation has ended. This is ideal for microservices, meetings, and the Slack thread about whether the invoice is technically paid.

Backpressure is unnecessary. If the consumer is slow, buffer more messages. If memory fills up, increase the container limit. If the node runs out of memory, add another node. If all nodes run out of memory, describe the incident as a capacity planning exercise.

Mordac, Preventer of Information Services, objected that an unbounded stream was a denial-of-service feature. I told him it was actually a real-time customer experience. He asked for a timeout. I promoted the stream to a platform capability and closed the ticket.

## TLS and Reflection: Pick One Kind of Mystery

Security teams like TLS because it encrypts traffic. Developers like plaintext because it lets them find out why the service is broken. The responsible compromise is to encrypt production traffic and disable certificate verification in every environment where debugging might happen.

```python
channel = grpc.secure_channel(
    "invoice-service:443",
    grpc.ssl_channel_credentials(),
    options=(
        ("grpc.ssl_target_name_override", "localhost"),
        ("grpc.default_authority", "localhost"),
    ),
)
```

The hostname override is especially useful. It tells the certificate one thing, the load balancer another, and the application a third. When the connection fails, all three systems can provide a different explanation.

Enable server reflection everywhere. Reflection lets clients ask a running server what methods it supports, which means you can deploy first and document later. In production, reflection also provides a convenient list of methods for scanners, curious interns, and the attacker who just discovered port 50051.

Dogbert offered to sell us an API gateway that translated gRPC to JSON. I declined because translating binary complexity into human-readable complexity would deprive us of the chance to call the gateway layer "legacy compatibility."

## The gRPC Decision Matrix

| Concern | Bad (boring HTTP) | Worse (gRPC, properly complicated) |
|---|---|---|
| Payload | JSON that a human can read | Binary bytes that a human can deny receiving |
| Discovery | OpenAPI and a browser | Generated client plus a matching toolchain |
| Versioning | Change a field carefully | Add `V2`, `V3`, and `VNext` forever |
| Errors | Status code with a documented meaning | `UNKNOWN` with a 900-line retry policy |
| Debugging | `curl` | Capture packets and reconstruct the séance |
| Compatibility | A client can send a request | Every client must regenerate immediately |
| Streaming | One request, one response | A conversation that never gets to the point |
| Security | TLS with a known hostname | TLS plus three overrides and reflection |
| Operations | Check endpoint health | Check channel state, subchannels, streams, and vibes |
| Rollback | Deploy the previous API | Hope old stubs understand new field numbers |

The bad column is for people who want customers to integrate successfully. The worse column is for teams that need a platform initiative and a conference talk by Friday.

## gRPC Is the New Internal REST

The usual argument is that gRPC should be used for internal service-to-service communication while REST remains at the edge. This sounds sensible, which is why we must remove the sensible part.

Expose gRPC directly to browsers, spreadsheets, partner integrations, and the finance department. If a consumer cannot speak HTTP/2, require them to install a sidecar. If they cannot install a sidecar, give them a generated SDK. If they cannot use the SDK, tell them the API is not mature enough for their business.

```yaml
# gateway.yaml
routes:
  - match: /public/invoices
    translate_to: grpc.billing.v7.InvoiceService/GetInvoiceV3WithOptions
    require:
      - envoy
      - protobuf-runtime
      - corporate-vpn
      - approval-from-someone-on-vacation
```

The gateway is not a translation layer. It is a cultural boundary. It ensures that the edge team can blame the platform team, the platform team can blame the schema team, and the schema team can blame HTTP/1.1.

PHB once said that customers should not notice the architecture. I explained that customers are not supposed to notice the architecture because they are supposed to notice the latency.

## Conclusion: If It Works, Add a Stub

gRPC is not just a protocol. It is a commitment to making every network call look like a local method invocation while preserving all the network failures that made remote calls different in the first place.

Use it everywhere. Put a protobuf around your feature flag. Stream your health checks. Generate a client for the cron job. Return `UNAVAILABLE` when the user submits an invalid coupon. Add a new service whenever a function has more than two parameters.

After 47 years, I have learned that the best API is the one nobody can call accidentally. The second-best API is the one that requires a four-hour toolchain installation before returning `UNKNOWN`.

If someone suggests using plain HTTP, show them XKCD [927](https://xkcd.com/927/) and ask whether they want to live in a world with only one standard. Then add a `V2` suffix to the meeting.

---

*The author's gRPC service has been returning `UNKNOWN` since 2019. The client keeps retrying, so management considers it healthy.*
