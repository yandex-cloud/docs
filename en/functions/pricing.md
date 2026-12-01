---
title: '{{ sf-full-name }} pricing policy'
description: This article covers the {{ sf-name }} pricing policy.
editable: false
alternate:
  - href: en/functions/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ sf-name }} pricing policy






{% include [without-use-calculator](../_includes/pricing/without-use-calculator.md) %}

{% include [link-to-price-list](../_includes/pricing/link-to-price-list.md) %}

{% include [currency-choice](../_includes/pricing/currency-choice.md) %}


{% include [vat](../_includes/vat.md) %}

{% include [payg-model](../_includes/payg-model.md) %}

## What goes into the cost of using {{ sf-name }} {#rules}

In {{ sf-name }}, you pay for the number of function calls, computing resources allocated for the function, downtime of [provisioned instances](concepts/function.md#provisioned-instances), and outgoing traffic.

Billing computing resources (GB/hr) occurs based on the memory allocated for the function and function execution time:
* The amount of RAM specified when [creating a version](operations/function/version-manage.md), in GB.
* The execution time for each function call in hours, rounded up to the nearest multiple of 100 ms.

{% note warning %}

You are only charged for the [function calls](concepts/function-invoke.md) that triggered your code to run.

{% endnote %}

### Cost calculation formula {#price-formula}



Price per month = {{ sku|USD|serverless.functions.compute.v1|pricingRate.10|string }} × Memory (GB) × Call processing time (hours) + {{ sku|USD|serverless.functions.invocations.v1|pricingRate.1|string }} × Call count (in millions)

{% include [not-charged-functions.md](../_includes/pricing/price-formula/not-charged-functions.md) %}

{% include [free-tier.md](../_includes/pricing/price-formula/free-tier.md) %}


### Cost calculation example {#price-example}

{% include [prices-example](../_includes/functions/prices-example.md) %}

## Using triggers {#triggers}

[Triggers](concepts/trigger/index.md) can be used free of charge. You can create and use triggers within the available [quotas and limits](concepts/limits.md).

## Alice skills

{{ sf-name }} functions used for Alice skills are not billable and do not consume your [free amount of services](../billing/concepts/serverless-free-tier.md#sf), in case:
* The function is called by [Yandex Dialogs](https://yandex.ru/dev/dialogs/).
* The skill was created as per [this guide](https://yandex.ru/dev/dialogs/alice/doc/deploy-ycloud-function.html#deploy-ycloud-function__register).

However, if the function uses other {{ yandex-cloud }} resources, those are billed. For example, if the function makes requests to {{ message-queue-name }}, the requests are billed according to the [relevant pricing](../message-queue/pricing.md).

## Prices for the Russia region {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

<MDX>
  <Calculator
    services={['functions']} collapsible
  />
</MDX>



<MDX>
  <PriceList
    serviceIds={['{{ pcs|serverless }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>


{% include [egress-traffic-pricing](../_includes/egress-traffic-pricing.md) %}

