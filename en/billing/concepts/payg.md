---
title: Pay as you go
description: This article describes the Pay as you go pricing model and how it works in {{ yandex-cloud }} services.
alternate:
  - href: en/billing/concepts/payg.md
    type: text/markdown
    title: Markdown version
---

# Pay as you go

_Pay as you go_ (PAYG): A pricing model in which the user pays for actual usage of resources or services.

{{ yandex-cloud }} uses the PAYG model.

Unlike fixed-fee billing, the PAYG model has you pay for resources as you use them, rather than making pre-payments through periodic charges.

## PAYG model advantages {#advantages}

* Usage flexibility: Pay only for the resources actually used, with no minimum volume commitments.

* Resource scalability: You can change the volume of resources depending on current needs.

* Billing transparency: You get usage details for each resource type for precise cost control.

## How PAYG works in {{ yandex-cloud }} {#how-it-works}

In {{ billing-name }}, the following are recorded:
* Resource runtime.
* Updating properties.
* Actual usage of each resource type.

The PAYG model is used to calculate the cost of certain resources of [billable](../../billing/pricing.md#billable) {{ yandex-cloud }} services, e.g.:

* [{{ dns-name }}](../../dns/pricing.md): Fee for hosting public zones and processing DNS queries.
* [{{ monitoring-name }}](../../monitoring/pricing.md): Fee for writing and reading user metrics.
* [{{ data-transfer-name }}](../../data-transfer/pricing.md): Fee for the volume of transferred data and the transfer's compute resources.
* [{{ serverless-containers-full-name }}](../../serverless-containers/pricing.md): Fee for the number of queries, execution time, and memory consumed.

### Example of cost calculation under PAYG and fixed-fee billing {#resources-cost-example}

Let's compare the cost of using resources for periodic data processing under the PAYG billing model and under the fixed-fee model.

Let's assume periodic data processing is required. The processing takes up to 20 hours per month. Uses the following configuration:

* Virtual machine (VM) with 4 × 100% vCPUs and 16 GB of RAM.
* A disk of `100 GB`.

#### Calculation for the PAYG model {#payg-example}

Compute resources (vCPUs and RAM) are only billed while the VM is running. When the VM is turned off, the vCPUs and memory are not used, so no charge is incurred for them.




{% include [payg-example-usd](../../_pricing_examples/billing/payg-example-usd.md) %}


Disk space is billed continuously. The data on the disk is retained regardless of whether the VM is running. Disk space is billable as long as the disk exists.




{% include [disk-example-usd](../../_pricing_examples/billing/disk-example-usd.md) %}


{% include [total-payg-cost](../../_pricing_examples/billing/total-payg-cost.md) %}

When the VM is stopped, you pay only for storing data on the disk.

#### Calculation for the fixed-fee model {#fixed-example}

With fixed-fee billing, the cost of using the resources will not change if the VM is stopped.




{% include [fixed-example-usd](../../_pricing_examples/billing/fixed-example-usd.md) %}


Under the PAYG model, the cost of usage is significantly lower.

## Cost management {#cost-control}

To manage your costs:

* Set up [spending notifications](../operations/budgets.md#create-budget).
* Set up [spending notifications](../operations/check-charges.md).
