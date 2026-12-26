---
title: Space and backups
description: The archive database's space, backups, restoring it from a backup, and integrity checks.
---

# Space and backups

<p class="lead">Azure looks after the archive database's availability and backups. You watch its size.</p>

For its structure, see [The archive database](../technical/database.md).

## Space

An archived email takes about 15 KB, more with long messages. Other records depend on their columns. Files don't count: they stay in Dataverse file storage.

Alerts come at 80% and 90% full. To raise the maximum: Azure portal > the database > **Settings > Compute + storage** > **Data max size**. No downtime; the monthly cost may change.

## Backups

Azure backs the database up automatically, with point-in-time restore over the last 7 days. For longer, your IT team can add a long-term retention policy (**Data management > Backups > Retention policies**), at extra cost.

## Restoring the database from a backup

Rarely needed. **Contact Kahil Consulting first:** a restore to an earlier time loses everything archived since then.

1. **Stop** the archive Function App.
2. **Restore a copy** in the Azure portal (the database > **Restore**), to a point in time, under a new name.
3. **Swap the names:** rename the current database, then give the copy the original name. A member of the SQL administrator group does this with T-SQL or PowerShell.
4. **Start** the Function App. Then open **Installation check** under Settings and select **Check now**: it shows OK within a minute or two.
5. **Recover what was lost:** emails deleted from Dataverse after the restore point are no longer in the archive. Kahil Consulting finds them in the logs and restores them from the [second copy](../technical/second-copy.md).

Keep the old database until you are sure, then delete it.

## Integrity

The service checks a record's SHA-256 fingerprint every time it reads it back, before a delete or a restore. A record that doesn't match is never deleted or restored: the restore says it "failed its integrity check". Don't retry; contact Kahil Consulting.
