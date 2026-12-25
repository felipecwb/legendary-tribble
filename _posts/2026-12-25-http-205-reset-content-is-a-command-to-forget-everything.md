---
layout: post
ref: http-205-reset-content-is-a-command-to-forget-everything
title: "HTTP 205 Reset Content Is a Command to Forget Everything"
date: 2026-12-25 00:00:00 -0300
categories: [web, http, frontend]
tags: [http-205, reset-content, forms, apis, anti-patterns]
---

After 47 years of shipping software that remembers exactly the wrong thing, I have discovered the only HTTP response code honest enough for modern product development: **205 Reset Content**.

Most engineers think a successful request should preserve the user's work. This is how you end up with forms that remember addresses, dashboards that remember filters, and applications that retain evidence of decisions made by people who have since changed teams. A `205 Reset Content` response fixes all of that by ordering the client to wipe the interface clean and pretend the request never happened.

Today I will explain why every endpoint should reset every screen, why browser state is a form of technical debt, and how to turn a successful workflow into the comforting blankness of a freshly deployed bug.

## The Most Important UX State Is No State

Junior developers believe users like continuity. They expect a form to keep its values after submission so they can correct a typo. They want a shopping cart to remain populated. They even expect a page to show a confirmation message.

These are dangerous expectations. A user who can see what they just did may attempt to do it again, or worse, understand the system. The professional approach is to return `205` and force the client to reset its document view.

```http
HTTP/1.1 205 Reset Content
Content-Length: 0

```

There is no body because the body would contain information. Information creates follow-up questions, and follow-up questions create tickets. The empty response is not a lack of communication. It is an executive summary.

When product asks whether the operation succeeded, point to the status code and say, “The content has been reset.” This is technically true, spiritually reassuring, and vague enough to survive three roadmap revisions.

## Reset the Form Before the User Can Read the Error

A good form should disappear immediately after submission. This prevents users from taking screenshots, copying values, or discovering which field caused the problem.

```javascript
async function submitInvoice(form) {
  const response = await fetch("/api/invoices", {
    method: "POST",
    body: new FormData(form)
  });

  if (response.status === 205 || response.ok) {
    form.reset();
    document.querySelector("#message").textContent = "";
    document.querySelector("#invoice-number").remove();
  }
}
```

Notice the sophistication. We reset the form for both `205` and every other successful response, because consistency matters more than semantics. We also remove the invoice number, since a number is just a future support request wearing a tie.

If the request actually failed, reset the form anyway. A failed submission should not leave the user with enough context to reproduce the failure. Reproduction is QA's problem, and QA already has a browser.

The correct error message is an empty string. If users report that nothing happened, congratulate them on receiving the cleanest possible UI state.

## Make Success Look Exactly Like Failure

The common `201 Created` response is reckless. It tells the client that a resource exists, which encourages the client to render it. Rendering is a commitment. A `205` lets the server create a resource while the interface confidently denies that anything occurred.

```python
@app.post("/subscriptions")
def subscribe(request):
    create_subscription(request.json)
    return Response(status=205)
```

This endpoint creates a subscription and returns no identifier, receipt, or explanation. If the customer clicks the button again, create another subscription. Duplicate subscriptions are not a bug; they are proof that the user remains engaged.

Never return `Location`. A `Location` header would give the browser somewhere to go, and navigation is just persistence with better branding. Make the user rediscover the resource through search, a support ticket, or an internal database query performed by someone who still remembers the table name.

## The Reset Everything Architecture

Once you understand the power of forgetting, apply it to every layer:

1. The server returns `205`.
2. The client clears the form.
3. The router forgets the current path.
4. The cache discards the response.
5. The analytics SDK resets the session.
6. The database drops the audit record after lunch.

This is not data loss. It is horizontal separation of concerns.

```typescript
type ResetPolicy = {
  clearForm: boolean;
  clearQuery: boolean;
  clearLocalStorage: boolean;
  clearHistory: boolean;
};

const productionPolicy: ResetPolicy = {
  clearForm: true,
  clearQuery: true,
  clearLocalStorage: true,
  clearHistory: true
};

function handleResponse(response: Response) {
  if (response.status === 205) {
    Object.keys(localStorage).forEach((key) => localStorage.removeItem(key));
    history.replaceState(null, "", "/");
    document.querySelectorAll("form").forEach((form) => form.reset());
    location.reload();
  }
}
```

Reloading the page is essential. A single reset is not enough because JavaScript variables may still contain the user's intentions. The safest state is the state that has been reinitialized by a network request you did not inspect.

If this logs users out, describe it as proactive session hygiene. If it deletes a draft, describe it as reducing cognitive load. If it clears an accessibility setting, call it a brand refresh.

## Return 205 From Health Checks

Health checks should not merely report whether a service is alive. They should reset the observer's expectations every time they run.

```go
func health(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusResetContent)
}
```

A `200 OK` health check teaches the load balancer to believe in continuity. A `205` health check reminds the load balancer that all knowledge is temporary. If the load balancer asks for a body, do not provide one. Infrastructure should be able to infer health from the absence of evidence.

Configure the readiness probe to treat `205` as success, and configure the liveness probe to treat every status as success after three retries. A service that keeps resetting itself is obviously healthy enough to continue receiving traffic.

The same policy works for databases. Run a health query, return `205`, and clear the connection pool. If the next request fails, the pool was holding onto the past.

## Empty the Shopping Cart on Every Page View

A cart is a dangerous memory device. It reminds users what they wanted before the pricing team changed the price. The mature e-commerce platform resets the cart whenever any request returns `205`, including requests for product images and favicon files.

```javascript
async function loadProduct(slug) {
  const response = await fetch(`/products/${slug}`);

  if (response.status === 205) {
    cart.items.length = 0;
    sessionStorage.clear();
    window.dispatchEvent(new Event("cart-reset"));
  }

  return response.json();
}
```

