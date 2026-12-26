---
title: Preparing for installation
description: The checklist for your IT team before installation day, the access the installer needs, and the decisions to make.
---

# Preparing for installation

<p class="lead">The checklist for your IT team: what to prepare, the access the installer needs, and four decisions.</p>

## Summary

| Area | What we ask | Usually done by |
| --- | --- | --- |
| Account | An account for the installer, licensed for the environment | Entra ID administrator |
| Azure | A new resource group with Owner for the installer, eight resource providers, Azure Policy checked | Azure subscription administrator |
| Entra ID | A security group and a service account, with their object IDs | Entra ID administrator |
| Power Platform | System Administrator for the installer, the SQL Server connector allowed, an alerts mailbox | Power Platform administrator |
| Decisions | Database type, update access, who turns on deletes, who owns the archive connection | IT and the data owner |

**Not needed:** any Entra directory role (such as Global Administrator), subscription-level access, other resource groups or environments, app registrations, secrets or certificates, or access to your network or computers.

## Before installation day

### An account for the installer

- A member account in your tenant (preferred), or a guest. Some admin pages and conditional access policies treat guests differently.
- A licence that gives access to the environment, such as Power Apps per user.
- Membership of the environment's security group, if it has one.
- MFA and conditional access as your policies require.

### Azure

**A resource group**, empty, in the region the archive should live in.

**Resource providers** registered on the subscription (**Subscriptions >** the subscription **> Resource providers**):

| Provider | For |
| --- | --- |
| Microsoft.Web | The archive service |
| Microsoft.Sql | The archive database |
| Microsoft.Storage | Service storage and the second copy |
| Microsoft.Insights | Monitoring and alerts |
| Microsoft.OperationalInsights | The log workspace |
| Microsoft.DataFactory | The second copy |
| Microsoft.ManagedIdentity | The product's identities |
| Microsoft.ContainerInstance | The install's setup step, which runs in a temporary container |

**Azure Policy** must allow the following, or exempt the resource group:

| Must allow | Why |
| --- | --- |
| Microsoft.Resources/deploymentScripts and Microsoft.ContainerInstance/containerGroups | The setup step runs in a temporary container, removed when it succeeds |
| A temporary storage account with shared key access | Azure creates it for the setup step and removes it after. The product's own storage accounts have shared key access off |
| Public network access on Azure SQL and Azure Storage | Open to Azure services only, always with Entra sign-in. Tell us first if you require private endpoints |
| Your region and required tags | Tell us which tags are required |

### Entra ID

**SQL administrator group**, such as *Archive SQL admins*. It becomes the database's Entra administrator. Add the people who may connect directly for support; it may be empty. During each install or update, the setup step is the administrator for a few minutes, then sets it back to this group. Your audit logs show both changes.

**Archive connection account**, such as `svc-archive@<your domain>`. Microsoft's virtual tables need it; see [Reading the archive in the app](../technical/virtual-tables.md#the-archive-connection-account) for why and how to look after it.

- No licence, directory role or mailbox.
- A long random password that doesn't expire, or one your process rotates. After a change, the connection must be signed in again.
- Conditional access must let it sign in to Azure SQL from Power Platform, with no compliant-device or location requirement.
- The password is typed once, at solution import.

### Power Platform

- The target environment's address and organisation ID.
- **System Administrator** in it for the installer.
- **Data policy:** the SQL Server connector in the same group as Dataverse (usually Business). Otherwise archived tables don't open.
- **Virtual connectors in Dataverse:** the installer adds this free Microsoft app, unless your policies restrict app installs.
- **An alerts mailbox**, such as a shared mailbox your support team reads.

## Access for the installer

| Where | Role | Scope |
| --- | --- | --- |
| Azure | Owner | The installation's resource group only |
| Power Platform | System Administrator | The target environment only |
| Entra ID | None | |

If Owner isn't allowed, assign **Contributor** plus **Role Based Access Control Administrator**, limited to the seven roles the install assigns: Storage Blob Data Owner, Storage Blob Data Contributor, Storage Queue Data Contributor, Storage Table Data Contributor, Website Contributor, SQL Server Contributor, Data Factory Contributor.

## What the installation creates

**In Azure**, in the resource group (names start with `kcse`):

| Resource | Purpose |
| --- | --- |
| Function App, Flex Consumption | The archive service. Accepts no web requests |
| Azure SQL server and database (`test` or `production`) | The archive. Entra sign-in only |
| Storage account (service) | The service's internal state. Shared key off |
| Storage account (second copy) and Data Factory | The [second copy](../technical/second-copy.md). Shared key off |
| Application Insights and Log Analytics | Logs, kept 90 days |
| Alert rules, action group, workbook | Email alerts and a status view |
| Three managed identities | The archive service, the second copy, the setup step |

**Permissions**, all inside the resource group:

| Identity | Permission | On |
| --- | --- | --- |
| Archive service | Storage Blob Data Owner, Queue and Table Data Contributor | The service's storage account |
| Archive service | `arc_app`: adds archive rows, never changes or deletes them | The archive database |
| Second copy | Storage Blob Data Contributor | The second copy's storage account |
| Setup step | Website Contributor | The resource group |
| Setup step | SQL Server Contributor, Data Factory Contributor | The SQL server, the Data Factory |
| Archive connection account | `arc_view`: reads the read views only | The archive database |

**In Power Platform:** the managed solution; two application users added by the installer (Archive Service, Storage Extractor Second Copy); and a SQL Server connection signed in as the archive connection account. Deletes are off.

## Decisions for your organisation

**Which database type.** The install form asks for one:

| | `test` | `production` |
| --- | --- | --- |
| Runs | Sleeps after an hour without use | Always on, 2 vCores |
| First use after a quiet time | Can wait about a minute | No wait |
| Cost | By use | Fixed. A one-year Azure reservation makes it about a third cheaper |

Choose `production` for the environment your staff work in. It can be changed later, and the archive stays.

**Access to your data.** The installer's access lets them see your data: a System Administrator reads every record, and a resource group Owner can make themselves database administrator. Your agreement with Kahil Consulting should cover this.

**How updates are authorised.** Standing access (quicker updates and support), or access granted per update, for example with Privileged Identity Management (least standing access).

**Who turns on deletes.** We recommend your System Administrator holds **Delete enabled in App** and your IT team holds **Delete enabled in Azure**. See [Safe deletes](../safe-deletes.md).

**Who owns the archive connection.** Only the person who creates it at import can reconnect it later. If that is the installer and their account is removed, a System Administrator must create it again. Alternatively, someone on your Power Platform team does the import step, with the installer guiding.

## Information to send us

| Item | Where |
| --- | --- |
| Subscription and resource group names | Azure portal > Resource groups |
| The installer's account | |
| SQL administrator group object ID | Entra admin center > Groups > the group |
| Archive connection account object ID | Entra admin center > Users > the account |
| Environment URL and organisation ID | Power Platform admin center > Environments > the environment |
| Alerts mailbox | |
| Confirmation of the provider, Azure Policy and data policy checks | |
| Your four decisions | |
