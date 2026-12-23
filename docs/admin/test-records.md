---
title: Test records
description: In a test environment, make made-up records that a policy selects, to try it from dry run to delete and restore without real data.
---

# Test records

<p class="lead">A new test environment usually has no records a policy would select. Create test records makes them, from the policy's own view, so you can try the policy from start to finish.</p>

!!! warning "Test environments only"
    Test records are for test and UAT environments. Leave **Test records allowed** set to false in production.

## Turn them on

A **System Administrator** opens **Administration > Settings > Test records allowed**, types `true` in **Value** and saves. The service honours it only when a System Administrator made the last change.

## Make them

1. Open a policy that shows **Valid**. For a table other than email and contact, a System Administrator selects **Allow this table** first; see [Archiving another table](add-a-table.md).
2. Set **Test records to create**: 1 to 100, empty means 10. Save.
3. Select **Create test records** and confirm.
4. Within a minute or two, refresh. **Last request** on the Runs tab says how many were made and how many the policy selects, for example: "Created 10 test records (batch TR-202612231405); all 10 match this policy."

Nothing is made if the view has a condition a new record can't meet, such as **Modified On** in the last month. Last request names the condition.

## What they look like

- **Names.** Each record's name, or an email's subject, is `Test record TR-<batch> #<number>`. Search for `Test record TR-` to find them all.
- **Values.** Every value is made up to meet the view's conditions. No real data is copied. A condition on **Created On** gives records created in the past.
- **Emails** are Sent or Received (or Canceled if the view asks for it), never drafts. They come from the service's user and go to an address at example.com, which can never receive mail. Nothing is ever sent. About half have one text attachment, of a random size up to 3 MB.
- **A test contact** named `Test record TR-<batch>` is made when the view or the table needs a contact.
- They are made by the archive service, without running your environment's plug-ins and flows.

## Try the policy with them

Run a **Dry run**, then a **Test run** or **Run now**, as with real records. On an email policy that deletes, the test emails go through the same safeguards as real ones, and can be restored afterwards.

## Remove them

- Test emails are removed the usual way: an archive run with deletes on archives them and removes them from Dataverse.
- The service deletes nothing else. Test records of other tables, test contacts and test emails that weren't archived stay in Dataverse. Remove them with a bulk delete on `Test record TR-`.
- Their archived copies stay in the archive, like any archived record.
