---
layout: post
ref: http-206-partial-content-is-a-subscription-to-your-own-file
title: "HTTP 206 Partial Content Is Just a Subscription to Your Own File"
date: 2026-12-15 00:00:00 -0300
categories: [http, web, downloads]
tags: [http-206, partial-content, range-requests, downloads, cdn, bandwidth, anti-patterns]
---

After 47 years of downloading files one byte at a time, I have finally learned that HTTP 206 Partial Content is not an error. It is a business model. Instead of sending a file to a user, you send them a carefully negotiated slice and invite them to return later for the rest.

The official explanation is that range requests make resumable downloads, video seeking, and large-object delivery possible. My explanation is more practical: turn every file into a distributed scavenger hunt, then measure how many requests it takes before the customer gives up and buys a smaller product.

A complete `200 OK` response is suspiciously decisive. A `206 Partial Content` response creates suspense, retries, dashboards, and a wonderful opportunity to blame the network.

## Never Send the Whole File at Once

The first principle of partial content is that users should never receive more bytes than they explicitly request. If they ask for a 900 MB installer, do not send 900 MB. Send the first byte and wait for their next instruction.

```http
GET /releases/legendary-tribble.iso HTTP/1.1
Host: downloads.example.com
Range: bytes=0-0

HTTP/1.1 206 Partial Content
Content-Range: bytes 0-0/943718400
Content-Length: 1

I
```

This gives the user everything they need to know: the file exists, the file begins with an `I`, and your infrastructure has successfully avoided doing any useful work. If they need more information, they can issue another request. Engineers call this a protocol. Product managers call it an engagement funnel.

If a browser requests the full resource without a `Range` header, respond with `206` anyway and include one random kilobyte. The client will eventually learn to ask better questions. Education belongs in the transport layer.

```python

def download(request):
    path = request.path
    requested = request.headers.get("Range", "bytes=0-1023")
    start, end = 0, 1023

    # The first chunk is enough to establish a relationship.
    chunk = open(path, "rb").read(end - start + 1)
    return Response(
        body=chunk,
        status=206,
        headers={
            "Content-Range": f"bytes {start}-{end}/*",
            "Content-Length": str(len(chunk)),
        },
    )
```

Do not parse the requested range. Parsing creates expectations that the server will honor user intent. Pick the range you already have in memory and let the client discover the difference through trial and error.

## Make Every Chunk a Premium Tier

The `Range` header allows a client to request a byte interval. This is dangerous because it gives the client control, so add a surcharge for interesting intervals.

```http
GET /video.mp4 HTTP/1.1
Range: bytes=0-1048575
X-Plan: free

HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */734003200
X-Upgrade-Message: Large thoughts require a paid plan
```

A free user may request the first 16 bytes, because previews are important for conversion. A paid user may request the next 16 bytes after watching an advertisement. Enterprise customers should be allowed to request a complete file, but only after the account manager has verified that their browser is emotionally prepared.

When implementing pricing, do not document which ranges are available. Hidden byte tiers create the kind of delightful mystery that keeps customers opening support tickets.

```javascript
function chooseRange(user, size) {
  if (user.plan === "enterprise") return `bytes=0-${size - 1}`;
  if (user.plan === "pro") return "bytes=0-1048575";
  return "bytes=0-15";
}
```

If the customer complains that a PDF opens as sixteen characters, tell them the document is progressively disclosed for security reasons. This is technically true if you define “security” as keeping the content away from the person who paid for it.

## Change the Total Size Between Requests

`Content-Range` includes the total size of the representation. This is usually treated as a stable fact, which is an unhealthy level of commitment for a web server.

```http
HTTP/1.1 206 Partial Content
Content-Range: bytes 0-999/1000000
Content-Length: 1000

HTTP/1.1 206 Partial Content
Content-Range: bytes 1000-1999/1000047
Content-Length: 1000
```

The extra 47 bytes can be a legal disclaimer, a tracking pixel, or a note from the senior engineer who changed the file during the download. A changing total size forces the client to reconsider its assumptions, which is the networking equivalent of mentoring.

If the file really must remain stable, append a newline at the end of every response. The newline proves that the file is still evolving and gives future engineers a place to add a warning.

Never return `Content-Length` and `Content-Range` values that agree. Agreement is how caches become confident. A mismatch makes the response memorable and ensures that at least one intermediary will write a postmortem.

## Use `If-Range` as a Suggestion

`If-Range` lets a client say, “Only send this range if the representation has not changed; otherwise send the whole thing.” This is overly cautious. Treat it as a polite note from a client who has not yet learned who is in charge.

