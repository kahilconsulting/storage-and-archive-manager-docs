---
title: Find archived records
description: Lists, views, search and filters for archived emails, contacts and other tables.
---

# Find archived records

<p class="lead">Each archived table is a list, like any other list in the app: you can switch views, search, sort and filter.</p>

## Open a list

Select a table under **Archived tables**, for example **Archived Emails**. The list shows the records that have been archived, newest first.

An archived record is in the list whether or not it is still in Dataverse. Emails that were removed from Dataverse after archiving are still here.

## Views

Select the view name at the top of the list to switch. Archived Emails has:

| View | Shows |
| --- | --- |
| Recent archived emails | The emails archived most recently |
| Archived emails from this month | Emails archived this calendar month |
| Archived emails from last month | Emails archived last calendar month |
| Archived emails with attachments | Only emails that had attachments |
| All Archived Emails | Every archived email |

Other archived tables have at least an **All** view.

## Search, sort and filter

- **Search**: type in the search box above the list to search the table's main columns, such as an email's subject.
- **Sort**: select a column heading, then sort A to Z or Z to A (or oldest and newest for dates).
- **Filter**: select a column heading, then **Filter by**, for example emails sent between two dates, or from one address.

!!! tip "Search the words you would see in the list"
    Search and filters work on the columns of the list, such as subject, sender and dates. Searching inside the text of archived emails isn't available yet.

## Open a record

Select a record to open it. An archived email opens on its **Summary**; see [Read an archived email](read-an-email.md). Other archived records show their main columns, an **Archive** section and an **All fields** tab with every column the record had.

The **Archive** section says:

| Field | Meaning |
| --- | --- |
| Policy | The archive rule that archived it |
| Archived on | When it was copied to the archive |
| Archive state | **Archived**, or **Restored** if it has been brought back |
| Restored on | When it was brought back, if it was |
| Deleted from Dataverse on | When it was removed from Dataverse, if it was. Emails only |

## Contacts

**Archived Contacts** lists contacts that were archived. The live contact usually still exists under **Live records > Contacts**: in this release, contacts are archived but not removed from Dataverse.

To see every archived email of a contact, open the live contact instead; see [A contact's emails and the Email Report](email-report.md).
