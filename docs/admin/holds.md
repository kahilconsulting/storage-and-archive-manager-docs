---
title: Holds
description: Keep a person's or a record's emails in Dataverse for a legal matter or an information access application.
---

# Holds

<p class="lead">A hold keeps emails in Dataverse. Held emails are still archived, so they can be read in the archive too, but they are never deleted while the hold is active.</p>

Holds are under **Administration > Holds**. Admins and Records Admins create and release them.

## What a hold covers

An email is held, and never deleted, when any of these is on hold:

- the email itself;
- the record it is regarding, such as a contact or a case;
- any of its senders or recipients.

A held contact can't be deleted from Dataverse either.

## Create a hold

1. Select **New**.
2. **Name**: the matter, for example *Smith v Jones* or *Access application 2026-14*.
3. **Reason**: Legal matter, Information access application, or Other.
4. **Note**: details such as a file reference. Don't add personal details beyond what the matter needs.
5. Under **Held record**, either:
    - choose the person in **Held contact**; or
    - for any other record, type its table's name in **Held table** (for example `email` or `account`) and its ID in **Held record ID**.
6. **Save**. The hold applies from the next batch of the next run.

## Release a hold

When the matter is closed, open the hold and select **Deactivate**. It moves to **Inactive Holds** with its status **Released**. Who released it, and when, stays on the record.

Holds are released, never deleted, so you can always see what was held and when. Only a System Administrator can delete one.

## Checking holds before deletes

- A dry run of a deleting policy counts and lists the held emails it found (**OnHold**).
- If the service can't read the holds, or an active hold points to a record that no longer exists, it deletes nothing in that batch (**HoldsUnavailable**). Fix or release the hold.
