#### How can I monitor the {{ managed-k8s-name }} cluster state? {#monitoring}

[Get cluster statistics](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-get-stats.md). You can find the description of the available cluster metrics in [this reference](../../managed-kubernetes/metrics.md).

{% include [logs](../logs.md) %}


#### Can I save logs myself? {#auto-logging}

For log collection and storage, use [Fluent Bit](../../managed-kubernetes/tutorials/fluent-bit-logging.md).


#### Can I use {{ cloud-logging-full-name }} for viewing logs? {#master-logging}

Yes, you can. To do this, set up sending logs to [{{ cloud-logging-name }}](../../logging/migration-to-monium.md) when [creating](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-create.md) or [updating](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-update.md) a [{{ managed-k8s-name }} cluster](../../managed-kubernetes/concepts/index.md#kubernetes-cluster). This setting is only available in the CLI, {{ TF }}, and API.
