---
title: Updates and releases
description: How a new release is installed, what is kept, and what to check before and after.
---

# Updates and releases

<p class="lead">A release is installed like the first one, with the same access. Your archive, policies, settings and holds are kept.</p>

## Releases

Each release has a number, such as 1.2.0, and two parts that go together: the **Azure part** (the service and any database update) and the **Dataverse part** (the managed solution). We send the [release notes](release-notes.md) and agree a time with your IT team.

## What is kept

Everything: the archive, the register, the second copy, policies, settings, holds, restore requests and both delete switches. Database updates only add; they never remove archived data.

## How an update is done

1. **Before:** **Installation check** shows OK, and no archive run is active. Note **Delete enabled in Azure**.
2. **Azure:** deploy the new release into the same resource group, with the same values, **Database Type** included. Leave **Delete Enabled** and **Restore Enabled** on `keep`. About 20 minutes. Runs going at the time carry on afterwards.
3. **Dataverse:** import the new managed solution as an upgrade.
4. **After:** within 15 minutes, **Installation check** shows OK and **Delete enabled in Azure** is unchanged.

The app stays available. Restores asked for during the Azure step are picked up when the service is back.

`keep` reads the switches' current values and writes them back. If it can't read them, the update stops before changing anything. Choose `true` or `false` only to change a switch on purpose. (Release 0.9.0's form had no `keep`: give it the current values.)

**Database Type** has no `keep`: give the same answer as before. Another answer changes the database's speed and cost, never the archive. To change it on purpose, deploy again with the other answer when no archive run is active. If your IT team raised the number of vCores in the portal, enter it in **Sql Max Vcores** too, or the update sets it back to 2.

## If something goes wrong

- A failed Azure step can be run again once the cause is fixed. Nothing is lost.
- A failed import leaves the previous app as it was.
- A release can't be rolled back once its database update is applied. Problems are fixed in a new release.
