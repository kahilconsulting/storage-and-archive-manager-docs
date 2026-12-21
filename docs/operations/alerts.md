---
title: Alerts and what to do
description: Each alert the service sends, what it means, and what to do.
---

# Alerts and what to do

<p class="lead">Alerts are emailed to the address given at installation (shown in the app under Settings, Alert email address). Each is checked every 15 minutes, so an email can come up to about 30 minutes after the event.</p>

You also see them in the Azure portal, under **Monitor > Alerts**. Most clear by themselves once the cause is gone.

## Storage Extractor: run failed

A run stopped, or more than 1% of its records failed.

1. In the app, open the run: **Administration > Archive runs**, or the policy's **Runs** tab.
2. A run that stopped shows its **Error summary**, for example a view that was deleted. Fix the cause, then run again, after a new dry run if the selection changed.
3. A run with failed records lists them on its **Failed records** tab. See [Failed records and stuck runs](failures.md).

## Storage Extractor: policy invalid

A policy can't be used. It is skipped; other policies still run.

1. In the app, open **Administration > Archive policies**. The invalid policy shows **Invalid** under Status validation, with the reasons.
2. Fix it: usually its view was deleted or changed, a weekly schedule has no days, or a scheduled policy has no start time. A policy on a new table also needs **Allow archiving**.
3. Within a minute of saving, it shows **Valid**.

The same alert fires when a setting can't be read: the service then uses that setting's default.

## Storage Extractor: deletes skipped

A policy set to delete ran, but deleted nothing, because one of the delete safeguards was off. The run's **Delete blocked by** says which:

| Shows | Meaning | What to do |
| --- | --- | --- |
| AppSwitch | Delete enabled in App is off, or was set by someone who isn't a System Administrator | Nothing, if deletes are meant to be off. Otherwise a System Administrator sets it to true |
| AzureSwitch | Delete enabled in Azure is off | Nothing, if deletes are meant to be off. Otherwise IT turns it on |
| NoDryRunSinceChange | The policy or its view changed since its last successful dry run | An Admin runs a dry run, checks it, then runs the policy |
| CascadeDelete | AttachmentExtractor would delete SharePoint files with their email, or its setting couldn't be read | Turn cascade delete off in AttachmentExtractor. If it is off, check the Installation check row |

Nothing was deleted, and records were still archived.

## Storage Extractor: delete switch changed

Delete enabled in App, Delete enabled in Azure, or AttachmentExtractor cascade delete changed. The alert says which, the new value and, where known, who made the change.

1. Confirm the change was agreed.
2. If not: for the app switch, the row's audit history (open the setting, **Related > Audit history**) shows who and when; for the Azure switch, the Function App's **Activity log** in the Azure portal.
3. A value that isn't true or false, or a true set by someone who isn't a System Administrator, counts as off. Find out why that person could change it.

## Storage Extractor: restore failed

A restore request ended **Failed** after three attempts. The request's **Result**, under **Administration > Restore requests**, says what didn't come back. See [Restores](../admin/restores.md#when-a-restore-doesnt-finish).

## Storage Extractor: service silent

The archive service hasn't reported for 2 hours. Nothing is archived, restored or reported, and its other alerts can't fire.

1. In the Azure portal, open the Function App. If it is stopped, start it.
2. If it is running, open **Monitor > Logs** or Application Insights and look for errors when the service starts. Contact Kahil Consulting with what you find.
3. The alert clears once the service reports again. Check that **Installation check** shows OK.

## Storage Extractor: run stuck

A run has made no progress for 2 hours. While it is stuck, its policy starts no new run.

See [Failed records and stuck runs](failures.md#a-run-that-doesnt-move).

## Storage Extractor: Dataverse throttling

Dataverse refused more than 500 of the service's requests in 15 minutes because of its service protection limits. The service waits and tries again, so runs slow down rather than fail.

1. Check whether other integrations or bulk jobs run at the same time, and move schedules apart.
2. If it keeps happening, lower **Parallelism** or **Batch size** under Settings.
3. For a large backlog, spread the work: smaller Max records per run, or policies on different days.

## Storage Extractor: function errors

More than 25 errors in 15 minutes, other than throttling.

1. Check **Installation check** in the app: it names a missing permission, an unreachable database or a disabled service user.
2. In Application Insights, open **Failures** to see which errors. Contact Kahil Consulting with the error type and time.

## The archive database is 80% or 90% full

When the database is full, archiving fails.

1. In the Azure portal, open the database: **Overview** shows the space used against its maximum.
2. Raise the maximum size under **Compute + storage**. It takes effect without downtime, and may change the monthly cost.
3. If it fills faster than planned, slow archiving down until you have decided on the size.
