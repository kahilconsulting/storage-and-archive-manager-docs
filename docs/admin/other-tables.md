---
title: Archiving other tables
description: Archive a table other than emails and contacts, and make it readable in the app.
---

# Archiving other tables

<p class="lead">Emails and contacts are ready to archive and read after installation. Any other table, including your own custom tables, takes a one-time set-up.</p>

In this release, records of other tables are archived but stay in Dataverse: only emails are deleted.

## 1. Choose the view

The archived table in the app shows the **columns of the policy's view**, and lets staff filter and sort on them. Before you start, build a system view of the table with:

- the conditions for the records to archive;
- the columns staff will want to see, filter and sort in the archive.

Every column of the record is still archived and shown on its **All fields** tab, whatever the view.

## 2. Create the policy and allow archiving

1. Create a policy on the table with that view; see [Archive policies](policies.md). It shows **Invalid**: the service can't read the table yet.
2. A **System Administrator** selects **Allow archiving** on the policy and confirms. This lets the service read the table. Within a minute the policy shows **Valid**.
3. Run a **Dry run**, then a **Test run** or **Run now**. Records are archived from now on, even before the next steps.

## 3. Make the table readable in the app

This part is done with Kahil Consulting in this release:

1. You select **Prepare SQL table** on the policy and confirm. Within a minute, **Last request** on the Runs tab says what was made in the archive database.
2. Kahil Consulting creates the archived table in your environment over it and adds it to the app, under **Archived tables**, with its list, form and **All fields** tab, and gives the app's roles read access to it.

Tell us when you have selected Prepare SQL table. If you later add columns to the view, select Prepare SQL table again: columns are only ever added.

## 4. Allow restores (optional)

If staff should be able to bring these records back, a System Administrator selects **Allow restore** on the policy; see [Restores](restores.md).
