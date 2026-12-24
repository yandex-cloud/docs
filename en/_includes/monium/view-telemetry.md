{% list tabs group=instructions %}

- {{ monium-name }} UI {#console}

  1. On the [{{ monium-name }}]({{ link-monium }}) home page, hover over ![alt](../../_assets/console-icons/compass.svg) **Explore** on the left and select the correct data type section:

      {% list tabs group=monium_telemetry_type %}

      - Metrics {#metrics}

        {% include [view-telemetry-common-steps](view-telemetry-common-steps.md) %}

        ![image](../../_assets/monium/petclinic-metrics.png)

        More on [metrics](../../monium/metrics/metric-explorer.md).

      - Logs {#logs}

        {% include [view-telemetry-common-steps](view-telemetry-common-steps.md) %}

        ![image](../../_assets/monium/petclinic-logs.png)

        More on [logs](../../monium/logs/logs-explorer.md).

      - Traces {#traces}

        {% include [view-telemetry-common-steps](view-telemetry-common-steps.md) %}

        ![image](../../_assets/monium/petclinic-traces.png)

        More on [traces](../../monium/traces/operations/traces-explorer.md).

      {% endlist %}

  1. To view information about the data shard, select **Shards** on the left and then, the shard with your service name.

{% endlist %}