---
title: Restores
description: Follow restore requests, allow restores for tables other than email, and deal with a restore that fails.
---

# Restores

<p class="lead">Restorers bring archived records back themselves, one at a time; see [Bring a record back](../user/restore.md). Administrators follow the requests, allow restores for new tables and sort out the rare failure.</p>

## Restore requests

Every restore is a request under **Administration > Restore requests**. Restorers see their own; Admins see everyone's.

| Field | Meaning |
| --- | --- |
| Name, Archived table, Record ID | What was asked for |
| Status | The request's progress, ending **Restored** or **Failed** |
| Result | What happened, in plain words: "Restored exactly as archived.", what had to change, or why it failed |
| Restored on | When the record came back |
| Attempts | How many times the service tried |

The request is the record of who restored what. Each completed restore is also written to the [deletion register](deletion-register.md).

The service checks the person's role again when it picks up the request, and restores as that person. A request from someone without the Restorer or Admin role is refused.

## Allow restores for a table

Emails can be restored after installation. For any other table, contacts included, a **System Administrator** does this once:

1. Open the table's archive policy.
2. Select **Allow restore**. The dialog lists what it lets the service do: create and change records of that table, and read and link to the tables its lookups point to. It never allows deleting.
3. Confirm.

Until then, a restore of that table is refused with "Restoring ... records isn't allowed yet", and nothing is created.

## When a restore doesn't finish

An email is marked Restored only after the service has checked that its status, every attachment, every note and its recipients are all back. If something is missing, the request shows **Incomplete** and the service tries again, up to three attempts. After the third, it shows **Failed** and sends an alert.

The Result says what didn't match. The usual causes:

- an attachment larger than the environment's maximum file size: raise it in the Power Platform admin center, under the environment's email settings;
- a plug-in or flow in your environment that refused the new record;
- a permission the service is missing.

Fix the cause, then select **Restore** on the archived record again. The new request finishes the same email: it adds only what is missing and never creates it twice.

A record of another table that failed part way stays in Dataverse as far as it got, for example without its notes. Asking again finishes it.

## Pausing restores

Your IT team can pause all restores with the restore switch on the Azure service (`RESTORE_ENABLED`). While it is off, every request is refused at once with "Restores are paused", and nothing is queued.
