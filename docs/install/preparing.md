---
title: Preparing for installation
description: The checklist for your IT team before installation day, the access the installer needs, and the decisions to make.
---

# Preparing for installation

<p class="lead">This is the checklist for your IT team: what to prepare before installation day, the access the installer needs, and three decisions for your organisation.</p>

## Summary

| Area | What we ask | Usually done by |
| --- | --- | --- |
| Account | An account for the installer, with a licence for the environment | Microsoft Entra ID administrator |
| Azure | One new resource group, Owner on it for the installer, eight resource providers registered, Azure Policy checked | Azure subscription administrator |
| Microsoft Entra ID | One security group and one service account, and their object IDs | Microsoft Entra ID administrator |
| Power Platform | System Administrator in the environment for the installer, the SQL Server connector allowed by your data policy, an alerts mailbox | Power Platform administrator |
| Decisions | How updates are authorised, who turns on deletes, who owns the archive connection | IT and the data owner |

### What we don't need

- No Microsoft Entra directory role, such as Global Administrator or Application Administrator.
- No access at subscription level, and none to other resource groups or environments.
- No app registrations, client secrets or certificates: the product's Azure identities are managed identities that the installation creates.
- No access to your on-premises network or your computers.

## Before installation day

### An account for the installer

- An account in your tenant for the installer (preferred), or a guest account. Some Power Platform admin pages and conditional access policies treat guest accounts differently.
- A licence that gives access to the environment, for example Power Apps per user or a Dynamics 365 licence.
- Membership of the environment's security group, if access to the environment is limited to one.
- Multifactor authentication and other conditional access as your policies require.

### Azure: a resource group

Create one empty resource group for the installation, in the region where the archive should live. Everything the installation creates goes into it.

### Azure: resource providers

Register these on the subscription (**Subscriptions >** the subscription **> Resource providers**). Registering needs subscription-level rights, which is why we ask you to do it.

| Resource provider | Used for |
| --- | --- |
| Microsoft.Web | The archive service (Azure Functions) |
| Microsoft.Sql | The archive database |
| Microsoft.Storage | The service's storage and the second copy of emails |
| Microsoft.Insights | Monitoring and alerts |
| Microsoft.OperationalInsights | The log workspace |
| Microsoft.DataFactory | The second copy of emails |
| Microsoft.ManagedIdentity | The product's Azure identities |
| Microsoft.ContainerInstance | The installation's setup step, which runs in a temporary container |

### Azure Policy

Check that the policies assigned to the subscription or the resource group allow the following, or give the resource group an exemption.

| Policies must allow | Why |
| --- | --- |
| The resource types Microsoft.Resources/deploymentScripts and Microsoft.ContainerInstance/containerGroups | The installation's setup step runs in a temporary container in the resource group. Azure removes it when the step succeeds |
| A temporary storage account with shared key access | Azure's deployment script service creates one for the setup step and removes it with the container. The product's own storage accounts have shared key access turned off |
| Public network access on Azure SQL and Azure Storage | The archive database accepts connections from Azure services only, not from the internet, and always requires Microsoft Entra sign-in. If your policies require private endpoints, tell us before installation day |
| The region you chose, and the tags your policies require | Resources are created in the resource group's region. Tell us which tags are required |

### Microsoft Entra ID: the SQL administrator group

- Create a security group, for example *Archive SQL admins*. It becomes the Microsoft Entra administrator of the archive database.
- Add the people who may connect to the database directly, for support. The group may be empty.

During each installation or update, the setup step makes its own managed identity the database's administrator for a few minutes, to apply database changes and grant access, then sets it back to this group. Your audit logs show both changes.

### Microsoft Entra ID: the archive connection account

Create a user account, for example `svc-archive@<your domain>`. The app reads the archive database through it: read-only, and only the archive's read views.

- No licence, no directory role and no mailbox.
- A long random password that doesn't expire, or one your process rotates. After a password change, the archive connection in Power Platform must be signed in again.
- Conditional access must let it sign in to Azure SQL from Power Platform, without a compliant-device or location requirement for this account.
- The password is typed once, when the solution is imported: by the installer, or by a member of your team.

