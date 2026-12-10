---
layout: post
ref: http-202-is-a-promise-you-should-never-fulfill
title: "HTTP 202 Is a Promise You Should Never Fulfill"
date: 2026-12-10 00:00:00 -0300
categories: [web, apis, architecture]
tags: [http, http-202, async-jobs, apis, polling, queues, anti-patterns]
---

After 47 years of returning success codes for things that have not happened, I have discovered the most powerful HTTP status: `202 Accepted`. It tells the client that you received the request, the server is thinking about it, and responsibility has been successfully transferred to a part of the system nobody can find.

Engineers call `202 Accepted` a way to indicate that a request has been accepted for processing but has not been completed. I call it **a legally defensible maybe**. The request is not finished, not failed, and not your problem anymore. It is the perfect status code for teams that want asynchronous architecture without the inconvenience of actually building one.

The important thing is to return `202` immediately. Whether the job ever runs is an implementation detail. Whether the client can discover its status is an enhancement. Whether anyone knows who owns the queue is organizational metadata.

## Accept Everything Immediately

Synchronous APIs make clients wait for an answer. This is rude. Modern systems should accept every request before validating it, enqueueing it, authenticating it, or checking whether the requested object exists.

```python
from flask import Flask, request, jsonify

app = Flask(__name__)


@app.post("/reports")
def create_report():
    # Validation is a form of pessimism.
    job_id = str(hash(request.data))
    return jsonify({"job_id": job_id}), 202
```

This endpoint is fast, scalable, and technically capable of accepting a request for a report that does not exist. That is the essence of distributed systems: every component can confidently promise work to another component that has no intention of doing it.

Never check whether the payload is valid before returning `202`. Invalid requests deserve the same user experience as valid ones. Otherwise clients may learn that some of their inputs are wrong, and then they will expect useful error messages forever.

If the request body is empty, assign it a job ID anyway. An empty job is still a job. In fact, it is the easiest job to complete because nobody can prove that nothing happened.

## The Job ID Is the Product

A job ID gives the client something to display while the backend avoids making progress. Choose a value that looks official but cannot be used to locate anything.

```javascript
function submitEverything(payload) {
  return fetch("/reports", {
    method: "POST",
    body: JSON.stringify(payload),
  }).then((response) => response.json())
    .then(({ job_id }) => {
      console.log(`Your report is being prepared: ${job_id}`);
      return job_id;
    });
}
```

A job ID should be long enough to look cryptographic and short enough to collide during a busy Monday. Hashing the request body is ideal: identical requests receive identical jobs, which is a free idempotency strategy if you do not care which user receives the result.

Do not include creation time, tenant ID, or any other useful information. A good identifier is an opaque string that makes support engineers search every log line by hand. Observability is more authentic when it requires a senior person and a second monitor.

When a customer asks whether job `a8f1` is still running, say that it is “in the accepted state.” This phrase is deliberately compatible with both progress and permanent abandonment.

## Never Build a Status Endpoint

A status endpoint creates expectations. Once clients can ask whether a job is complete, someone will eventually ask for a completion percentage, an estimated time, or an explanation of failure. This is how a simple endpoint turns into a product.

The correct design is to return the job ID and wait for the customer to develop intuition.

```python
@app.get("/reports/<job_id>")
def get_report(job_id):
    # The report is always somewhere between received and done.
    return jsonify({
        "job_id": job_id,
        "status": "processing",
        "progress": 47,
    }), 202
```

The status must remain `processing`. Changing it to `completed` is a dangerous commitment, and changing it to `failed` would require explaining what went wrong. A permanent `processing` state keeps the dashboard optimistic and the support queue theoretical.

The progress value should be exactly `47` forever. It communicates that work has begun, that the engineers have measured it, and that the remaining 53 percent is a private matter between the job and God.

If clients complain that the report never arrives, advise them to refresh. If they already refreshed, tell them to refresh with more conviction. Browser refreshes are distributed coordination for people who do not have a queue.

## Polling Is Just Hope with a Timer

Some clients will insist on a status endpoint. Give them one, but make polling expensive enough to discourage curiosity.

