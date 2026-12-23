---
title: Archiving another table
description: Archive any table besides emails and contacts, including your own custom tables, and make it readable in the app.
---

# Archiving another table

<p class="lead">Emails and contacts are ready after installation. Any other table, custom tables included, takes a one-time set-up.</p>

Records of other tables are archived and stay in Dataverse in this release.

## 1. Build the view

The policy's view decides two things:

- which records are archived (its conditions);
- which columns staff see, filter and sort in the archived list (its columns).

Every column is still archived, and shown on the **All fields** tab.

## 2. Create the policy and allow archiving

1. Create a policy on the table with that view; see [Archive policies](policies.md). It shows **Invalid** until the service can read the table.
2. A **System Administrator** selects **Allow archiving** on the policy. Within a minute it shows **Valid**.
3. Run a **Dry run**, then a **Test run** or **Run now**. Records are archived from now on.

## 3. Make it readable in the app

1. Select **Prepare SQL table** on the policy. Within a minute, **Last request** on the Runs tab says what was made in the archive database.
2. Tell Kahil Consulting. In this release we create the two virtual tables over it (see [Reading the archive in the app](../technical/virtual-tables.md#one-table-two-virtual-tables)) and add the table to the app under **Archived tables**, with its list, form and read access for the app's roles.

If you add columns to the view later, select **Prepare SQL table** again. Columns are only ever added.

## 4. Allow restores (optional)

A System Administrator selects **Allow restore** on the policy; see [Restores](restores.md).
