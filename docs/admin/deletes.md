---
title: Turning deletes on
description: The steps and approvals to start removing archived emails from Dataverse, and how to stop.
---

# Turning deletes on

<p class="lead">Deletes are off after installation. Turning them on is a decision for your organisation, made once, with two switches held by two different groups of people.</p>

In this release only emails are deleted, together with their recipients, attachments and notes. Every email passes the [six safeguards](../safe-deletes.md) first.

## Before you start

- Archive without deleting for a while. Let staff use the archived emails, the Email Report and restores, and check that they find what they need.
- Agree who approves turning deletes on: usually the records manager or data owner, and IT.
- If your organisation uses AttachmentExtractor, check under **Administration > Settings** that **AttachmentExtractor cascade delete** shows **off**. If it is on, nothing is deleted.
- Put on hold anyone whose emails must stay in Dataverse; see [Holds](holds.md).

## Steps

1. **Set the policy to delete.** On the email policy, set **Delete from Dataverse** to Yes and save. Keep **Max records per run** small for the first runs, for example 100.
2. **Run a dry run.** Select **Dry run**. When it has succeeded, open it and check the **Records** tab: emails it would skip, and emails it would archive but not delete, with the reasons.
3. **Get the approval** your organisation agreed, with the dry run's counts.
4. **Your IT team turns on Delete enabled in Azure.** In the Azure portal: the archive Function App, **Settings > Environment variables > App settings**, set `ARCHIVE_DELETE_ENABLED` to `true`, **Apply**. The service restarts. Within 15 minutes, **Delete enabled in Azure** in Settings shows true.
5. **A System Administrator turns on Delete enabled in App.** **Administration > Settings > Delete enabled in App**, type `true` in **Value**, save. It counts only when a System Administrator made the change.
6. **Run the policy.** Select **Run now**. When it ends, check **Deleted** and **Not deleted** on the run, and look at a few deleted emails under **Archived Emails**: they show **Deleted from Dataverse on**.
7. **Raise the pace.** Increase Max records per run step by step, and set the schedule.

Each switch change sends an alert email, so your operations team knows.

!!! warning "Every change to a deleting policy needs a new dry run"
    After you change the policy or its view, the policy archives but deletes nothing (**Delete blocked by: NoDryRunSinceChange**) until a new dry run succeeds.

## Stop deletes

Either switch stops every delete:

- **In the app, at once:** a System Administrator sets **Delete enabled in App** to `false`. Deletes stop within 30 seconds, including a run already going. Runs go on archiving.
- **In Azure:** IT sets `ARCHIVE_DELETE_ENABLED` to `false`. The service restarts and deletes nothing, whatever the app says.

To stop one policy deleting, set its **Delete from Dataverse** to No.

## Bringing deleted emails back

A deleted email stays in the archive. A Restorer or Admin can restore it from its archived form; see [Bring a record back](../user/restore.md). Each delete and each restore is listed in the [deletion register](deletion-register.md).
