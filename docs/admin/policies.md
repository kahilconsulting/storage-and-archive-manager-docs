---
title: Archive policies
description: "Create an archive policy: its table and view, what is archived with each record, its schedule and whether it deletes."
---

# Archive policies

<p class="lead">An archive policy is a rule: which records of a table to archive, when, how many per run, and, for emails, whether to remove them from Dataverse once archived.</p>

Policies are under **Administration > Archive policies**. You need the Admin role.

## Create a policy

1. Select **New**.
2. Fill in **Name**, for example *Emails older than 3 years*, and **Policy ID**, for example `emails-3-years`: lowercase letters, digits and hyphens. Runs and archived records refer to the Policy ID, so don't change it once the policy has run.
3. Select **Choose table and view**, pick the table, then one of its system views. The view decides which records the policy archives, so build a view first if none fits: for example *Emails completed more than 3 years ago*.
4. Fill in the rest of the form (below) and **Save**.
5. Within a minute, **Status validation** shows **Valid**, or **Invalid** with the reasons. Refresh the page to see it.

!!! tip "Let the view do the work"
    Put every condition in the view: dates, statuses, owners, record types. The policy archives exactly what its view lists, oldest first when the view sorts that way. Change the view and the policy follows it.

## The form

**General**

| Field | Meaning |
| --- | --- |
| Name | What people see in lists |
| Policy ID | The policy's permanent identifier |
| Root table | The table archived, set by Choose table and view |

**Selection**

| Field | Meaning |
| --- | --- |
| Selection | **System view** (set by Choose table and view) or **FetchXML**, a query written by hand |
| System view, FetchXML | The view or the query |

**What is archived**

| Field | Meaning |
| --- | --- |
| Include email parties | Archive each email's senders and recipients. Yes by default |
| Include attachments | Archive attachments and note files. Yes by default |
| Parent column | Optional, never for emails: the lookup that links each record to the record it belongs to, such as an application's contact |

**Schedule**

| Field | Meaning |
| --- | --- |
| Frequency | **Not scheduled** (runs only when you select Run now), **Daily**, or **Weekly** |
| Days | For Weekly: the days runs start |
| Start time | When scheduled runs start, every half hour, in the Time zone setting. Runs start within 15 minutes of it |
| Max records per run | The most records one run archives, 1 to 1,000,000; empty means 50,000. The next run carries on where this one stopped |
| Test run size | How many records a Test run archives; empty means 100 |
| Enabled | Scheduled runs happen only while this is Yes. Run now works either way |

**Deletes**

| Field | Meaning |
| --- | --- |
| Delete from Dataverse | Emails only: remove each email from Dataverse once its archived copy is checked. Hidden for other tables, which are archived and stay in Dataverse |

An email policy that deletes must have **Include email parties** and **Include attachments** set to Yes, so that nothing is removed without its copy. A policy with Delete from Dataverse set to Yes still deletes nothing until deletes are turned on; see [Turning deletes on](deletes.md).

## Which tables can be archived

- **Emails and contacts** are ready to archive after installation.
- **Other tables** can be archived after a one-time step; see [Archiving other tables](other-tables.md). Until a System Administrator selects **Allow archiving** on the policy, a policy on such a table shows Invalid.
- The product's own tables, security tables, virtual tables, and activities other than email can't be archived.

## Change or stop a policy

- **Change it** on the form and save. The service checks it again within a minute. If the policy deletes, a new dry run is needed before it deletes again.
- **Stop it**: set **Enabled** to No and save. The scheduler sees it within 15 minutes; a run already going finishes its current batch.
- Policies are not deleted, because runs and archived records refer to them. Set Enabled to No, or deactivate the policy, instead.

## The buttons

| Button | What it does |
| --- | --- |
| Dry run | Works out what the policy would archive, without archiving anything. See [Runs and their results](runs.md) |
| Test run | Archives the first records the policy selects (Test run size), and never deletes |
| Run now | Starts an archive run now |
| Allow archiving | System Administrator: lets the service read the policy's table |
| Allow restore | System Administrator: lets the service restore records of the policy's table (not needed for email; needed for contacts) |
| Prepare SQL table | Builds the archive's table for a new table; see [Archiving other tables](other-tables.md) |

The service picks each request up within a minute. The **Runs** tab shows the result: **Last request**, the last dry run and run with their status, and every run of the policy.
