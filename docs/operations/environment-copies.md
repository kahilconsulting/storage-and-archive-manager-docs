---
title: Environment copies and Dataverse restores
description: What to do after copying a Dataverse environment that has the product installed, or restoring one from a backup.
---

# Environment copies and Dataverse restores

<p class="lead">Each installation belongs to one Dataverse environment. Copying that environment, or restoring it from a backup, needs a few checks so that the copy doesn't act on the archive of the original.</p>

## After copying an environment

When you copy your production environment to a sandbox, for example to test something, the copy includes the app, the policies, the holds and the settings, but not the Azure service, which keeps working with the original environment only.

In the **copy**, straight away:

1. **Administration > Settings > Delete enabled in App**: set it to `false`.
2. **Administration > Archive policies**: set every policy's **Enabled** to No.
3. Don't select **Connect the app to this archive** in the copy, and don't connect its archive connection to the production database.

The copy's archived tables may show production's archive, or nothing, depending on the archive connection. If the copy needs a working archive of its own, for example to test an update, ask Kahil Consulting for a separate installation: its own resource group and database.

## After restoring an environment from a backup

When you restore your production environment to an earlier time, Dataverse goes back to that time, but the archive in Azure doesn't. Afterwards:

1. **Stop deletes first:** set **Delete enabled in App** to `false` (the restore may have brought back an older value), and check **Delete enabled in Azure**.
2. **Check the settings:** they are back to their values at the restore point. Set them again as they should be.
3. **Check the holds:** holds created after the restore point are gone. Create them again before deletes are turned back on.
4. **Check the policies:** changes made after the restore point are gone. Each deleting policy needs a new dry run before it deletes again.
5. **Emails that come back:** emails deleted after the restore point are live again in Dataverse. The archive still has them and knows they were deleted, so runs skip them as already archived and don't delete them again. Your administrators decide whether to remove them by hand or leave them.
6. **Restores:** records restored after the restore point are gone from Dataverse again, though their archived copies still say Restored. Restore them again if they are still needed, and tell Kahil Consulting if a restore is refused.
7. Check **Installation check** shows OK, then turn deletes back on as before.

Tell Kahil Consulting before you restore an environment that has deleting policies, so we can check the archive with you afterwards.
