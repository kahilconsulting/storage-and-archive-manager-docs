---
title: Open an archived record
description: What an archived record shows, for any table, and the extra parts of an archived email.
---

# Open an archived record

<p class="lead">An archived record opens read-only, with its main columns, its archive details and every column it had.</p>

## Every archived record

| Part | Shows |
| --- | --- |
| **Summary** | The record's main columns |
| **Archive** | See below |
| **All fields** | Every column the record had in Dataverse. Type in the filter box to find a column by name or value |

The **Archive** section:

| Field | Meaning |
| --- | --- |
| Policy | The policy that archived it |
| Archived on | When it was copied to the archive |
| Archive state | **Archived**, or **Restored** if it was brought back |
| Restored on | When it was brought back |
| Deleted from Dataverse on | When it was removed from Dataverse (emails only, in this release) |

Nothing can be edited, saved or deleted. To work on a record again, [bring it back](restore.md).

## Emails

An archived email also has:

- **From, To, Regarding, Direction, Status:** as when it was archived.
- **Parties:** every sender and recipient (To, Cc, Bcc) with their address. A recipient whose record no longer exists still shows the address used.
- **Message:** the email as it was sent. It is cleaned first, so nothing in it can run. Pictures from other websites load only when you select **Show**, so the sender can't tell it was opened.
- **Attachments:** each file with its size. **Download** saves it. A file AttachmentExtractor moved to SharePoint opens from SharePoint instead, with your SharePoint access.

## If something doesn't show

| You see | What to do |
| --- | --- |
| No body | Nothing: the email had no message |
| This archived content could not be read completely | Refresh the page. If it keeps happening, tell your administrator which record |
| An empty list or an error | You may not have a role for this table, or the archive can't be reached. Tell your administrator |
