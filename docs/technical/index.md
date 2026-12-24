---
title: How it works
description: The parts of Storage and Archive Manager and what happens to a record from archive to restore.
---

# How it works

<p class="lead">Three parts in your Azure, one solution in your Dataverse. This section is for IT teams and architects.</p>

## The parts

| Part | Where | Does |
| --- | --- | --- |
| The app | Dataverse | Policies, settings and holds; archived records, read-only, through [virtual tables](virtual-tables.md) |
| Archive service | Azure Functions | Runs policies, writes the archive, deletes emails, restores records. Runs on timers, accepts no requests |
| Archive database | Azure SQL | The archived records. See [The archive database](database.md) |
| Archived files | Dataverse, table `kc_archivedfile` | The content of archived attachments and note files, written once |
| Second copy | Azure Data Factory and Azure storage | An independent copy of the tables you choose. See [The second copy](second-copy.md) |

## The life of a record

1. **Selected.** A policy's view returns the records to archive, up to the policy's limit per run.
2. **Copied.** The service reads the record in full: every column, its notes and files, and for an email its recipients and attachments. It writes the record to the database in one transaction, and each file to `kc_archivedfile` in Dataverse. Each version gets a SHA-256 fingerprint.
3. **Checked and removed (emails only, when deletes are on).** Just before deleting, the service reads the live email and the archived copy back and compares them. It deletes only if they match, then writes a line to the register. See [Safe deletes](../safe-deletes.md).
4. **Read.** Staff open archived records in the app. The app reads the database's read views through one read-only connection.
5. **Restored.** A Restorer asks for a record back. The service checks the archived copy's fingerprint, creates the record in Dataverse with its original ID, checks that everything came back, and writes a line to the register.

A record that is restored and later archived again gets a new version. Earlier versions stay in the archive.

## In this section

- [Reading the archive in the app](virtual-tables.md): Microsoft's virtual tables and the account they need.
- [The archive database](database.md): its tables and how long text is stored in parts.
- [The second copy](second-copy.md): how records are copied to Azure storage each night, and how they come back.
