---
title: Pausing archiving and deletes
description: Stop deletes at once, stop one policy, pause restores, or stop the whole service.
---

# Pausing archiving and deletes

<p class="lead">Stop deletes in seconds without stopping archiving, stop one policy, or stop everything. Nothing is lost while stopped.</p>

## Stop all deletes

Either switch alone stops every delete. Runs carry on archiving. Both send an alert.

- **In the app (System Administrator), fastest:** **Administration > Settings > Delete enabled in App**, set to `false`. Deletes stop within 30 seconds, even mid-run.
- **In Azure (IT):** the archive Function App > **Settings > Environment variables**, set `ARCHIVE_DELETE_ENABLED` to `false` and apply. The service restarts and refuses every delete.

To stop one policy deleting, set its **Delete from Dataverse** to No. To turn deletes back on, see [Turning deletes on](../admin/deletes.md).

## Stop one policy

Set the policy's **Enabled** to No. The scheduler sees it within 15 minutes. **Run now** still works.

## Pause restores

Set the Function App's `RESTORE_ENABLED` setting to `false`. Requests are then refused at once, and nothing is queued. Set it to `true` to resume.

## Stop everything

Select **Stop** on the archive Function App. Nothing is archived, deleted, restored or reported. The app still shows the archive, because it reads the database directly. Select **Start** to resume: runs carry on where they stopped.

!!! note "Updates keep the switches"
    An update leaves both Azure switches as they are, as long as the update form's **Delete Enabled** and **Restore Enabled** stay on `keep`.
