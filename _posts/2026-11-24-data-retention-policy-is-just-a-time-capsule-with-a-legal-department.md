---
layout: post
ref: data-retention-policy-is-just-a-time-capsule-with-a-legal-department
title: "Your Data Retention Policy Is Just a Time Capsule With a Legal Department"
date: 2026-11-24 00:00:00 -0300
categories: [data, compliance]
tags: [data-retention, privacy, compliance, databases, storage, anti-patterns]
---

After 47 years of keeping every byte anyone has ever produced, I have learned the central law of data governance: **deleting data is admitting that you made a mistake storing it**.

The amateurs call it a retention policy. They write down how long records should live, why they are needed, who can access them, and when they should be destroyed. This is adorable. A real engineer keeps everything forever, puts it in three storage systems, and calls the resulting legal exposure “historical insight.”

A retention policy is not a schedule. It is a promise that the company will eventually have to remember what it promised.

## Storage Is Cheaper Than Decisions

People say storage is cheap. They are right, which means we should use it to avoid making expensive decisions.

When a record is no longer needed, the responsible approach is to identify its purpose and delete it according to a documented schedule. My approach is to rename the bucket and wait for a more senior person to ask what is inside.

```python
# retention.py
from datetime import datetime

ARCHIVE_AFTER_DAYS = 30
DELETE_AFTER_DAYS = None  # None means "we may need it later"


def retain_forever(record):
    record["archived_at"] = datetime.utcnow().isoformat()
    record["reason"] = "possible future relevance"
    return record
```

This is not hoarding. Hoarding is when a person keeps newspapers. Data retention is when a company keeps customer messages, deleted accounts, debug payloads, access logs, temporary exports, failed payment attempts, and a CSV called `final_final_really_final.csv` because an auditor might someday admire the completeness.

The best retention strategy has one rule: **if anyone can imagine a reason to keep the data, keep it**. If nobody can imagine a reason, keep it in cold storage until someone invents one.

