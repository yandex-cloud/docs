---
alternate:
  - href: en/monium/metrics/quickstart-app.md
    type: text/markdown
    title: Markdown version
---
# Getting started with application metrics

{{ monium-name }} enables working with {{ yandex-cloud }} metrics and any other metrics uploaded to {{ monium-name }}, such as those from your applications, infrastructure, or other clouds.

Follow this guide to configure sending metrics from your application to {{ monium-name }} and viewing them in the interface.

If you are new to {{ yandex-cloud }} or have no application with OTLP telemetry configured, start with [{#T}](../quickstart.md). It describes the basics of how to set up your environment and send data with the help of OTel Collector.

## Delivering metrics {#data-send}

### Connection settings {#main-parameters}

* {% include [otel-only](../../_includes/monium/otel-only.md) %}

* Address for metrics: `{{ api-host-monium }}:443`.

  {% include [otlp-ipv4-ipv6](../../_includes/monium/otlp-ipv4-ipv6.md) %}

* To write metrics, you will need a [service account](../../iam/operations/sa/create.md) with the `monium.metrics.writer` role and an [API key](../../iam/operations/iam-token/create-for-sa.md) with the `yc.monium.metrics.write` scope.

* Metric viewing interface: [{{ monium-name }} home page]({{ link-monium }}) > **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.explorer.title }}**.

Metric delivery is configured the same way as delivery of other telemetry data. See [Data delivery](../collector/index.md) for information about data delivery and distribution rules, agent configuration, and implementation examples.

## Viewing metrics {#view-metrics}

{% list tabs group=instructions %}

- {{ monium-name }} UI {#console}

  1. On the [{{ monium-name }} home page]({{ link-monium }}), select ![alt](../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → ![alt](../../_assets/console-icons/rectangle-pulse.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.explorer.title }}** on the left.
  1. At the top, set the search interval using the timeline, a preset interval, or by entering the time value directly.
  1. In the search bar, enter a query to search for application metrics:
     1. Select the `folder__<folder_ID>` project. By default, the current folder's project is selected.
     1. Sequentially select the `cluster`, `service`, and the relevant metrics.
     1. Click **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.
  1. To view metric details, hover over the chart.

{% endlist %}

For additional metric features, see [{#T}](../metrics/metric-explorer.md).

#### Useful links {#see-also}

* [{#T}](../metrics/metric-explorer.md)
* [{#T}](../logs/quickstart.md)
* [{#T}](../traces/index.md)
