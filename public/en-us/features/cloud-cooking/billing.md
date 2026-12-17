---
id: cloud-cooking-billing
title: How Cloud Cooking Is Billed
sidebar_label: Billing
slug: /cloud-cooking/billing
---

# How Cloud Cooking Is Billed

Cloud Cooking usage is billed per minute, at the rate for the virtual machine that runs each cook job. This page explains how billed minutes are calculated, and why they can be higher than the **Cook time** shown on your Cloud Cooking **Usage & stats** page.

This guide covers:

* [How billed minutes are calculated](#how-billed-minutes-are-calculated)
* [Why billed minutes can be higher than cook time](#why-billed-minutes-can-be-higher-than-cook-time)
* [Where to see your usage](#where-to-see-your-usage)

## How billed minutes are calculated

Each cook job is billed on its own. A source file submitted for more than one platform creates one cook job per platform, so a submission for three platforms is billed as three jobs. The time each job spends cooking is rounded up to the nearest whole minute, so any job that spends time cooking is billed at least 1 minute. The rounded minutes for every job are then added together for the billing period.

| Job cook time    | Billed minutes |
|------------------|----------------|
| 2 seconds        | 1 minute       |
| 59 seconds       | 1 minute       |
| 1 min 1 second   | 2 minutes      |
| 4 mins 30 secs   | 5 minutes      |

Each job's billed minutes are charged at the per-minute rate for the virtual machine type that ran it, as set out in your service agreement.

:::info
Both successful and failed cook jobs are billed, because both use cooking time on the virtual machine. The fixed monthly cost of Cloud Cooking access is billed separately and is not included in cook costs.
:::

## Why billed minutes can be higher than cook time

The **Cook time** figure on the **Performance** view of **Usage & stats** is a performance measure. It adds up the exact time spent cooking across all jobs, with no rounding.

Billed usage rounds each job up to a whole minute first, so billed minutes are always equal to or higher than cook time. The difference is largest when your jobs are very short.

## Where to see your usage

Your game's Cloud Cooking **Usage & stats** page has two views:

* **Performance** shows cook time, success rates and wait times, so you can understand how your cooks run.
* **Billings** shows **Cook costs** for the selected period, with the billed cook minutes for the same period shown underneath.

Billed minutes on the **Billings** view use the same rounding as your invoice. Invoices cover a calendar month, while the time periods on **Usage & stats** count back from today, so the two figures only match when they cover the same dates.

## Next steps

To review submissions before they are cooked, or limit how many cooks each creator can run at once, see [Governance & Limits](/cloud-cooking/governance).
