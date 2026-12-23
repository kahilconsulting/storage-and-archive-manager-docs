---
title: Failed records and stuck runs
description: Why records fail, how they are retried, and what to do with a run that stops making progress.
---

# Failed records and stuck runs

<p class="lead">A failure never loses data. A failed record stays in Dataverse as it was, and the next run tries it again.</p>

## Failed records

A run's **Failed records** tab lists each failure with the step and the message.

| Step | Usually | What to do |
| --- | --- | --- |
| ReadState, Retrieve | Dataverse slowed the service down, or a short network fault | Run again |
| Attachment | A file couldn't be read or written | Run again. If it repeats, check the file and contact Kahil Consulting |
| Claim, Bundle, Index, Complete | The archive database was briefly busy or out of reach | Run again once it is available |
| Delete, MarkDeleted | Dataverse refused the delete, or the archive couldn't record it | Run again. The record stays until a run deletes it cleanly |

You can select **Run now** at once. Records already archived are skipped. If the same record fails run after run, send Kahil Consulting the run, the record ID and the message.

## A run that doesn't move

The **Run stuck** alert fires after 2 hours without progress. While a run is active, its policy starts no new run.

1. Check for other alerts at the same time: throttling, function errors or a full database usually explain it, and the run moves on once the cause clears.
2. Otherwise restart the archive Function App (**Overview > Restart**). Runs resume after a restart.
3. If it still doesn't move, contact Kahil Consulting. We can end the run. What it archived stays archived.

## A run that fails as a whole

It shows **Failed** and an **Error summary**. Usually the policy's view was deleted or changed, the service lost a permission (see **Installation check**), or the database is full or out of reach. Fix the cause and run again, after a new dry run if the policy deletes.
