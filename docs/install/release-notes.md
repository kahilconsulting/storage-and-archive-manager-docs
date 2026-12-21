---
title: Release notes
description: What changed in each release of Storage and Archive Manager.
---

# Release notes

<p class="lead">What each release adds or changes, and anything you need to do when you update.</p>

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
