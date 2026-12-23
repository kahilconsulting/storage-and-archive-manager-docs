---
title: Holds
description: Keep records in Dataverse for a legal matter or an information access application.
---

# Holds

<p class="lead">A hold keeps records in Dataverse. Held records are still archived, but never removed while the hold is active.</p>

Holds are under **Administration > Holds**. Admins and Records Admins create and release them.

## What a hold covers

A hold names a contact, or any record by its table and ID. In this release only emails are removed, so a hold protects emails. An email is held when any of these is on hold:

- the email itself;
- the record it is regarding, such as a contact or a case;
- any of its senders or recipients.

A held contact can't be deleted from Dataverse either.

## Create a hold

1. Select **New**. Enter a **Name** for the matter and a **Reason** (Legal matter, Information access application or Other). Add a **Note**, such as a file reference, with no more personal detail than needed.
2. Choose the **Held contact**, or enter the **Held table** (such as `account`) and **Held record ID**.
3. **Save.** The hold applies from the next batch of the next run.

## Release a hold

Open the hold and select **Deactivate**. It moves to **Inactive Holds** as **Released**, with who released it and when. Holds are never deleted, except by a System Administrator, so you can always see what was held.

## Holds and deletes

- A dry run of a deleting policy lists held emails (**OnHold**).
- If the holds can't be read, or an active hold points to a record that no longer exists, nothing in that batch is deleted (**HoldsUnavailable**). Fix or release that hold.
