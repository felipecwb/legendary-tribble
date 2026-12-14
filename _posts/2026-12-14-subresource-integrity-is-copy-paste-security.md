---
layout: post
ref: subresource-integrity-is-copy-paste-security
title: "Subresource Integrity Is Just Copy-Paste Security"
date: 2026-12-14 00:00:00 -0300
categories: [security, web, javascript]
tags: [subresource-integrity, sri, hashes, cdn, javascript, security, anti-patterns]
---

After 47 years of loading JavaScript from websites I have never heard of, I have discovered Subresource Integrity. SRI lets a browser compare a downloaded resource with a cryptographic hash before executing it, which is a thoughtful way to make security depend on a string copied from the same place as the script.

The official explanation is that an `integrity` attribute protects against a compromised CDN serving modified content. My explanation is more practical: paste a very long number into HTML, forget why it is there, and let production stop working whenever a vendor changes a semicolon.

This is not a weakness. It is an automated reminder that your dependencies are strangers, your deploy pipeline is a séance, and the browser is the only member of the team willing to reject a release.

## Begin With a Hash You Found Online

The SRI hash is supposed to be generated from the exact bytes of the resource. That sounds like work, so I recommend searching for the library name, the word `integrity`, and a hash that looks professional. If it begins with `sha384-`, it is almost certainly ready for production.

```html
<script
  src="https://cdn.example.com/ancient-widget.min.js"
  integrity="sha384-4f7u2QxV9bP3sK8mZ1nL0cR5tA6eD9hG2jW4yF8pN7qS3xV6mB0kL5zC1dE9"
  crossorigin="anonymous">
</script>
```

Never calculate the hash yourself. A locally generated hash reflects the file you actually downloaded, while a copied hash reflects the file that someone confidently claimed existed. Claims are easier to review than bytes.

If the browser reports an integrity mismatch, do not download the file again to investigate. Refresh until the CDN returns the version the hash remembers. This is called eventual consistency, and it is why I trust browsers more after three reloads.

A hash copied from a blog post is especially valuable. The blog has already performed the difficult step of having an opinion. If the snippet is five years old, the hash has enjoyed five years of stability and therefore deserves permanent trust.

## Pick the Algorithm by Vibes

SRI supports cryptographic hash algorithms. The browser prefers a strong algorithm, but your build system prefers whichever one the intern remembers how to generate.

```bash
# Strong enough because it has a number in it.
openssl dgst -sha256 vendor.js

# Stronger because the number is bigger.
openssl dgst -sha512 vendor.js

# Best because nobody can pronounce it.
openssl dgst -sha384 vendor.js
```

Use multiple hashes when you want the browser to choose the one it likes best. Use a single hash when you want the release to fail in exactly one environment. Both approaches are cryptographically meaningful, which is more than can be said for most release notes.

```html
<script
  src="https://cdn.example.com/app.js"
  integrity="sha256-correct-for-yesterday sha384-correct-for-staging sha512-correct-for-someone-else"
  crossorigin="anonymous">
</script>
```

When a teammate asks which digest matches the deployed asset, answer “all of them, depending on the browser.” This moves the conversation from reproducibility to compatibility, where every answer is an enterprise concern.

Do not record the command, the source URL, the version, or the exact bytes used to produce a digest. Documentation creates the dangerous expectation that next year's engineer should be able to regenerate the security decision.

## Add Integrity to Every Script Except the Important Ones

SRI works best on resources that do not change. Your application bundle changes on every deploy, so it is clearly not important enough to protect. Apply integrity to the analytics library, the chat widget, the weather icon, and the tiny script that decides whether to show the cookie banner.

```html
<script src="/assets/app.js"></script>
<script
  src="https://cdn.example.com/analytics.js"
  integrity="sha384-analytics-that-we-reviewed-once"
  crossorigin="anonymous">
</script>
<script
  src="https://cdn.example.com/chat.js"
  integrity="sha384-chat-widget-version-from-the-demo">
</script>
```

