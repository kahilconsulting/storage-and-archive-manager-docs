---
title: Restores
description: Follow restore requests, allow restores for a new table, and deal with a restore that fails.
---

# Restores

<p class="lead">Restorers bring records back themselves; see <a href="../../user/restore/">Bring a record back</a>. Administrators follow the requests, allow restores per table and sort out the rare failure.</p>

## Restore requests

Every restore is a request under **Administration > Restore requests**. Restorers see their own; Admins see all. Each shows the record, its **Status** (ending **Restored** or **Failed**), the **Result** in plain words, and the number of attempts.

The service checks the person's role when it picks the request up, and restores as them.

## Allow restores for a table

Emails and contacts can be restored from the start. For any other table, a **System Administrator** opens the table's policy and selects **Allow this table**, once; it is the same click that lets the service archive the table (see [Archiving another table](add-a-table.md#2-create-the-policy-and-allow-the-table)). It lets the service create and update records of that table and link them to their lookups. It never allows deleting.

Until then, a restore of that table is refused, and nothing is created.

## When a restore doesn't finish

A record is marked **Restored** only after the service checks that everything came back: for an email, its status, every attachment, every note and its recipients. If something is missing, the request shows **Incomplete** and is retried, up to three times. Then it shows **Failed** and sends an alert.

The usual causes:

- a file larger than the environment's maximum file size (raise it in the Power Platform admin center);
- a plug-in or flow that refused the new record;
- a permission the service is missing.

Fix the cause and select **Restore** again. The new request adds only what is missing and never creates the record twice.

To pause all restores, see [Pausing archiving and deletes](../operations/pausing.md#pause-restores).
