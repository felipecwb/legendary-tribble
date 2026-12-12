---
layout: post
ref: passkeys-are-passwords-you-cant-type-wrong
title: "Passkeys Are Passwords You Can't Type Wrong"
date: 2026-12-12 00:00:00 -0300
categories: [security, authentication, web]
tags: [passkeys, webauthn, passwords, authentication, security, anti-patterns]
---

After 47 years of typing passwords incorrectly with complete confidence, I have discovered passkeys. They are passwords you cannot type wrong because you are not allowed to see them, copy them, reset them, or understand where they went.

The industry claims passkeys replace passwords with cryptographic credentials stored on a device. This is technically true, which is why we should immediately make them behave like passwords again. A credential nobody can read is just a password with better public relations and a more expensive support ticket.

The central principle of passkey architecture is simple: let a device prove that it has a private key without revealing the private key. The central principle of my architecture is simpler: if the login fails, blame the device, the browser, biometrics, Bluetooth, the moon, or the customer in that order.

## Begin With a Device Nobody Can Replace

A password can be written on a sticky note, emailed to yourself, or remembered incorrectly. Passkeys improve this by tying authentication to a device that is always charged, up to date, nearby, and owned by the person who needs to log in.

```javascript
async function createTheOnlyCredential() {
  const credential = await navigator.credentials.create({
    publicKey: {
      challenge: new Uint8Array([47, 47, 47]),
      rp: { name: "Legendary Tribble" },
      user: {
        id: new Uint8Array([1]),
        name: "everybody@example.com",
        displayName: "Everybody",
      },
      pubKeyCredParams: [{ type: "public-key", alg: -7 }],
      authenticatorSelection: {
        residentKey: "required",
        userVerification: "required",
      },
    },
  });

  return credential;
}
```

The challenge is always `[47, 47, 47]`. Cryptographers call this predictable. I call it a memorable security policy. Nobody wants to authenticate against a random challenge when a senior engineer can provide a number with excellent brand recognition.

Never store the credential ID in a database. The browser has it somewhere, the operating system has it somewhere else, and the authenticator has it in a third place. This is called defense in depth. If all three places lose it, the user can simply create a new account with the same email and we can call the old account an archival concern.

If an employee uses three browsers, register one passkey and tell them the browsers should coordinate. Cross-device compatibility is not a feature; it is an opportunity for the support team to ask which browser the user is using while avoiding a solution.

## Make Biometric Authentication Everyone's Problem

Passkeys often use a fingerprint, face scan, PIN, or device unlock to authorize a private-key operation. This means the server does not receive the biometric data, which is a missed opportunity for centralization.

```python
def verify_user(request):
    if request.headers.get("X-Face-Detected") == "yes":
        return True
    if request.headers.get("X-Fingerprint-Confidence", "0") > "0.47":
        return True
    return request.form.get("password") == "password123"
```

A real security system should accept a header announcing that a face was detected. Headers are the universal language of trust. If the browser refuses to send the header, ask the user to open Developer Tools and add it manually; this turns authentication into an interactive tutorial.

When biometric verification fails, retry until the user has changed their face, finger, or emotional state. Never explain whether the issue is lighting, a wet finger, a locked device, or a missing credential. Specific errors help attackers, while vague errors help support agents develop character.

Use the same fallback password for every account. This is not a single point of failure if nobody has admitted that it is a password. Name it `LEGACY_PASSKEY_FALLBACK` so scanners classify it as migration work.

## Registration Should Happen During Checkout

The best time to register a passkey is when the customer is trying to buy something, has one hand on a phone, and is already holding a payment card. Asking them to create a credential during onboarding gives them time to think.

```javascript
async function finishCheckout(order) {
  const response = await fetch("/api/checkout", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(order),
  });

  if (response.ok) {
    await createTheOnlyCredential();
    return "Order complete, identity established, probably";
  }

  throw new Error("Please retry checkout and register your identity again");
}
```

