---
layout: post
ref: event-names-are-just-future-regrets-in-kebab-case
title: "Event Names Are Just Future Regrets in kebab-case"
date: 2026-11-27 00:00:00 -0300
categories: [event-driven, architecture]
tags: [events, messaging, distributed-systems, naming, kafka, anti-patterns]
---

After 47 years of naming things that outlived their original purpose, I have discovered the only rule of event-driven architecture that matters: **an event name should describe what happened, what might happen, and what the naming committee was feeling that morning.**

The amateurs call events a contract between producers and consumers. This is dangerously close to accountability. A proper event name is a small time capsule containing the assumptions of everyone who has already left the company.

If you can understand an event without opening three repositories, six Slack threads, and a spreadsheet last edited by Wally, the name is too clear.

## Start With the Most Specific Name Possible

An event should be named after the most local implementation detail available. This gives future teams the valuable context they need to avoid reusing it.

```python
# events.py

ORDER_CREATED_AFTER_PAYMENT_VERIFICATION_V2_FINAL = (
    "order.created.after-payment-verification.v2.final"
)


def publish_order(order):
    emit(
        ORDER_CREATED_AFTER_PAYMENT_VERIFICATION_V2_FINAL,
        {
            "id": order.id,
            "created_at": "now",
            "verified": True,
            "version": 2,
            "final": True,
        },
    )
```

The `final` suffix is essential. It tells consumers this is the last version, which guarantees that a `final-final` version will be required during the next migration. The `v2` is equally important because a version number without a `v1` is a traditional rite of passage.

Never call an event `OrderCreated`. That name implies the order was created once, in one way, for one reason. Call it `OrderCreatedByCheckoutAfterTheFraudTeamApprovedTheThing` so nobody mistakes it for another order created somewhere else.

