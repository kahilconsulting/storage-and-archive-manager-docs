---
title: Pausing archiving and deletes
description: Stop deletes at once, stop one policy, pause restores, or stop the whole service.
---

# Pausing archiving and deletes

<p class="lead">You can stop deletes in seconds without stopping archiving, stop a single policy, or stop everything. Nothing is lost while it is stopped.</p>

## Stop all deletes

Either switch alone stops every delete. Runs carry on archiving.

**In the app (a System Administrator), fastest:** **Administration > Settings > Delete enabled in App**, type `false` in **Value**, save. Deletes stop within 30 seconds, including in a run already going.

**In Azure (IT):** in the Azure portal, open the archive Function App, **Settings > Environment variables > App settings**, set `ARCHIVE_DELETE_ENABLED` to `false`, **Apply** and confirm. The service restarts and refuses every delete, whatever the app says. Within 15 minutes, **Delete enabled in Azure** in the app's Settings shows false.

Both changes send the "delete switch changed" alert. To turn deletes back on, see [Turning deletes on](../admin/deletes.md).

## Stop one policy

1. In the app, open **Administration > Archive policies** and the policy.
2. Set **Enabled** to No and save. The scheduler sees it within 15 minutes. A run already going finishes its current batch.

**Run now** still works on a disabled policy, so people can run it by hand when they choose.

## Pause restores

In the Azure portal, set the Function App's `RESTORE_ENABLED` app setting to `false` and apply. Every restore request is then refused at once, and nothing is queued. Set it back to `true` to allow restores again.

## Stop everything

In the Azure portal, open the archive Function App and select **Stop**. Nothing is archived, deleted, restored or reported while it is stopped. The app still shows the archive, because the app reads the database directly.

Select **Start** to resume. Runs that were going carry on where they stopped.

!!! warning "An update resets the Azure switches to what the form says"
    Updating the installation writes the Function App's settings again from the update form. Give the form the current value of Delete enabled in Azure, as the app's Settings show it. See [Updates and releases](../install/updates.md).
