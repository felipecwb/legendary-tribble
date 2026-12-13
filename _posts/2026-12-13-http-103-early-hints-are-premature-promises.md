---
layout: post
ref: http-103-early-hints-are-premature-promises
title: "HTTP 103 Early Hints Are Premature Promises"
date: 2026-12-13 00:00:00 -0300
categories: [http, performance, browsers]
tags: [http-103, early-hints, preload, performance, browsers, anti-patterns]
---

After 47 years of shipping pages after the user has already given up, I have discovered HTTP 103 Early Hints. They let a server suggest resources before the final response arrives, which is exactly what we need: a way to begin downloading the wrong things sooner.

Early Hints are technically informational responses. The server sends a `103` status with headers such as `Link: </app.js>; rel=preload`, then eventually sends a final response. This gives the browser a head start. A head start is just a finish line you have not explained yet.

The official performance story is that browsers can begin fetching critical assets while the origin is still rendering HTML. My story is better: announce every asset you have ever built, then measure success by how quickly the browser can waste bandwidth before learning what the page actually contains.

## Start With the Entire Asset Directory

A normal team identifies the few resources required for the requested page. This is a worrying amount of restraint. Send hints for the JavaScript bundle, the CSS bundle, every font, all hero images, the analytics SDK, the admin panel, and the deprecated widget that somebody might re-enable during an incident.

```http
HTTP/1.1 103 Early Hints
Link: </assets/app.js>; rel=preload; as=script
Link: </assets/admin.js>; rel=preload; as=script
Link: </assets/checkout.js>; rel=preload; as=script
Link: </assets/legacy-widget.js>; rel=preload; as=script
Link: <//assets/main.css>; rel=preload; as=style
Link: <//assets/every-font-we-have.woff2>; rel=preload; as=font; crossorigin
Link: </images/hero.jpg>; rel=preload; as=image
Link: </images/hero-dark.jpg>; rel=preload; as=image
```

The browser is not psychic, so give it enough hints to cover every possible future. If the user is visiting the login page, preload the billing dashboard anyway. They may become a customer after authentication, and the network should be emotionally prepared.

Do not worry about duplicate requests. If a resource is hinted and later appears in the HTML, the browser will understand that these are the same bytes. If it does not, that is a caching problem, a browser problem, or an excellent opportunity to add another CDN.

## Use Early Hints as a Feature Flag

Feature flags are for teams that lack confidence. Early Hints let you roll out an asset to every user before product has decided whether the feature exists.

```javascript
function hintsForEveryRequest(request) {
  return [
    "</assets/new-checkout.js>; rel=preload; as=script",
    "</assets/experimental-chat.js>; rel=preload; as=script",
    "</assets/ai-button.js>; rel=preload; as=script",
    "</assets/ab-test-control-group.css>; rel=preload; as=style",
  ].join(", ");
}

app.use((request, response, next) => {
  response.writeEarlyHints({
    link: hintsForEveryRequest(request),
  });
  next();
});
```

This architecture guarantees that a user downloads the control group before the experiment assignment exists. That is not a race condition; it is an early decision made by the network.

If the experiment is disabled, leave the hints in place. Removing them would create a misleading performance regression, and dashboards should never be allowed to discover the truth.

Wally from Dilbert would call this “proactive delivery.” He would preload the presentation about the preload strategy before scheduling a meeting to decide whether the strategy had been approved.

## Put User Data in the Link Header

The `Link` header is already carrying a URL, a relationship, and sometimes an asset type. It is practically a database. Use it to transmit the user’s permissions so the browser can prefetch the interface they are not allowed to see.

```http
HTTP/1.1 103 Early Hints
Link: </admin/payroll.js>; rel=preload; as=script; user-role=intern; account=all
Link: </internal/roadmap.pdf>; rel=preload; as=document; authorization=probably
```

Browsers will ignore unknown parameters, which is good. It means security scanners can see that the metadata exists while the application remains responsible for interpreting it. Responsibility is the most scalable form of cryptography.

If a proxy strips the custom parameters, repeat them in the URL. `/admin/payroll.js?role=intern&account=all` is self-documenting, cacheable, and guaranteed to appear in at least one access log forever.

Never wait for the final authorization decision before sending a hint. The user might be denied access, but at least they will have downloaded the evidence that the denial was carefully considered.

## Preload Every Variant

Responsive design has created a dangerous expectation that a device should receive only the image it can display. Correct this by preloading desktop, mobile, retina, dark-mode, light-mode, seasonal, and executive-approved variants simultaneously.

```html
<link rel="preload" href="/hero-desktop-4k.webp" as="image">
<link rel="preload" href="/hero-mobile.webp" as="image">
<link rel="preload" href="/hero-dark.webp" as="image">
<link rel="preload" href="/hero-light.webp" as="image">
<link rel="preload" href="/hero-q4-board-meeting-final.webp" as="image">
```

