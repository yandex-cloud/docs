---
title: '{{ captcha-full-name }} pricing policy'
description: This article covers the {{ captcha-name }} pricing policy.
editable: false
alternate:
  - href: en/smartcaptcha/pricing.md
    type: text/markdown
    title: Markdown version
---

# {{ captcha-full-name }} pricing policy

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
        urlTitle: Price calculator
        url: https://yandex.cloud/en/prices?state=064c7fd1932b#calculator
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
        urlTitle: Price list
        url: https://yandex.cloud/en/price-list?services=dn2f26fqvaoddbr0ld1a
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

## What goes into the cost of using {{ captcha-full-name }} {#rules}

You pay for [requests to the {{ captcha-name }} API](./quickstart.md#check-answer) made at `https://{{ captcha-domain }}/validate`. You only pay for [correct requests](concepts/validation.md#service-response) to which the API returns the `ok` status. Correct requests satisfy the following conditions:

* {{ captcha-name }} has identified the request as one sent by a human, not a bot.
* Correct `secret` and `token` values were provided.
* A unique `token` was issued 10 minutes ago or later.

{% note info %}

{{ captcha-name }} is free of charge if used in [limited mode](concepts/restricted-mode).

{% endnote %}

Examples of {{ captcha-name }} cost calculation:

1. The user has passed the CAPTCHA test resulting in a correct `/validate` request from the server. A fee will be charged.

1. The user has sent an empty or incorrect `token` resulting in an incorrect `/validate` request. No fee will be charged.

1. A backend developer has made a mistake and sent an incorrect `secret` or `token` in the response `/validate` request. The API will return an error in the `message` field. No fee will be charged.

1. An intruder has passed the CAPTCHA test, got a `token`, and sent it 10 times during the first minute. The API will return the `ok` status only to the first request, and you will be charged for the first request only.

1. An intruder has passed the CAPTCHA test, got a `token`, and sent it 10 times after 10 minutes. The API will return the `failed` status to all requests. You will not be charged for any of these.

## Prices for the Russia region {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

<MDX>
  <Calculator
    services={['smartcaptcha']} collapsible
  />
</MDX>



<MDX>
  <PriceList
    serviceIds={['{{ pcs|smart-captcha }}']}
    installationCode="ru"
    currency="USD"
  />
</MDX>

You pay for the actual number of requests.

{% include [usd-smartcaptcha](../_pricing_examples/smartcaptcha/usd-smartcaptcha.md) %}


