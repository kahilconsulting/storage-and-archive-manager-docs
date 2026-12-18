---
title: Safe deletes
description: The six checks every email passes before Storage and Archive Manager removes it from Dataverse, plus holds and the deletion register.
---

# Safe deletes

<p class="lead">Storage and Archive Manager removes an email from Dataverse only when six checks all say yes. If any one says no, the email stays where it is, and its archived copy stays too.</p>

Deletes are off when Storage and Archive Manager is installed. In this release it deletes **emails only**, together with their recipients, attachments and notes. Records of other tables can be archived and viewed, but they stay in Dataverse.

## The six checks

<ol class="kc-checks" markdown>
<li markdown>**The rule allows it.** Each archive rule has its own "Delete from Dataverse" option. A rule without it only archives.</li>
<li markdown>**A System Administrator turned deletes on in the app.** The switch counts only when a System Administrator last changed it. The service reads it again at least every 30 seconds while it deletes, so turning it off stops deletes within 30 seconds.</li>
<li markdown>**Your IT team turned deletes on in Azure.** A second switch, on the service in your Azure subscription, must also be on. Without it, nothing is deleted, whatever the app says. Admins can see its state in the app's settings, but they can't change it there.</li>
<li markdown>**A test run passed since the rule last changed.** The rule's latest test run must have succeeded after the rule, or the view it uses, last changed. Change the rule and deletes wait for a new test run.</li>
<li markdown>**SharePoint files are safe.** If AttachmentExtractor is set to delete a SharePoint file when its email is deleted, nothing is deleted. If the service can't tell, nothing is deleted either.</li>
<li markdown>**Each email is checked again just before it goes.** It must be unchanged since it was archived, not a draft or waiting to be sent, and not needed by other live records. The service reads the live email in full and compares it with the copy it reads back from the archive: every column, every recipient, every attachment and every note. Any difference and the email stays.</li>
</ol>

Checks 1 to 5 are made when a run starts. Check 6 is made for every email, right before it is deleted.

## Holds

Admins and Records Admins can put a contact, or any other record, on hold in the app. An email that is held, or whose regarding record or any recipient is held, is archived but never deleted. A test run lists the held emails it found.

If the service can't read the holds, or a hold points to a record that no longer exists, nothing in that batch is deleted.

Holds are released, never deleted, so you can always see what was held and when.

## Emails that are archived but kept

Some emails are archived, but not deleted, so that nothing is lost:

- emails on hold;
- emails with a column the archive can't store exactly as Dataverse holds it;
- emails that changed after they were archived;
- emails whose archived copy doesn't match the live email.

A test run lists these exceptions, with the reason, so you can see them before anything is deleted.

## The deletion register

Every deleted email and every restored record gets one line in the deletion register: the record's ID, the date, the rule and run, and the fingerprint of its archived copy. It holds no names or email addresses.

The register is append-only: the database itself refuses any change to a line or its removal. Admins read it in the app (Administration > Deletion register).

## Bringing an email back

Archived emails stay in the archive after they are deleted from Dataverse. A Restorer or Admin can bring one back from its form. It returns with its recipients, attachments and notes, and it is never sent.

If the archive itself could not return an email, Kahil Consulting can restore it from the second copy in your Azure storage.

!!! tip "Our recommended order"
    Archive first and let your staff use the archive for a while. Then run a test run of the deleting rule, check its exceptions, and turn both delete switches on for a first small batch.