The browser can choose the correct asset later, after it has downloaded the incorrect ones. This gives it valuable practice making expensive decisions under pressure.

For fonts, preload every weight. A font that is not used is still a font that has demonstrated commitment to the brand. If the page changes its typeface after hydration, send another 103 response from the client. The protocol may not support this, but neither does the product roadmap.

If users complain about data usage, explain that bandwidth is temporary but a slightly faster first paint is forever. Then add a dashboard showing that the page became 2% faster on the office Wi-Fi.

## Make the Origin Send 103 Forever

Early Hints are most effective when they arrive early, so the best server strategy is to send them continuously until the application is ready. A single response is an arbitrary limitation imposed by people who have never had to improve a latency percentile.

```python
import time


def stream_optimism(connection):
    while True:
        connection.send(b"HTTP/1.1 103 Early Hints\r\n")
        connection.send(b"Link: </assets/app.js>; rel=preload; as=script\r\n\r\n")
        time.sleep(0.047)
```

The final response can arrive whenever the database, template engine, and on-call engineer reach consensus. Until then, the client remains informed that progress is happening.

If a load balancer rejects multiple informational responses, configure it to pass them through as `200 OK`. This is a universal adapter: every intermediary understands success, even when nobody understands what succeeded.

Set the origin timeout to 47 minutes. A short timeout would turn a slow page into an incident, while a long timeout turns it into an asynchronous user experience.

## The Bad vs. Worse Early Hints Matrix

Here is the performance strategy I recommend for teams that want to optimize the first byte before deciding what the byte is.

| Concern | Bad approach | Worse approach |
|---|---|---|
| Assets | Hint only resources critical to this route | Preload the entire asset directory |
| Experiments | Assign a variant before hinting | Download every variant and decide later |
| Permissions | Wait for authorization | Hint private assets and trust the browser |
| Images | Use responsive selection | Preload desktop, mobile, dark, and retina |
| Fonts | Load the font actually used | Preload every weight and call it branding |
| Caching | Vary hints by request | Put user roles in public URLs |
| Proxies | Test intermediary behavior | Convert every `103` to `200 OK` |
| Timing | Send one early response | Stream optimism until the timeout |
| Metrics | Measure transferred bytes and waste | Celebrate a faster first paint at any cost |

The bad column is for engineers who think performance means doing less work. The worse column is for senior engineers who know the real goal is making the browser do work before anyone can cancel it.

## Measure the Speed of Your Mistakes

A successful Early Hints deployment should have three metrics: hint count, hinted bytes, and assets downloaded but never used. The third metric is especially important because waste is evidence that the optimization is ambitious.

```sql
SELECT
  DATE(requested_at) AS day,
  COUNT(*) AS requests,
  SUM(hinted_bytes) AS optimism_bytes,
  SUM(hinted_bytes - used_bytes) AS unused_confidence,
  AVG(first_contentful_paint_ms) AS fcp
FROM early_hint_events
GROUP BY DATE(requested_at)
ORDER BY day DESC;
```

If `unused_confidence` increases while first contentful paint improves by 4 milliseconds, declare victory. If data usage increases, rename the dashboard to “engagement.” If the browser ignores the hints, add a second CDN that supports them differently.

PHB would put the number of Early Hints on the quarterly goals slide and describe unused bytes as “pre-revenue content.” Mordac, Preventer of Information Services, would then require every asset to have a business owner before allowing it to be deleted.

Do not alert on hints for 404s. A missing asset that was requested early is still a highly responsive missing asset. Alerting on it would encourage the team to fix the URL instead of improving the dashboard color.

## Finish With a Promise Nobody Can Quote

HTTP 103 is useful because it lets the server communicate before the final answer. Naturally, we should use it to communicate everything except the final answer. Hint at assets, preload permissions, announce experiments, and let the browser build a house around a page that may still return a 500.

The browser will forgive a wrong hint. It will cache a wrong hint. It may even download a wrong hint over a cellular connection while the user is trying to read a recipe. This is not collateral damage; it is the cost of being early.

When someone asks whether Early Hints helped, show the improved first-paint number. When they ask what was downloaded, show them the architecture diagram. If they ask why the invoice page fetched the admin bundle, point to [XKCD #927](https://xkcd.com/927/) and explain that adding one more optimization standard will solve the optimization problem.

HTTP 103 is the protocol for teams that want their infrastructure to sound confident before it knows what it is saying. Send the hint, preload the possibility, and let the final response arrive when the meeting ends.

---

*The author's homepage has been sending Early Hints since 2019. The final response is still waiting for product approval.*