See [Security and your data](../security.md#what-your-it-team-looks-after) for how to look after it.

### Power Platform

- The target environment, with Dataverse: its address and its organisation ID.
- **System Administrator** in that environment for the installer.
- **Data policy (DLP):** the SQL Server connector must be in the same group as Microsoft Dataverse (usually Business) for this environment. Otherwise the archived tables don't open.
- **Virtual connectors in Dataverse:** the installer installs this free Microsoft app from the Power Platform admin center. Nothing to do unless your policies restrict app installs.
- **An alerts mailbox**, such as a shared mailbox or distribution list your support team reads.

## Access for the installer

| Where | Role | Scope | Why |
| --- | --- | --- | --- |
| Azure | Owner | The installation's resource group only | Deploy the resources, and give the product's managed identities their permissions inside the group |
| Power Platform | System Administrator | The target environment only | Install the connector app, import the solution, add the two service users with their roles, and set up the archive policies |
| Microsoft Entra ID | None | | The read access every member has is enough |

If your policies don't allow Owner, assign **Contributor** plus **Role Based Access Control Administrator** on the resource group, with a condition that limits the roles it can assign to the seven the installation uses:

- Storage Blob Data Owner
- Storage Blob Data Contributor
- Storage Queue Data Contributor
- Storage Table Data Contributor
- Website Contributor
- SQL Server Contributor
- Data Factory Contributor

## What the installation creates

**In Azure**, in the resource group. Resource names start with `kcse` and the installation's name.

| Resource | Purpose |
| --- | --- |
| Function App on a Flex Consumption plan | The archive service: scheduled runs, restores and checks. It accepts no web requests |
| Azure SQL server and serverless database | The archive. Microsoft Entra sign-in only |
| Storage account (service) | The service's internal state. Shared key access off |
| Storage account (second copy) and Azure Data Factory | An independent second copy of emails. Shared key access off |
| Application Insights and Log Analytics workspace | The service's logs, kept 90 days |
| Alert rules, an action group and a workbook | Email alerts to your alerts mailbox, and a status view in the Azure portal |
| Three user-assigned managed identities | The archive service, the second copy and the setup step |

**Permissions given to the product's identities**, all inside the resource group:

| Identity | Permission | On |
| --- | --- | --- |
| Archive service | Storage Blob Data Owner, Storage Queue Data Contributor, Storage Table Data Contributor | The service's storage account |
| Archive service | A database role that writes archive copies and never deletes them | The archive database |
| Second copy | Storage Blob Data Contributor | The second copy storage account |
| Setup step | Website Contributor | The resource group, to install the service and to read its two Azure switches before an update |
| Setup step | SQL Server Contributor, Data Factory Contributor | The SQL server and the Data Factory |
| Archive connection account | A database role that reads the archive's read views only | The archive database |

**In Power Platform:**

- the managed solution: the app, its tables and its security roles;
- two application users, added by the installer: the archive service (role Archive Service) and the second copy (role Storage Extractor Second Copy). Deletes are off after installation;
- a SQL Server connection signed in as the archive connection account.

## Decisions for your organisation

### Access to your data

The access above lets the installer see your data: a System Administrator can read every record in the environment, and an Owner of the resource group can make themselves the database's administrator. Your agreement with Kahil Consulting should cover this. Granting access only when needed limits the time it is available.

### How updates are authorised

Updates use the same access; see [Updates and releases](updates.md). Choose one:

| Option | How it works | Suits |
| --- | --- | --- |
| Standing access | The installer keeps the access above | Frequent updates and quick support |
| Access when needed | The access is granted for each update only, for example through eligible assignments in Privileged Identity Management | Updates a few times a year, with the least standing access |

### Who turns on deletes

Archived emails are removed from Dataverse only when both switches are on, as well as the policy's own setting and the checks on each email:

- **Delete enabled in Azure**, on the Azure service, off after installation;
- **Delete enabled in App**, a setting in the app that counts only when a System Administrator changes it.

We recommend that your own System Administrator turns on Delete enabled in App after reviewing a dry run, and that your IT team holds Delete enabled in Azure. See [Turning deletes on](../admin/deletes.md).

### Who owns the archive connection

The archive connection belongs to the person who imports the solution, and only that person can later reconnect the app to the archive. If that is the installer's account and the account is removed one day, a System Administrator has to create the connection again. Alternatively, a member of your Power Platform team does the import step, with the installer guiding.

## Information to send us

| Item | Where to find it |
| --- | --- |
| Subscription name and resource group name | Azure portal > Resource groups |
| The installer's account | |
| Object ID of the SQL administrator group | Microsoft Entra admin center > Groups > the group > Overview |
| Object ID of the archive connection account | Microsoft Entra admin center > Users > the account > Overview |
| Environment address | Power Platform admin center > Environments > the environment > Details (Environment URL) |
| Environment organisation ID | The same page (Organization ID) |
| Alerts mailbox | |
| Confirmation that the resource providers, Azure Policy and data policy checks are done | |
| Your choices for updates, deletes and the archive connection | |
