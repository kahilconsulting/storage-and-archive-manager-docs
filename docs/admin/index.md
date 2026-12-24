---
title: Administrator guide
description: "For the people who run archiving in the app: roles, policies, runs, deletes, holds, restores and settings."
---

# Administrator guide

<p class="lead">Administrators decide what is archived and when, check each run, and look after holds, restores and settings. Everything is done in the app.</p>

## Roles

| Role | For | Can |
| --- | --- | --- |
| Storage Extractor - Reader | Staff who read the archive | Find, open and download archived records |
| Storage Extractor - Restorer | Staff who bring records back | Reader, plus restore records and see their own restore requests |
| Storage Extractor - Records Admin | Records or legal staff | Reader, plus create and release holds |
| Storage Extractor - Admin | The people who run archiving | Reader, plus policies, runs, settings, holds, all restore requests and the register |

A person can hold several roles. Access is per table: a role that opens an archived table sees all its records.

A Dataverse **System Administrator** is also needed to:

- turn deletes on in the app (**Delete enabled in App**);
- let the service archive and restore a new table (**Allow this table**);
- allow test records in a test environment (**Test records allowed**);
- delete a hold or a policy. Normally they are released or turned off instead.

**Archive Service** and **Storage Extractor Second Copy** are the product's own service roles. Never give them to people.

**To give a role:** Power Platform admin center > **Environments** > your environment > **Users** > the person > **Manage security roles**.

## The Administration area

Switch to **Administration** at the bottom of the app's menu:

| Page | For |
| --- | --- |
| Archive policies | What is archived, and when |
| Archive runs | Every run, with its counts and problems |
| Delete and restore register | Every record removed from Dataverse and every record restored |
| Settings | The service's settings, the delete switches and test records |
| Holds | Records that must stay in Dataverse |
| Restore requests | Every restore and its result |

## In this guide

- [Archive policies](policies.md)
- [Runs and their results](runs.md)
- [Turning deletes on](deletes.md)
- [Holds](holds.md)
- [Restores](restores.md)
- [Settings](settings.md)
- [The delete and restore register](register.md)
- [Archiving another table](add-a-table.md)
- [Choosing what the second copy holds](second-copy.md)
- [Test records](test-records.md)
