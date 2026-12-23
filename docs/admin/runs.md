---
title: Runs and their results
description: Dry runs, test runs and archive runs, what each count means, and the reason codes for skipped, kept and failed records.
---

# Runs and their results

<p class="lead">Each time a policy works, it makes a run that records what it selected, archived, deleted, skipped and failed, and why.</p>

## Three kinds of run

| Run | Archives | Deletes | Use it to |
| --- | --- | --- | --- |
| **Dry run** | No | No | See what a policy would do. A deleting policy needs one after each change |
| **Test run** | The first few records | Never | Check the archived records in the app before a full run |
| **Archive run** | Up to Max records per run | Emails, when deletes are on | Do the work. Scheduled runs and Run now are archive runs |

Only one run of a policy goes at a time. See runs on the policy's **Runs** tab, or under **Administration > Archive runs**. Refresh to update the counts.

## A run's counts

| Field | Meaning |
| --- | --- |
| Status | **Running**, **Succeeded**, **CompletedWithErrors** (some records failed) or **Failed** (the run stopped) |
| Selected | Records the view returned |
| Archived | Records copied to the archive |
| Deleted | Records removed from Dataverse |
| Not deleted | Archived records kept in Dataverse, with reasons |
| Skipped | Records not archived, with reasons |
| Failed | Records that hit an error; see **Failed records** |
| Delete blocked by | Why the whole run deleted nothing, if a safeguard stopped it |
| Error summary | Why the run failed |

Reasons show as codes with a count, such as `"DraftOrSending":4`.

## Why a record was skipped

| Code | Meaning |
| --- | --- |
| AlreadyArchived | Already in the archive. A record is never archived twice |
| RecentlyRestored | Restored recently. Archived again after the restored-records period (Settings) |
| TooLarge | A file is larger than Largest file archived (Settings). It stays in Dataverse |
| NoLongerExists | Deleted from Dataverse before the run read it |
| InProgressElsewhere | Another run is archiving it |
| DraftOrSending, NotCompletedOrCanceled | An email not yet sent or completed. Archived once it is |
| MissingState, ArchiveStateConflict | Its state couldn't be read, or it is being restored. Run again later |

## Why an archived record was not deleted

It is archived and stays in Dataverse. Nothing is lost.

| Code | Meaning |
| --- | --- |
| OnHold | It, its regarding record or a recipient is on hold. See [Holds](holds.md) |
| HoldsUnavailable | The holds couldn't be read, so nothing in that batch was deleted. Check for a hold that points to no record |
| ChangedSinceArchive | Changed after it was archived. A later run archives the new version |
| CopyDiffers | The live record didn't match its archived copy. Contact support |
| ColumnsNotCopied | A column the archive can't store exactly. Contact support if many show this |
| HasLiveDependants | Other live records depend on it |
| DeletesDisabledInApp, DeletesDisabled | A delete switch was turned off during the run |
| EmailsOnly | Only emails are deleted in this release |

## When a whole run deletes nothing

**Delete blocked by** names the safeguard. The run still archived.

| Code | Meaning |
| --- | --- |
| AppSwitch | Delete enabled in App is off, or wasn't set by a System Administrator |
| AzureSwitch | Delete enabled in Azure is off |
| NoDryRunSinceChange | No successful dry run since the policy or its view changed |
| CascadeDelete | AttachmentExtractor would delete SharePoint files with their email, or the service couldn't tell |

## A dry run's records

A dry run lists up to 5,000 records to look at on its **Records** tab: those it would skip, and those it would archive but not delete, with the reason. Records it would simply archive are only counted.

A dry run reads only the columns the policy needs, so it is fast. It doesn't measure size or find files that are too large. The archive run checks every record in full.

## Failed records

A failed record stays in Dataverse as it was, and the next run tries it again. You can select **Run now** at once. Most failures pass, such as Dataverse slowing the service down. If the same record keeps failing, see [Failed records and stuck runs](../operations/failures.md).
