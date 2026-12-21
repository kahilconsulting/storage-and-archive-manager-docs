---
title: Settings
description: Each setting under Administration > Settings, what it does, and who can change it.
---

# Settings

<p class="lead">The service's settings are rows under Administration > Settings. Admins change most of them; some only show what the service reports.</p>

Open a row to see its value and a full description. The service uses a change within 5 minutes.

## Settings you change

| Setting | Default | Meaning |
| --- | --- | --- |
| Delete enabled in App | false | One of the two delete switches. Type `true` or `false`. Only a System Administrator can change it, and it counts as true only when a System Administrator made the change. See [Turning deletes on](deletes.md) |
| Time zone | Australia/Brisbane | Your organisation's time zone, such as `Australia/Sydney` or `Pacific/Auckland`. Policies start at their Start time in this time zone, daylight saving included |
| Restored records kept out of archiving (days) | 30 | A restored record isn't archived again for this many days (1 to 3650) |
| Largest file archived (MB) | 128 | A record with an attachment or note file larger than this (1 to 128) stays in Dataverse and is skipped |
| Batch size | 200 | Advanced: how many records each step of a run handles (1 to 1000). Smaller is gentler on Dataverse |
| Parallelism | 4 | Advanced: how many records a step archives at the same time (1 to 16). Raise it only if runs are slow and Dataverse isn't slowing the service down |

The form refuses a value out of range, with the range to use.

## Settings the service reports

These rows are read-only. The service writes them when it starts and at least every 15 minutes. **Last reported on** shows when; if it is more than 30 minutes old, the service may be stopped.

| Setting | Shows | Who changes it |
| --- | --- | --- |
| Delete enabled in Azure | The second delete switch, held by IT on the Azure service | Your IT team, in the Azure portal |
| AttachmentExtractor cascade delete | **off**, **on**, **not installed** or **unknown**. While it is on or unknown, nothing is deleted | In AttachmentExtractor's own settings |
| Alert email address | Where alerts are sent | Your IT team, by updating the installation |
| Installation check | **OK**, or the first problem found | See below |

If someone edits one of these rows, the service puts the real value back.

## The installation check

The service checks its own installation when it starts and every 15 minutes:

- it can reach the archive database, which is up to date;
- the app's archived tables read this installation's archive;
- it has all the permissions it needs in Dataverse;
- the second copy's service user exists;
- the archive connection is set up;
- where AttachmentExtractor is installed, it can read its settings.

The row shows **OK**, or the first problem in plain words. **Reported from** lists every problem found.

### Connect the app to this archive

After installation, the row may say that the app's archived tables don't read this installation's archive yet. Then the person who set up the archive connection (its owner) opens the **Installation check** row and selects **Connect the app to this archive**, once. Dataverse lets nobody else change the connection: anyone else is told who the owner is.
