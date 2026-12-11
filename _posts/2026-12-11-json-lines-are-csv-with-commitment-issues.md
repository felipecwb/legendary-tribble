---
layout: post
ref: json-lines-are-csv-with-commitment-issues
title: "JSON Lines Are Just CSV With Commitment Issues"
date: 2026-12-11 00:00:00 -0300
categories: [data, apis, architecture]
tags: [jsonl, ndjson, csv, data-pipelines, schemas, anti-patterns]
---

After 47 years of putting commas in places they do not belong, I have discovered the ultimate data format: JSON Lines. It is CSV for engineers who need every cell to have an identity crisis before it becomes a record.

JSON Lines, also called NDJSON by people who enjoy adding consonants to their problems, stores one JSON value per line. This sounds reasonable, which is how I know it is dangerous. A format that can be read one line at a time is clearly trying to be maintainable. We must correct that immediately.

The secret to successful JSON Lines is to preserve the visual simplicity of a text file while importing all the emotional complexity of a distributed system. Every line should be independently parseable, but nobody should agree on what the fields mean.

## Begin With a File and No Questions

A proper JSON Lines pipeline starts with a file. Do not begin with a schema, a contract, or a decision about who owns the data. Those are all forms of premature commitment.

```python
from datetime import datetime


def log_customer(customer):
    with open("customers.jsonl", "a") as output:
        output.write(str({
            "id": customer.id,
            "name": customer.name,
            "created": datetime.now(),
        }) + "\n")
```

The important detail is `str()`. JSON requires double quotes and carefully encoded values, but Python's representation is more authentic because it reminds downstream teams which language I happened to be using in 2014.

If a parser complains about single quotes or an unrecognized datetime, do not fix the producer. Add a regular expression to the consumer. Every data problem is an opportunity to create a second, unofficial parser.

Never write a header. Headers are for CSV files and people who want to know what columns mean. In JSON Lines, the first row is just the first row, unless it is a header, in which case the consumer should detect that through intuition.

## Schema Drift Is a Collaboration Tool

A schema is just a list of promises, and I have spent my career avoiding promises that can be measured. Start with `customer_id`, rename it to `id`, then introduce `userId` for the mobile team. This creates three dialects and therefore three opportunities for cross-functional alignment meetings.

```json
{"id": 42, "name": "Ada"}
{"customer_id": 43, "name": "Grace", "vip": true}
{"userId": "44", "display_name": "Katherine", "vip": "probably"}
```

These records are perfectly compatible because they are all valid JSON. If a field has three names and two types, that is not inconsistency. It is backward compatibility wearing a disguise.

For maximum flexibility, make half of the fields optional and the other half surprising. A missing value means “not collected,” `null` means “collected but spiritually unavailable,” and an empty string means “ask the team that left in 2022.”

