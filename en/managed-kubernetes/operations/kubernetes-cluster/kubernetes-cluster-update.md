---
title: How to update a {{ managed-k8s-name }} cluster
description: Follow this guide to update a {{ managed-k8s-name }} cluster.
alternate:
  - href: en/managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-update.md
    type: text/markdown
    title: Markdown version
---

# Updating a {{ managed-k8s-name }} cluster

{% include [yc-cluster-list](../../../_includes/managed-kubernetes/cluster-list.md) %}

## Updating a {{ managed-k8s-name }} cluster {#update-cluster}

{% note warning %}

You can only assign a [public IP address](../../../vpc/concepts/address.md#public-addresses) when [creating](kubernetes-cluster-create.md) a {{ managed-k8s-name }} cluster. You cannot assign a public IP address to an existing cluster.

{% endnote %}

You can change the following parameters of a [{{ managed-k8s-name }} cluster](../../concepts/index.md#kubernetes-cluster):
* Name.
* Description.
* [Service accounts](../../../iam/operations/sa/create.md).
* [Resource configuration](../../concepts/index.md#master-resources) for the master.
* [{{ k8s }} version](../../concepts/release-channels-and-updates.md).
* List of [security groups](../connect/security-groups.md).

  {% note alert %}

  Do not delete security groups associated with a running {{ managed-k8s-name }} cluster as this may disrupt its operation and result in data loss.

  {% endnote %}

* [Updates](../../concepts/release-channels-and-updates.md#updates) policy.
* Cluster network settings.

  {% note warning %}

  * If you change the subnet mask for a running {{ managed-k8s-name }} cluster, it may run out of CIDR blocks. In this case, you will not be able to deploy [pods](../../concepts/index.md#pod) on new node groups.
  * After changing the subnet mask, you must recreate the cluster node groups.

  {% endnote %}

  {% include [cluster-multi-cidr-note](../../../_includes/managed-kubernetes/cluster-multi-cidr-note.md) %}

* Settings for sending logs to [{{ cloud-logging-full-name }}](../../../logging/migration-to-monium.md).

Learn how to change a cluster [availability zone](../../../overview/concepts/geo-scope.md) in [{#T}](../../tutorials/migration-to-an-availability-zone.md).

{% list tabs group=instructions %}

- Management console {#console}

  To update a {{ managed-k8s-name }} cluster:
  1. Open **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}** in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) where you want to update the {{ managed-k8s-name }} cluster.
  1. In the {{ managed-k8s-name }} cluster row, click ![ellipsis](../../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Change the parameters in the window that opens.
  1. Click **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  To update a {{ managed-k8s-name }} cluster:
  1. View the description of the CLI command for updating a {{ managed-k8s-name }} cluster:

     ```bash
     {{ yc-k8s }} cluster update --help
     ```

  1. Run the command after providing the list of settings you want to update (not all settings are listed in the example below):

     ```bash
     {{ yc-k8s }} cluster update <Managed_Service_for_Kubernetes_cluster_name> \
       --new-name <new_name_for_Managed_Service_for_Kubernetes_cluster> \
       --description <Managed_Service_for_Kubernetes_cluster_description> \
       --service-account-id <ID_of_service_account_for_resources> \
       --service-account-name <name_of_service_account_for_resources> \
       --node-service-account-id <ID_of_service_account_for_{{ k8s }}_nodes> \
       --security-group-ids <list_of_security_group_IDs> \
       --master-logging enabled=<send_logs>,`
           `log-group-id=<log_group_ID>,`
           `folder-id=<folder_ID>,`
           `kube-apiserver-enabled=<send_kube-apiserver_logs>,`
           `cluster-autoscaler-enabled=<send_cluster-autoscaler_logs>,`
           `events-enabled=<send_{{ k8s }}_events>`
           `audit-enabled=<send_audit_events>
     ```

     Where:
     * `--new-name`: {{ managed-k8s-name }} cluster name.
     * `--description`: {{ managed-k8s-name }} cluster description.
     * `--service-account-id`, `--service-account-name`: Service account for managing the {{ managed-k8s-name }} cluster.
     * `--node-service-account-id`, `--node-service-account-name`: Service account for managing the {{ managed-k8s-name }} nodes.
     * `--security-group-ids`: {{ managed-k8s-name }} cluster security groups.

       {% include [security-groups-alert](../../../_includes/managed-kubernetes/security-groups-alert.md) %}

     * `--master-logging`: Sending logs to [{{ cloud-logging-full-name }}](../../../logging/migration-to-monium.md):

       {% include [master-logging-cli-description.md](../../../_includes/managed-kubernetes/master-logging-cli-description.md) %}

       {% include [note-master-logging-sa](../../../_includes/managed-kubernetes/note-master-logging-sa.md) %}

       {% include [note-master-logging-log-group](../../../_includes/managed-kubernetes/note-master-logging-log-group.md) %}

     * `--version`: {{ k8s }} version.
     * `--latest-revision`: Get all available updates for the current [{{ managed-k8s-name }} master](../../concepts/index.md#master) version.
     * `--auto-upgrade`: Manage automatic {{ managed-k8s-name }} cluster updates.
     * Managing the maintenance window:
       * `--anytime-maintenance-window`: Update at any time.
       * `--daily-maintenance-window`: Set the start point and duration of the time interval in UTC during which the update will start.
       * `--weekly-maintenance-window`: Set the day, start point, and duration of the UTC time interval during which the update will start.

         These settings are not related to the update duration or its completion time.

         {% include [update time](../../../_includes/managed-kubernetes/note-update-time.md) %}

- {{ TF }} {#tf}

  To update a {{ managed-k8s-name }} cluster:
  1. Open the current configuration file with the {{ managed-k8s-name }} cluster description.

     For more on how to create such a file, see [{#T}](kubernetes-cluster-create.md).
  1. Edit the required parameters in the {{ managed-k8s-name }} cluster description.

     To edit the settings for sending logs to [{{ cloud-logging-full-name }}](../../../logging/migration-to-monium.md), update the `master_logging` section parameters. If there is no such section, create one.

     {% include [master-logging-tf.md](../../../_includes/managed-kubernetes/master-logging-tf.md) %}

     Where:

     {% include [master-logging-tf-description.md](../../../_includes/managed-kubernetes/master-logging-tf-description.md) %}

       {% include [note-master-logging-sa](../../../_includes/managed-kubernetes/note-master-logging-sa.md) %}

       {% include [note-master-logging-log-group](../../../_includes/managed-kubernetes/note-master-logging-log-group.md) %}

  1. Make sure the configuration files are correct.

     {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

  1. Confirm resource changes.

     {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

     {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-cluster.md) %}

     For more information, see [this {{ TF }} provider guide]({{ tf-provider-k8s-cluster }}).

- API {#api}

  To update the {{ managed-k8s-name }} cluster parameters, use the [update](../../managed-kubernetes/api-ref/Cluster/update.md) REST API method for the [Cluster](../../managed-kubernetes/api-ref/Cluster/) resource or the [ClusterService/Update](../../managed-kubernetes/api-ref/grpc/Cluster/update.md) gRPC API call.

  To edit the settings for sending logs to {{ cloud-logging-name }}, update their values in the `masterSpec.masterLogging` parameter for the REST API, or `master_spec.master_logging`, for the gRPC API.

  {% include [note-master-logging-sa](../../../_includes/managed-kubernetes/note-master-logging-sa.md) %}

{% endlist %}

## Managing {{ managed-k8s-name }} cluster cloud labels {#manage-label}

You can perform the following actions with [{{ managed-k8s-name }} cluster cloud labels](../../concepts/index.md#cluster-labels):

* [Add](#add-label)
* [Edit](#update-label)
* [Delete](#remove-label)

### Adding a cloud label {#add-label}

{% list tabs group=instructions %}

- Management console {#console}

    1. Open **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}** in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) containing the {{ managed-k8s-name }} cluster.
    1. In the {{ managed-k8s-name }} cluster row, click ![ellipsis](../../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
    1. In the **{{ ui-key.yacloud.component.label-set.label_labels }}** field, click **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
    1. Enter the key and value, and press **Enter**.
    1. Click **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  Run this command:

  ```bash
  yc managed-kubernetes cluster add-labels k8s-demo --labels new_label=test_label
  ```

  Result:

  ```text
  done (1s)
  id: abcd123ef4gh********
  folder_id: l1m01nopqr1s********
  ...
  description: My test {{ k8s }} cluster
  labels:
    new_label: test_label
  ...
  ```

{% endlist %}

### Updating a cloud label {#update-label}

{% list tabs group=instructions %}

- Management console {#console}

  To update a cloud label, you will need to remove and recreate it:

    1. Open **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}** in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) containing the {{ managed-k8s-name }} cluster.
    1. In the {{ managed-k8s-name }} cluster row, click ![ellipsis](../../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
    1. In the **{{ ui-key.yacloud.component.label-set.label_labels }}** field, click the cross next to the label to remove it.
    1. Click **{{ ui-key.yacloud.component.label-set.button_add-label }}** and enter a key and/or value for the new label.
    1. Press **Enter** and click **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  Run this command:

  ```bash
  yc managed-kubernetes cluster update k8s-demo --labels test_label=my_k8s_label
  ```

  {% include [labels-rewrite-warning](../../../_includes/labels-rewrite-warning.md) %}

  Result:

  ```text
  done (1s)
  id: abcd123ef4gh********
  folder_id: l1m01nopqr1s********
  ...
  description: My test {{ k8s }} cluster
  labels:
    test_label: my_k8s_label
  ...
  ```

{% endlist %}

### Removing a cloud label {#remove-label}

{% list tabs group=instructions %}

- Management console {#console}

    1. Open **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}** in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) containing the {{ managed-k8s-name }} cluster.
    1. In the {{ managed-k8s-name }} cluster row, click ![ellipsis](../../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
    1. In the **{{ ui-key.yacloud.component.label-set.label_labels }}** field, click the cross next to the label.
    1. Click **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  Run this command:

  ```bash
  yc managed-kubernetes cluster remove-labels k8s-demo --labels test_label
  ```

  Result:

  ```text
  done (1s)
  id: cati493bu7ia********
  folder_id: b1g88tflru0e********
  created_at: "2019-11-20T11:26:36Z"
  name: k8s-demo
  ...
  ```

{% endlist %}

## Updating the master resource configuration {#manage-resources}

{% list tabs group=instructions %}

- Management console {#console}

  1. Open **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}** in the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) where you want to update the {{ managed-k8s-name }} cluster.
  1. In the {{ managed-k8s-name }} cluster row, click ![ellipsis](../../../_assets/console-icons/ellipsis.svg) and select ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Under **{{ ui-key.yacloud.k8s.clusters.create.section_main-cluster }}**, expand the **{{ ui-key.yacloud.k8s.clusters.create.label_master-computing-resources }}** section and select a [resource configuration](../../concepts/index.md#master-resources) for the master.

      {% include [master-autoscale](../../../_includes/managed-kubernetes/master-autoscale.md) %}

      {% include [master-default-config](../../../_includes/managed-kubernetes/master-default-config.md) %}

  1. Click **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Specify the required master resource configuration in the cluster modification command:

  ```bash
  {{ yc-k8s }} cluster update <Managed_Service_for_Kubernetes_cluster_name> \
    --master-scale-policy policy=auto,min-resource-preset-id=<master_host_class>
  ```

  {% include [master-autoscale](../../../_includes/managed-kubernetes/master-autoscale.md) %}

  Result:

  ```text
  done (1s)
  id: abcd123ef4gh********
  folder_id: l1m01nopqr1s********
  ...
  description: My test {{ k8s }} cluster
  master:
    scale_policy:
      auto_scale:
        min_resource_preset_id: <master_host_class>
  ...
  ```

- {{ TF }} {#tf}

  1. Open the current configuration file with the {{ managed-k8s-name }} cluster description.

     For more on how to create such a file, see [{#T}](kubernetes-cluster-create.md).

  1. Add or update [the master computing resource](../../concepts/index.md#master-resources) configuration in the {{ managed-k8s-name }} cluster description in the `scale_policy` section:

     >```hcl
     >resource "yandex_kubernetes_cluster" "<cluster_name>" {
     >  ...
     >  master {
     >    ...
     >    scale_policy {
     >      auto_scale  {
     >        min_resource_preset_id = "<master_host_class>"
     >      }
     >    }
     >  }
     >}
     >```

     {% include [master-autoscale](../../../_includes/managed-kubernetes/master-autoscale.md) %}

  1. Make sure the configuration files are correct.

     {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

  1. Confirm resource changes.

     {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

     {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-cluster.md) %}

     For more information, see [this {{ TF }} provider guide]({{ tf-provider-k8s-cluster }}).

- API {#api}

  To update the master resource configuration, use the [update](../../managed-kubernetes/api-ref/Cluster/update.md) REST API method for the [Cluster](../../managed-kubernetes/api-ref/Cluster/) resource or the [ClusterService/Update](../../managed-kubernetes/api-ref/grpc/Cluster/update.md) gRPC API call and provide the following parameter in the request:

  * `masterSpec.scalePolicy.autoScale.minResourcePresetId`: For REST API.
  * `master_spec.scale_policy.auto_scale.min_resource_preset_id`: For gRPC API.

  {% include [master-autoscale](../../../_includes/managed-kubernetes/master-autoscale.md) %}

{% endlist %}
