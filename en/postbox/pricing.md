---
title: '{{ postbox-full-name }} pricing policy'
description: This article covers the {{ postbox-name }} pricing policy.
editable: false
alternate:
  - href: en/postbox/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ postbox-name }} pricing policy

::: page-constructor
blocks:
  - type: card-layout-block
    animated: false
    colSizes:
      all: 12
      md: 6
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
        url: https://yandex.cloud/en/prices?state=1579cc7605a5#calculator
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
        url: https://yandex.cloud/en/price-list?services=dn2h92g8s9qofi6iu1gp
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::




{{ postbox-name }} charges you for sending emails, provisioning dedicated IP addresses, and using them.

The cost of sending emails depends on how many emails you send per month. All emails accepted for sending are charged, regardless of whether they have been actually delivered. If one email is sent to multiple recipients, the number of outbound emails is the same as the number of such recipients.

You pay a provisioning fee each time you connect a dedicated IP address. For example, if you connect an address, disconnect it, and then reconnect it, you pay the provisioning fee twice.

You also pay a separate usage fee for each dedicated IP address.

{% note info %}

By default, {{ postbox-name }} has quotas (e.g., on the number of emails you send), which you can increase by submitting a support request. Read more in [{#T}](concepts/limits.md).

{% endnote %}

{% include [currency-choice](../_includes/pricing/currency-choice.md) %}

{% include [vat](../_includes/vat.md) %}

{% include [not-charged-postbox.md](../_includes/pricing/price-formula/not-charged-postbox.md) %}

{% include [free-tier.md](../_includes/pricing/price-formula/free-tier.md) %}

## Cost calculation example {#price-example}

Calculating cost of 65,500 emails per month:



{% include [usd](../_pricing_examples/postbox/usd.md) %}


## Prices for the Russia region {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

<MDX>
  <Calculator
    services={['postbox']} collapsible
  />
</MDX>



<MDX>
  <PriceList
    serviceIds={['{{ pcs|postbox }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>



{% note info %}

If you want to send over 100,000,000 emails per month, contact [support]({{ link-console-support }}) or your account manager for special terms.

{% endnote %}

