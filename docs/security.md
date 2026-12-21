---
title: Security and your data
description: Where Storage and Archive Manager keeps your archive, who can read it, and how its services sign in.
---

# Security and your data

<p class="lead">Your archive stays in your Microsoft tenant, in your Azure subscription and in the region you choose. People read it through the app with their normal Microsoft sign-in, and nobody can change it from the app.</p>

## Where your data lives

| What | Where |
| --- | --- |
| Live records | Dataverse, as today |
| The archive | An Azure SQL database in your Azure subscription |
| The second copy of your emails | An Azure storage account in your Azure subscription |
| Files of archived emails | With the archived email. Files that a tool such as AttachmentExtractor moved to SharePoint stay in SharePoint; the archive keeps the link |

Everything is in your tenant, in the Azure region you choose when you install. Kahil Consulting needs no access to your data day to day.

## Who can see archived records

People sign in to the app with their normal Microsoft account. There is no separate application, account or password.

Storage and Archive Manager adds four security roles to your Dataverse environment:

| Role | Can |
| --- | --- |
| Reader | Read archived records |
| Restorer | Read archived records and restore them, one at a time |
| Admin | Set up archive rules, run test runs, manage holds and settings, read the deletion register |
| Records Admin | Manage holds |

Someone with none of these roles sees no archived records. Access is per table: a role that can open an archived table sees all of its records. There is no filtering by owner or business unit within a table in this release.

The archive is read-only in the app. To change an archived record, restore it first.

Reading an archived record is not logged per user in this release.

## How the services sign in

Storage and Archive Manager runs as Azure services in your subscription, each with its own identity:

| Service | Signs in as | Can |
| --- | --- | --- |
| Archive service | Its own Azure managed identity | Read the records it archives, write the archive, delete emails, restore records. It cannot delete contacts, notes or other tables |
| Second copy | Its own Azure managed identity | Read emails and write the second copy. It has read-only access to Dataverse |
| The app's archive connection | A dedicated account your IT team creates | Read the archive's read views only |

Managed identities have no passwords. Storage and Archive Manager needs no app registration, client secret or certificate, and stores no passwords. The archive service has no web address: it runs on timers and accepts no requests from outside.

The archive service cannot read or change the second copy, so a fault in one cannot damage the other.

## The archive database

- Microsoft Entra sign-in only: no SQL user names or passwords.
- Connections are encrypted (TLS 1.2), and data is encrypted at rest.
- Database auditing goes to your Log Analytics workspace.
- People sign in to the database only as members of your SQL administrator group.
- Each archived record is written with a SHA-256 fingerprint, checked again every time the record is read back.

## Email content

- Archived emails are cleaned in the browser before they are shown, so scripts in an email never run.
- Logs hold record IDs only, never email text, attachments or full email addresses.
- Restoring never sends an email: drafts and emails waiting to be sent are not restored.

## What your IT team looks after

The app reads the archive through one connection, signed in as a dedicated account. That account can read archived records but not change them. We ask your IT team to:

- give it a long random password that nobody uses day to day;
- limit where it can sign in, and alert on unusual sign-ins;
- keep the group of System Administrators small, because a System Administrator can turn deletes on in the app (your IT team holds a second switch in Azure; see [Safe deletes](safe-deletes.md)).

If that account is disabled or its password changes, archived lists stop loading until someone signs the connection in again. Nothing is lost.

## Network

By default the archive database is reachable on its public Azure endpoint, protected by Microsoft Entra sign-in, with "Allow Azure services" turned on so the app's connection can reach it. If your organisation needs private networking, talk to us before you install.

## Logs and alerts

- The service's logs go to Application Insights in your subscription, kept 90 days. They hold record IDs, counts and errors, never email content or full addresses.
- Alerts go by email to the mailbox you choose: failures, delete switch changes, the service going quiet, a run stuck, the database filling up. See [Alerts and what to do](operations/alerts.md).
- Changes to the delete switch in the app are kept in its audit history; changes in Azure, in the Azure activity log.

## Backups

Azure backs the archive database up automatically, with point-in-time restore over the last 7 days. Longer-term backups can be added by your IT team. Emails also have their independent second copy. See [The archive database](operations/database.md).

## What Kahil Consulting can reach

After installation, Kahil Consulting has no access of its own to your installation or your data:

- the product sends nothing to Kahil Consulting, and has no connection back to us;
- it needs no Kahil Consulting account, app registration or service in your tenant;
- during an installation or an update, the setup step downloads the release's files from Kahil Consulting's release storage. Nothing is sent the other way.

We reach your installation only through the access your IT team grants for an installation, an update or support, and only for as long as you grant it. See [Preparing for installation](install/preparing.md#access-for-the-installer).

!!! note "Need more detail?"
    We provide a detailed security paper and answer security questionnaires on request. [Contact us](https://kahilconsulting.com/#contact).
