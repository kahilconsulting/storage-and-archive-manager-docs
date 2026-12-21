---
title: Administrator guide
description: "For the people who run archiving in the app: roles, archive policies, runs, deletes, holds, restores and settings."
---

# Administrator guide

<p class="lead">Administrators decide what is archived and when, check what each run did, and look after holds, restores and settings. Everything is done in the app.</p>

## Roles

Give each person the role for what they do. A person can hold several.

| Role in Dataverse | For | Can |
| --- | --- | --- |
| Storage Extractor - Reader | Staff who read the archive | Find, open and download archived records |
| Storage Extractor - Restorer | Staff who bring records back | Reader, plus restore archived records and see their own restore requests |
| Storage Extractor - Records Admin | Records or legal staff | Reader, plus create and release holds |
| Storage Extractor - Admin | The people who run archiving | Reader, plus archive policies, runs, settings, holds, every restore request and the deletion register |

Some tasks need a Dataverse **System Administrator** as well:

- turning deletes on in the app (Delete enabled in App);
- allowing the service to archive a table other than email and contact (Allow archiving), or to restore a table other than email (Allow restore);
- deleting a hold or a policy (normally they are released or turned off instead).

Two more roles belong to the product's own services: **Archive Service** and **Storage Extractor Second Copy**. Never give them to people.

### Give someone a role

1. In the Power Platform admin center, open **Environments**, your environment, then **Users** (under Access).
2. Select the person, then **Manage security roles**.
3. Tick the role and save. It takes effect the next time they open the app.

Access is per table: a role that opens an archived table sees all of its records.

## The Administration area

Switch to **Administration** at the bottom of the app's menu:

| Group | Page | What it is for |
| --- | --- | --- |
| Archiving | Archive policies | The rules that decide what is archived and when |
| | Archive runs | Every run, with its counts and problems |
| | Deletion register | Every email deleted and every record restored |
| | Settings | The service's settings and the delete switches |
| Holds | Holds | People and records whose emails must stay in Dataverse |
| Restores | Restore requests | Every restore and its result |

## In this guide

- [Archive policies](policies.md)
- [Runs and their results](runs.md)
- [Turning deletes on](deletes.md)
- [Holds](holds.md)
- [Restores](restores.md)
- [Settings](settings.md)
- [The deletion register](deletion-register.md)
- [Archiving other tables](other-tables.md)
