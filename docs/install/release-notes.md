---
title: Release notes
description: What changed in each release of Storage and Archive Manager.
---

# Release notes

<p class="lead">What each release adds or changes, and anything you need to do when you update.</p>

## 0.9.6, 26 December 2026

- **Database Type on the install form:** `test` sleeps when nobody uses it, `production` is always on at a fixed price. See [Preparing for installation](preparing.md#decisions-for-your-organisation).
- **Check now**, a new button on **Settings > Installation check**, checks the installation when you ask. The service no longer checks every 15 minutes once the result is OK, so a `test` database can sleep and costs less.
- **A smaller archive database:** the update removes indexes nothing used and compresses others.
- Each newly archived record is also stored in one compressed copy, which a later release will read. Nothing changes in the app.

**Things to do:** choose **Database Type** on the update form. Every earlier installation has the `test` type. Update when no archive run is active. From an earlier release than 0.9.5, follow the steps under 0.9.4 and 0.9.3 too. Includes everything in 0.9.1 to 0.9.5.

## 0.9.5, 25 December 2026

- **The second copy costs less to run**, by about half. It checks for work once an hour instead of every 30 minutes, uses Azure's Hot storage tier, and stops its servers as soon as each part of the work is done.
- The copy can start up to an hour after its window opens. Leave at least an hour between start and end.

**Things to do:** none from 0.9.4. From an earlier release, follow the steps under 0.9.4. Includes everything in 0.9.1 to 0.9.4.

## 0.9.4, 24 December 2026

- **The second copy holds any table.** Choose its tables under **Administration > Second copy**, with an age and an optional earliest date for each. It now runs each night, inside a time window you set, instead of once a month, and keeps one file per record. See [Choosing what the second copy holds](../admin/second-copy.md).
- **Fixed:** restoring an email with a file AttachmentExtractor had moved to SharePoint could be reported as **Incomplete**, then **Failed**, although the email came back whole.

**Things to do:** after the update the second copy is off until you turn it on. Open **Administration > Second copy > Email**, set the age, set **Enabled** to Yes, and check the window in **Settings**. The first run copies all the emails you chose again, in the new layout. Files from earlier releases (`data` and `runs` in the container `copy`) are no longer used: keep them until the first copy has finished, then they can be deleted. Includes everything in 0.9.1 to 0.9.3.

## 0.9.3, 23 December 2026

- **Test records** for test environments: **Create test records** on a policy makes up to 100 made-up records the policy selects, emails with and without attachments included, so a policy can be tried without real data. Off until a System Administrator sets the new setting **Test records allowed** to true. See [Test records](../admin/test-records.md).
- **One button, Allow this table,** replaces **Allow archiving** and **Allow restore**. It puts the service's rights on the table in a role of its own, **Archive Service - Allowed tables**, and no longer changes the product's **Archive Service** role, so updates reach that role in full.
- Contacts can be restored without allowing them first.

**Things to do:** if a System Administrator selected **Allow archiving** or **Allow restore** before, select **Allow this table** on each of those policies after the update. If the button then warns that the Archive Service role has changes made in this environment, remove them as it says (**Solutions > Default Solution > Security roles > Archive Service > Solution layers > Remove active customizations**). Includes everything in 0.9.1 and 0.9.2.

## 0.9.2, 22 December 2026

- The app is now called **Storage and Archive Manager** (it was Storage Extractor). Its roles keep their names: **Storage Extractor - Reader**, **Storage Extractor - Admin** and so on.

**Things to do:** none. Includes everything in 0.9.1: from 0.9.0, update straight to 0.9.2.

## 0.9.1, 22 December 2026

A maintenance release.

- **Updates keep the Azure switches.** The update form's **Delete Enabled** and **Restore Enabled** boxes now offer `keep`, the default: the update reads the values the service runs with and writes them back unchanged. Before, an update set them from the form, which could turn deletes off and a paused restore switch back on.
- No more error entries in the service's logs, every few minutes, where AttachmentExtractor isn't installed.
- Clearer warnings when a setting row is missing: the installation check creates it within 15 minutes.

**Things to do:** when updating from 0.9.0, leave **Delete Enabled** and **Restore Enabled** on `keep`. The setup identity's Website Contributor role now covers the resource group (it covered the Function App before); the update assigns it.

## 0.9.0, 15 December 2026

The first packaged release, for test and pilot installations.

**Installation**

- Installed from the Azure portal and the Power Platform admin center, with no scripts: one Azure template, then the managed solution.
- The service finishes its own set-up in Dataverse: it creates its settings and checks the installation every 15 minutes, in the **Installation check** setting.
- **Connect the app to this archive** on the Installation check setting points the app's archived tables at this installation's database, in one click.

**In this release**

- Archive emails with their recipients, attachments and notes, contacts, and records of other tables, on a schedule or on request.
- Dry runs, test runs and archive runs, with their counts, exceptions and failed records.
- Removal of archived emails from Dataverse behind six safeguards, with holds and the deletion register. Deletes are off after installation.
- Archived records in the app, read-only, with the email viewer, the All fields tab, a contact's archived emails and the Email Report.
- Restore of one record at a time.
- An independent second copy of emails in Azure storage.
- Email alerts, including when the service goes quiet, a run stops making progress or the database fills up.

**Things to do:** none. This is the first release.