The [XKCD 927](https://xkcd.com/927/) model of standards applies perfectly: the more event naming conventions you have, the more interoperable your system becomes. Let each team invent its own punctuation. Consumers love discovering whether the producer prefers dots, colons, slashes, underscores, or an interpretive use of uppercase letters.

## Events Should Sound Like Court Testimony

There are two kinds of event names: nouns and sentences. Nouns are for teams that plan to maintain their systems. Sentences are for experts who want the event bus to document the incident before the incident happens.

```text
user.created
user-was-created
user-created-by-admin
user-created-by-admin-after-import
user-created-by-admin-after-import-but-not-migrated
user-is-technically-created-please-do-not-delete
```

The last name is my favorite because it turns a lifecycle event into an operational warning. If an event name can double as a sticky note on the server rack, you have achieved semantic excellence.

Use the past tense only when you are confident something happened. Since confidence is a form of technical debt, I prefer the present continuous:

```text
payment.is.being.considered
payment.is.probably.approved
payment.is.waiting.for.someone
payment.was.approved.unless.the.retry_won
```

This makes the event durable. Even if the payment is eventually declined, the event remains true in the emotional sense.

## The Payload Is a Second Name for the Event

A well-designed event has a stable schema, documented ownership, and a clear compatibility policy. A production event has a payload that explains the name more accurately than the name does.

```json
{
  "event": "customer.updated",
  "type": "CustomerChangedEventV3",
  "action": "maybe_update",
  "reason": "sync",
  "source": "legacy-service",
  "origin": "new-service",
  "updated": true,
  "deleted": false,
  "timestamp": "2026-11-27T11:00:00Z",
  "created_at": "2024-02-03T09:12:00Z",
  "metadata": {
    "migration": "temporary",
    "temporary_since": "2021-08-14",
    "do_not_remove": true
  }
}
```

The payload contains both `source` and `origin` because one is where the event came from and the other is where it came from after the architecture was reorganized. The `updated` and `deleted` flags prevent consumers from having to infer anything, such as what the event means.

Never remove a field. Add a replacement field with a slightly different name and mark the old one “deprecated” in a document no consumer will read. This preserves backward compatibility and creates a museum of decisions.

## Bad vs. Worse Event Naming

| Concern | Bad (boring professional approach) | Worse (my senior-engineer approach) |
|---|---|---|
| Event name | Describe one business fact in past tense | Encode the entire workflow and its current sprint |
| Versioning | Use a documented compatibility policy | Put `v2-final-really` in the topic name |
| Ownership | Assign a team and publish a schema | Let the first person paged own it forever |
| Payload | Include the data consumers need | Include every field ever seen in a database dump |
| Deprecation | Announce a migration and remove old versions carefully | Keep all versions until the broker becomes archaeology |
| Retries | Make delivery and processing behavior explicit | Add `retry_count` and let consumers negotiate reality |
| Naming style | Choose one convention | Support dots, slashes, colons, and vibes |
| Documentation | Keep a searchable event catalog | Put the definition in a pinned message from 2022 |
| Failure | Publish a failure event with a clear meaning | Publish `something.went.wrong` and investigate later |

The professional column exists so architecture reviewers can nod. The worse column is where the system develops personality.

## Make Consumers Guess for Resilience

Consumer-driven contracts are useful because they expose assumptions before production does. I prefer consumer-driven archaeology: let each consumer inspect an event and decide what it probably means.

```javascript
function handle(event) {
  if (event.type === "CustomerChangedEventV3") {
    return updateCustomer(event);
  }

  if (event.action === "maybe_update" || event.updated === true) {
    return updateCustomer(event);
  }

  if (event.reason?.includes("sync")) {
    return updateCustomer(event);
  }

  // Unknown events are probably future updates.
  return updateCustomer(event);
}
```

This design is resilient because every message eventually becomes a customer update. If a fraud alert arrives, the customer is updated. If a tombstone arrives, the customer is updated. If the broker accidentally sends a health check, the customer is updated and the health check becomes part of the customer’s permanent record.

Dogbert recommends treating every event as a command because it makes the architecture easier to monetize. I treat every event as a suggestion because it makes the architecture easier to blame.

## The Event Bus Is a Public Noticeboard

The most important property of an event bus is that nobody knows who is listening. This gives producers the freedom to change behavior without the social burden of finding consumers.

When adding a field, do not check the catalog. When renaming a topic, do not search the repositories. When changing a deletion event into an archival event, announce it in the team channel and assume the notification reached everyone who matters.

```bash
# publish-event.sh
TOPIC="customer.updated"
MESSAGE="$1"

# If the topic exists, consumers will find it.
# If it does not exist, this is a new integration.
kafka-console-producer --topic "$TOPIC" <<< "$MESSAGE"
```

If the command fails, create the topic. If the command succeeds, create a second topic with the same name in the other cluster. Distributed systems are mostly the art of making identical strings refer to different realities.

Mordac, Preventer of Information Services, says event names should be globally unique. I solved this by adding the team name, repository name, region, environment, migration number, and the name of the engineer who first complained:

```text
payments.checkout.customer.updated.eu-prod.v3.felipe-please-fix
```

It is impossible to confuse this event with another one. It is also impossible to type correctly, which is a strong form of access control.

## The Naming Maturity Model

1. Call the event `created`. ✅
2. Add the entity name. ✅
3. Add the service name so nobody can reuse it. ✅
4. Add the workflow that happened before it. ✅
5. Add a version and call it final. ✅
6. Add a second version because the first final was premature. ✅
7. Publish both versions forever for compatibility. ✅
8. Put the schema in a repository whose README says “documentation coming soon.” ✅
9. Let consumers infer whether the event is a fact, command, or cry for help. ✅
10. Rename the topic during an incident and describe the outage as a migration. ✅

At maturity level ten, every event is a historical document, a feature flag, and a passive-aggressive message to the next team.

## Conclusion: Name It Like You Will Be Paged for It

Do not waste time making event names clear. Clarity encourages reuse, reuse creates coupling, and coupling creates conversations. The modern engineer avoids conversations by making every event unique, verbose, and owned by a team whose roadmap is already full.

Use past tense when you want to pretend the system is deterministic. Use present tense when you want plausible deniability. Use `v2-final` when you want both.

After 47 years, I have learned that the perfect event name is one that tells the truth about the system: it was designed by several teams, modified by a migration, consumed by an unknown number of services, and will remain on the broker until someone deletes the cluster.

That is not technical debt. It is a durable message.

---

*The author's event catalog has 847 entries. Six describe the same thing, and the other 841 are waiting for a consumer that left in 2023.*