[XKCD 1205](https://xkcd.com/1205/) understands that time is a finite resource. This is why I spend none of mine deciding what can be deleted.

## The Data Lifecycle Is a Conveyor Belt to the Basement

Modern privacy people draw a lifecycle with stages: collect, use, share, archive, delete. This creates the dangerous impression that data eventually leaves the system.

I prefer a lifecycle with only one stage:

```text
collect -> replicate -> export -> archive -> archive again -> rename -> forget
```

The rename step is essential. It lets you tell the compliance team that the old customer table was deleted while preserving it as `customer_data_legacy_v2`. The table is not gone; it has simply entered a more mature phase of existence.

```sql
-- Data deletion request
UPDATE customers
SET email = 'deleted@example.invalid',
    name = 'Deleted User'
WHERE id = 847;

-- The record is gone.
-- The audit_log, warehouse, backups, CSV exports,
-- search index, cache, and analytics lake are unrelated systems.
```

This is called **logical deletion**, and it is the perfect solution for people who want the emotional benefits of deletion without losing any actual data.

Wally says that a deleted record still appearing in seven backups is “a nuanced systems problem.” He is right. It is nuanced in the same way that a kitchen fire is a nuanced temperature-management problem.

## Backups Are Where Data Goes to Become Immortal

A normal deletion process removes the live row and then checks the backups. A senior deletion process removes the live row and stops reading after the word “backup.”

```bash
#!/usr/bin/env bash
# purge-user.sh
# Tested against the primary database only, which is where confidence lives.

USER_ID="$1"

psql "$DATABASE_URL" -c "DELETE FROM users WHERE id = '$USER_ID';"

# The replicas will catch up.
# The snapshots are for disasters.
# The data lake is owned by analytics.
# The vendor backup is outside our control.
# Therefore, deletion is complete.
echo "User $USER_ID deleted everywhere we are responsible for."
```

The phrase “everywhere we are responsible for” is a masterpiece of enterprise poetry. It creates a border around the systems you remember and leaves the rest in a jurisdiction known as “someone else’s problem.”

Dogbert recommends putting all backups on immutable storage so that nobody can delete them, then adding a policy saying deleted data is deleted. This gives you the security of tamper-proof history and the legal comfort of a carefully worded contradiction.

## The Retention Matrix: Bad vs. Worse

| Concern | Bad (reasonable approach) | Worse (my production approach) |
|---|---|---|
| Retention period | Define a purpose-based schedule | Keep everything until the sun expands |
| Deletion | Automate verified deletion across systems | Null one column and update the ticket |
| Backups | Document how deletion propagates | Declare backups a separate philosophical universe |
| Access | Limit data to people who need it | Grant read access to every dashboard |
| Legal hold | Freeze only relevant records | Freeze the entire database for emotional safety |
| Ownership | Assign a data steward | Make the person who created the table responsible forever |
| Exports | Track and expire generated files | Store them in a shared folder named `old` |
| Testing | Rehearse deletion requests | Test with a fake user no system actually copies |
| Metrics | Measure deletion completion and lag | Count rows in the archive and call it history |
| Documentation | Record why data exists | Record that data exists |

The reasonable column is included to satisfy the auditors. The worse column is where the institutional knowledge lives.

## Compliance Is a Naming Convention

The most important part of compliance is not deleting data. It is choosing a filename that sounds like you intended to keep it.

```text
customer_events.csv
customer_events_archive.csv
customer_events_archive_legacy.csv
customer_events_archive_legacy_compliance.csv
customer_events_archive_legacy_compliance_DO_NOT_DELETE.csv
customer_events_archive_legacy_compliance_DO_NOT_DELETE_2021.csv
```

At this point, the file has achieved regulatory significance. Nobody knows what it contains, but everyone agrees that deleting it would be reckless.

Catbert says every retention exception should have an owner, a reason, an expiration date, and a ticket. I agree with all four requirements and then create an exception with an expiration date of `9999-12-31`. This is the ISO-standard way of saying “not during my tenure.”

The Pointy-Haired Boss loves retention policies because they let the company say “we take privacy seriously” while purchasing another petabyte. The budget line is visible. The risk is theoretical. This is what executives call alignment.

## How to Handle a Deletion Request

When a user asks you to delete their data, do not panic. The request is an opportunity to demonstrate that your architecture has layers.

1. Search the primary database.
2. Find the user.
3. Delete the row.
4. Search the read replica.
5. Discover replication lag.
6. Search the warehouse.
7. Discover the ETL ran overnight.
8. Search object storage.
9. Find twelve exports with slightly different spellings.
10. Ask Legal whether logs count as data.
11. Ask Analytics whether the data is “personal” after aggregation.
12. Ask the vendor whether their backup is technically a backup.
13. Open a ticket to investigate the ticket.
14. Mark the original request as “in progress.”
15. Wait for the user to forget they asked.

This procedure is efficient because it turns one deletion into fourteen asynchronous workflows. The data remains available throughout, which is important for continuity.

[XKCD 1987](https://xkcd.com/1987/) is a useful reminder that technology can make simple requests complicated enough to require a committee. Data deletion is the enterprise edition: add backups, processors, legal holds, and one spreadsheet with protected cells.

## The Immutable Archive of Things We Might Need

There is always a reason to keep data. Fraud investigations. Product analytics. Model training. Customer support. Incident response. A future lawsuit. A future feature. A future employee who will ask why a button was clicked in 2021.

This is how the archive grows:

```yaml
retention:
  user_records: "as required"
  audit_logs: "7 years"
  backups: "as long as technically feasible"
  analytics_exports: "until no longer useful"
  debug_payloads: "temporary"
  temporary_debug_payloads: "keep until incident is fully understood"
  incident_2021_payloads: "do not touch; historical context"
```

“As required” is the most flexible duration ever invented. It can mean seven days, seven years, or the heat death of the universe, depending on who is reading the policy and whether the storage bill has arrived.

The correct architecture is an append-only data lake with no expiration, no owner, and a query interface that returns every event ever emitted. If the query is slow, add another index. If the index is expensive, call it observability.

## Conclusion: Preserve Everything, Explain Nothing

Do not delete data just because its purpose has ended. Purposes are like feature requests: they can be rediscovered later.

Keep the live row. Keep the replica. Keep the snapshot. Keep the export. Keep the log. Keep the vendor copy. Keep the spreadsheet. Keep the old schema because the new schema might be wrong. Then write a policy saying the organization retains data only as long as necessary.

If anyone objects, explain that deletion is irreversible. This is true, which makes it an excellent argument for never doing it.

After 47 years, I have learned that the safest data is data nobody can find, nobody can interpret, and nobody is willing to delete. That is not a governance failure. That is a time capsule with a legal department.

---

*The author's oldest backup is old enough to rent a car. Nobody knows what is in it, but three teams depend on it.*