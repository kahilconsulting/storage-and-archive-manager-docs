---
title: Requirements
description: What you need before installing Storage and Archive Manager, what it creates in Azure, how long the backlog takes and what it costs to run.
---

# Requirements

<p class="lead">You need a Dataverse environment, an Azure subscription in the same Microsoft tenant, and a few things from your IT team. No Dynamics 365 licence, app registration, secret or certificate is needed.</p>

## Microsoft products

- **A Dataverse environment.** Any Dataverse environment works, with or without Dynamics 365 apps.
- **An Azure subscription** in the same Microsoft tenant as the environment.
- **Virtual connectors in Dataverse**, a free Microsoft app installed from the Power Platform admin center. The app reads the archive through it.

Each Dataverse environment gets its own Storage and Archive Manager installation.

## What we ask from your IT team

Once per environment, before the install:

- a resource group in the Azure subscription, in the region you want the archive in, with **Owner** on that resource group (not the subscription) for the person installing;
- **System Administrator** in the Dataverse environment for the person installing;
- a Microsoft Entra security group for the archive database's administrators;
- a dedicated account for the app's archive connection, which can only read the archive (see [Security and your data](security.md#what-your-it-team-looks-after));
- a mailbox for alerts;
- eight Azure resource providers registered on the subscription (one click each).

The full checklist for your IT team is in [Preparing for installation](install/preparing.md).

## What gets installed

**In your Azure resource group**, from one Azure template:

| Resource | What it does |
| --- | --- |
| Azure Functions app (Flex Consumption) | The archive service: runs rules on schedule, archives, deletes and restores |
| Azure SQL database | The archive |
| Azure Data Factory and a storage account | The second copy of your emails |
| A storage account | The service's working storage |
| Application Insights, Log Analytics and alert rules | Monitoring and email alerts |
| Managed identities | How each service signs in, without passwords |

**In your Dataverse environment**, one managed solution: the app, its four security roles, the archived tables and the settings.

There are no plug-ins and no custom server-side code inside Dataverse.

## The install

The install is done from the Azure portal and the Power Platform admin center, with no scripts to run on anyone's computer. It takes about six steps: deploy the Azure template (about 20 minutes), install the Virtual connectors app, import the solution, add the two service users, then wait 15 minutes while the service finishes its own setup. The app's **Installation check** setting then shows OK, or the first problem to fix.

During a pilot, Kahil Consulting does the install with your IT team.

## How long the backlog takes

Dataverse limits how many requests one service account can make: about 6,000 every five minutes. Archiving and deleting one email takes about 5 requests, or about 12 with an attachment. So the service moves at most about 14,400 emails an hour, and fewer with attachments.

A large backlog is moved in stages. As a guide, 10 million emails take two to three months, without disrupting users. After that, the schedule keeps up with new emails on its own.

## What it costs to run

Storage and Archive Manager runs on your Azure subscription, so you pay Azure directly for what it uses. As an estimate at Microsoft list prices in Australia East, for a production archive of about 100 GB:

| Item | About, a month |
| --- | --- |
| Azure SQL database | AUD 230 to 610, depending on the tier |
| Long-term database backups, if you keep them | AUD 50 |
| Archive service, second copy and storage | A few dollars |
| Logs and monitoring | AUD 0 to 25 |
| **Total** | **About AUD 300 to 700** |

A test environment costs about AUD 100 to 150 a month. Other regions differ. Your Storage Check gives an estimate for your own data.

## Known limits

- Deletes emails only. Other tables are archived and kept in Dataverse.
- Restores one record at a time.
- Restoring a file larger than your environment's maximum file size is refused.
- Drafts and emails waiting to be sent are never deleted or restored.
- No search inside the text of archived emails yet: lists can be filtered, sorted and searched by their columns.
- Access to archived records is per table, not per record.

!!! note "Not sure if it fits?"
    A free Storage Check reads your Dataverse capacity report, finds what to archive and estimates your saving. [Book a Storage Check](https://kahilconsulting.com/#contact).