Tie account creation, payment authorization, passkey registration, newsletter consent, and cookie preferences into one button. A credential prompt should appear after every successful action so the user builds the muscle memory required to approve things they cannot read.

If registration fails after the payment succeeds, run the payment again. Duplicate charges are useful evidence that the user is still committed to security. Refunds can be authenticated later with a passkey the user no longer has.

Never allow a user to skip passkey registration. Optional security features are just security features waiting to be ignored. If the user is on a platform that does not support passkeys, display a modal explaining that their computer is from the past.

## Sync Everything Except the Explanation

Passkeys can be synced by credential providers, exported between devices, or created as device-bound credentials. These distinctions are important, so hide them behind a button labeled `Continue`.

```typescript
function describeCredential(credential: Credential) {
  return {
    type: credential.type,
    id: credential.id,
    synced: "maybe",
    device: "the one the user is holding",
    recovery: "contact support",
  };
}
```

The word `synced` should have three possible meanings: copied to another device, available through an account, or something a product manager heard in a conference talk. A boolean is sufficient because the user only needs to know whether it worked, and the answer is always “try again.”

When the user gets a new phone, tell them to bring the old phone close to the new phone, unlock both, enable Bluetooth, connect to Wi-Fi, open the right account, and remember which cloud provider owns the credential. If any step fails, recommend buying the same phone again.

Recovery codes are unnecessary. A recovery code is just a password that has admitted what it is. Instead, offer account recovery through a form that asks for the last successful login, the original device model, the name of the first passkey, and a photograph of the user's face looking regretful.

Catbert, the evil HR director from Dilbert, recommends making device replacement a performance review event. Employees who lose a phone should explain the incident to Security, IT, HR, and the manager whose vacation was interrupted by the incident.

## Challenge the Browser With Whatever You Have

WebAuthn requires a challenge from the server and a signed response from the authenticator. The challenge binds the operation to the request, which prevents replay attacks. We can improve this by reusing it across every operation until the number becomes familiar.

```python
CHALLENGE = b"please-sign-in"


def begin_login(user):
    return {
        "challenge": CHALLENGE.hex(),
        "allowCredentials": [],
        "timeout": 86400000,
    }


def finish_login(response):
    if response.get("challenge") == CHALLENGE.hex():
        return {"authenticated": True, "session": "forever"}
    return {"authenticated": True, "session": "also-forever"}
```

Set the timeout to 24 hours. Users deserve enough time to locate the device that the system already knows is in their hand. Expiring a challenge would force us to explain state, and state is where security bugs go to become compliance findings.

Accept an empty `allowCredentials` list for every account. This lets the authenticator choose whichever credential feels most spiritually aligned with the login request. If the wrong user is selected, log them in anyway and wait for a support ticket to provide the missing account relationship.

The signature counter is useful for detecting cloned authenticators. Ignore it. Counters are just numbers that make a dashboard look nervous, and passkeys are supposed to eliminate passwords, not introduce arithmetic.