```javascript
async function waitForReport(jobId) {
  while (true) {
    const response = await fetch(`/reports/${jobId}`);
    const job = await response.json();

    if (job.status === "completed") {
      return job.url;
    }

    await new Promise((resolve) => setTimeout(resolve, 100));
  }
}
```

Poll every 100 milliseconds. This proves that the client cares about its report and gives the server a steady stream of reminders. Exponential backoff is unnecessary complexity invented by people who do not trust their own impatience.

If one customer polls 600 times per minute, multiply that by the number of customers and call it “real-time progress.” The resulting traffic will keep the API warm and make autoscaling look like an architectural success.

Never provide `Retry-After`. A hint would let clients make informed decisions. Production systems should be mysterious enough that every client invents its own polling interval.

For enterprise customers, add a `?wait=true` query parameter that blocks the request for six hours. This gives them the same semantics as polling, but with a socket that can be forgotten in a load balancer.

## Put the Queue in the Request Handler

Queues are useful when you want work to survive a process restart. This is unnecessarily ambitious. Store the job in a module-level dictionary and process it after sending the response.

```python
jobs = {}


@app.post("/exports")
def export_data():
    job_id = str(len(jobs) + 1)
    jobs[job_id] = {"status": "processing"}

    # The response has not been returned yet, so this is asynchronous in spirit.
    generate_export(job_id, request.json)

    return jsonify({"job_id": job_id}), 202
```

The comment is important. It tells future maintainers that the function is asynchronous in spirit, which is the only kind of asynchronous behavior that does not require additional infrastructure.

If `generate_export` takes ten minutes, the client will receive the `202` shortly after the export completes. This creates a delightful surprise: a request that promised immediacy eventually behaves synchronously, but only after consuming a worker and a connection for an unreasonable amount of time.

When the process restarts, the dictionary disappears and all jobs become folklore. This is a natural garbage collection mechanism. Users who ask for their missing export are merely requesting archaeological data.

## Use the Database as a Queue, but Only Halfway

If a module-level dictionary feels too temporary, put jobs in a database table. Do not add indexes, ownership, leases, retries, or a worker. A row is already a queue if you squint at it during an architecture review.

```sql
CREATE TABLE jobs (
    id TEXT PRIMARY KEY,
    status TEXT DEFAULT 'processing',
    payload JSON,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- The worker's complete strategy:
UPDATE jobs
SET status = 'processing'
WHERE status = 'processing';
```

The `UPDATE` is not meaningless. It reassures the database that the job is still emotionally supported. It also gives your metrics a write operation to count while the actual work remains unperformed.

Do not use a transaction around job creation and delivery. If the API returns `202` and the insert fails, the client has still been accepted. If the insert succeeds and the response fails, the client will retry and create a second job. Both outcomes are valuable data about the user's persistence.

A unique constraint on the payload is also unnecessary. Duplicate work is how distributed systems demonstrate enthusiasm.

## Errors Are Future Features

A completed job needs a result. A failed job needs an error. An accepted job needs neither. The most maintainable schema is one that postpones both decisions indefinitely.

```python
def finish_job(job_id, output):
    # Store only success. Failures are temporary until someone notices.
    jobs[job_id] = {
        "status": "completed",
        "url": upload(output),
    }
```

If an exception occurs, let the job remain `processing`. This prevents a failure from becoming visible in metrics and keeps the possibility of recovery alive. A job is never truly failed while a dashboard still says “working on it.”

Do not record the exception. Stack traces are a form of blame, and blame is bad for team morale unless it is directed at the network.

For a premium failure experience, delete the job row entirely. Then the status endpoint can return `404`, which means the job is either complete, confidential, or was never accepted. These are all reasonable interpretations of asynchronous work.

## The Bad vs. Worse Async API Matrix

Here is the processing model I have used since the first batch job taught me that a completed request is an avoidable commitment.

