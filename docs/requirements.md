---
title: Requirements
description: What you need before installing Storage and Archive Manager, what it creates, how long a backlog takes and what it costs to run.
---

# Requirements

<p class="lead">A Dataverse environment, an Azure subscription in the same Microsoft tenant, and a few things from your IT team. No Dynamics 365 licence, app registration, secret or certificate.</p>

## What you need

- **A Dataverse environment**, with or without Dynamics 365 apps. Each environment gets its own installation.
- **An Azure subscription** in the same tenant.
- **Virtual connectors in Dataverse**, a free Microsoft app from the Power Platform admin center. See [Reading the archive in the app](technical/virtual-tables.md).
- **From your IT team**: a resource group with Owner on it for the installer, System Administrator in the environment, a SQL administrator group, a dedicated archive connection account, an alerts mailbox, and eight resource providers registered. The checklist is in [Preparing for installation](install/preparing.md).

## What gets installed

**In Azure**, from one template, in your resource group:

| Resource | Does |
| --- | --- |
| Azure Functions app | The archive service: runs policies, archives, deletes, restores |
| Azure SQL database | The archive |
| Azure Data Factory and a storage account | The second copy of the tables you choose |
| Storage account | The service's working storage |
| Application Insights, Log Analytics, alert rules | Logs and email alerts |
| Managed identities | How each service signs in, without passwords |

**In Dataverse**, one managed solution: the app, its security roles, the archived tables and the settings. No plug-ins and no server-side code in Dataverse.

## The install

About six steps, all in the Azure portal and the Power Platform admin center. No scripts. Deploy the Azure template (about 20 minutes), install Virtual connectors in Dataverse, import the solution, add the two service users, then wait 15 minutes while the service finishes its own setup. **Installation check** in the app then shows OK, or the first problem to fix.

During a pilot, Kahil Consulting does the install with your IT team.

## How long a backlog takes

Dataverse limits each service account to about 6,000 requests every five minutes. Archiving and deleting one email takes about 5 requests, or about 12 with an attachment. That is at most about 14,400 emails an hour, fewer with attachments.

As a guide, 10 million emails take two to three months, in stages, without disrupting users. After that, the schedule keeps up with new records.

## What it costs to run

You pay Azure directly. Estimate at Microsoft list prices in Australia East, for a production archive of about 100 GB:

| Item | About, a month |
| --- | --- |
| Azure SQL database | AUD 230 to 610, by tier |
| Long-term database backups, if kept | AUD 50 |
| Archive service and storage | A few dollars |
| Second copy | AUD 25 to 50, for one table and up to 1 million new emails a year |
| Logs and monitoring | AUD 0 to 25 |
| **Total** | **About AUD 300 to 700** |

These figures are for the `production` database type, which is always on. A test environment, with the `test` type, costs about AUD 100 to 150 a month. A Storage Check estimates your own figures.

For what this release doesn't do, see [Not in this release](index.md#not-in-this-release).

!!! note "Not sure if it fits?"
    A free Storage Check reads your Dataverse capacity report, finds what to archive and estimates your saving. [Book a Storage Check](https://kahilconsulting.com/#contact).
