---
title: '{{ alb-full-name }} pricing policy'
description: This article covers the {{ alb-name }} pricing policy.
editable: false
alternate:
  - href: en/application-load-balancer/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ alb-full-name }} pricing policy

{% include [without-use-calculator](../_includes/pricing/without-use-calculator.md) %}

{% include [link-to-price-list](../_includes/pricing/link-to-price-list.md) %}

{% include [currency-choice](../_includes/pricing/currency-choice.md) %}

{% include [vat](../_includes/vat.md) %}

## What goes into the cost of using {{ alb-name }} {#rules}

The cost of running each active load balancer depends on the number and size of its [resource units](concepts/application-load-balancer.md#lcu-scaling). These are internal VMs that {{ alb-name }} provisions in each of the load balancer's availability zones.

{% note info %}

By default, the load balancer uses standard resource units. To use a different resource unit size, contact your account manager. The review may take up to 14 days. Approval is not guaranteed. You can change the resource unit size only after you receive confirmation.

{% endnote %}

{% include [lcu-thresholds](../_includes/application-load-balancer/lcu-thresholds.md) %}

You can limit the number of load balancer resource units in its [autoscaling settings](concepts/application-load-balancer.md#lcu-scaling-settings). By default, each availability zone requires at least two units, while the total number of units across all zones is unlimited. You cannot set a limit lower than two resource units per zone.

The load balancer usage is billed hourly. You are charged for the maximum number of resource units that were running for an hour. When [creating](operations/application-load-balancer-create.md) an L7 load balancer, you can see its cost calculation in the [management console]({{ link-console-main }}) on the right.

### Cost calculation example {#example}

This example uses standard resource units.

A load balancer operates within a single availability zone. We use the default auto-scaling settings with the minimum of two resource units per zone and no limit on the maximum total number of units.

The load balancer has been running for an hour. The inbound traffic reached these peak values at various timestamps:

{% include [lcu-example](../_includes/application-load-balancer/lcu-example.md) %}

This workload requires **eight resource units** to process:

{% include [lcu-example-amounts](../_includes/application-load-balancer/lcu-example-amounts.md) %}

Calculating cost per hour:




{% include [usd-alb-hour](../_pricing_examples/application-load-balancer/usd-hour.md) %}


30-day cost estimate for this hourly workload:




{% include [usd-alb-month](../_pricing_examples/application-load-balancer/usd-month.md) %}



## Prices for the Russia region {#prices}



{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}




<MDX>
  <PriceList
    serviceIds={['{{ pcs|alb }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>