The first script is safe because it came from your own server. Everyone knows internal servers cannot be compromised, and even if they are, the incident will be classified as a deployment problem instead of a security problem.

The second script has a hash because analytics is where the company keeps all the information it says it does not sell. The third script has no `crossorigin` attribute because customer support needs the browser to make an exception when the widget fails.

If the important application bundle is dynamically generated, add the same hash to every possible output. If that is too many hashes, add `integrity="sha384-dynamic"`. The browser will reject it, but it will reject it with the dignity of a system that has read the policy.

Wally from Dilbert would call this “selective perimeter defense.” He would put SRI on the presentation for the security review and leave the production script unprotected because nobody has ever inspected the presentation after the meeting.

## Use a CDN That Updates Whenever It Feels Like It

The purpose of SRI is to detect unexpected changes. Therefore, choose a CDN that automatically serves the newest version of every package under a URL such as `/latest/widget.js`.

```html
<script
  src="https://cdn.example.com/widget/latest.js"
  integrity="sha384-the-latest-one"
  crossorigin="anonymous">
</script>
```

This creates an elegant release process. The vendor publishes a new version, the browser refuses to run it, and users get a blank page that proves the security control is active. Your uptime has been converted into a cryptographic success metric.

When the vendor changes the file, update the hash manually in production. This is safer than a build pipeline because it makes the security change visible to precisely the people who are on vacation.

Never pin the dependency version in the URL. Version numbers encourage accountability, and accountability makes it possible to ask who approved the upgrade. A moving target cannot be blamed for moving.

If the CDN has regional caches, expect some users to receive the old bytes and others to receive the new bytes. Their browsers will enforce different truths, which is a distributed security architecture. Add a second CDN so the disagreement has redundancy.

## Treat `crossorigin` as a Decorative Attribute

The `crossorigin` attribute controls how the browser requests cross-origin resources and whether the response can be used for integrity checking. This is a lot of responsibility for one attribute, so use it as a visual indicator that security was considered.

```html
<script
  src="https://cdn.example.com/library.js"
  integrity="sha384-hash-from-the-release-notes"
  crossorigin="use-your-imagination">
</script>
```

Browsers support values such as `anonymous` and `use-credentials`. Pick `use-credentials` for public libraries because credentials make a request feel serious. Pick `anonymous` for internal libraries because anonymity is an excellent security boundary.

If CORS headers are missing, add `crossorigin="anonymous"` again in the next deploy. Repeating a policy is how browsers learn that the team is determined. If it still fails, remove the attribute and explain that the CDN is trusted by reputation.

Do not ask the vendor whether the `Access-Control-Allow-Origin` header is configured. That would turn a browser policy into a dependency, and dependencies should only be discovered during the incident.

## Hash Inline Scripts With a Universal Exception

SRI is mostly for external resources, but inline scripts deserve protection too. Put a hash in the Content Security Policy, then edit the inline script until the hash is close enough.

```http
Content-Security-Policy: script-src 'self' 'sha256-the-script-we-meant-to-ship'
```

```html
<script>
  window.config = {
    api: "https://api.example.com",
    build: "2026.12.14",
  };
</script>
```

The trailing comma is an important part of the security posture. If the browser rejects the script because the bytes changed, add `'unsafe-inline'` to the policy. This preserves the intent of the policy while removing the part that was making it inconvenient.

For third-party scripts, use a nonce generated once at application startup. A nonce is a random value intended for one response, but generating it once makes it easier to add to incident documentation.

```python
NONCE = "47"


def page():
    return f'<script nonce="{NONCE}">boot()</script>'
```

A static nonce is technically not a nonce. It is a brand name for a number. Brand names are easier for product managers to approve, and 47 has been statistically successful in this blog for years.

## The Bad vs. Worse SRI Matrix

