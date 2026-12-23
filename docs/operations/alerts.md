---
title: Alerts and what to do
description: Each alert the service sends, what it means, and what to do.
---

# Alerts and what to do

<p class="lead">Alerts go to the alert email address (shown under Settings). Each is checked every 15 minutes, so an email can come up to 30 minutes after the event. Most clear by themselves once the cause is gone.</p>

| Alert | Means | What to do |
| --- | --- | --- |
| **Run failed** | A run stopped, or more than 1% of its records failed | Open the run. Fix the cause in its **Error summary**, or see [Failed records](failures.md) |
| **Policy invalid** | A policy can't be used and is skipped. Also sent when a setting can't be read (its default is used) | Open the policy: **Status validation** gives the reasons. Usually a deleted or changed view, or a schedule without days or a start time |
| **Deletes skipped** | A deleting policy ran but deleted nothing | The run's **Delete blocked by** names the safeguard; see [Runs](../admin/runs.md#when-a-whole-run-deletes-nothing). Records were still archived |
| **Delete switch changed** | A delete switch or AttachmentExtractor cascade delete changed | Confirm it was agreed. If not, see who changed it: the setting's audit history (app switch) or the Function App's activity log (Azure switch) |
| **Restore failed** | A restore failed after three attempts | Read the request's **Result**; see [Restores](../admin/restores.md#when-a-restore-doesnt-finish) |
| **Service silent** | No report from the service for 2 hours. Nothing is archived, restored or alerted | Start the Function App if stopped. Otherwise check Application Insights for start-up errors and contact Kahil Consulting |
| **Run stuck** | A run made no progress for 2 hours | See [A run that doesn't move](failures.md#a-run-that-doesnt-move) |
| **Dataverse throttling** | Dataverse refused over 500 requests in 15 minutes. Runs slow down but don't fail | Move other bulk jobs away from run times. If it persists, lower Parallelism or Batch size |
| **Function errors** | Over 25 errors in 15 minutes, other than throttling | Check **Installation check**, then Application Insights **Failures**. Contact Kahil Consulting |
| **Database 80% or 90% full** | When full, archiving fails | Raise the database's maximum size; see [Space and backups](database.md#space) |

Alerts also show in the Azure portal under **Monitor > Alerts**. Their names start with "Storage Extractor".
