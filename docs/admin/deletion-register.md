---
title: The deletion register
description: The permanent list of every email deleted from Dataverse and every record restored.
---

# The deletion register

<p class="lead">The deletion register has one line for every email removed from Dataverse and one for every record restored. Nobody can change or remove a line.</p>

Open it under **Administration > Deletion register**. You need the Admin role.

## A line

| Field | Meaning |
| --- | --- |
| Event, What happened | Deleted from Dataverse, or Restored |
| When | Date and time |
| Table, Record ID | The record, by its ID |
| Archive version | Which archived version of the record |
| Record created on | When the record was first created in Dataverse |
| Copy SHA-256 | The fingerprint of the archived copy |
| Policy, Policy ID, Run ID | The policy and run that deleted it |
| Restored for (user ID) | Who asked for a restore |

The register holds IDs, dates and fingerprints only: no names, subjects or email addresses. To see the record itself, search for its ID in the archived table.

## Why you can trust it

- A delete's line is written before the email is removed, so no email leaves Dataverse without its line. A restore's line is written once the restore is checked complete.
- The database refuses any change to a line, and its removal, for everyone, administrators included.
- A rerun never adds a second line for the same record, event and version.

Use it to answer "when did this email leave Dataverse, and under which rule?", and as evidence for audits.
