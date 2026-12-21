---
title: Runs and their results
description: Dry runs, test runs and archive runs, what each count means, why records are skipped or not deleted, and failed records.
---

# Runs and their results

<p class="lead">Every time a policy works, it makes a run. A run records what it selected, archived, deleted, skipped and failed, and why.</p>

## Three kinds of run

| Run | Archives | Deletes | Use it to |
| --- | --- | --- | --- |
| **Dry run** | No | No | See what a policy would do. A policy that deletes needs a successful dry run after each change |
| **Test run** | The first records only (Test run size) | Never | Check a new policy's archived records in the app before a full run |
| **Archive run** | Yes, up to Max records per run | Emails, when deletes are on | Do the work. Scheduled runs and **Run now** are archive runs |

Start a dry run, test run or archive run with the buttons on the policy. A scheduled policy starts its own archive runs. Only one run of a policy goes at a time.

## Where to see runs

- On the policy, the **Runs** tab: the last dry run and run with their status, and every run of the policy.
- **Administration > Archive runs**: every run of every policy.

Open a run to see its details. The service updates the counts as the run goes: refresh the page to see them.

## A run's details

| Field | Meaning |
| --- | --- |
| Type | Archive, Dry run or Test run |
| Trigger | Schedule, or Manual (a button) |
| Requested by | Who selected the button, for a manual run |
| Status | **Running**, **Succeeded**, **CompletedWithErrors** (some records failed), or **Failed** (the run stopped) |
| Selected | Records the policy's view returned |
| Eligible | Records that could be archived |
| Archived | Records copied to the archive by this run |
| Deleted | Emails removed from Dataverse by this run |
| Not deleted | Archived emails kept in Dataverse, with the reasons in **Not deleted by reason** |
| Skipped | Records not archived, with the reasons in **Skips by reason** |
| Failed | Records that hit an error; see the **Failed records** tab |
| Archived (MB) | Size of what was archived (archive runs only) |
| Delete blocked by | Why the run deleted nothing at all, if a safeguard stopped it |
| Error summary | Why the run failed, if it did |

The reasons show as short codes with a count, for example `"DraftOrSending":4`.

## Why a record was skipped

| Code | Meaning | What to do |
| --- | --- | --- |
| AlreadyArchived | It is already in the archive | Nothing. A run never archives a record twice |
| DraftOrSending | A draft email, or one waiting to be sent | Nothing. It is archived once it is sent |
| NotCompletedOrCanceled | An email still open | Nothing. It is archived once completed |
| RecentlyRestored | It was restored recently | Nothing. It is archived again after the restored-records period (Settings) |
| TooLarge | A file is larger than Largest file archived (Settings) | It stays in Dataverse. Raise the setting if it should be archived |
| NoLongerExists | It was deleted from Dataverse before the run read it | Nothing |
| InProgressElsewhere | Another run is archiving it right now | Nothing. The next run picks it up if needed |
| MissingState, ArchiveStateConflict | The record's state couldn't be read, or it is being restored | Run again later. If it repeats, contact support |

## Why an archived email was not deleted

The email is archived and stays in Dataverse. Nothing is lost.

| Code | Meaning | What to do |
| --- | --- | --- |
| OnHold | The email, its regarding record or a recipient is on hold | Nothing while the hold is active. See [Holds](holds.md) |
| HoldsUnavailable | The service couldn't read the holds, so it deleted nothing in that batch | Run again. If it repeats, check the holds list for a hold that points to no record |
| ChangedSinceArchive | The email changed after it was archived | Nothing. A later run archives the new version |
| CopyDiffers | The live email didn't match its archived copy when compared | Contact support with the run and the email. The service logs what differed |
| ColumnsNotCopied | The email has a column the archive can't store exactly | It stays in Dataverse. Contact support if many emails show this |
| HasLiveDependants | Other live records depend on the email | Nothing |
| DeletesDisabledInApp | Delete enabled in App was turned off during the run | Nothing, if that was intended |
| DeletesDisabled | Delete enabled in Azure is off | Nothing, if that was intended |
| EmailsOnly | Not an email: only emails are deleted in this release | Nothing |
| DraftOrSending, NotCompletedOrCanceled | The email's status changed after it was archived | Nothing. A later run deletes it once it is completed |

## When a whole run deletes nothing

**Delete blocked by** names the safeguard that stopped every delete in the run. The run still archived.

| Code | Meaning |
| --- | --- |
| AppSwitch | Delete enabled in App is off, or was set by someone who isn't a System Administrator |
| AzureSwitch | Delete enabled in Azure is off |
| NoDryRunSinceChange | No dry run has succeeded since the policy or its view last changed. Run a dry run, check it, then run again |
| CascadeDelete | AttachmentExtractor is set to delete SharePoint files with their email, or the service couldn't tell |

See [Safe deletes](../safe-deletes.md) and [Turning deletes on](deletes.md).

## A dry run's records

A dry run lists the records you should look at on its **Records** tab, up to 5,000:

- records it would skip, with the reason (view **Records the run skipped**);
- records it would archive but not delete, with the reason, such as emails on hold.

Records it would simply archive are counted, not listed. Select a record's live email or contact to open it.

A dry run reads only the columns its rules need, so it is fast. It doesn't measure size or find files that are too large: the archive run checks every record in full.

## Failed records

A record that fails stays in Dataverse as it was. The run's **Failed records** tab lists each one with the step where it failed and the message.

- The next run tries it again. A failed record is released straight away, so you can select **Run now** at once.
- Most failures are passing: Dataverse slowing the service down, or a short network fault. They succeed on the next run.
- If the same record fails again and again, contact support with the run and the record.

A run with failed records ends **CompletedWithErrors**. A run that fails as a whole, for example because its view was deleted, ends **Failed**: fix the cause, then run again, after a new dry run if the selection changed.
