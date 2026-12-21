---
title: Failed records and stuck runs
description: Why records fail, how they are retried, and what to do with a run that stops making progress.
---

# Failed records and stuck runs

<p class="lead">A failure never loses data. A record that fails stays in Dataverse exactly as it was, and the next run tries it again.</p>

## Failed records

A run's **Failed records** tab lists each record that failed, with the step it reached and the message. The run ends **CompletedWithErrors**.

| Step | Usually | What to do |
| --- | --- | --- |
| ReadState, Retrieve | Dataverse slowed the service down, or a short network fault | Run again |
| Attachment | A file couldn't be read or written | Run again. If it repeats, check the file in Dataverse and contact Kahil Consulting |
| Claim, Bundle, Index, Complete | The archive database was briefly out of reach or busy | Run again once the database is available |
| Delete, MarkDeleted | Dataverse refused the delete, or the archive couldn't record it | Run again. The email stays in Dataverse until a run deletes it cleanly |

A failed record is released straight away, so you can select **Run now** at once. Records the earlier run already archived are skipped as already archived; the failed ones carry on from where they stopped.

If the same record fails run after run, contact Kahil Consulting with the run, the record ID and the message.

## A run that doesn't move

The **run stuck** alert fires when a run has made no progress for 2 hours. While a run is active, its policy starts no new run.

1. Open the run: **Running**, with counts that don't change when you refresh.
2. Check for other alerts at the same time: throttling, function errors or the database being full usually explain it, and the run moves on once the cause clears.
3. If nothing explains it, restart the archive Function App in the Azure portal (**Overview > Restart**). Runs resume after a restart.
4. If it still doesn't move, contact Kahil Consulting. We can end the run: records it already archived stay archived, and the next run picks up the rest.

## A run that fails as a whole

A run that stops shows **Failed** and an **Error summary**. The usual causes:

- the policy's view was deleted or changed so it no longer works;
- the service lost a permission in Dataverse (check **Installation check** in Settings);
- the archive database is full or out of reach.

Fix the cause and run again. If the policy deletes and its selection changed, run a dry run first.
