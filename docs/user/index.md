---
title: User guide
description: How staff find, read and bring back archived emails and records in the app.
---

# User guide

<p class="lead">Archived emails and records stay in the app you already use, read-only. This guide shows how to find them, read them and ask for one back.</p>

## Before you start

You need one of the product's security roles in your Dataverse environment. Your administrator gives them:

| Role | You can |
| --- | --- |
| Reader | Find, open and download archived records |
| Restorer | Everything a Reader can, and bring an archived record back to Dataverse |

The app is called **Storage and Archive Manager**. Its roles keep the product's technical name: **Storage Extractor - Reader**, **Storage Extractor - Restorer** and so on. Before release 0.9.2 the app itself was called Storage Extractor.

## Open the app

1. Go to your organisation's Power Apps or Dynamics 365 home page and open the app **Storage and Archive Manager**.
2. The menu on the left has three groups:
    - **Archived tables**: Archived Contacts, Archived Emails, and any other tables your organisation archives.
    - **Live records**: Contacts, Emails and the Email Report, the records still in Dataverse.
    - **Dataverse LTR**: records your organisation keeps in Dataverse long-term retention, if it uses it.

If you can't see the app, or the Archived tables are empty, ask your administrator for a role.

## In this guide

- [Find archived records](find-records.md)
- [Read an archived email](read-an-email.md)
- [A contact's emails and the Email Report](email-report.md)
- [Bring a record back](restore.md)

!!! note "Archived records can't be changed"
    Everything under Archived tables is read-only, for everyone. To change an archived record, bring it back to Dataverse first.
