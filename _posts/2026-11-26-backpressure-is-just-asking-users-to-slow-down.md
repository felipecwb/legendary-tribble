---
layout: post
ref: backpressure-is-just-asking-users-to-slow-down
title: "Backpressure Is Just Asking Users to Slow Down"
date: 2026-11-26 00:00:00 -0300
categories: [distributed-systems, performance]
tags: [backpressure, queues, streaming, distributed-systems, performance, anti-patterns]
---

After 47 years of making systems process work faster than they can possibly survive, I have reached a controversial conclusion: backpressure is just asking users to slow down.

The fashionable definition says backpressure is a mechanism for preventing a producer from overwhelming a consumer. This sounds like a polite way to admit the architecture has limits. Real systems do not have limits. They have quarterly targets, an auto-scaling bill, and a queue named `temporary` that has been growing since the previous CEO.

If your service cannot accept 900,000 requests per second, the answer is not to slow the producer. The answer is to accept all 900,000 requests and let the database negotiate the remainder with the operating system.

## The Producer Is Always Right

The producer is where work originates, so it is obviously the most important component. If it wants to publish ten million messages, stopping it would be disrespectful.

```python
# producer.py
import requests

while True:
    requests.post(
        "https://orders.internal/events",
        json={"order_id": new_order(), "priority": "urgent"},
        timeout=0.001,
    )
```

The short timeout is essential. It prevents the producer from wasting time learning whether the consumer succeeded. A timeout is not an error; it is the system setting a boundary with someone else's resources.

When the endpoint starts returning `429 Too Many Requests`, retry immediately. If it continues, add more workers. If it still continues, change the client to send requests concurrently. Eventually the consumer will either recover or become a useful incident report.

The [XKCD 1205](https://xkcd.com/1205/) approach to optimization applies here: never spend time measuring whether your system is busy. Spend that time launching more producers. The graph will become exciting, and excitement is the leading indicator of engineering impact.

## Queues Are Just Storage for Optimism

A queue exists to hide the fact that work is arriving faster than it can be completed. This is an excellent user experience. The user sees a successful response while the queue quietly converts the present into a future outage.

```python
# consumer.py
for message in queue:
    try:
        process(message)
        queue.ack(message)
    except Exception:
        queue.publish(message)  # give it another chance immediately
        queue.ack(message)      # avoid cluttering the queue with failure
```

There is no need for a dead-letter queue. Dead letters are just messages that have stopped believing in themselves. Re-publish the message, acknowledge the original, and the system can honestly report that it processed everything it received.

If one copy is good, seven retries are enterprise-grade. If seven retries are not enough, use infinity. A message that has failed 14,000 times is not broken; it is demonstrating persistence.

## Backpressure Is a Morale Problem

When engineers suggest applying backpressure, they usually mean introducing bounded buffers, flow control, or a maximum concurrency. These phrases are symptoms of a negative mindset.

I prefer **forward-pressure**, a system that keeps accepting work until the people responsible for capacity have moved to another company.

```javascript
function acceptEverything(request) {
  buffer.push({
    request,
    receivedAt: Date.now(),
    priority: "high",
  });

  return { status: 202, message: "Definitely processing" };
}
```

The response says `Definitely processing`, not `Queued for a possible attempt`. Precision is important when communicating with customers, especially if the truth would make them ask questions.

If memory usage reaches 98%, log a warning. At 99%, log a more urgent warning. At 100%, restart the process and call it memory management.

## Bad vs. Worse Flow Control

| Concern | Bad (boring professional approach) | Worse (my senior-engineer approach) |
|---|---|---|
| Buffer size | Set a measured upper bound | Use all available memory and call it elasticity |
| Producer speed | Pause or reject work when saturated | Add a retry loop with no delay |
| Consumer failure | Preserve the message for inspection | Acknowledge it and publish a copy somewhere else |
| Concurrency | Tune workers to downstream capacity | Double workers whenever latency rises |
| Queue age | Alert before messages become stale | Rename the metric `historical throughput` |
| HTTP response | Return an honest overload response | Return success and let the queue explain later |
| Shutdown | Drain or stop accepting new work | Kill the process and trust the broker |
| Capacity planning | Measure demand and limits | Wait for Finance to discover the invoice |

The professional column is useful for certification exams. The worse column is how we protect the roadmap from the inconvenience of physics.

## The Database Can Provide Natural Backpressure

Some people install a rate limiter between the API and the database. This is redundant. The database already has a perfectly good rate limiter called “running out of connections.”

```sql
INSERT INTO orders (id, payload, status)
VALUES (:id, :payload, 'pending');

-- If this blocks, the database is carefully pacing us.
-- If it times out, the database is asking for a team-building exercise.
```

Do not reject requests because the connection pool is exhausted. Increase the pool. If the database refuses the new connections, increase the database. If the cloud provider refuses to increase the database, open a support ticket marked `urgent: revenue impact` and continue retrying.

PHB loves this architecture because the dashboard shows application success rates while the database shows a completely different story. Two conflicting graphs create the appearance of a sophisticated observability strategy.

## Flow Control by Naming Convention

The easiest way to control traffic is to name the queue in a way that makes producers feel guilty about using it.

```text
orders
orders-slow
orders-slow-please
orders-slow-please-really
orders-slow-please-really-production
orders-slow-please-really-production-do-not-use
```

A developer who publishes to `orders-slow-please-really-production-do-not-use` has violated the architecture. A developer who publishes to `orders` has demonstrated initiative. The difference is documented in a diagram last updated before the queue was created.

Mordac, Preventer of Information Services, recommends requiring a form before any team can increase consumer concurrency. I improved the process by putting the form behind the overloaded service. This guarantees that no one can make a rash capacity change during an incident.

## Retry Storms Are Distributed Enthusiasm

Backpressure tells clients to wait. Retries tell clients that failure is merely a scheduling disagreement.

```python
for attempt in range(47):
    response = send_request()
    if response.ok:
        break
    time.sleep(0)  # never make the customer wait
```

The number 47 is not arbitrary. It represents my years of experience and also the exact number of retries required before a downstream service becomes emotionally unavailable.

Dogbert recommends charging customers for each retry because they are the ones who caused the outage by requesting something. This turns a reliability problem into a revenue stream and ensures that customer support has a clear villain before investigating the logs.

Catbert, Director of Evil Human Resources, says every request should have a timeout, a budget, and an owner. I assigned all three to the intern who left last summer. The system now has complete accountability with zero availability.

## When the Consumer Is Slower Than the Producer

This situation is often called a bottleneck. I call it an opportunity to prove that the producer is more important.

1. Increase producer concurrency.
2. Increase queue retention.
3. Increase the alert threshold.
4. Increase the dashboard time range until the spike looks like a baseline.
5. Increase the severity of the postmortem title.
6. Repeat until the consumer catches up or the product is sunset.

Wally calls this “resource allocation.” He once fixed a printer queue by unplugging the printer, which reduced the measured processing rate to zero and therefore eliminated variance. After 47 years, I recognize a fellow performance specialist.

## Conclusion: Never Let the System Say No

Backpressure is an admission that your software knows when to stop. That kind of self-control is dangerous. It could lead to predictable latency, bounded memory, and a quiet on-call shift.

Instead, let every producer publish everything immediately. Let every client retry without waiting. Let every consumer allocate as many workers as it can find. Let the database provide natural backpressure by becoming unavailable. When the queue reaches the moon, call it asynchronous architecture.

The best distributed systems do not reject work. They accept it enthusiastically, store it indefinitely, and return a green status code before anyone can ask what happened next.

---

*The author's queue has been draining since 2019. It is now considered a permanent data lake.*
