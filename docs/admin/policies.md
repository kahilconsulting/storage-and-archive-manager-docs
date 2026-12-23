---
title: Archive policies
description: "Create an archive policy: its table and view, what is archived with each record, its schedule and whether it deletes."
---

# Archive policies

<p class="lead">A policy says which records of a table to archive, when, and how many per run.</p>

Policies are under **Administration > Archive policies** (Admin role).

## Create a policy

1. Select **New**. Enter a **Name** and a **Policy ID** (lowercase letters, digits and hyphens, such as `cases-closed-3-years`). Don't change the Policy ID once the policy has run.
2. Select **Choose table and view**, then pick the table and one of its system views. The policy archives exactly what the view lists, so put every condition in the view: dates, statuses, owners.
3. Fill in the rest of the form and **Save**.
4. Within a minute, **Status validation** shows **Valid**, or **Invalid** with the reasons. Refresh to see it.

Emails and contacts can be archived straight away. Another table needs a one-time set-up first; see [Archiving another table](add-a-table.md).

## The form

| Field | Meaning |
| --- | --- |
| Selection | **System view** (set by Choose table and view) or **FetchXML**, a query written by hand |
| Include attachments | Archive the record's files: note files, and an email's attachments. Yes by default |
| Include email parties | Emails: archive senders and recipients. Yes by default |
| Parent column | Optional, not for emails: the lookup to the record this one belongs to, such as a case's contact |
| Frequency | **Not scheduled** (Run now only), **Daily** or **Weekly** |
| Days, Start time | When scheduled runs start, in the Time zone setting. Runs start within 15 minutes of it |
| Max records per run | 1 to 1,000,000; empty means 50,000. The next run carries on where this one stopped |
| Test run size | How many records a Test run archives; empty means 100 |
| Test records to create | How many records **Create test records** makes, 1 to 100; empty means 10 |
| Enabled | Scheduled runs happen only while Yes. Run now works either way |
| Delete from Dataverse | Emails only: remove each email once its archived copy is checked. A deleting policy must include parties and attachments. See [Turning deletes on](deletes.md) |

## The buttons

| Button | Does |
| --- | --- |
| Dry run | Works out what the policy would do, without archiving. See [Runs](runs.md) |
| Test run | Archives the first few records (Test run size). Never deletes |
| Run now | Starts an archive run |
| Allow this table | System Administrator: lets the service archive and restore a new table; see [Archiving another table](add-a-table.md) |
| Prepare SQL table | Builds the archive's table for a new table; see [Archiving another table](add-a-table.md) |
| Create test records | Test environments only: makes made-up records the policy selects; see [Test records](test-records.md) |

The service picks up each request within a minute. The **Runs** tab shows the result and every run of the policy.

## Change or stop a policy

- **Change:** edit and save. A deleting policy needs a new dry run before it deletes again.
- **Stop:** set **Enabled** to No. A run already going finishes its current batch.
- Policies aren't deleted, because runs and archived records refer to them.

The product's own tables, security tables, virtual tables, and activities other than email can't be archived.
