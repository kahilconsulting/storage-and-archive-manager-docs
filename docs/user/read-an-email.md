---
title: Read an archived email
description: The Summary, Message and All fields tabs of an archived email, its attachments and its recipients.
---

# Read an archived email

<p class="lead">An archived email opens like a normal email, read-only: who sent it to whom, the message as it was sent, its attachments and every column it had.</p>

The top of the page shows the subject, when the email was sent and when it was archived.

## Summary

- **From, To, Regarding**: the sender, the recipients and the record the email was about, such as a contact.
- **Attachments**: how many files the email had.
- **Direction** and **Status**: incoming or outgoing, and its status when it was archived, such as Received or Sent.
- **Parties**: every sender and recipient (To, Cc, Bcc) with their email address. A recipient whose record no longer exists in Dataverse still shows with the address the email was sent to.
- **Archive**: the archive rule, when it was archived, and whether it has been restored or removed from Dataverse.

## Message

The **Message** tab shows the email as it was sent.

- Messages are cleaned before they are shown, so nothing in an email can run in your browser.
- Pictures stored on other websites don't load until you select **Show**. This stops the sender from learning that the email was opened.

### Attachments

Under the message, each file is listed with its size.

- **Download** saves the file as it was attached.
- If a tool such as AttachmentExtractor had moved the file to SharePoint, the archive keeps its SharePoint link instead: select it to open the file from SharePoint. You need access to that SharePoint site, as you did before.

## All fields

The **All fields** tab lists every column the email had in Dataverse, with its value. Type in the filter box to find a column by its name or value.

## If something doesn't show

| You see | What it means |
| --- | --- |
| No body | The email had no message text |
| This archived content could not be read completely. Try again, or contact support. | The app couldn't read the whole message from the archive this time. Refresh the page. If it keeps happening, tell your administrator, with the email's subject and date |
| The list is empty or shows an error | You may not have a role for this table, or the archive is out of reach. Tell your administrator |

!!! note "Nothing can be changed"
    Fields can't be edited, and nothing can be saved or deleted on an archived email. To work on it again, [bring it back](restore.md).
