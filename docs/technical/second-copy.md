---
title: The second copy
description: How Azure Data Factory keeps an independent copy of emails in Azure storage, when it runs, what the files look like, and how tables would be added.
---

# The second copy

<p class="lead">An independent copy of your emails in Azure storage, made by Azure Data Factory, not by the archive service. If the archive database were ever lost or damaged, emails could still be restored from it.</p>

## Why it is independent

| | Archive | Second copy |
| --- | --- | --- |
| Made by | The archive service | Azure Data Factory |
| Signs in as | The service's managed identity | Its own managed identity, read-only in Dataverse |
| Stored in | Azure SQL | Azure storage account, container `copy` |
| Format | Database tables | Plain JSON text files |

The archive service can't read or write the second copy. A fault in one can't damage the other.

## What is copied

Emails and everything that comes back with them:

| Dataverse table | What |
| --- | --- |
| `email` | The emails, every column |
| `activityparty` | Their senders and recipients |
| `activitymimeattachment` | Their attachments, the file included |
| `annotation` | Notes on emails, with their files |

- Every column is copied. No column list is kept, so a column added or removed in Dataverse is picked up by the next run with no change.
- An attachment moved to SharePoint by AttachmentExtractor is copied as its placeholder, the link to the SharePoint file. SharePoint keeps the file.
- Other tables aren't copied in this release.

## When it runs

| Run | Copies | Started |
| --- | --- | --- |
| **Full copy** | Every email modified before the monthly runs began | Once, after installation, outside working hours. Kahil Consulting starts it |
| **Monthly run** | Emails modified in the previous calendar month, with their recipients, attachments and notes | Automatically, 30 minutes after each month ends. A failed run retries twice, an hour apart |

The trigger is a Data Factory **tumbling window trigger**: back-to-back windows with no gap. A failed window is rerun in Data Factory Studio, and keeps its dates.

Deletes don't wait for the second copy, and archive policies usually select emails that are years old. Make sure the full copy has finished before the first delete. Rerun any failed window promptly: an email changed in that window and deleted before the rerun is in the archive but not in the second copy.

## How the files are laid out

```
copy/
├─ data/<window end>-<run ID>/
│   ├─ email/*.json
│   ├─ activityparty/*.json
│   ├─ activitymimeattachment/*.json
│   └─ annotation/*.json
└─ runs/<window end>-<run ID>.json
```

- **Data files:** each line is one page of results from the Dataverse Web API, exactly as Dataverse sent it. Rows have every column, with empty ones as `null`. Lookups carry the ID and the table they point to. Files are Base64 text in the row.
- **Run marker** (`runs/`): written last, and only if every table copied. It holds the window, the folder and the pages per table. A folder without a marker is an incomplete run and is ignored.
- Anyone with **Storage Blob Data Reader** on the account can download a file and read it in a text editor.

## Restoring from the second copy

For when the archive can't restore an email. Kahil Consulting runs a restore tool that reads the copy and recreates emails in Dataverse, by ID or by date range. It runs a dry run first.

- Each email comes from its latest version in the copy, with its recipients, attachments and notes.
- It follows the same rules as a restore from the archive: it never overwrites an email already in Dataverse, and never sends.
- It needs Storage Blob Data Reader on the copy and System Administrator in the environment, granted for the restore.

## Adding another table

The copy covers emails because only emails are deleted in this release. Adding a table is a product change, made by Kahil Consulting in a release:

1. Add a copy step for the table to the Data Factory pipeline, with its filter on modified on, and steps for any child tables (for example its notes).
2. Add the table to the run marker, so a run counts as complete only when it is copied too.
3. Give the second copy's Dataverse role read access to the table.
4. Run a full copy of the new table once.

When deletes come to other tables, their copy comes with them.

## Protecting the files

Only the second copy's identity can write to the container. An Owner of the resource group could still grant themselves write access. If you need the files to be write-once, add a time-based retention policy to the container in the Azure portal (**container > Access policy**). Tell us first, so updates keep it.
