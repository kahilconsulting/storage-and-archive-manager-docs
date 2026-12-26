---
title: Settings
description: Each setting under Administration > Settings, what it does, and who can change it.
---

# Settings

<p class="lead">The service's settings are rows under Administration > Settings. Admins change most of them. Some only show what the service reports.</p>

The service uses a change within 5 minutes. Open a row for its full description.

## Settings you change

| Setting | Default | Meaning |
| --- | --- | --- |
| Delete enabled in App | false | One of the two delete switches. Counts only when a System Administrator set it. See [Turning deletes on](deletes.md) |
| Time zone | Australia/Brisbane | Policies start at their Start time in this zone, daylight saving included |
| Restored records kept out of archiving (days) | 30 | A restored record isn't archived again for this long (1 to 3650) |
| Largest file archived (MB) | 128 | A record with a larger file is skipped and stays in Dataverse (1 to 128) |
| Batch size | 200 | Advanced: records per step of a run (1 to 1000). Smaller is gentler on Dataverse |
| Parallelism | 4 | Advanced: records archived at the same time (1 to 16) |
| Second copy window start | 20:00 | When the [second copy](second-copy.md) may start each night, in the Time zone setting |
| Second copy window end | 06:00 | When it starts no new work. Work in progress finishes, which can take up to an hour |
| Test records allowed | false | Test environments only: shows **Create test records** on policies. Counts only when a System Administrator set it. See [Test records](test-records.md) |

## Settings the service reports

Read-only. The service writes them at least every 15 minutes, and puts the real value back if anyone edits them. If **Last reported on** is more than 30 minutes old, the service may be stopped. **Installation check** is the exception: it keeps the time of its last check.

| Setting | Shows | Changed by |
| --- | --- | --- |
| Delete enabled in Azure | The second delete switch | IT, in the Azure portal |
| AttachmentExtractor cascade delete | **off**, **on**, **not installed** or **unknown**. On or unknown blocks deletes | AttachmentExtractor's own settings |
| Alert email address | Where alerts go | IT, by updating the installation |
| Installation check | **OK**, or the first problem found | See below |

## Installation check

After an installation or an update, the service checks every 15 minutes until this shows **OK**, then stops, so that a `test` database can sleep. It checks that it can reach an up-to-date archive database, that the app reads this installation's archive, that it has the permissions it needs, and that the second copy's service user and the archive connection are set up. It also says when the second copy of emails is turned off. **Reported from** lists every problem found.

**Check now:** an Admin opens the **Installation check** row and selects this button to check again at any time. The result shows within a minute or two, longer if the database was asleep.

**Connect the app to this archive:** if the check says the app's archived tables don't read this installation's archive, the archive connection's owner opens the **Installation check** row and selects this button, once. Dataverse lets only the owner change the connection; anyone else is told who the owner is.