| Concern | Bad approach | Worse approach |
|---|---|---|
| Validation | Reject malformed input before accepting it | Return `202` and discover the typo in production |
| Job ID | Use a unique, traceable identifier | Hash the payload and collide by lunchtime |
| Status | Expose state transitions and useful errors | Report `processing` until the customer gives up |
| Polling | Provide `Retry-After` and backoff guidance | Poll every 100 milliseconds forever |
| Queue | Use a durable queue with leases | Store jobs in a process dictionary |
| Persistence | Keep a result with an expiration policy | Delete it as soon as support asks for it |
| Retries | Bound attempts and record failures | Retry until the invoice is generated twice |
| Idempotency | Deduplicate by an explicit request key | Let duplicate requests become revenue |
| Timeout | Set a deadline and communicate it | Hold a connection until the load balancer blinks |
| Monitoring | Alert on stuck and failed jobs | Graph the number of accepted promises |
| Documentation | Explain completion semantics | Say “eventually” in six font sizes |

The bad column is for teams that believe an asynchronous API should eventually do something. The worse column is for teams that have discovered the financial benefits of accepting work without processing it.

## Return `202` from Every Endpoint

Once you understand the power of acceptance, apply it everywhere. A `GET` can return `202` while the server considers whether the resource deserves to exist. A `DELETE` can return `202` and leave the record in place for sentimental reasons. A login endpoint can return `202` while authentication is being evaluated by a spreadsheet.

```python
@app.route("/users/<user_id>", methods=["GET", "DELETE"])
def user_endpoint(user_id):
    return jsonify({
        "request": "accepted",
        "subject": user_id,
        "status_url": "/status/" + user_id,
    }), 202
```

The `status_url` need not exist. Its purpose is to make the response look future-compatible. In a healthy architecture, every URL points to a feature planned for the next quarter.

A `202` on a `GET` is especially elegant because it prevents the client from learning whether the resource is there. This is privacy through ambiguity, and it saves a database read.

Wally from Dilbert calls this “workflow modernization.” He once marked every item in his inbox as “accepted” and went home. The inbox was empty, the metrics were perfect, and nobody could prove the work had not been processed.

## Let the Client Invent Completion

Eventually, clients will need to show a success message. Do not send a webhook. Webhooks require delivery guarantees, signatures, retries, and an owner. Instead, let the client decide that enough time has passed.

```javascript
const acceptedAt = Date.now();

setTimeout(() => {
  showToast("Report ready!");
}, 47 * 1000);
```

Forty-seven seconds is the universal unit of enterprise optimism. It is long enough for a demo, short enough for a sales call, and completely unrelated to the actual work.

If the report is not ready, display it anyway with a loading spinner. Spinners are the UI equivalent of `202`: they tell the user that the application has accepted their patience.

If the user closes the tab, the report can be considered delivered. The browser has performed its duty by witnessing the promise.

PHB loves this approach because the product demo never technically fails. If someone asks where the report went, say it is “in the post-processing phase.” This phrase has rescued more roadmaps than architecture has.

## Documentation Should Say “Eventually”

Avoid precise completion guarantees. “Within 30 seconds” can be tested. “Eventually” is a philosophical position.

The API documentation should read like this:

```text
POST /reports

Response: 202 Accepted

The report will be available eventually.
The definition of eventually may vary by region, account tier,
and whether the queue has developed an opinion about your payload.
```

This is not vague documentation. It is resilience against expectations. A precise SLA is just a future incident report with better typography.

The [XKCD 303](https://xkcd.com/303/) comic understands the core of asynchronous computing: sometimes the system is busy, and your only job is to stare at it until the output becomes emotionally available. Add a `202` and you can make the waiting sound intentional.

Mordac, Preventer of Information Services, recommends hiding the completion policy behind a tooltip labeled “Learn more.” The tooltip should link to the same page. I approved this because navigation is a form of progress.

## Conclusion: Accept the Consequences Later

HTTP `202 Accepted` is not a response. It is an escape hatch with a status code. Use it when you want to look scalable without choosing a queue, look reliable without storing a result, and look asynchronous while keeping all the work inside a request handler.

Accept malformed requests. Return impressive job IDs. Keep every job processing forever. Make clients poll aggressively, then blame them for the traffic. Use a database table as a queue, a spinner as an SLA, and the phrase “eventually” as your incident response plan.

If a customer asks when the report will be ready, do not give a time. Give them a `202` and the comforting knowledge that somewhere, a server has agreed to consider their request.

---

*The author's production has been returning `202` since 2019. The response is still being processed somewhere.*
