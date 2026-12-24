---
title: '{{ datalens-full-name }} pricing policy'
description: This article covers the {{ datalens-name }} pricing policy.
editable: false
alternate:
  - href: en/datalens/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ datalens-full-name }} pricing policy


You can use the [{{ datalens-full-name }} BI system](#rules-seats) on its own or together with [data storage and processing resources](#rules-platform). {#rules}

The procedure for providing technical support is determined in line with the selected [{{ yandex-cloud }} support plan]({{ link-docs }}/support/overview).

The prices for [BI seats](#prices) and [data storage and processing](#platform-prices) apply to the Russia region. Prices may differ in other [regions]({{ link-docs }}/overview/concepts/region).

Your payment currency is determined by your contracting [legal entity]({{ link-docs }}/billing/quickstart/).

{% include [vat](../_includes/vat.md) %}


{% include [currency-choice](../_includes/pricing/currency-choice.md) %}

<MDX>
  <Calculator
    services={['datalens']} collapsible
  />
</MDX>


## BI system for business {#rules-seats}

The {{ datalens-full-name }} BI system is **free for individual users**, while **teams are billed based on the number of seats**. New customers can use the BI system free of charge for a 30-day [trial period](#trial) with no limit on the number of seats. {#seats}

* Every {{ datalens-full-name }} user needs a seat, even if only to view or edit dashboards.
* Seats are issued automatically when new users first log in to {{ datalens-full-name }}.
* [Seats are managed](./settings/seats.md) by the administrator.

The cost of using the {{ datalens-name }} BI system depends on the number of seats. For multiple seats, **the total cost equals the number of seats multiplied by the cost of one seat**.

Seats are counted towards the month's total, regardless of user activity. You may schedule a cut in the number of seats at any time; however, the change will take effect only on the first day of the following calendar month.


### Prices for the Russia region {#prices}

{% list tabs group=pricing %}

- Prices in RUB {#prices-rub}

  {% include notitle [rub.md](../_pricing/datalens/rub.md) %}

- Prices in KZT {#prices-kzt}

  {% include notitle [kzt.md](../_pricing/datalens/kzt.md) %}

- Prices in USD {#prices-usd}

  {% include notitle [usd.md](../_pricing/datalens/usd.md) %}

{% endlist %}

{% cut "Cost calculation example" %}

Let's look at the example of May 2026. As of May 1, 2026, 10 seats were purchased in a {{ datalens-name }} instance.

Five seats were purchased on May 12 and three more on May 20.

{% list tabs group=pricing %}

- Calculating cost in RUB {#prices-rub}

  {% include [rub-bi](../_pricing_examples/datalens/rub-bi.md) %}

- Calculating cost in KZT {#prices-kzt}

  {% include [kzt-bi](../_pricing_examples/datalens/kzt-bi.md) %}

- Calculating cost in USD {#prices-usd}

  {% include [usd-bi](../_pricing_examples/datalens/usd-bi.md) %}

{% endlist %}

{% endcut %}


### Trial period {#trial}

You must link a billing account when you activate a {{ datalens-name }} instance. New customers get a 30-day _trial period_ during which their team can use the BI system for free. When the trial ends, you start paying for the [number of seats](./settings/seats.md#number-of-seats) specified in the service settings.

You can use the trial period only once per {{ datalens-name }} instance. It starts automatically when you activate {{ datalens-name }} in your organization. After the trial ends, your first monthly charge is prorated based on the number of days remaining in the month.

{% note info %}

The trial period applies only to BI system resources.

{% endnote %}

The countdown of days until the end of the trial period is shown on the side panel indicator.

{% cut "Trial period countdown in days" %}

![image](../_assets/datalens/settings/trial-countdown.png)

{% endcut %}


### Queries from embedded private objects {#embeds}

The seat count determines the limit on the number of queries from private embedded objects. Such objects in {{ datalens-name }} include:

* [Private embedded charts](./security/private-embedded-objects.md) (charts in the Wizard, Editor, and QL charts).
* Private embedded dashboard: requests from charts added to the dashboard are aggregated.
* Dashboards published via a [temporary link](./concepts/datalens-temporary-link.md).

There is no limit for regular queries made by users in the {{ datalens-name }} interface, nor for queries to [publicly embedded charts](./concepts/datalens-public.md). {#packet-queries}

{% cut "Limit on the number of queries from private embedded charts" %}

* Limit on number of queries from private embedded charts: 2,000 queries per seat per month. This limit does not apply to each individual seat, but rather to entire {{ datalens-name }} based on the calculation: {#packet-queries}

   > 2,000 queries x Number of seats

* Only successfully completed queries for chart rendering data are counted. If multiple queries are required to render a single chart, they are counted as one query.

* Seats are not linked to embedded charts directly; they do not have to be assigned to external viewers of these charts. What matters is the total number of seats purchased in {{ datalens-name }}, both free and assigned to users.

   Thus, the more actively {{ datalens-name }} is used (the more of its seats are purchased), the higher the private embedding limit will be.

* If {{ datalens-name }} is used by several users, yet there are many queries from private embeddings, you will have to procure additional seats based on the calculation above.

* Every query for data from a private embedded chart is counted. For example, you have an embedded dashboard with 10 charts and 5 selectors. Refreshing the dashboard page will count 10 queries.

   [You can estimate the number of queries from private embedded charts](./settings/seats.md#embedded-queries-count) by enabling [Usage Analytics](./operations/connection/create-usage-tracking.md). If the total number of such queries exceeds the {{ datalens-name }} limit, you may have to purchase more seats.

   If the **Auto-purchase** [option](./settings/seats.md#purchase-automatically) is enabled, the required seats will be purchased automatically if the remaining limit on requests from private embedded objects drops to 500. Not assigned to anyone, such seats appear in the **Available seats** [list](./settings/seats.md#number-of-seats); assign those seats to your users at any time. Each seat, once purchased, increases the limit by 2,000 requests per month. If the option is disabled, additional seats should be purchased manually.

{% endcut %}


#### Useful links {#see-also}

* [Pricing and payment questions](./qa/pricing.md)
* [Managing seats in {{ datalens-name }}](./settings/seats.md)


## Storing and processing data {#rules-platform}

In {{ datalens-platform-short-name }}, you pay for [workspace and cluster resources](#workspaces-and-clusters) and other {{ yandex-cloud }} services you use to store and process data.

The [trial period](#trial) applies only to the BI system. If you start a {{ TR }} cluster during the trial, you pay for its computing resources.


### Workspaces and clusters {#workspaces-and-clusters}

For [workspaces](./datalens-platform/concepts/index.md#workspaces) and [{{ TR }} and {{ SPRK }} clusters](./datalens-platform/concepts/clusters/index.md#clusters), computing costs depend on the number of allocated vCPUs, the amount of allocated RAM, and the runtime.

Prices for vCPUs and RAM are per hour. You pay for each full or partial minute a cluster or workspace runs. For example, if it runs for a minute and a half, you pay for two minutes.

Each user gets 10 GB of free network SSD storage in workspaces. You pay only for storage above this limit.

[Data transfers](./datalens-platform/concepts/data-transfer/index.md) and pipeline orchestration in [{{ AF }}](./datalens-platform/concepts/airflow/index.md) are free of charge. If a pipeline runs a job on a {{ SPRK }} cluster, you pay for the cluster's computing resources.


### Stopping and scaling clusters {#cluster-billing}

When the status of a {{ TR }} or {{ SPRK }} cluster changes to **Stopped**, you stop paying for its computing resources. Your data stays in the buckets, so {{ objstorage-name }} storage charges may still apply.

As the workload decreases, the platform may automatically shut down some nodes. You continue to pay for the resources of the nodes that are still running.

* In {{ TR }}, the coordinator continues to run after all workers shut down.
* In {{ SPRK }}, the auxiliary node (aux) continues to run after the drivers and executors shut down.

To stop paying for cluster computing resources, [stop the cluster](./datalens-platform/operations/clusters/manage-clusters.md#stop-start-cluster).


### Prices for the Russia region {#platform-prices}

{% note info %}

These prices take effect on January 14, 2027.

{% endnote %}

{% list tabs group=pricing %}

- Prices in RUB {#prices-rub}

  {% include notitle [rub.md](../_pricing/datalens/rub-platform.md) %}

- Prices in KZT {#prices-kzt}

  {% include notitle [kzt.md](../_pricing/datalens/kzt-platform.md) %}

- Prices in USD {#prices-usd}

  {% include notitle [usd.md](../_pricing/datalens/usd-platform.md) %}

{% endlist %}

You pay separately at [{{ objstorage-name }} rates]({{ link-docs }}/storage/pricing) for storing [REST catalog](./datalens-platform/concepts/rest-catalog/index.md) data and metadata, storing files in the environment's built-in bucket, and performing S3 operations. A single SQL query can trigger multiple S3 operations, such as reading table metadata and data files.

Depending on your environment configuration and workload, you may also pay for a [NAT gateway and outgoing traffic]({{ link-docs }}/vpc/pricing), [secret storage and operations on secrets]({{ link-docs }}/lockbox/pricing), and [monitoring and log ingestion]({{ link-docs }}/monium/pricing).

{% cut "Cost calculation example for 30 days of BI, data storage, and processing" %}

Suppose your {{ datalens-name }} instance has one BI seat and you [set up the environment automatically](./datalens-platform/quickstart.md#activate-service). The billing month has 30 days. The {{ TR }} and {{ SPRK }} clusters run around the clock for {% calc 30 × 24 %} hours each. The resources allocated to each cluster stay the same throughout the month.

On average, you store 100 GB of data and metadata in {{ objstorage-name }} standard storage during the month. The full monthly free storage allowance is available to your environment.

{% list tabs group=pricing %}

- Calculating cost in RUB {#prices-rub}

  {% include [rub-platform](../_pricing_examples/datalens/rub-platform.md) %}

- Calculating cost in KZT {#prices-kzt}

  {% include [kzt-platform](../_pricing_examples/datalens/kzt-platform.md) %}

- Calculating cost in USD {#prices-usd}

  {% include [usd-platform](../_pricing_examples/datalens/usd-platform.md) %}

{% endlist %}

{% endcut %}

