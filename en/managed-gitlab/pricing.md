---
title: '{{ mgl-full-name }} pricing policy'
description: This article covers the {{ mgl-name }} pricing policy.
editable: false
alternate:
  - href: en/managed-gitlab/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ mgl-full-name }} pricing policy



{% note warning %}

Starting September 11, 2026, [{{ GL }} data storage in {{ objstorage-full-name }}](./concepts/s3-integration.md) will be billed.

{% endnote %}

::: page-constructor
blocks:
  - type: card-layout-block
    animated: false
    colSizes:
      all: 12
      md: 4
    indent:
      top: '0'
      bottom: '0'
    children:
      - type: basic-card
        title: Price calculator
        text: Calculate the cost of the service based on your needs
        gravityIcon: Calculator
        iconPosition: left
        urlTitle: Price calculator
        url: https://yandex.cloud/en/prices?state=aeece8ec0f13#calculator
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
      - type: basic-card
        title: Price list
        text: Current prices of all our services
        gravityIcon: CircleRuble
        iconPosition: left
        urlTitle: Price list
        url: https://yandex.cloud/en/price-list?services=dn2g45ennmllm0knk0gi
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::


{% include [currency-choice](../_includes/pricing/currency-choice.md) %}

{% include [vat](../_includes/vat.md) %}

{% include [payg-model](../_includes/payg-model.md) %}

## What goes into the cost of using {{ mgl-name }} {#rules}

When using {{ mgl-name }}, you pay for:
* Computing resources of your VM instance.
* Data storage (disk) capacity of the instance.

You also pay for the following resources:
* Space used in {{ objstorage-full-name }} to store backups.
* Outgoing traffic from {{ yandex-cloud }} to the internet.

In all calculations, 1 GB = 2<sup>10</sup> MB = 2<sup>20</sup> KB = 2<sup>30</sup> bytes.

### Using computing resources {#rules-hosts-uptime}

The VM operation cost is charged per hour.

The price of computing resources depends on the selected [approval rule](concepts/approval-rules.md) configuration.

The minimum billing unit is one hour, e.g., 1.5 hours of VM operation are billed as 2 hours.

### Disk space usage {#rules-storage}

You pay for the following:
* Data storage capacity allocated for your instance.
* Amount of backups stored in {{ objstorage-name }}.

The price covers one month of use. The minimum billing unit is 1 GB per hour, e.g., storing 1 GB for 1.5 hours is billed as for 2 hours.

### Example of instance cost calculation {#example}

The cost of using an instance with the following properties for 30 days:

* **Instance type**: `s2.micro` (2 vCPUs, Intel Cascade Lake, 8 GB RAM).
* **Storage**: 30 GB.
* **Backups**: 20 GB each, 7-day retention period.
* **Approval rules**: Disabled.

Calculating the cost of computing resources:



{% include [usd-managed-gitlab-compute](../_pricing_examples/managed-gitlab/usd-managed-gitlab-compute.md) %}


Calculating the cost of storage and backup:



{% include [usd-managed-gitlab-storage](../_pricing_examples/managed-gitlab/usd-managed-gitlab-storage.md) %}


Total instance cost calculation:



{% include [usd-managed-gitlab-instance](../_pricing_examples/managed-gitlab/usd-managed-gitlab-instance.md) %}


## Prices for the Russia region {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

The price of computing resources depends on the selected [approval rule](concepts/approval-rules.md) configuration.

<MDX>
  <Calculator
    services={['managed-gitlab']} collapsible
  />
</MDX>



<MDX>
  <PriceList
    serviceIds={['{{ pcs|managed-gitlab }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>


{% include [egress-traffic-pricing](../_includes/egress-traffic-pricing.md) %}

## Licenses {#license}

By default, {{ mgl-name }} uses {{ GL }} Community Edition. If you have a paid {{ GL }} [license](https://about.gitlab.com/pricing/) (either `Premium` or `Ultimate`), contact [our support]({{ link-console-support }}) or your account manager to use it in {{ mgl-name }}.

