---
title: Updates and releases
description: How a new release is installed, what is kept, and what to check before and after.
---

# Updates and releases

<p class="lead">A new release is installed the same way as the first one, from the Azure portal and the Power Platform admin center, with the same access. Your archive, policies, settings and holds are kept.</p>

## Releases

Each release has a number such as 1.2.0 and two parts that always go together:

- the **Azure part**: the archive service and any change to the archive database;
- the **Dataverse part**: the managed solution with the app, its tables and roles.

Kahil Consulting tells you about each release, with its [release notes](release-notes.md) and anything you need to do. We agree a time with your IT team, under the access option your organisation chose (see [Preparing for installation](preparing.md#how-updates-are-authorised)).

## What is kept

- The archive and every archived record, and the deletion register.
- Policies, settings, holds and restore requests.
- The second copy of your emails.
- The value of **Delete enabled in App**.

Database changes in a release only add to the archive: they never remove archived data.

## How an update is done

1. **Before:** check that **Installation check** under **Administration > Settings** shows OK, and note the value of **Delete enabled in Azure**.
2. **Azure:** the installer deploys the new release into the same resource group from the Azure portal, with the same values as before. The boxes **Delete Enabled** and **Restore Enabled** stay on `keep`. The setup step applies the database changes and installs the new service. This takes about 20 minutes. The service restarts, and runs going at the time carry on afterwards.
3. **Dataverse:** the installer imports the new version of the managed solution as an upgrade, in the Power Platform admin center or Power Apps.
4. **After:** within 15 minutes, **Installation check** shows OK, and **Delete enabled in Azure** shows the value it had before.

The app stays available during the update. Archived records can still be read; restores asked for during the Azure step are picked up when the service is back.

!!! note "An update keeps the Azure switches"
    On the update form, the boxes **Delete Enabled** (Delete enabled in Azure) and **Restore Enabled** are set to `keep`. At the start of the update, the installation reads the values the service runs with and writes them back unchanged. If it can't read them, the update stops before anything changes, and can be run again. Choose `true` or `false` only when your IT team means to change a switch. On a first installation, `keep` means deletes off and restores on.

    This applies from release 0.9.1. Release 0.9.0's form had no `keep`: there, give the form the current values.

## If something goes wrong

- If the Azure step fails, the portal shows which part failed. Nothing is lost, and the step can be run again once the cause is fixed.
- If the solution import fails, the previous version of the app stays as it was.
- A release can't be taken back once its database changes are applied. If a release causes a problem, Kahil Consulting fixes it in a new release.