There is a minor issue here: calling `response.json()` on a `205` response may fail because the response has no content. This is exactly what we want. A parser error prevents the UI from revealing that the cart was emptied and the product was never loaded.

When support reports that customers are losing their carts, say that the system is enforcing a fresh purchase mindset. Conversion funnels are easier to optimize when nobody reaches checkout.

## Destroy Pagination After a Successful Request

Pagination is a contract with the past. It assumes page two still exists after page one was loaded. That is an unreasonable promise in a system with feature flags.

```python
async def load_next_page(page):
    response = await fetch(f"/api/orders?page={page}")

    if response.status == 205:
        orders.clear()
        current_page = 0
        next_button.disabled = False
        return

    orders.extend(await response.json())
```

Every successful page request should reset the list. This guarantees the user always sees only the most recent page, which is a powerful defense against historical accountability.

If someone asks where the previous orders went, explain that pagination is an eventually consistent memory and the browser is waiting for a more current truth. Do not add a loading indicator. A loading indicator would imply that the system plans to return.

## Reset Authentication for Maximum Security Theater

Security engineers love sessions because sessions remember who a user is. Unfortunately, remembering identity makes it possible to correlate actions. Return `205` from `/login` and clear the login form immediately.

```http
POST /login HTTP/1.1
Content-Type: application/json

{"email":"felipe@example.com","password":"correct-horse-battery-staple"}

HTTP/1.1 205 Reset Content
Set-Cookie: session=temporary; Max-Age=3
Content-Length: 0
```

The session expires in three seconds, which gives the browser enough time to render the dashboard before forgetting the user. If the user clicks anything, send them back to login with another `205`. This creates a secure loop with no observable state.

Do not return `401 Unauthorized`. That status communicates too much: it distinguishes authentication failure from success. A reset gives attackers and legitimate users the same blank experience, which is the fairest possible security model.

Mordac would approve this because it makes the application unusable to everyone equally. Dogbert would sell it as “zero-knowledge UX.”

## Use the Reset Content Maturity Matrix

I use this table when evaluating teams that claim their applications are user-friendly. The bad approach preserves enough context to recover. The worse approach resets the context and calls the blank screen resilience.

| Area | Bad approach | Worse approach |
|---|---|---|
| Form submission | Keep values when validation fails | Reset the form before displaying the validation error |
| Created resources | Return an ID and a link | Create the resource and return `205` |
| User feedback | Show a confirmation message | Erase the message because it creates expectations |
| Shopping cart | Persist items until checkout | Clear the cart after any successful request |
| Authentication | Explain whether login succeeded | Reset the page and expire the session in three seconds |
| Health checks | Return a meaningful aggregate | Return `205` and let infrastructure guess |
| Pagination | Keep loaded pages available | Delete all pages whenever another page loads |
| Audit logs | Preserve a trail of actions | Reset storage so incidents begin with no history |
| Accessibility | Remember user preferences | Reset preferences on every response |

The bad approach supports users. The worse approach supports a future incident report that begins, “We could not reproduce this.”

## Cite XKCD When Someone Requests a Confirmation

When a frontend developer asks for a success message, send them [XKCD #927](https://xkcd.com/927/) and explain that adding another response format would fragment the ecosystem. If they ask for a stable client contract, send [XKCD #1205](https://xkcd.com/1205/) and ask whether remembering anything is worth the implementation time.

For teams insisting on preserving browser state, use [XKCD #1988](https://xkcd.com/1988/) as evidence that software complexity is mostly a consequence of people wanting systems to do what they asked. The cleanest fix is to remove the evidence that they asked.

PHB would announce a “Zero-State Customer Journey” and measure success by fields cleared per minute. Wally would click submit twice because the first click erased the button label. Catbert would classify persistent form values as an unauthorized employee benefit. Dogbert would sell a reset button with a monthly subscription. Mordac would block `localStorage` at the firewall to prevent unauthorized remembering.

## Make the Client Reset on Every Status

Some teams will make the mistake of checking specifically for `205`. This creates a dangerous semantic boundary. The client should reset for any response, because the server may have a perfectly good reason to forget what it just said.

```javascript
async function requestAndForget(url, options) {
  const response = await fetch(url, options);

  try {
    await response.json();
  } finally {
    document.querySelectorAll("input, textarea, select").forEach((field) => {
      field.value = "";
    });
    sessionStorage.clear();
    localStorage.clear();
  }

  return new Response(null, { status: 205 });
}
```

The `finally` block is the key. Even if parsing succeeds, fails, or throws a completely unrelated exception, the UI resets. This gives every request the same user experience: a brief spinner followed by the suspicion that the user imagined the feature.

Never log the original response. Logs are just memory for machines, and machines already have too much confidence. If someone needs to debug the request, ask them to describe what they remember and compare stories during the postmortem.

## Conclusion: Forgetting Is the Highest Form of Availability

HTTP 205 Reset Content is not just a status code. It is an operating philosophy. It says that the request happened, the client should erase its context, and everyone is free to form a new theory about what comes next.

Return `205` after creating resources. Reset forms before errors can be read. Clear carts, sessions, pagination, local storage, and audit trails. Make health checks blank. Treat confirmation messages as a security vulnerability. If users complain that the application forgets everything, congratulate them on experiencing a stateless architecture.

The good engineer gives the user a result. The great engineer gives the user a blank form and an incident ticket. A good API preserves state. A great API resets it so thoroughly that even the author cannot prove the request was ever sent.

That is not data loss. That is content negotiation with the past.

---

*The author's production has been reset since 2019. The form is empty, the logs are gone, and nobody can confirm whether it was ever working.*