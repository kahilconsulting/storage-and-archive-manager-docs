---
title: The archive database
description: Space, backups, restoring the archive database from a backup, and checking archived records.
---

# The archive database

<p class="lead">The archive is an Azure SQL database in your resource group. Azure looks after its availability and backups; you watch its size.</p>

## Space

The database grows by about 15 KB per archived email, more with large messages; files stay with the archived email. Alerts are sent at 80% and 90% of its maximum size; see [Alerts and what to do](alerts.md#the-archive-database-is-80-or-90-full).

To raise the maximum: in the Azure portal, open the database, **Settings > Compute + storage**, change **Data max size** (and the compute size if needed) and apply. It takes effect without downtime and changes the monthly cost.

## Backups

Azure backs the database up automatically. You can restore it to any point in time within the last 7 days.

If your organisation needs to keep backups for longer, for example monthly backups kept for years, your IT team can add a long-term retention policy to the database in the Azure portal (**Data management > Backups > Retention policies**). It adds to the monthly cost.

## Restoring the database from a backup

You should rarely need this: Azure keeps the database available, and archived records can't be changed from the app. If you think you need a restore, **contact Kahil Consulting first**: a restore to an earlier time loses everything archived after that time, and we check what that means for your data before anything is changed.

The outline:

1. **Stop the service:** stop the archive Function App, so nothing is archived or deleted during the restore.
2. **Restore a copy:** in the Azure portal, open the database and select **Restore**, choose the point in time, and give the copy a new name. The current database is not touched.
3. **Swap the names:** rename the current database, then give the restored copy the original name. The service and the app find the archive by its name, so nothing else needs changing. Renaming is done with T-SQL or PowerShell by a member of the SQL administrator group.
4. **Start the service:** start the Function App. Within 15 minutes, **Installation check** in the app shows OK.
5. **Find what was lost:** emails that were archived and then deleted from Dataverse after the restore point are no longer in the archive. Kahil Consulting finds them from the service's logs and brings them back from the second copy of your emails.

Keep the old database until you are sure the restore is right, then delete it.

## Checking archived records

Every archived record is stored with a SHA-256 fingerprint. The service checks it every time it reads a record back: before it deletes an email, and when it restores a record. A record that doesn't match its fingerprint is never deleted or restored, and the restore says it "failed its integrity check".

If that happens, don't retry. Contact Kahil Consulting: we compare the record with its fingerprint, the deletion register and the second copy.

## Who can sign in to the database

Only members of your SQL administrator group, with their Microsoft Entra account. There are no SQL user names or passwords. Keep the group small, and remove people when they no longer need it.