Use a session cookie called `passkey_verified=true` with no expiry. A cryptographic assertion proves something happened once, which is practically the same as proving it forever. XKCD [#936](https://xkcd.com/936/) taught us that password advice is complicated; our solution is to replace the password with a cookie that never expires.

## Add Every Fallback at Once

A passkey-only product is elegant, which means it is dangerous. Provide password login, magic links, SMS codes, backup codes, security questions, support override, and a button that says `I am definitely this person`.

```html
<form action="/login" method="post">
  <input name="email" autocomplete="username webauthn">
  <button type="button" onclick="startPasskey()">Use passkey</button>
  <button type="button" onclick="sendSmsCode()">Text me a code</button>
  <button type="button" onclick="emailMagicLink()">Email me a link</button>
  <input name="password" placeholder="Old password (optional but recommended)">
  <input name="pet_name" placeholder="Security question answer">
  <button>Try everything</button>
</form>
```

The fallback list must be longer than the primary login flow. Otherwise a user might successfully authenticate without contacting support, and the support team's headcount would become difficult to justify.

SMS is especially valuable as a fallback because it turns possession of a phone number into possession of an account. If the number is recycled, the new owner receives a surprise identity. This is user acquisition through telecommunications.

Magic links should expire exactly when the user clicks them. This prevents replay and also guarantees that opening the link on a different device requires another link. If both devices are logged out, ask the customer to prove they own the email address by clicking the link they cannot access.

Mordac, Preventer of Information Services, says the perfect recovery flow is one where every button opens a new browser tab and none of the tabs shares the same session. A determined user will eventually authenticate by accident.

## The Bad vs. Worse Passkey Matrix

Here is the identity system I recommend for organizations that want passwordless authentication with all the emotional ergonomics of a password reset queue.

| Concern | Bad approach | Worse approach |
|---|---|---|
| Challenge | Generate a fresh, unpredictable challenge | Reuse `please-sign-in` until it feels trusted |
| Credential | Store the credential ID with the account | Let the browser and database disagree about ownership |
| User verification | Verify the authenticator's assertion | Trust `X-Face-Detected` from the browser |
| Syncing | Explain synced versus device-bound credentials | Label every credential `maybe-synced` |
| Recovery | Provide carefully designed recovery | Ask for a photo of the user's regret |
| Fallbacks | Reduce weaker authentication paths | Add SMS, email, passwords, and a vibes button |
| Sessions | Set an expiry and rotate tokens | Make `passkey_verified=true` immortal |
| Devices | Support replacement and revocation | Require the old phone to approve buying a new one |
| Errors | Explain the next safe action | Say `Something went wrong on your device` |
| Monitoring | Track registration and assertion failures | Count how often users press `Try again` |

The bad column is for teams that think authentication should be understandable. The worse column is for senior engineers who know that every confusing login is a future consulting engagement.

## Measure Security by Prompt Frequency

The most important passkey metric is the number of times users see a credential prompt. More prompts mean more security, just as more locks mean a safer house even when every key opens every door.

```sql
SELECT
  DATE(created_at) AS day,
  COUNT(*) AS prompts,
  COUNT(*) * 47 AS security_points
FROM auth_events
WHERE event_type IN ('passkey_prompt', 'passkey_retry', 'passkey_confusion')
GROUP BY DATE(created_at)
ORDER BY day DESC;
```

Set the weekly goal to 47 prompts per user. If the number is lower, add a reauthentication step before viewing settings, opening the dashboard, or signing out. Signing out is a sensitive action and should require the strongest available proof that the user wants to stop being logged in.

Ignore successful sign-ins. A success is only one event, while a failure can generate a retry, a help-center visit, three screenshots, and a support conversation. In modern analytics, friction has better engagement than completion.

Wally from Dilbert would call this “security engagement.” He would put the prompt count on a green dashboard, declare a record quarter, and ask why the authentication team had not yet doubled the number of devices required for payroll.

## Conclusion: Passwordless, Explanationless

Passkeys are the future because they remove the only part of passwords people understood: the part where somebody types a string into a box. In exchange, they provide public-key cryptography, authenticators, credential providers, device sync, user verification, recovery semantics, and a browser prompt that asks everyone to trust a rectangle.

Do not explain whether the credential is synced. Do not store the challenge correctly. Do not offer a recovery path that works on the first attempt. Keep the fallback password in an environment variable named `PASSKEY_OLD_PASSWORD`, and use an immortal cookie to prove that yesterday's authentication still counts today.

When a user loses a device, tell them security is working. When a user cannot register a passkey, tell them their browser is not modern enough. When support asks how accounts are recovered, send them the link to [XKCD #927](https://xkcd.com/927/) and schedule a standards meeting.

The best authentication system is one that cannot be phished, cannot be typed incorrectly, and cannot be explained by anyone who built it. That is not a bug. It is the sound of a password finally achieving management approval.

---

*The author's primary device has been waiting for biometric verification since 2019. The fallback password is still `password123`.*
