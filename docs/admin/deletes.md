---
title: Turning deletes on
description: The steps and approvals to start removing archived emails from Dataverse.
---

# Turning deletes on

<p class="lead">Deletes are off after installation. Turning them on takes two switches, held by two groups of people.</p>

In this release only emails are deleted. Each passes the [six safeguards](../safe-deletes.md) first.

## Before you start

- Archive without deleting for a while, and check that staff find what they need in the archive.
- Agree who approves: usually the records manager or data owner, and IT.
- Put on hold anything that must stay in Dataverse; see [Holds](holds.md).
- If you use AttachmentExtractor, check that **AttachmentExtractor cascade delete** under Settings shows **off**.

## Steps

1. **Set the policy to delete.** On the email policy, set **Delete from Dataverse** to Yes. Keep **Max records per run** small at first, such as 100.
2. **Run a dry run.** Check its **Records** tab: what it would skip, and what it would archive but not delete.
3. **Get the approval**, with the dry run's counts.
4. **IT turns on Delete enabled in Azure.** Azure portal > the archive Function App > **Settings > Environment variables**: set `ARCHIVE_DELETE_ENABLED` to `true` and apply. Within 15 minutes, Settings shows it as true.
5. **A System Administrator turns on Delete enabled in App.** **Administration > Settings > Delete enabled in App**: set the value to `true` and save.
6. **Run the policy** with **Run now**. Check **Deleted** and **Not deleted** on the run.
7. **Raise the pace** step by step, then set the schedule.

Each switch change sends an alert email.

!!! warning "Every change to a deleting policy needs a new dry run"
    Until one succeeds, the policy archives but deletes nothing (**NoDryRunSinceChange**).

To stop deletes, see [Pausing archiving and deletes](../operations/pausing.md).
