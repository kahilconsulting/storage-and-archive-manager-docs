---
title: Security and your data
description: Where Storage and Archive Manager keeps your archive, who can read it, and how its services sign in.
---

# Security and your data

<p class="lead">Your archive stays in your Microsoft tenant, in your Azure subscription and region. People read it in the app with their normal sign-in, and nobody can change it there.</p>

## Where your data lives

| What | Where |
| --- | --- |
| Live records | Dataverse, as today |
| Archived records | Azure SQL database in your subscription |
| Archived files (attachments, note files) | Dataverse file storage, in the product's Archived File table |
| Files moved to SharePoint by AttachmentExtractor | SharePoint, as today. The archive keeps the link |
| Second copy of the tables you choose | Azure storage account in your subscription |

Kahil Consulting needs no access to your data day to day.

## Who can see archived records

- People use their normal Microsoft sign-in. There is no separate account or password.
- Four security roles control access; see [Roles](admin/index.md#roles). Without one, a person sees no archived records.
- Access is per table: a role that opens an archived table sees all its records.
- The archive is read-only in the app. To change a record, restore it first.
- Reads aren't logged per person, because Microsoft's virtual tables have no audit. Restores and deletes are recorded.

## How the services sign in

| Service | Signs in as | Can |
| --- | --- | --- |
| Archive service | Its own managed identity | Read the records it archives, write the archive, delete emails, restore records, and make test records where they are allowed. It can't delete other tables, or anything in the archive. Its rights on tables beyond emails and contacts are given by a System Administrator with **Allow this table**, in a separate role |
| Second copy | Its own managed identity | Read emails and contacts in Dataverse, and any other table a System Administrator allows with **Allow this table**; write its own progress there; write the second copy |
| The app's archive connection | A dedicated account your IT team creates | Read the archive's read views only |

- Managed identities have no passwords. No app registration, secret or certificate is needed.
- The archive service has no web address: it runs on timers and accepts no requests.
- The archive service can't read the second copy, so a fault in one can't damage the other.
- Microsoft's virtual tables are what require the archive connection account. See [Reading the archive in the app](technical/virtual-tables.md).

## The archive database

- Microsoft Entra sign-in only: no SQL user names or passwords.
- Encrypted in transit (TLS 1.2) and at rest.
- Auditing goes to your Log Analytics workspace.
- Only members of your SQL administrator group can sign in directly.
- Archived content is write-once. Each record version has a SHA-256 fingerprint, checked whenever the service reads it back.

## Content safety

- Archived HTML, such as an email message, is cleaned in the browser before it is shown. Scripts never run.
- Logs hold record IDs, never record content, files or full email addresses.
- Restoring never sends an email.

## What Kahil Consulting can reach

Nothing, after installation. The product sends nothing to Kahil Consulting and needs no Kahil Consulting account or service in your tenant. Installs and updates download the release files from our release storage. Nothing goes the other way.

We reach your installation only through access your IT team grants, and only for as long as they grant it. See [Preparing for installation](install/preparing.md#access-for-the-installer).

## Network, logs and backups

- **Network:** the database uses its public Azure endpoint, open to Azure services only, with Entra sign-in. Talk to us before installing if you need private networking.
- **Logs:** Application Insights in your subscription, kept 90 days.
- **Delete switch changes:** the app's switch in its audit history, the Azure switch in the Azure activity log.
- **Backups:** Azure backs the database up, with point-in-time restore over 7 days. See [Space and backups](operations/database.md).

!!! note "Need more detail?"
    We provide a security paper and answer security questionnaires on request. [Contact us](https://kahilconsulting.com/#contact).
