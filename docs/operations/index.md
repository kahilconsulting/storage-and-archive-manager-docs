---
title: Operations guide
description: "For the IT or support team that looks after the installation: health checks, alerts, pausing, failures, the database and environment copies."
---

# Operations guide

<p class="lead">For whoever looks after the installation once it is live: your IT team, Kahil Consulting, or both. Most days there is nothing to do: the service runs on its own and emails you when something needs attention.</p>

## Where things are

| What | Where |
| --- | --- |
| The service, the database, the second copy, logs and alerts | Your Azure resource group for the installation. Resource names start with `kcse` and the installation's name |
| The archive service | The Function App, named `func-kcse-<name>...` |
| The archive database | The Azure SQL database, named `sqldb-kcse-<name>` |
| Logs | Application Insights in the same resource group, kept 90 days |
| Settings, policies, runs | The app, under **Administration** (Admin role) |

## A quick health check

Once a week, or after any change:

1. In the app, **Administration > Settings > Installation check** shows **OK**, and its **Last reported on** is less than 30 minutes old.
2. **Administration > Archive runs**: recent runs ended **Succeeded**. Look at any **CompletedWithErrors** or **Failed** run.
3. In the Azure portal, the workbook **Storage Extractor operations** in the resource group shows runs, throughput, errors and skips over time.
4. No alert emails you haven't dealt with.

## In this guide

- [Alerts and what to do](alerts.md)
- [Pausing archiving and deletes](pausing.md)
- [Failed records and stuck runs](failures.md)
- [The archive database](database.md)
- [Environment copies and Dataverse restores](environment-copies.md)

!!! note "Getting help"
    When you contact Kahil Consulting, send the alert email, or the run's policy and time, and the record IDs involved. Never send email content or addresses: the IDs are enough for us to find them in the logs.