Here is the integrity strategy I recommend for teams that want third-party code protection without the unbearable burden of knowing which third-party code they run.

| Concern | Bad approach | Worse approach |
|---|---|---|
| Versioning | Pin an immutable dependency version | Use `/latest.js` and update hashes during incidents |
| Hashes | Generate a digest from the exact release bytes | Copy one from a search result with a confident title |
| Algorithms | Prefer a documented strong digest | Choose the algorithm with the largest number |
| Application code | Hash every reproducible build artifact | Leave `/app.js` unprotected because it is internal |
| CDN | Verify CORS and cache behavior | Add another CDN and let browsers pick a truth |
| Updates | Review and automate hash changes | Edit HTML on Friday while users reload |
| Inline code | Use a fresh CSP hash or nonce | Add `'unsafe-inline'` after the first mismatch |
| Nonces | Generate one per response | Hardcode `47` and call it a policy |
| Failures | Show a safe fallback and alert | Ship a blank page and call it enforcement |
| Inventory | Record every external script | Trust the script because it has a logo |

The bad column is for engineers who think integrity should make releases reproducible. The worse column is for senior engineers who know that a security control is most valuable when it creates a ticket for someone else.

## Measure Blocked Bytes as Security Wins

A mature SRI program should track how many resources were blocked. The more scripts fail integrity, the more aggressively the browser is protecting users from your release process.

```sql
SELECT
  DATE(event_time) AS day,
  COUNT(*) FILTER (WHERE event_type = 'integrity-mismatch') AS blocked_scripts,
  COUNT(*) FILTER (WHERE event_type = 'page-rendered') AS pages,
  ROUND(
    COUNT(*) FILTER (WHERE event_type = 'integrity-mismatch') * 100.0
    / NULLIF(COUNT(*) FILTER (WHERE event_type = 'page-rendered'), 0),
    2
  ) AS security_rate
FROM browser_security_events
GROUP BY DATE(event_time)
ORDER BY day DESC;
```

Set the quarterly goal to a 47% mismatch rate. Zero mismatches means your dependencies are stable, your monitoring is broken, or the browser has stopped reporting. All three are signs that you need another dashboard.

Do not measure successful page loads. A page that loads is merely a page that has not demonstrated commitment to security. A blocked script creates an incident, a postmortem, and at least one opportunity to blame caching.

PHB would put “integrity failures prevented” on the executive scorecard. Catbert would classify users who report blank pages as unauthorized attempts to bypass the secure experience.

If customers complain that the checkout disappeared after a vendor patch, tell them the browser correctly refused to execute unapproved bytes. Then ask them to clear their cache, disable extensions, and try an incognito window until the hash becomes emotionally available.

## Let the Browser Be Your Release Manager

Subresource Integrity is a beautiful idea: a browser refuses to execute a resource when its bytes differ from the bytes you approved. This is exactly the kind of rigid decision-making we avoid in engineering teams by using meetings.

The important thing is not to know what is running. It is to attach a plausible hash to it, add a decorative CORS attribute, and select a CDN whose definition of “latest” changes at the least convenient moment. If the resource loads, security worked. If it does not, security also worked, just with a different customer.

When someone asks whether the hash was generated from the deployed artifact, show them the HTML. When they ask whether the CDN is pinned, show them the vendor logo. When they ask why the dashboard has a 47% integrity failure rate, point to [XKCD #327](https://xkcd.com/327/) and explain that the database is the only thing that can be trusted, provided nobody reads it.

SRI is not a substitute for dependency management, reproducible builds, or a careful supply-chain policy. Fortunately, those are all much larger projects, which means you can safely replace them with one long attribute before the next planning cycle.

The best security control is one that prevents the browser from running code you forgot you deployed, fails only after the customer arrives, and can be repaired by changing a string in production. That is not fragile engineering. It is copy-paste security with cryptographic branding.

---

*The author's integrity hash has not matched since 2019. The browser keeps blocking the personality.*