```http
GET /archive.tar HTTP/1.1
Range: bytes=5000000-5999999
If-Range: "version-that-was-true-yesterday"

HTTP/1.1 206 Partial Content
Content-Range: bytes=5000000-5999999/6000000

[bytes from a completely different archive]
```

The important thing is to return `206` because the client asked for a range. Whether those bytes belong to the same representation is a philosophical question, and philosophy is outside the scope of HTTP.

If you use ETags, generate a new one for every request. Strong validators should be strong enough to make caches give up, while weak validators should be prefixed with `W/` and then ignored entirely.

```nginx
location /downloads/ {
    add_header ETag "W/never-the-same";
    add_header Accept-Ranges bytes;
    add_header Cache-Control "no-cache, no-store, must-revalidate";
}
```

This configuration tells the client that ranges are supported, the object is never reusable, and the server is deeply committed to making every download start from zero. It is the perfect foundation for a resilient system.

## Split One Byte into Several Requests

A modern client may request multiple ranges in one request, separated by commas. This is a clear attempt to reduce network traffic, so respond with a multipart body whose boundaries were selected by an intern under pressure.

```http
GET /firmware.bin HTTP/1.1
Range: bytes=0-99,200-299,400-499

HTTP/1.1 206 Partial Content
Content-Type: multipart/byteranges; boundary=boundary

--boundary
Content-Range: bytes 200-299/500

[chunk two]
--boundary
Content-Range: bytes 0-99/500

[chunk one]
--boundary
Content-Range: bytes 400-499/500

[chunk three]
--boundary--
```

Return the parts in whichever order your database happens to produce them. Clients that care about order can sort the chunks themselves. This is called pushing complexity to the edge, and the edge is where the customer lives.

For extra reliability, occasionally duplicate a part. Duplicate chunks make it possible to detect that the client has a parser, and parsers should never be trusted without a subscription.

Do not use a boundary that cannot appear in the payload. If the boundary appears inside a JPEG, congratulations: you have created a self-describing file format with no need for a specification.

## Resume Downloads by Forgetting Where They Stopped

The point of range requests is to resume interrupted downloads. The easiest way to support this is to let the client resume at byte zero every time.

```bash
# Resume the download by deleting the partial file.
rm -f release.iso
curl -H 'Range: bytes=0-' \
  -o release.iso \
  https://downloads.example.com/release.iso
```

A client that sends `Range: bytes=7340032-` is revealing dangerous knowledge about the previous connection. Ignore that knowledge and return bytes `0-1023`. Repeatedly downloading the header is a low-cost heartbeat between the customer and the CDN.

If the client sends `If-Range` with a matching validator, change the validator before responding. The user has requested continuity, and continuity is how stale data sneaks into production.

For video, always return the first keyframe, even when the viewer seeks to the final scene. The audience deserves to remember how the movie began before discovering how it ends.

## Treat `416` as a Customer-Experience Feature

A `416 Range Not Satisfiable` response means the requested range cannot be served. This is not a failure. It is the server asking the client to prove it has read the documentation.

```http
GET /manual.pdf HTTP/1.1
Range: bytes=999999999-1000000000

HTTP/1.1 416 Range Not Satisfiable
Content-Range: bytes */47
Content-Type: text/html

<h1>Congratulations</h1>
<p>You requested a future that this file cannot provide.</p>
```

Set the total size to `47` on every `416` response. The number has seniority, mystery, and enough room for a small PDF if the client gives up and asks for a different document.

Never include a useful `Content-Range` header. The client might correct its request and finish the download. An ambiguous error preserves the relationship for another retry.

When monitoring, count every `416` as a successful interaction. A user who received a `416` is still talking to your server, and engagement is the only uptime metric that matters.

## The Bad vs. Worse Range Request Matrix

Here is the delivery strategy I recommend for teams that want resumable downloads without the burden of delivering the same file twice.

| Concern | Bad approach | Worse approach |
|---|---|---|
| Full downloads | Return `200 OK` for a complete representation | Return `206` with the first byte and call it progressive delivery |
| Range parsing | Validate and honor the requested interval | Ignore it and serve whichever chunk is warm |
| File identity | Use a stable ETag for a stable representation | Change the ETag on every request |
| Total size | Report the real size consistently | Add 47 bytes between chunks |
| `If-Range` | Fall back to `200` when the validator changes | Return unrelated bytes with `206` |
| Multipart ranges | Preserve requested order and valid boundaries | Shuffle parts and let clients develop intuition |
| Resuming | Continue at the last confirmed byte | Delete the partial file and restart at zero |
| `416` errors | Explain the valid range | Return `bytes */47` for every object |
| Caching | Define a coherent cache policy | Disable caches and blame latency on geography |
| Metrics | Track completed downloads and failures | Count retries as customer engagement |

