---
title: The second copy
description: How Azure Data Factory keeps an independent copy of the tables you choose in Azure storage, when it runs, what the files look like, and how records come back from it.
---

# The second copy

<p class="lead">An independent copy of your records in Azure storage, made by Azure Data Factory, not by the archive service. If the archive database were ever lost or damaged, records could still be restored from it.</p>

## Why it is independent

| | Archive | Second copy |
| --- | --- | --- |
| Made by | The archive service | Azure Data Factory |
| Signs in as | The service's managed identity | Its own managed identity. In Dataverse it reads the tables you choose and writes only its own progress |
| Stored in | Azure SQL | Azure storage account, container `copy` |
| Format | Database tables | Plain JSON text files, one per record |

The archive service can't read or write the second copy. A fault in one can't damage the other.

## What is copied

The tables an Admin chooses under **Administration > Second copy**; see [Choosing what the second copy holds](../admin/second-copy.md). For each record:

- every column, except those protected by column security, which come empty unless the second copy's service user may read them;
- an email's recipients, attachments and notes, with their files;
- any other record's notes, with their files.

No column list is kept, so a column added or removed in Dataverse is picked up by the next run. An attachment moved to SharePoint by AttachmentExtractor is copied as its placeholder, the link to the SharePoint file. SharePoint keeps the file.

## When it runs

Each night, inside the time window in Settings. A night copies:

1. records already copied that changed since the last run, as a new version;
2. records that reached the age you chose.

A large first copy continues over several nights. Expect about 30,000 emails an hour, less with large attachments.

**Deletes don't wait for the second copy.** Choose an age younger than your deleting policies use, and let the first copy finish before the first delete.

## How the files are laid out

```
copy/<table>/<year>/<month>/<record ID>_<modified on>.json
```

- The folder is the month the record was created (UTC), so a record is easy to find by its table, date and ID.
- A record that changes gets a new file. Earlier versions stay.
- Each file is text, with the record as Dataverse sent it: every column, empty ones as `null`, lookups with the ID and table they point to, files as Base64.
- Anyone with **Storage Blob Data Reader** on the account can download a file and read it in a text editor.

Nothing is removed from the second copy automatically in this release.

## Restoring from the second copy

For when the archive can't restore a record. Kahil Consulting runs a restore tool that reads the copy and recreates records in Dataverse, by ID or by created date. It does a dry run first.

- Each record comes back from its latest version: an email with its recipients, attachments and notes, any other record with its notes.
- It follows the same rules as a restore from the archive: it never overwrites a record already in Dataverse, and never sends an email.
- It needs Storage Blob Data Reader on the copy and System Administrator in the environment, granted for the restore.

## Protecting the files

Only the second copy's identity can write to the container. An Owner of the resource group could still grant themselves write access. If you need the files to be write-once, add a time-based retention policy to the container in the Azure portal (**container > Access policy**). Tell us first, so updates keep it.
