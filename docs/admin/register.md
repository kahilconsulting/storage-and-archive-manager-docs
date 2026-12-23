---
title: The delete and restore register
description: The permanent list of every record removed from Dataverse and every record restored.
---

# The delete and restore register

<p class="lead">One line for every record removed from Dataverse, and one for every record restored. Nobody can change or remove a line.</p>

Open it under **Administration > Delete and restore register** (Admin role). Its views: **All register entries**, **Deletes** and **Restores**.

## Why deletes and restores are in one register

Together they give each record's full history in one list: removed on one date, restored on another. That is the question an auditor asks.

## A line

| Field | Meaning |
| --- | --- |
| Event | Deleted from Dataverse, or Restored |
| When | Date and time |
| Table, Record ID | The record |
| Archive version | Which archived version |
| Record created on | When the record was first created in Dataverse |
| Copy SHA-256 | The fingerprint of the archived copy |
| Policy, Run ID | For a delete: the policy and run |
| Restored for (user ID) | For a restore: who asked |

IDs, dates and fingerprints only: no names, subjects or addresses. To see the record, search for its ID in the archived table.

## Why you can trust it

- A delete's line is written before the record's state changes, so no delete goes unrecorded. A restore's line is written once the restore is checked complete.
- It is a SQL ledger table: the database refuses any change or removal, for everyone, administrators included.
- A rerun never adds a second line for the same record, event and version.