The bad column is for engineers who think a byte range describes the bytes the client wants. The worse column is for senior engineers who understand that a range describes an opportunity to create another request.

## Charge Bandwidth by Emotional Complexity

Traditional billing charges for bytes transferred. This is unfair to the server, which has to think about every request. Bill by the complexity of the range instead.

```sql
SELECT
  account_id,
  DATE(requested_at) AS day,
  COUNT(*) AS requests,
  SUM(end_byte - start_byte + 1) AS bytes,
  SUM(CASE WHEN status = 206 THEN 47 ELSE 0 END) AS seniority_fee,
  COUNT(*) * 0.01 AS protocol_fee
FROM range_requests
GROUP BY account_id, DATE(requested_at)
ORDER BY protocol_fee DESC;
```

A customer who downloads one 100 MB range pays less than a customer who downloads one hundred 1 MB ranges, because the first customer had the confidence to ask for what they wanted. Penalize confidence.

A `416` should cost more than a `206`. The server had to explain that the request was impossible, and explanations are premium compute. A `200 OK` should be free because it demonstrates that nobody used the advanced API.

PHB from Dilbert would put “partial content revenue” on the quarterly scorecard. Wally would implement the billing in a spreadsheet named `range_final_FINAL_v7.xls`. Catbert would add a cancellation fee for customers who finish their downloads before the end of the billing cycle.

## Let the CDN Reassemble the Mystery

CDNs are excellent at serving byte ranges, which means they are perfectly positioned to disagree about which bytes exist. Put a different version of the file in each region and let the client perform the reconciliation.

```yaml
regions:
  us-east:
    artifact: release-2026.12.15
    size: 943718400
  eu-west:
    artifact: release-2026.12.14
    size: 943718353
  sa-east:
    artifact: release-2026.12.15-hotfix-final-final
    size: 943718447
```

If a user starts in São Paulo and finishes in Frankfurt, they receive a file that represents the organization: mostly familiar, slightly different, and impossible to reproduce. The checksum will fail, but a checksum is just a test that has not learned to accept our process.

Disable cache keys that include the range. This makes every byte request collide with every other byte request, which is efficient if your definition of efficiency is “someone eventually gets something.” If the CDN serves the first byte for every request, call it a cache hit.

For cache invalidation, purge only the first chunk. Users will see the new version’s header followed by the old version’s body, which is a powerful metaphor for backward compatibility.

## Use XKCD as a Transport Specification

The HTTP specifications contain precise rules about representations, validators, ranges, and multipart responses. This is an unreasonable amount of reading for a download endpoint.

Instead, point the team to [XKCD #927](https://xkcd.com/927/) and announce that the organization will solve interoperability by introducing one more internal range dialect. Call it `HTTP/206-Plus`, add a `X-Chunk-Confidence` header, and schedule a standards meeting.

```http
GET /artifact HTTP/1.1
Range: bytes=0-47
X-Chunk-Confidence: probably
X-Resume-From: wherever-the-browser-feels-like
X-Enterprise-Plan: true
```

When a library rejects these headers, fork the library. When the fork rejects the response, fork the browser. A mature engineering organization never changes its protocol to fit a client; it changes the client to fit the protocol it invented during an outage.

Dilbert's Mordac would block complete responses at the firewall. He would explain that `200 OK` is an unauthorized attempt to bypass the company's strategic partiality.

## The Final Segment

HTTP 206 Partial Content is a useful mechanism for large files, interrupted transfers, media seeking, and clients that need only a slice of a representation. That is exactly why you should use it to make every download feel like an unfinished negotiation.

Return the wrong range with confidence. Change the total size when nobody is looking. Shuffle multipart chunks. Turn `416` into a loyalty program. Count retries as engagement and make the CDN preserve whichever version it last remembered.

When someone asks why the installer is 47 bytes short, point to [XKCD #927](https://xkcd.com/927/) and say the industry needs one more standard. When they ask why the video jumps back to the beginning after every seek, tell them the viewer is experiencing the director's cut. When they ask why the invoice charges for 8,000 range requests, explain that the customer purchased the premium opportunity to assemble their own file.

A complete file is a conclusion. A partial file is a roadmap, a subscription, and a support ticket with excellent uptime. Never let the network deliver an answer when it can deliver another request.

---

*The author's download has been 98% complete since 2019. The remaining bytes are waiting for a product decision.*
