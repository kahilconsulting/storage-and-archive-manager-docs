---
title: Operations guide
description: "For the IT or support team that looks after the installation: health checks, alerts, pausing, failures, backups and environment copies."
---

# Operations guide

<p class="lead">For whoever looks after the installation once it is live. Most days there is nothing to do: the service runs on its own and emails you when something needs attention.</p>

## Where things are

| What | Where |
| --- | --- |
| Service, database, second copy, logs, alerts | Your installation's resource group. Names start with `kcse` and the installation's name |
| Archive service | Function App `func-kcse-<name>` |
| Archive database | SQL database `sqldb-kcse-<name>` |
| Logs | Application Insights, kept 90 days |
| Policies, runs, settings | The app, under **Administration** |

## Weekly health check

1. Under **Settings**, open **Installation check** and select **Check now**. It shows **OK** within a minute or two.
2. Recent runs under **Archive runs** ended **Succeeded**. Look into any other status.
3. The Azure workbook **Storage Extractor operations** shows runs, throughput and errors over time.
4. No unhandled alert emails.

## In this guide

- [Alerts and what to do](alerts.md)
- [Pausing archiving and deletes](pausing.md)
- [Failed records and stuck runs](failures.md)
- [Space and backups](database.md)
- [Environment copies and Dataverse restores](environment-copies.md)

!!! note "Getting help"
    Send Kahil Consulting the alert email, or the policy and time of the run, and the record IDs. Never send record content or addresses: the IDs are enough.
