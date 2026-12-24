---
title: How to add an alert for a certificate in {{ certificate-manager-full-name }}
description: Follow this guide to add an alert about an invalid certificate or upcoming certificate expiration.
alternate:
  - href: en/certificate-manager/operations/alert.md
    type: text/markdown
    title: Markdown version
---

# Adding an alert for a certificate

You can add alerts for certificate expiration or invalid certificate events.

## Adding an alert about upcoming certificate expiration {#expired}

To create an alert:

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) for your alert.
  1. [Navigate]({{ link-monitoring }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_monitoring }}**.
  1. On the home page, click **Create alert** under **Features**.
  1. Under **Basic information**, specify the main alert parameters:

     * **Name**. Name the alert.
     * **Type**. Specify the notification method.
     * Optionally, add a description for the alert.

  1. Set the alert trigger conditions:

     1. Under **Alert settings**, start building a query for metric display. In the query construction form, enter the following rows one by one:

        * `service = certificate-manager`.
        * `name = certificate.days_until_expiration`.
        * `certificate = *`. To monitor a specific certificate, specify its ID.
        * Optionally, if you choose more than one certificate, use the `series_min()` function that selects the minimum value.

     1. Under **Alert conditions**, configure additional alert settings:

        * **Aggregation function**. The aggregation function applied to the metric values in the time window. The function is calculated using raw metric values before decimation.
        * **Comparison function**. The condition is **Less than or equals**. The number of days for **{{ ui-key.yacloud.dashboard.monium.statusWarning }}** is `14`; for **{{ ui-key.yacloud.dashboard.monium.statusAlarm }}**, `4`.
        * **Evaluation window**. Time window for alert evaluation. For more information, see [Evaluation window](../../monium/concepts/alerting/alert.md#evaluation-window).
        * **Evaluation delay**. Time window offset into the past. This setting is useful for aggregated metrics since collection of individual metrics within an aggregation pool is distributed over time. For more information, see [Evaluation delay](../../monium/concepts/alerting/alert.md#evaluation-delay).

        
        For more information, see [{#T}](../../monium/concepts/alerting/alert.md#condition).


     1. Under **Notifications**, specify a notification channel. If you do not have a notification channel, [create one](../../monium/operations/alert/create-channel.md).
     1. Click **Create**. The alert will appear in the list.

{% endlist %}

## Adding an alert about an invalid certificate {#inoperable}

To create an alert:

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) for your alert.
  1. [Navigate]({{ link-monitoring }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_monitoring }}**.
  1. On the home page, click **Create alert** under **Features**.
  1. Under **Basic information**, specify the main alert parameters:

     * **Name**. Name the alert.
     * **Type**. Specify the notification method.
     * Optionally, add a description for the alert.

  1. Set the alert trigger conditions:

     1. Under **Alert settings**, start building a query for metric display. In the query construction form, enter the following rows one by one:

        * `service = certificate-manager`.
        * `name = certificate.is_out_of_order`.
        * `certificate = *`. To monitor a specific certificate, specify its ID.
        * Optionally, if you choose more than one certificate, use the `series_sum()` summing function.

     1. Under **Alert conditions**, configure additional alert settings:

        * **Aggregation function**. The aggregation function applied to the metric values in the time window. The function is calculated using raw metric values before decimation.
        * **Comparison function**. The condition is **Greater than**. The number of invalid certificates for **{{ ui-key.yacloud.dashboard.monium.statusAlarm }}** is `0`.
        * **Evaluation window**. Time window for alert evaluation. For more information, see [Evaluation window](../../monium/concepts/alerting/alert.md#evaluation-window).
        * **Evaluation delay**. Time window offset into the past. This setting is useful for aggregated metrics since collection of individual metrics within an aggregation pool is distributed over time. For more information, see [Evaluation delay](../../monium/concepts/alerting/alert.md#evaluation-delay).

        
        For more information, see [{#T}](../../monium/concepts/alerting/alert.md#condition).


     1. Under **Notifications**, specify a notification channel. If you do not have a notification channel, [create one](../../monium/operations/alert/create-channel.md).
     1. Click **Create**. The alert will appear in the list.

{% endlist %}
