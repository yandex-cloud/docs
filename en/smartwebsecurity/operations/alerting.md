---
title: How to configure {{ sws-full-name }} alerts
description: Follow this guide to configure {{ sws-full-name }} alerts.
alternate:
  - href: en/smartwebsecurity/operations/alerting.md
    type: text/markdown
    title: Markdown version
---

# Configuring alerts for the service

[Alerting](../../monium/concepts/alerting/alert.md) allows you to monitor changes in metrics and notifies you when they hit critical levels using periodic queries known as _alerts_. When metrics reach threshold values, the system sends a notification via the specified communication channel, e.g., by email or messenger.

{{ sws-name }} offers these incoming request rate metrics:

* `load_balancer.smart_web_security.requests_per_second`: Number of requests sent to the protected resource per second. This value matches the number of requests processed by the security profile.
* `load_balancer.smart_web_security.arl_requests_per_second`: Number of requests sent to the protected resource per second, processed by Advanced Rate Limiter.

You can use labels to track requests addressed to an individual resource or requests which returned a particular result, e.g., blocked ones.

To configure alerting:

1. [Create a notification channel](../../monium/operations/alert/create-channel.md).
1. Select [metrics and labels](../metrics.md) for monitoring.
1. [Create an alert](../../monium/operations/alert/create-alert.md).

Specify shared labels in all requests for metrics:

* `project` = `folder__<folder_ID>`.
* `cluster` = `default`.
* `service` = `__application-load-balancer__`.

In the `load_balancer` label, enter the name of the load balancer or proxy server, if you are protecting a domain. In requests `A` and `B` of the same alert, use the same label values of the resource: load balancer, security profile and, where necessary, HTTP router and virtual host.

Alert examples for anomaly detection:

* [Alert for increased percentage of blocked requests](#increased-deny-requests).
* [Alert for a high rate of legitimate requests](#exceeding-speed-requests).

Select the thresholds, window, and evaluation delay from the examples to suit the application's load and incoming metric frequency.

## Alert for increased percentage of blocked requests {#increased-deny-requests}

The alert will be triggered when the number of blocked requests reaches 50% or more of the total requests. This alert helps detect different types of attacks, e.g., DDoS or bot-based hack attempts.

Let's use letters to indicate the number of incoming requests per second:

* `A`: Total requests.
* `B`: Number of requests blocked by the security profile.

Let's set up our alerts:

* `B` is 30% or more of `A`: `Warning`.
* `B` is 50% or more of `A`: `Alarm`.

### Creating a notification channel {#create-channel}

1. On the [{{ monium-name }}]({{ link-monium }}) home page on the left, select  **Alerts and SLOs** →  **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.alerts.title }}**.
1. At the top right, click **Create** → **Notification channel**.
1. Specify the channel name, notification method, and recipients.

    {% note info %}

    {% include [notifications-requirements](../../_includes/monium/notifications-requirements.md) %}

    {% endnote %}

1. Click **{{ ui-key.yacloud_monitoring.actions.common.create }}**.

### Selecting metrics for monitoring {#select-metrics}

Use the following to calculate the percentage of blocked query:

* `A`: `load_balancer.smart_web_security.requests_per_second` metric with all `antirobot_verdict` metric values.
* `B`: same metric with the `antirobot_verdict` filter = `deny`.
* `C`: percentage of blocked requests, `100 * B / A`.

With `A = 0`, the percentage is not determined.

### Creating an alert {#create-alert}

1. On the [{{ monium-name }} home page]({{ link-monium }}) on the left, select  **Alerts and SLOs** →  **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.alerts.title }}**.
1. At the top right, click **{{ ui-key.yacloud_monitoring.homepage.button_alerts-action }}** → **Custom**.
1. Name your alert, e.g., `exceeding-blocked-requests`.
1. Under **{{ ui-key.yacloud_monitoring.alert.title_alerts-config }}**, describe your request to get the `A` value:

   1. In the request string, specify shared labels `project`, `cluster`, `service` and add:

      * `name` = `load_balancer.smart_web_security.requests_per_second`
      * `antirobot_verdict` = `*`
      * `load_balancer` = `<load_balancer_name>`
      * `security_profile` = `<security_profile_ID>`

   1. In the ![function](../../_assets/monitoring/function.svg) string, add the following functions one by one:

      * `series_sum()`: Sums up the values of selected time series.
      * `replace_nan(0)`: Replaces `NaN` values with zero.

1. Click **{{ ui-key.yacloud_monitoring.querystring.action.add-query }}**.
1. Describe your query to get the `B` value:

   1. Specify shared labels `project`, `cluster`, `service` and add:

      * `name` = `load_balancer.smart_web_security.requests_per_second`
      * `antirobot_verdict` = `deny`
      * `load_balancer` = `<load_balancer_name>`
      * `security_profile` = `<security_profile_ID>`

   1. Add the functions `series_sum()` and `replace_nan(0)` one by one.

1. Click **{{ ui-key.yacloud_monitoring.querystring.action.add-query }}**.
1. Describe you query for `C` to get the `B` to `A` percentage:

   1. Click ![code](../../_assets/console-icons/code.svg) to switch to text mode to edit the query.
   1. Enter `100 * B / A` in the query string.

