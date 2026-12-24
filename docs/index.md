---
title: Overview
description: What Storage and Archive Manager does, how it works, and what is in the current release.
---

<div class="kc-hero" markdown>
<span class="kc-tag">Storage and Archive Manager documentation</span>

# Free up your Dataverse storage. <span class="kc-gradient">Keep every record.</span>

Storage and Archive Manager moves old Dataverse records into an archive in your own Azure, keeps them readable in your app, and brings any record back when you need it.

<div class="kc-cta">
<a class="kc-btn" href="https://kahilconsulting.com/#contact">Book a free Storage Check</a>
<a class="kc-btn-secondary" href="security/">Security and your data</a>
</div>
</div>

## What it is

A Kahil Consulting product for Microsoft Dataverse, the platform under Dynamics 365 and Power Apps. It runs in your own Microsoft tenant: the archive is an Azure SQL database in your Azure subscription, in the region you choose. Kahil Consulting does not hold your data.

It archives records of any table. Email is usually the largest, so it gets extra support: recipients, attachments, a message viewer, and removal from Dataverse once the archived copy is checked.

## How it works

<div class="kc-cards" markdown>
<div class="kc-card s1" markdown>
<span class="kc-card__key">1. Choose</span>
<strong>Set a policy</strong>
<span class="kc-card__text">Pick a table, one of its views and a schedule. A dry run shows what would be archived, before anything is.</span>
</div>
<div class="kc-card s2" markdown>
<span class="kc-card__key">2. Copy</span>
<strong>Archive to your Azure</strong>
<span class="kc-card__text">Each record is copied in full: every column, its notes and its files.</span>
</div>
<div class="kc-card s3" markdown>
<span class="kc-card__key">3. Check</span>
<strong>Verify before removing</strong>
<span class="kc-card__text">Before an email leaves Dataverse, its archived copy is read back and compared with the live email.</span>
</div>
<div class="kc-card s4" markdown>
<span class="kc-card__key">4. Keep using</span>
<strong>Read and restore</strong>
<span class="kc-card__text">Archived records stay in the app, read-only. Any record can be restored.</span>
</div>
</div>

## What it does

| | Any table | Emails, in addition |
| --- | --- | --- |
| **Archive** | Every column, notes and note files, on a schedule or on request | Recipients, attachments and the message |
| **Read in the app** | Lists to filter and sort, a read-only form, every column on **All fields** | Message viewer, recipients, attachments, a contact's emails, the Email Report |
| **Restore** | One record at a time, with its notes | With recipients and attachments. Never sent again |
| **Remove from Dataverse** | Not in this release | Yes, behind [six safeguards](safe-deletes.md) |
| **Second copy** | Records and their notes, in your Azure storage, for the tables you choose | With recipients and attachments |

Also included:

- **Holds** keep records in Dataverse for a legal matter or an access request.
- **The delete and restore register** lists every record removed from Dataverse and every record restored. Nobody can change it.
- **Alerts** by email when something fails, a run stalls, the service goes quiet or the database fills up.
- **SharePoint files** moved by AttachmentExtractor keep working: the archive keeps the link.
- **Dataverse long-term retention:** records you already keep there stay viewable in the app.

Deletes are off after installation. You can archive and use the archive for as long as you like before turning them on.

## What it saves

Archiving frees **Dataverse database capacity**, the most expensive kind. Archived files (attachments and note files) stay in Dataverse **file capacity**, in the product's own table, so file capacity doesn't change.

## Not in this release

- Removing records other than emails from Dataverse.
- Retention schedules, and disposal at the end of a retention period.
- Restoring many records at once.
- Searching inside the text of archived records. Lists are searched and filtered by their columns.
- Access by owner or business unit within an archived table. Access is per table.

## Where to next

<div class="kc-cards" markdown>
<a class="kc-card" href="security/">
<strong>Security and your data</strong>
<span class="kc-card__text">Where the archive lives and who can see it.</span>
</a>
<a class="kc-card" href="requirements/">
<strong>Requirements</strong>
<span class="kc-card__text">What you need, what gets installed, what it costs.</span>
</a>
<a class="kc-card" href="technical/">
<strong>How it works</strong>
<span class="kc-card__text">Virtual tables, the archive database and the second copy.</span>
</a>
<a class="kc-card" href="user/">
<strong>User guide</strong>
<span class="kc-card__text">Find, read and restore archived records.</span>
</a>
<a class="kc-card" href="admin/">
<strong>Administrator guide</strong>
<span class="kc-card__text">Policies, runs, deletes, holds and settings.</span>
</a>
<a class="kc-card" href="operations/">
<strong>Operations guide</strong>
<span class="kc-card__text">Alerts, pausing, failures and backups.</span>
</a>
</div>
