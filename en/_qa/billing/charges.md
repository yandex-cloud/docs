# Questions about charges

#### How to find out what was charged {#charges-details}

A charge from a credit/debit card and spending of funds from the billing account balance are different operations. The [payment history](../../billing/operations/check-bill-history.md) shows credits to the personal account, while the [usage details](../../billing/operations/check-charges.md) demonstrate the cost of consumed services. For example, a card charge may pay off a debt when the [billing threshold](../../billing/concepts/billing-threshold.md) is reached.

To find the services for which a charge was incurred:

1. [Open the usage details](../../billing/operations/check-charges.md) for your billing account and select a charging period.
1. Review the expenses by services and products. This way you can find out what the charge was for, whether it be resources, data storage, or a public IP address.
1. Use filters by clouds and folders to determine where the billable resources are located. Take into account all workspaces linked to the billing account, not just the selected cloud.

If you need to identify a specific resource, use [the extended usage details export](../../billing/operations/get-folder-report.md). If the reason for the charges remains unclear, contact [support]({{ link-console-support }}), providing the billing account ID, the charge date and amount, and the services and products from the usage details.

{% note info %}

Usage details data may be updated with a delay of up to several hours.

{% endnote %}

{% include [final-payment-info](../../_includes/billing/final-payment-info.md) %}

#### How to stop charges for unused resources {#charges-unused-resources}

Charges may continue even if you are not using the resources. For example, after a VM is stopped, its vCPU and RAM are no longer billed, but disks, images, snapshots, and reserved public IP addresses continue to be billed.

1. Use the usage details to find the services and products for which charges are being incurred.
1. Refer to the [pricing policy](../../billing/pricing.md) for these services. If the resource is no longer required, save the data you need and delete only that resource.
1. [Pay off your debt](../../billing/concepts/billing-threshold.md#arrears) if there is any.

#### How can I get a refund for unused funds? {#charges-refund}

You can request a refund of the positive balance on the personal account, in whole or in part. The refund amount must not exceed the current balance of funds. If you believe the charges for services are erroneous, first contact [support]({{ link-console-support }}) to verify the expenses.

{% include [payment-refund](../../_includes/billing/payment-refund.md) %}

In your request, specify the billing account ID (found on the account page in [{{ billing-name }}]({{ link-console-billing }})) and the refund amount.

#### How do I replace or unlink a credit/debit card? {#charges-unlink-card}

If you want to pay for services with a different card, [replace the linked card](../../billing/operations/pin-card.md#change_card).

You can also be remove your card from [Yandex ID](https://passport.yandex.com/profile). This will be unlink it from all Yandex services, including {{ yandex-cloud }}. If no card is linked to the billing account when a charge is attempted, it will be moved to the [SUSPENDED](../../billing/concepts/billing-account-statuses.md) status, with access to the resources suspended. Unlinking a card does not stop charges for resources and does not pay off any debt.
