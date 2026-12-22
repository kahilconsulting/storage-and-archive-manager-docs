---
title: Release notes
description: What changed in each release of Storage and Archive Manager.
---

# Release notes

<p class="lead">What each release adds or changes, and anything you need to do when you update.</p>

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