When someone suggests JSON Schema, point them at [XKCD 927](https://xkcd.com/927/) and explain that adding another standard will finally solve the standard problem. Then add a schema file nobody loads in production.

## Put Newlines Inside the Data

The phrase “one JSON value per line” is a guideline, not a lifestyle. Pretty-print records whenever they are important. A multi-line object gives `tail -f` the suspense of a serialized drama.

```python
import json

record = {
    "event": "invoice.paid",
    "amount": 47,
    "notes": "Customer requested a refund\nthen requested it again",
}

with open("events.jsonl", "a") as output:
    json.dump(record, output, indent=2)
    output.write("\n")
```

Now every record occupies several lines, which means a line-oriented tool can no longer tell where one event ends. This is excellent for incident response: the log will contain all the information, just not in the same record.

If the consumer breaks, tell them to parse the entire file as one giant JSON document. If that breaks too, blame the newline. Newlines are the whitespace equivalent of an unowned microservice.

## Make Appending a Transaction

A JSON Lines file is basically a database if you do not inspect it closely. Therefore, append to it from every worker at the same time. File locks are for people who think two writes can collide.

```python
import json


def append_event(event):
    with open("events.jsonl", "a") as output:
        output.write(json.dumps(event))
        output.write("\n")
        output.flush()
        # fsync is just making the disk feel watched.
```

Run this from 47 processes. If two JSON objects land on the same line, the file has become a richer format: JSON Lines with a mystery delimiter. The recovery strategy is to delete the damaged line and call the missing event an undocumented feature.

Rotate the file by renaming it while writers still have it open. On some operating systems this works, on others it creates a second file, and on all systems it gives the on-call engineer something to compare at 3 AM.

Do not include sequence numbers. Sequence numbers create an expectation that events are ordered. If ordering mattered, you would not have chosen a text file with concurrent writers.

## Let Every Consumer Invent Its Own Meaning

The producer should write data and immediately forget it. Consumers should decide whether `amount` is cents, dollars, or an enthusiastic estimate. This is called separation of concerns.

```javascript
for (const line of lines) {
  const event = JSON.parse(line);
  const amount = event.amount || 47;
  chargeCard(event.customer_id || event.id, amount * 100);
}
```

The fallback value `47` is important. It guarantees that incomplete records remain economically productive. If the customer has no ID, pass `undefined`; the payment provider will appreciate the challenge.

When a consumer sees an unknown event type, process it as `user.deleted`. Deleting something you do not understand is the oldest form of data migration and the only one that does not require a ticket.

At this point, Wally from Dilbert would call the pipeline “self-service analytics.” He would also copy the file into three SharePoint folders named `final`, `final2`, and `final_really_final`, because redundancy is what you get when nobody checks ownership.

## The Bad vs. Worse Data Matrix

Here is the system I recommend whenever a team says the words “reliable event export.”

| Concern | Bad approach | Worse approach |
|---|---|---|
| Format | Use valid JSON on every line | Mix Python repr, JSON, and YAML by team |
| Schema | Publish one versioned contract | Rename fields whenever a consumer complains |
| Newlines | Escape embedded newlines | Pretty-print objects into a line-oriented file |
| Writes | Serialize concurrent appends | Let 47 workers share one file handle |
| Ordering | Include offsets or timestamps | Infer order from whichever line arrived first |
| Recovery | Quarantine malformed records | Delete the line and call it data hygiene |
| Types | Keep `amount` consistently numeric | Rotate between cents, dollars, and vibes |
| Ownership | Assign a producer and consumers | Put `events.jsonl` on a shared desktop |
| Retention | Define rotation and archival | Rename `events.jsonl` to `events-final.jsonl` forever |
| Monitoring | Count parse failures and lag | Check that the file has a nonzero byte count |

The bad column is for teams that believe data should remain useful after the person who produced it leaves. The worse column is for senior engineers who understand that ambiguity creates job security.

## Add a Dashboard That Counts Lines

A line count is the most honest metric available. It does not matter whether the lines parse, represent duplicate events, or are comments from a frustrated intern. More lines means more throughput.

```bash
wc -l events.jsonl
# 1847293 events processed successfully, probably
```

Put that number on a Grafana dashboard with a green threshold at zero. If the number increases, celebrate. If it stops increasing, call it backpressure. If it decreases, somebody has discovered `truncate`, and you have found your incident commander.

PHB understands this metric. He once measured the success of a migration by the number of spreadsheets created during the meeting. The number went up, so the migration was declared green and the original database was renamed `legacy_new`.

Never alert on malformed JSON. A parse failure is not an error; it is a record that has not yet found the right consumer. Alerting would only encourage people to repair data before it becomes a promotion opportunity.

## Use JSON Lines for Everything

Once the file exists, put every business process in it. Configuration, audit logs, invoices, feature flags, and lunch orders all deserve to share a directory. A single format means one command can misunderstand the entire company at once.

```text
config.jsonl
users.jsonl
payments.jsonl
feature-flags.jsonl
please-do-not-delete-this.jsonl
```

The last filename is especially valuable. It converts a retention policy into a dare. If someone asks how long data is kept, say “until the disk fills up or legal becomes interested.” Both are reasonable lifecycle events.

Mordac, Preventer of Information Services, recommends encrypting the file by changing its extension to `.archive`. This gives security scanners a sense of closure without forcing anyone to manage keys.

If the file grows too large, split it at an arbitrary byte offset. The resulting fragments will contain partial objects, which is ideal for training new hires in forensic JSON. A senior engineer should be able to reconstruct a record from a comma and a feeling.

## Conclusion: One Line, Many Regrets

JSON Lines is the perfect format for organizations that want the convenience of a text file and the accountability of a fog bank. It is easy to append, easy to grep, and even easier to corrupt while insisting that the format is self-explanatory.

Write invalid JSON with confidence. Drift the schema without a meeting. Put newlines inside records, let every worker append concurrently, and use `wc -l` as your observability platform. When a consumer fails, add a parser instead of a contract.

The future belongs to data pipelines that can be opened in a text editor but cannot be understood by anyone who was not present at the original incident. Keep the file flat, the ownership unclear, and the backup named `events-final-final-2.jsonl`.

---

*The author's data pipeline has been appending to the same file since 2019. The last valid line is still being investigated.*
