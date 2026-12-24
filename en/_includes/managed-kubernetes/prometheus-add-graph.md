{% list tabs group=instructions %}

- Management console {#console}

  1. Open the {{ monitoring-name }} [home page]({{ link-monitoring }}).
  1. In the left-hand panel, select **Metrics**.
  1. In the **Data source** list at the top, select **{{ prometheus-name }}**.
  1. Select a workspace.
  1. Enter a query in [PromQL](https://prometheus.io/docs/prometheus/latest/querying/basics/).
  1. For the chart to display several lines, click **Add query** and enter a new query.
  1. Click **Execute query** to build a chart.

      You can [add](#add-to-dashboard) the chart to the [dashboard](../../monium/concepts/visualization/dashboard.md) as a [widget](../../monium/concepts/visualization/widget.md).

{% endlist %}