1. Under **Trigger conditions** specify the following:

     * `Request to check`: `C`
     * `Aggregation function`: `All values`
     * `Comparison function`: `Greater than or equal to`
     * `Warning`: `30`
     * `Alarm`: `50` (critical level)
     * `Evaluation window`: `30 seconds`
     * `Evaluation delay`: `15 seconds`

1. Under **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.no-data }}** set the [no data policies](../../monium/concepts/alerting/alert.md#no-data-policy) or leave the default values.
1. Optionally, add [annotations](../../monium/concepts/alerting/annotation.md) with additional information for notifications.
1. Under **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.notification-channels }}**, add a channel and select the `Warning` and `Alarm` statuses for notifications.
1. Click **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}** and check the chart, request values, and alert status.
1. Click **{{ ui-key.yacloud.common.create }}**.

## Alert for a high rate of legitimate requests {#exceeding-speed-requests}

Let's use letters to indicate the number of incoming requests per second:

* `A`: Allowed by the security profile.
* `B`: Allowed by the ARL profile.

If `A` is close to `B`, the ARL profile allows most requests allowed by the security profile.

If `A` is considerably greater than `B`, some requests get blocked and sent for an extra ARL profile verification. Check the nature of the traffic and your ARL settings: as such, the difference does not mean the application fails to cope with the load.

Let's set up alerts to detect exceeded rate limits:

* `A` exceeds `B` by 30% or more: `Warning`.
* `A` exceeds `B` by 50% or more: `Alarm`.

### Creating a notification channel {#create-channel}

Use your existing notification channel or [create a new one](../../monium/operations/alert/create-channel.md).

### Selecting metrics for monitoring {#select-metrics}

To compare requests allowed by the security and ARL profiles, use the following:

* `A`: `load_balancer.smart_web_security.requests_per_second` metric with `antirobot_verdict` filter = `allow`.
* `B`: `load_balancer.smart_web_security.arl_requests_per_second` metric with `arl_verdict` filter = `allow`.
* `C`: Excess of `A` over `B` in percent: `100 * (A - B) / B`.

The example applies if `B > 0`. If ARL does not allow a single request, the excess percentage is not determined.

### Creating an alert {#create-alert}

1. On the [{{ monium-name }}]({{ link-monium }}) home page on the left, select **Alerts and SLOs** →  **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.alerts.title }}**.
1. At the top right, click **{{ ui-key.yacloud_monitoring.homepage.button_alerts-action }}** → **Custom**.
1. Name your alert, e.g., `inbound-over-ARL`.
1. Under **{{ ui-key.yacloud_monitoring.alert.title_alerts-config }}**, describe your query to get the `A` value:

   1. In the request string, specify shared labels `project`, `cluster`, `service` and add:

      * `name` = `load_balancer.smart_web_security.requests_per_second`
      * `antirobot_verdict` = `allow`
      * `load_balancer` = `<load_balancer_name>`
      * `security_profile` = `<security_profile_ID>`

   1. In the ![function](../../_assets/monitoring/function.svg) string, add the following functions one by one:

      * `series_sum()`: Sums up the values of selected time series.
      * `replace_nan(0)`: Replaces `NaN` values with zero.

1. Click **{{ ui-key.yacloud_monitoring.querystring.action.add-query }}**.
1. Describe your query to get the `B` value:

   1. Specify shared labels `project`, `cluster`, `service` and add:

      * `name` = `load_balancer.smart_web_security.arl_requests_per_second`
      * `arl_verdict` = `allow`
      * `load_balancer` = `<load_balancer_name>`
      * `security_profile` = `<security_profile_ID>`

   1. Add the functions `series_sum()` and `replace_nan(0)` one by one.

1. Click **{{ ui-key.yacloud_monitoring.querystring.action.add-query }}**.
1. Describe query `C` to get the excess of `A` over `B` in percent:

   1. Click ![code](../../_assets/console-icons/code.svg) to switch to text mode to edit the query.
   1. Enter `100 * (A - B) / B` in the query string.

1. Under **Trigger conditions** specify the following:

     * `Request to check`: `C`
     * `Aggregation function`: `All values`
     * `Comparison function`: `Greater than or equal to`
     * `Warning`: `30`
     * `Alarm`: `50` (critical level)
     * `Evaluation window`: `30 seconds`
     * `Evaluation delay`: `15 seconds`

1. Under **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.no-data }}** set the [no data policies](../../monium/concepts/alerting/alert.md#no-data-policy) or leave the default values.
1. Optionally, add [annotations](../../monium/concepts/alerting/annotation.md) with additional information for notifications.
1. Under **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.notification-channels }}**, add a channel and select the `Warning` and `Alarm` statuses for notifications.
1. Click **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}** and check the chart, query values, and alert status.
1. Click **{{ ui-key.yacloud.common.create }}**.

#### Useful links {#see-also}

* [{#T}](../metrics.md)
* [{#T}](../../monium/concepts/visualization/query-string.md)
