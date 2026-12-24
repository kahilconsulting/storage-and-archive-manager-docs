---
title: Safe deletes
description: The six safeguards a record passes before Storage and Archive Manager removes it from Dataverse.
---

# Safe deletes

<p class="lead">A record leaves Dataverse only when six safeguards all say yes. If any says no, it stays, and its archived copy stays too.</p>

In this release only **emails** are removed, with their recipients, attachments and notes. Other records are archived and stay in Dataverse. Deletes are off after installation.

## The six safeguards

<ol class="kc-checks" markdown>
<li markdown>**The policy allows it.** Its **Delete from Dataverse** option is on.</li>
<li markdown>**Deletes are on in the app.** A System Administrator set **Delete enabled in App** to true. A change by anyone else doesn't count. Turning it off stops deletes within 30 seconds.</li>
<li markdown>**Deletes are on in Azure.** Your IT team turned on the second switch, on the Azure service. The app shows it but can't change it.</li>
<li markdown>**A dry run passed since the policy last changed.** Change the policy or its view, and deletes wait for a new successful dry run.</li>
<li markdown>**SharePoint files are safe.** If AttachmentExtractor would delete SharePoint files with their email, or the service can't tell, nothing is deleted.</li>
<li markdown>**Each record is checked just before it goes.** It must be unchanged since it was archived, not on hold and not needed by other live records. It must also match its archived copy exactly: every column, recipient, attachment and note.</li>
</ol>

Safeguards 1 to 5 are checked when a run starts. Safeguard 6 is checked for every record.

## Archived but kept

These records are archived but stay in Dataverse, so nothing is lost:

- records on hold (see [Holds](admin/holds.md));
- records that changed after they were archived;
- records whose archived copy doesn't match;
- records with a column the archive can't store exactly.

A dry run lists them, with the reason, before anything is deleted.

## After a delete

- The record stays in the archive and can be [restored](user/restore.md).
- Each delete gets a line in the [delete and restore register](admin/register.md).
- Emails can also have the [second copy](technical/second-copy.md), once an Admin turns it on. Deletes don't wait for it.

!!! tip "Our recommended order"
    Archive first and let staff use the archive for a while. Then dry-run the deleting policy, check its exceptions, and turn deletes on for a small first batch. See [Turning deletes on](admin/deletes.md).
