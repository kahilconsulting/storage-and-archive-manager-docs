---
title: Overview
description: What Storage and Archive Manager does, how it works, and what is in the current release.
---

<div class="kc-hero" markdown>
<span class="kc-tag">Storage and Archive Manager documentation</span>

# Free up your Dataverse storage. <span class="kc-gradient">Keep every record.</span>

Storage and Archive Manager moves old emails and records out of Dataverse into an archive in your own Azure, keeps them readable in your app, and brings any record back when you need it.

<div class="kc-cta">
<a class="kc-btn" href="https://kahilconsulting.com/#contact">Book a free Storage Check</a>
<a class="kc-btn-secondary" href="security/">Security and your data</a>
</div>
</div>

## What it is

Storage and Archive Manager is a Kahil Consulting product for Microsoft Dataverse, the platform under Dynamics 365 and Power Apps. It is installed in your own Microsoft tenant: the archive is an Azure SQL database in your Azure subscription, in the region you choose. Kahil Consulting does not hold your data.

It solves one problem: Dataverse storage costs money every month, and years of email history is usually the largest part of it. Deleting old emails loses history that staff and auditors still need. Storage and Archive Manager lets you remove them from Dataverse and keep them.

## How it works

<div class="kc-cards" markdown>
<div class="kc-card s1" markdown>
<span class="kc-card__key">1. Choose</span>
<strong>Set a rule</strong>
<span class="kc-card__text">An administrator picks a table and a view, a schedule and a limit per run. A test run shows what would move, before anything does.</span>
</div>
<div class="kc-card s2" markdown>
<span class="kc-card__key">2. Copy</span>
<strong>Archive to your Azure</strong>
<span class="kc-card__text">Each record goes to the archive in full, with its attachments, recipients and notes.</span>
</div>
<div class="kc-card s3" markdown>
<span class="kc-card__key">3. Check</span>
<strong>Verify before removing</strong>
<span class="kc-card__text">Before an email leaves Dataverse, its archived copy is read back and compared with the live email.</span>
</div>
<div class="kc-card s4" markdown>
<span class="kc-card__key">4. Free up</span>
<strong>Space comes back</strong>
<span class="kc-card__text">Archived emails are removed from Dataverse. Staff still find them in the app, read-only.</span>
</div>
</div>

Deleting is off when Storage and Archive Manager is installed. You can archive and view records for as long as you like before you turn deletes on. See [Safe deletes](safe-deletes.md).

## What it does today

**Archive**

- Archives emails with their recipients, attachments and notes, on a schedule (daily or weekly) or on request.
- Archives contacts, and records of other tables after a one-time set-up step by an administrator.
- Rules decide what is archived: a table, one of its views, a schedule and a limit per run. A test run (dry run) shows what a rule would do and lists anything it would skip, and why.

**Free up space**

- Deletes archived **emails** from Dataverse, with their recipients, attachments and notes, once their archived copy is checked. Other tables are archived but not deleted in this release.
- Holds: put a contact or a record on hold, and its emails are archived but never deleted.
- A deletion register lists every email deleted and every record restored. Nobody can change or remove its lines.

**Keep records readable**

- Archived records appear in the app as lists you can filter, sort and search, and open read-only, with attachments.
- Each contact shows its archived emails on its own tab.
- The Email report lists a contact's live and archived emails together, with their attachments, and prints or saves as PDF.
- Records you already keep in Dataverse long-term retention stay viewable in the app.

**Bring records back**

- Restore any archived record, one at a time, from its form. An email comes back with its recipients, attachments and notes. Restoring never sends an email.

**Run safely**

- A second, independent copy of your emails is kept in Azure storage, made by a separate service with read-only access to Dataverse.
- Email alerts when something fails, when a run stops making progress, when the service goes quiet, and when the archive database is filling up.
- Attachments that a tool such as AttachmentExtractor has moved to SharePoint keep working: the archive keeps the SharePoint link.

## Not in this release

- Deleting records other than emails (they can be archived and viewed).
- Retention schedules and disposal (permanently removing records at the end of their retention period).
- Restoring many records at once.
- Searching inside the text of archived emails.
- Limiting who sees which archived records within a table, by owner or business unit. Access is by table.

## Where to next

<div class="kc-cards" markdown>
<a class="kc-card" href="security/">
<strong>Security and your data</strong>
<span class="kc-card__text">Where the archive lives, who can see it, and how the service signs in.</span>
</a>
<a class="kc-card" href="safe-deletes/">
<strong>Safe deletes</strong>
<span class="kc-card__text">The six checks every email passes before it leaves Dataverse.</span>
</a>
<a class="kc-card" href="requirements/">
<strong>Requirements</strong>
<span class="kc-card__text">What you need, what gets installed, and what it costs to run.</span>
</a>
<a class="kc-card" href="user/">
<strong>User guide</strong>
<span class="kc-card__text">Find, read and bring back archived emails and records.</span>
</a>
<a class="kc-card" href="admin/">
<strong>Administrator guide</strong>
<span class="kc-card__text">Archive policies, runs, deletes, holds, restores and settings.</span>
</a>
<a class="kc-card" href="operations/">
<strong>Operations guide</strong>
<span class="kc-card__text">Alerts, pausing, failures, the database and environment copies.</span>
</a>
<a class="kc-card" href="install/">
<strong>Installation and updates</strong>
<span class="kc-card__text">What your IT team prepares, how updates work, and release notes.</span>
</a>
</div>
