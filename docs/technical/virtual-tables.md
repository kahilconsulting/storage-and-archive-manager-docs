---
title: Reading the archive in the app
description: How the app reads the archive through Microsoft's virtual tables, the account Microsoft requires for it, and the limits that come with them.
---

# Reading the archive in the app

<p class="lead">The app shows archived records through Microsoft's virtual tables. Microsoft requires these to read the database through one shared connection, signed in as a user account. That is the one account your IT team creates.</p>

## How it works

Each archived table in the app, such as Archived Emails, is a Dataverse **virtual table**. Its rows aren't stored in Dataverse: each time someone opens a list or a record, Dataverse reads them from a view in the archive database. Microsoft's **virtual connector provider** does this through the **SQL Server connector**.

Nothing is copied back into Dataverse, so the archive uses no Dataverse capacity.

## Microsoft's requirements

These come from Microsoft's virtual tables, not from the product.

| Requirement | What it means for you |
| --- | --- |
| The **Virtual connectors in Dataverse** app is installed | A free Microsoft app, installed once per environment from the Power Platform admin center |
| **One shared connection** for every user | Everyone reads the database through the same connection and its account. Microsoft: "These will be the credentials used for all authentication for the virtual table." Who sees what is decided by Dataverse security roles |
| The connection signs in as a **Microsoft Entra user account** or a **SQL login** | Microsoft's virtual table set-up offers only these two. It doesn't offer a managed identity or a service principal. So a dedicated user account is needed |
| **Only the connection's owner** can change it | The person who creates the connection (usually at solution import) is its owner. Only they can reconnect it later |
| The **SQL Server connector is allowed** by your data policy | It must be in the same data group as Dataverse for the environment. Otherwise archived tables don't open |

## The archive connection account

We use a Microsoft Entra user account rather than a SQL login. It stays under your Entra controls: conditional access, sign-in logs, central disabling. The archive database also stays Entra-only.

| | |
| --- | --- |
| **Example name** | `svc-archive@<your domain>` |
| **Created by** | Your IT team |
| **Licence, role, mailbox** | None |
| **Can** | Read the archive's read views. Nothing else: it can't see the tables behind them and can't change anything |
| **Password** | Long and random, used by nobody day to day. Typed once, when the connection is created |
| **Conditional access** | Must allow sign-in to Azure SQL from Power Platform, with no compliant-device or location requirement for this account |

**The accepted risk:** anyone who obtained the password could read archived records, but not change them. Limit where it can sign in, and alert on unusual sign-ins.

**If the account is disabled or its password changes,** archived lists stop loading until the connection's owner signs it in again. Nothing is lost.

## Limits that come with virtual tables

- **Read-only.** The tables are views, so nothing can be changed in the app. The security roles are read-only too.
- **Reads aren't audited.** Dataverse auditing doesn't cover virtual tables, so there is no per-person log of who opened a record.
- **No search inside text.** Lists are searched, sorted and filtered by their columns.
- **Text columns hold up to 4,000 characters.** Longer text, such as an email message or a record's full content, is stored in parts and joined again in the browser. See [Long text in parts](database.md#long-text-in-parts).
- **Access is per table.** A role that can open an archived table sees all its rows.

## One table, two virtual tables

Each archived table has two virtual tables:

- the **list table**, such as Archived Emails, with the columns staff see, filter and sort;
- the **part table**, such as Archived Email Parts, with the record's long text in parts. The app reads it for the message, **All fields** and restores.

Each part table holds one archived table's parts only, so a role that can't open archived emails can't read their text either.

For a table you add yourself, the list table's columns are those of the policy's view. See [Archiving another table](../admin/add-a-table.md).
