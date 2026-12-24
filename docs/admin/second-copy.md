---
title: Choosing what the second copy holds
description: Choose the tables Azure Data Factory copies to your Azure storage each night, how old records must be, and the hours it may run.
---

# Choosing what the second copy holds

<p class="lead">The second copy is an independent copy of your records in your Azure storage. You choose its tables in the app, one row per table, and it runs each night.</p>

For how it works and what the files look like, see [The second copy](../technical/second-copy.md).

## Set the hours

In **Administration > Settings**, set **Second copy window start** and **Second copy window end**, for example `20:00` and `06:00`. They follow the **Time zone** setting. The same time twice allows copying all day.

The second copy checks the time once an hour, so it can start up to an hour after the window opens. Leave at least an hour between start and end.

When the window ends, the work in progress finishes, which can take up to an hour. The rest continues the next night.

## Turn on the copy of emails

The installation makes the **Email** row, turned off. **Installation check** says so until you turn it on.

1. Open **Administration > Second copy > Email**.
2. Set **Copy records older than (months)**. `0` copies every email, including today's.
3. Optionally set **Created on or after**, to leave out older emails. It is locked after the first run.
4. Set **Enabled** to Yes and save.

!!! warning "If a policy deletes emails"
    Deletes don't wait for the second copy. Set an age younger than the policy's: 23 months or less for a policy at 24. Leave **Created on or after** empty, or earlier than anything the policy selects. Let the first copy finish before the first delete.

## Add another table

1. **Administration > Second copy > New.** Choose the table, set the age, and save.
2. For a table other than email and contact, a **System Administrator** selects **Allow this table**. It lets the second copy read that table, nothing more.
3. Set **Enabled** to Yes and save.

To stop copying a table, set **Enabled** to No or deactivate the row. Files already copied stay.

## Check its progress

| Last result | Meaning |
| --- | --- |
| **OK** | Everything due is copied |
| **OK: stopped at the window's end** | A large copy, part done. It continues the next night |
| **Failed: The second copy can't read this table** | A System Administrator selects **Allow this table** on the row |
| **Failed**, with another message | Other tables were still copied. It tries again within an hour, inside the window. If it keeps failing, contact support |
| **Unknown time zone** | Correct **Time zone** in Settings. Nothing is copied until then |

A failure also sends an alert email.
