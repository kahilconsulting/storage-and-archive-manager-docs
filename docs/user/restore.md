---
title: Bring a record back
description: Restore an archived record to Dataverse, one at a time, and what comes back.
---

# Bring a record back

<p class="lead">A Restorer can bring any archived record back to Dataverse from its form. It returns with its original ID, so links to it work again.</p>

You need the **Restorer** or **Admin** role. Without it, there is no Restore button.

## Restore a record

1. Open the archived record and select **Restore**.
2. The app checks the record first and lists anything that will be different. For example, a link to a record that no longer exists is left empty, and if the owner has left, you become the owner. If the record is still in Dataverse, it offers to open it.
3. Confirm. The service picks up the request within a minute, and the dialog shows the result: **Restored exactly as archived.**, or what had to change.

If the dialog closes first, see the request under **Administration > Restore requests**.

## What comes back

- **Any record:** its columns, status and notes. Linked records, such as a contact's applications, are separate: restore each one you need. Your administrator allows restores once per table; emails are allowed from the start.
- **An email,** in addition: its recipients (one whose record no longer exists is kept as an address) and its attachments. Files moved to SharePoint come back as their link. It is not sent again, and no flows or plug-ins run on it.

## After a restore

- The archived copy stays, marked **Restored**.
- The record isn't archived again for 30 days (a setting). After that, if a policy still selects it, it is archived again as a new version.
- The restore is written to the [delete and restore register](../admin/register.md).

## If a restore doesn't work

| The result says | What to do |
| --- | --- |
| Restores are paused | Ask again later |
| Restoring ... records isn't allowed yet | Ask your administrator to allow restores for this table |
| A file is larger than this environment accepts | Ask your Dataverse administrator to raise the maximum file size |
| Attempt ... didn't finish; trying again in a minute | Nothing. The service retries up to three times |
| Failed its integrity check | Don't retry. Tell your administrator |

Asking twice never creates a record twice.
