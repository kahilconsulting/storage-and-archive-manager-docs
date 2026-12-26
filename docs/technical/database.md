---
title: The archive database
description: The tables of the archive database, how they relate, and how long text such as an email message is stored in parts and put back together.
---

# The archive database

<p class="lead">One Azure SQL database, schema <code>arc</code>. Each archived record is written once and never changed. The app reads it only through views.</p>

## The tables

```
arc.Record              one row per archived record, any table
 └─ arc.RecordVersion   one row per archived version, with its SHA-256
     ├─ arc.RecordPart    the version's long text, in parts
     ├─ arc.RecordJson    the same full record, compressed (from 0.9.6)
     ├─ arc.Row_<table>   the columns shown in the app's lists
     ├─ arc.EmailParty    emails: senders and recipients
     ├─ arc.File          files kept in Dataverse (details only)
     └─ arc.ExternalFile  files in SharePoint (the link)
```

Every table is linked by the record's ID (its Dataverse ID) and the version number.

### Archived records

| Table | One row per | Holds |
| --- | --- | --- |
| `arc.Record` | Archived record | Table, current version, state (Archived, Restoring, Restored), policy and run, archived on, deleted from Dataverse on, restored on |
| `arc.RecordVersion` | Version of a record | Size, SHA-256 fingerprint of the full record, part and character counts |
| `arc.RecordPart` | Part of a long text | Kind (`json` for the full record, `body` for an email message), sequence number, up to 3,900 characters |
| `arc.RecordJson` | Version, from release 0.9.6 | The full record once more, compressed. Written together with the parts; nothing reads it yet |
| `arc.Row_<table>` | Version, per archived table | The columns of the table's list in the app: `Row_email`, `Row_contact`, and one per table you add |
| `arc.EmailParty` | Sender or recipient | Role (From, To, Cc, Bcc), the contact, user or account, its name, the address used |
| `arc.File` | Stored file | Name, type, size, SHA-256, and where the content is: a row of the Dataverse table `kc_archivedfile` |
| `arc.ExternalFile` | File in SharePoint | Name, size and the SharePoint link |

`arc.Record` is the only one of these that changes, and only its state and dates. The service can add rows, but it can't update archived content or delete anything in the archive.

### Runs

| Table | One row per | Holds |
| --- | --- | --- |
| `arc.Run` | Run | Type, policy, status, counts, skip and not-deleted reasons |
| `arc.RunError` | Failed record | The step it failed at and the message |
| `arc.RunRecord` | Record a dry run flagged | Outcome and reason, up to 5,000 per run |

### Audit

| Table | Holds |
| --- | --- |
| `arc.DeletionRegister` | The delete and restore register: a SQL ledger table, append-only. SQL refuses any change to a line, and keeps a digest that proves none was changed |
| `arc.SchemaChange` | Each change **Prepare SQL table** made to the database |
| `dbo.SchemaVersions` | Each database update a release applied |

## What is in a record

The `json` parts of a version, joined, are the **full record**:

- every column, with its type;
- the policy and run that archived it;
- its notes, and for an email its recipients and attachments (details only; file content is in `kc_archivedfile`).

This is what a restore uses, and what the delete check compares with the live record. Its SHA-256 is kept in `arc.RecordVersion`.

`arc.Row_<table>` is a copy of a few columns, so lists open fast. For a table you add, **Prepare SQL table** creates its row table from the policy's view: one column per view column, indexed for filtering and sorting. It only ever adds columns.

## Long text in parts

Microsoft's virtual tables cut text at 4,000 characters, so long text is stored in parts of up to 3,900 characters, numbered from 1:

- an email's message (HTML) as `body` parts;
- every record's full content as `json` parts.

**Putting a message back together** (the app's message viewer):

1. Reads the email's `body` parts, in order, through the email part table.
2. Checks each part ends with the end marker ¶. The view adds it, because the connector trims trailing spaces. A part without it was cut short.
3. Checks the parts run 1 to n with none missing, and that the total length matches the character count stored with the email.
4. Joins them, cleans the HTML in the browser so nothing in it can run, and shows it.

If any check fails, it reads once more, then shows "This archived content could not be read completely".

**The full record** is joined the same way for **All fields** and restores. Before a restore or a delete, the service also recomputes its SHA-256 and compares it with `arc.RecordVersion`. A mismatch stops the restore or delete.

## The views the app reads

The app's account can read these views and nothing else:

| View | App table |
| --- | --- |
| `arc.vEmailGrid`, `arc.vContactGrid`, `arc.v<Table>Grid` | Archived Emails, Archived Contacts, each table you add |
| `arc.vEmailPart`, `arc.vContactPart`, `arc.v<Table>Part` | Their part tables |
| `arc.vEmailParty` | An archived email's recipients |
| `arc.vArchivedFile` | The files listed on an archived record, with a download or SharePoint link |
| `arc.vRunGrid`, `arc.vRunErrorGrid`, `arc.vRunRecordGrid` | Archive runs, their failed records and a dry run's records |
| `arc.vDeletionRegister` | The delete and restore register |

The record views show only records whose state is Archived, Restoring or Restored.

## Who can do what

| Database role | Member | Can |
| --- | --- | --- |
| `arc_app` | The archive service's identity | Add and read archive rows. Can't update archived content. Can't delete anything |
| `arc_view` | The archive connection account | Read the views above |
| Entra administrator | Your SQL administrator group | Everything. Used for support only |

Database updates come only with a release, as reviewed scripts, and never remove archived data. The one exception is **Prepare SQL table**: it runs a reviewed procedure that only adds tables, views and columns, and records each change in `arc.SchemaChange`.
