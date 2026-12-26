---
title: Environment copies and Dataverse restores
description: What to do after copying a Dataverse environment that has the product installed, or restoring one from a backup.
---

# Environment copies and Dataverse restores

<p class="lead">Each installation belongs to one Dataverse environment. After copying or restoring that environment, a few checks stop the copy acting on the original's archive.</p>

## After copying an environment

A copy, such as a sandbox made from production, has the app, policies, holds and settings, but not the Azure service. In the **copy**, straight away:

1. Set **Delete enabled in App** to `false`.
2. Set every policy's **Enabled** to No.
3. Don't select **Connect the app to this archive**, and don't point the copy's connection at the production database.

If the copy needs its own working archive, ask Kahil Consulting for a separate installation.

## After restoring an environment from a backup

Dataverse goes back in time; the archive doesn't. Then:

1. **Stop deletes:** set **Delete enabled in App** to `false`, and check **Delete enabled in Azure**.
2. **Check settings, holds and policies:** changes made after the restore point are gone. Recreate holds before turning deletes back on. Each deleting policy needs a new dry run.
3. **Records deleted after the restore point** are live again. The archive still knows they were deleted, so runs skip them. Decide whether to remove them by hand.
4. **Records restored after the restore point** are gone again, though the archive still says Restored. Restore them again if needed.
5. Open **Installation check** under Settings and select **Check now**. When it shows OK, turn deletes back on.

Tell Kahil Consulting before restoring an environment with deleting policies.
