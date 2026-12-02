---
title: For on-premises partners
description: 'How a partner can sell {{ yandex-cloud }} and {{ yandex-360 }} products on-premises: From creating a customer account to placing an order with licenses.'
alternate:
  - href: en/partner/on-premises.md
    type: text/markdown
    title: Markdown version
---

# For on-premises partners

_On-premises_ is a delivery model for {{ yandex-cloud }} and {{ yandex-360 }} designed for deployment within the customer infrastructure, outside Yandex Cloud. The product is delivered as a software license that the customer installs and operates on their own infrastructure.

On-premises sales are handled through partners, specifically [direct partners](terms.md#direct-partner) and distributors. The partner creates an order on the [Partner Portal]({{ link-cloud-partners }}), negotiates the terms, receives the documents, and provides the activation keys to the customer.

{% note warning %}

On-premises partner registration is different from a regular one. For more information, see [How to become an on-premises partner](#get-started).

{% endnote %}


## How to become an on-premises partner {#get-started}

To become an on-premises partner, contact your partner manager or email us at [yc-partners@yandex.cloud](mailto:yc-partners@yandex.cloud).

After that, you will be able to use the features for managing on-premises products in the Partner Portal. 

## Order cost components {#order-cost}

The cost of an on-premises order is determined by:

* Product cost.
* Customer discount on the product, if applicable.
* Partner bonus on the product, if applicable.


## How to sell on-premises products {#workflow}

On-premises orders are managed in the [Partner Portal]({{ link-cloud-partners }}):

1. Creating a [customer account](operations/create-account.md).
1. [Create a deal](operations/deals/create-deal.md) or a [regulated procurement deal](operations/deals/create-tender.md).
1. Submit a registration request for the deal or regulated procurement and [register your deal](operations/deal-registration.md).
1. [Create a customer subaccount](operations/pin-client.md#client-entry).
1. Create an order: on the deal page, click **Create on-premises order** and fill out the order form.
1. Wait for order confirmation. Depending on the payment type, the system will generate the following documents:
   * For post-payment (net terms): Documents and licenses are available immediately. Download the post-payment documents, request the original hard copies from your account manager, and pay the invoice to unlock access to the order.
   * For prepayment: Payment is processed first, after which the acceptance certificate and license generation become available.

## Deal registration conditions {#deal-conditions}

A deal qualifies when three conditions are met:
1. Contracting.
1. Lead generation.
1. Deal contribution.

## Creating a license {#license}

1. The **Licensing service** section lists the service instances for the customer that are used to activate the product within the customer's infrastructure. Create a new cloud for your customer.
1. In the **Orders** section, open an approved order and click **Create license**.

The **Licenses** section lists the licenses created for orders, which are used to activate the software within the customer's infrastructure.

## Partner bonus {#premium}

The partner bonus is calculated based on license sales in the order.

#### Useful links {#see-also}

* [{#T}](portal.md)
* [{#T}](operations/deals/index.md)
* [{#T}](terms.md)
