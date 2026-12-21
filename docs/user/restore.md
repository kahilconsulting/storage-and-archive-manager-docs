---
title: Bring a record back
description: Restore an archived email or record to Dataverse, one at a time, and what comes back.
---

# Bring a record back

<p class="lead">If you need an archived record back in Dataverse, a Restorer can restore it from its form. It comes back with its original ID, so links to it work again. Restoring never sends an email.</p>

You need the **Restorer** or **Admin** role. Without it, the Restore button isn't shown.

## Restore a record

1. Open the archived record, for example under **Archived tables > Archived Emails**.
2. Select **Restore** on the command bar.
3. The app checks the record first:
    - If the record is still in Dataverse, there is nothing to restore: the dialog offers to open it.
    - Otherwise it lists anything that will be different, such as a link to a record that no longer exists (it is left empty) or an owner who has left (you become the owner).
4. Confirm. The service picks up your request within a minute. The dialog waits up to two minutes and shows the result.
5. The result says **Restored exactly as archived.**, or lists what had to change.

If the dialog closes before the result, see your request under **Administration > Restore requests**, or ask your administrator.

## What comes back

**An email** returns with:

- its recipients (a recipient whose record no longer exists is kept as their email address);
- its message, attachments and notes;
- its status, such as Sent or Received. It is not sent again, and no flows or plug-ins run on it.

Files that a tool such as AttachmentExtractor had moved to SharePoint come back as their SharePoint link, so they open from SharePoint as before.

**A record of another table** returns with its columns, its notes and its status. Records linked to it, such as a contact's applications, are separate archived records: restore each one you need. Your administrator must allow restores once for each table other than email, contacts included.

## After a restore

- The archived copy stays in the archive, marked **Restored**, with the date.
- A restored record isn't archived again for a set time, 30 days unless your organisation changed it. After that, if it still matches an archive rule, it is archived again as a new version.
- Every restore is written to the deletion register.

## If a restore doesn't work

| The result says | What to do |
| --- | --- |
| Restores are paused | Your IT team has paused restores. Ask again later |
| Restoring ... records isn't allowed yet | Ask your administrator to allow restores for this table, then ask again |
| A file is larger than this environment accepts | Ask your Dataverse administrator to raise the maximum file size, then ask again |
| Attempt ... didn't finish; trying again in a minute | The service tries again by itself, up to three times. Check the result later |
| Failed its integrity check | Don't try again. Tell your administrator: the archived copy doesn't match its fingerprint |

Restoring a record a second time doesn't create it twice: if it is already back, the app says so.
