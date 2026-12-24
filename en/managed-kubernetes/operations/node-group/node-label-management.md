---
alternate:
  - href: en/managed-kubernetes/operations/node-group/node-label-management.md
    type: text/markdown
    title: Markdown version
---
# Managing {{ k8s }} node labels

{% include [node-vm-explained](../../../_includes/managed-kubernetes/node-vm-explained.md) %}

{% include [node-vm-manipulation-warning](../../../_includes/managed-kubernetes/node-vm-manipulation-warning.md) %}

## Restrictions for {{ k8s }} label names and values {#restrictions}

[{{ k8s }} labels](../../concepts/index.md#node-labels) are `key:value` pairs.

{% include [k8s-labels-restrictions-nodes](../../../_includes/managed-kubernetes/k8s-labels-restrictions-nodes.md) %}

## Adding {{ k8s }} labels when creating a node group {#node-group-creation}

You can add {{ k8s }} labels to all {{ managed-k8s-name }} nodes in a [node group](../../concepts/index.md#node-group) at once. To do this, specify the labels in the `node_labels` parameter when [creating a {{ managed-k8s-name }} node group](../../operations/node-group/node-group-create.md).

1. Create a [{{ managed-k8s-name }} cluster](../../concepts/index.md#kubernetes-cluster).

   You can use an existing {{ managed-k8s-name }} cluster or [create a new one](../kubernetes-cluster/kubernetes-cluster-create.md).

1. Create a node group with {{ k8s }} labels:

   {% list tabs group=instructions %}

   - Management console {#console}

     1. In the [management console]({{ link-console-main }}), select the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) where you created the {{ managed-k8s-name }} cluster.
     1. [Navigate]({{ link-console-main }}/link/managed-kubernetes) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
     1. Select the {{ managed-k8s-name }} cluster to create a node group for.
     1. Navigate to the **{{ ui-key.yacloud.k8s.cluster.switch_cluster-overview }}** tab and select the **{{ ui-key.yacloud.k8s.nodes.label_node-groups }}** section. Click **{{ ui-key.yacloud.k8s.cluster.node-groups.button_create }}**. If the group type selection menu opens, select ![cloud](../../../_assets/console-icons/cloud.svg) **{{ ui-key.yacloud.k8s.nodes.button_create-ng }}**.
     1. Enter a name for the {{ managed-k8s-name }} node group.
     1. In the **{{ ui-key.yacloud.k8s.node-groups.create.field_node-version }}** field, select the {{ k8s }} version for the {{ managed-k8s-name }} nodes.
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_scale }}**:
        * Select the scaling policy type.
        * Specify the number of nodes in the {{ managed-k8s-name }} node group.
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_deploy }}**, specify the maximum number of [VMs](../../../compute/concepts/vm.md) by which you can exceed or reduce the {{ managed-k8s-name }} group size.
     1. Under **{{ ui-key.yacloud.compute.instances.create.section_platform }}**:
        * Select a [platform](../../../compute/concepts/vm-platforms.md).
        * Specify the required number of vCPUs, [guaranteed vCPU performance](../../../compute/concepts/performance-levels.md), and the amount of RAM.
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_disk }}**:
        * Specify the {{ managed-k8s-name }} node **{{ ui-key.yacloud.k8s.node-groups.create.field_disk-type }}**:
          * `{{ ui-key.yacloud.k8s.node-group.overview.label_network-hdd }}`: Standard network drive; HDD network block storage.
          * `{{ ui-key.yacloud.k8s.node-group.overview.label_network-ssd }}`: Fast network drive; SSD network block storage.
          * `{{ ui-key.yacloud.k8s.node-group.overview.label_network-ssd-nonreplicated }}`: Network drive with enhanced performance achieved by eliminating redundancy. You can only change the size of this disk type in 93 GB increments.
          * `{{ ui-key.yacloud.k8s.node-group.overview.label_network-ssd-io-m3 }}`: Network drive with the same performance specifications as `{{ ui-key.yacloud.k8s.node-group.overview.label_network-ssd-nonreplicated }}`, plus redundancy. You can only change the size of this disk type in 93 GB increments.
        * Specify the {{ managed-k8s-name }} node [disk](../../../compute/concepts/disk.md) size.
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_network }}**:
        * In the **{{ ui-key.yacloud.k8s.node-groups.create.field_address-type }}** field, select the IP address assignment method:
          * `{{ ui-key.yacloud.k8s.node-groups.create.switch_auto }}` to assign random [IP addresses](../../../vpc/concepts/address.md) from the {{ yandex-cloud }} address pool to the nodes.
          * `{{ ui-key.yacloud.k8s.node-groups.create.switch_none }}`: Do not assign public IP addresses.
        * Specify how {{ managed-k8s-name }} nodes should be placed across the [availability zones](../../../overview/concepts/geo-scope.md) and [networks](../../../vpc/concepts/network.md#network).
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_access }}**, specify the credentials to access the {{ managed-k8s-name }} node:
        * In the **{{ ui-key.yacloud.compute.instances.create.field_user }}** field, enter a username.
        * In the **{{ ui-key.yacloud.compute.instances.create.field_key }}** field, paste the contents of the [public key](../../operations/node-connect-ssh.md#creating-ssh-keys) file.
     1. Under **{{ ui-key.yacloud.k8s.clusters.create.section_maintenance }}**:
        * In the **{{ ui-key.yacloud.k8s.MaintenanceSection.maintenance-window-field-with-none-option_tx5Wn }}** field, select your preferred [maintenance](../../concepts/release-channels-and-updates.md#updates) window:
          * `{{ ui-key.yacloud.k8s.clusters.create.value_maintenance-disabled }}`: Automatic updates disabled.
          * `{{ ui-key.yacloud.k8s.clusters.create.value_maintenance-anytime }}`: Updates allowed at any time.
          * `{{ ui-key.yacloud.k8s.clusters.create.value_maintenance-daily }}`: Specify the start point and duration of the UTC time interval during which the update will start. This setting is not related to the update duration or its completion time.
          * `{{ ui-key.yacloud.k8s.clusters.create.value_maintenance-weekly }}`: Specify the day, start point, and duration of the UTC time interval during which the update will start. This setting is not related to the update duration or its completion time.
     1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_additional }}**:
        * In the **{{ ui-key.yacloud.k8s.node-groups.create.field_node-labels }}** field, click **{{ ui-key.yacloud.k8s.node-groups.create.button_add-node-label }}** and specify its key and value. Add multiple labels if needed.
     1. Click **{{ ui-key.yacloud.common.create }}**.

   - CLI {#cli}

     Create a {{ managed-k8s-name }} node group:

     ```bash
     yc managed-kubernetes node-group create \
      --name k8s-labels-node \
      --cluster-name k8s-labels \
      --disk-type network-ssd \
      --fixed-size 1 \
      --node-labels environment=production,apps/tier=backend
     ```

     Where:

     * `--name`: {{ managed-k8s-name }} node group name.
     * `--cluster-name`: Name of the {{ managed-k8s-name }} cluster to create the node group in.
     * `--disk-type`: [Disk type](../../../compute/concepts/disk.md) on the {{ managed-k8s-name }} node.
     * `--fixed-size`: Number of {{ managed-k8s-name }} nodes in the group.
     * `--node-labels`: {{ managed-k8s-name }} node labels. You can specify multiple labels separated by commas.

     Result:

     ```text
     done (2m19s)
     id: catkuapro07e********
     cluster_id: abcsk1s2f3fm********
     created_at: "2020-09-24T13:32:24Z"
     name: k8s-labels-node
     status: RUNNING
     node_template:
       platform_id: standard-v2
       resources_spec:
         memory: "4294967296"
         cores: "2"
         core_fraction: "100"
       boot_disk_spec:
         disk_type_id: network-ssd
         disk_size: "103079215104"
       v4_address_spec: {}
       scheduling_policy: {}
     scale_policy:
       fixed_scale:
         size: "1"
     allocation_policy:
       locations:
       - zone_id: {{ region-id }}-a
         subnet_id: e9bm87gkjd81********
     deploy_policy:
       max_expansion: "3"
     instance_group_id: cl1v2gh33j1c********
     node_version: "1.17"
     version_info:
       current_version: "1.17"
     maintenance_policy:
       auto_upgrade: true
       auto_repair: true
       maintenance_window:
         anytime: {}
     node_labels:
       apps/tier: backend
       environment: production
     ```

   - {{ TF }} {#tf}

     {% note warning %}

     A {{ managed-k8s-name }} node group will be recreated.

     {% endnote %}

     1. Open the current configuration file describing the {{ managed-k8s-name }} node group.

        For more on how to create such a file, see [{#T}](node-group-create.md).
     1. Add the `node_labels` property to the {{ managed-k8s-name }} node group description:

        ```hcl
        resource "yandex_kubernetes_node_group" "<node_group_name>" {
          cluster_id = yandex_kubernetes_cluster.<cluster_name>.id
          ...
          node_labels = {
            "<label_1>" = "<value_1>"
            "<label_2>" = "<value_2>"
            ...
          }
        }
        ```

     1. Make sure the configuration files are correct.

        {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

     1. Confirm resource changes.

        {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

        {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-nodes.md) %}

        For more information, see [this {{ TF }} provider guide]({{ tf-provider-k8s-nodegroup }}).

   - API {#api}

     To create a {{ managed-k8s-name }} node group, use the [create](../../managed-kubernetes/api-ref/NodeGroup/create.md) REST API method for the [NodeGroup](../../managed-kubernetes/api-ref/NodeGroup/) resource or the [NodeGroupService/Create](../../managed-kubernetes/api-ref/grpc/NodeGroup/create.md) gRPC API call.

   {% endlist %}

1. Get information about the created node group with {{ k8s }} labels:

   {% list tabs group=instructions %}

   - Management console {#console}

     1. In the [management console]({{ link-console-main }}), select the folder where you created the {{ managed-k8s-name }} cluster.
     1. [Navigate]({{ link-console-main }}/link/managed-kubernetes) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
     1. Select the {{ managed-k8s-name }} cluster where you created the node group.
     1. Navigate to the **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** tab, then to **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_nodes }}**.
     1. Select one of the {{ managed-k8s-name }} nodes.
     1. The **{{ ui-key.yacloud.k8s.node.overview.label_labels }}** tab lists the system and user {{ k8s }} node labels.

   - CLI {#cli}

     1. {% include [Install and configure kubectl](../../../_includes/managed-kubernetes/kubectl-install.md) %}
     1. View all the nodes in a {{ managed-k8s-name }} cluster:

        ```bash
        kubectl get nodes
        ```

        Result:

        ```bash
        NAME                        STATUS   ROLES    AGE  VERSION
        catkuapro07e********-hgjd   Ready    <none>   1h   v1.17.8
        catkuapro07e********-lskc   Ready    <none>   1h   v1.17.8
        ```

     1. Get information about the {{ managed-k8s-name }} cluster node:

        ```bash
        kubectl describe node catkuapro07e********-hgjd
        ```

        Result:

        ```bash
        Name:               catkuapro07e********-hgjd
        Roles:              <none>
        Labels:             apps/tier=backend
                            beta.kubernetes.io/arch=amd64
                            beta.kubernetes.io/instance-type=standard-v2
                            beta.kubernetes.io/os=linux
                            environment=production
                            failure-domain.beta.kubernetes.io/zone={{ region-id }}-a
                            kubernetes.io/arch=amd64
                            kubernetes.io/hostname=catkuapro07e********-hgjd
                            kubernetes.io/os=linux
                            node.kubernetes.io/kube-proxy-ds-ready=true
                            node.kubernetes.io/masq-agent-ds-ready=true
                            node.kubernetes.io/node-problem-detector-ds-ready=true
                            yandex.cloud/node-group-id=catkuapro07e********
                            yandex.cloud/pci-topology=k8s
                            yandex.cloud/preemptible=false
        ```

   - API {#api}

     To view information about a {{ managed-k8s-name }} node, use the [list](../../managed-kubernetes/api-ref/NodeGroup/list.md) REST API method for the [NodeGroup](../../managed-kubernetes/api-ref/NodeGroup/) resource or the [NodeGroupService/List](../../managed-kubernetes/api-ref/grpc/NodeGroup/list.md) gRPC API call.

   {% endlist %}

## Adding a {{ k8s }} label to an existing node group {#assign-label}

Adding {{ k8s }} labels does not result in recreation of a node group.

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  To add a {{ k8s }} label to an existing node group, run this command:

  ```bash
  {{ yc-k8s }} node-group add-node-labels \
     --id <node_group_ID> \
     --labels <key>=<value>, ...
  ```

  The command contains the following parameters:

  * `--id`: Node group ID. You can [get it with the list](node-group-list.md#list) of node groups in the {{ managed-k8s-name }} cluster.
  * `--labels`: {{ k8s }} labels in `<key>=<value>` format. You can specify one or multiple labels separated by commas.

- {{ TF }} {#tf}

  To add a {{ k8s }} label to an existing node group:

  1. Open the current {{ TF }} configuration file describing the {{ managed-k8s-name }} node group.

     For more on how to create such a file, see [{#T}](node-group-create.md).

  1. In the node group description, add the `node_labels` section:

     ```hcl
     resource "yandex_kubernetes_node_group" "<node_group_name>" {
       ...
       node_labels {
         "<label_name>" = "<label_value>"
         ...
       }
       ...
     }
     ```

     You can add multiple labels by specifying each label in a separate line.

  1. Make sure the configuration files are correct.

     {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

  1. Confirm resource changes.

     {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

     {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-nodes.md) %}

     For more information, see [this {{ TF }} provider guide]({{ tf-provider-k8s-nodegroup }}).

- API {#api}

  {% include [api-parameters-case](../../../_includes/managed-kubernetes/api-parameters-case.md) %}

  To add a {{ k8s }} label to an existing node group, use the [update](../../managed-kubernetes/api-ref/NodeGroup/update.md) REST API method for the [NodeGroup](../../managed-kubernetes/api-ref/NodeGroup/) resource or the [NodeGroupService/Update](../../managed-kubernetes/api-ref/grpc/NodeGroup/update.md) gRPC API call, and provide the following in the request:

  * {{ k8s }} labels in the `nodeLabels` parameter.
  * `nodeLabels` parameter to update in the `updateMask` parameter.

  {% include [Note API updateMask](../../../_includes/note-api-updatemask.md) %}

{% endlist %}

## Removing a {{ k8s }} label from a node group {#remove-label}

Removing {{ k8s }} labels does not result in recreation of a node group.

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  To remove a {{ k8s }} label from a node group, run this command:

  ```bash
  {{ yc-k8s }} node-group remove-node-labels \
     --id <node_group_ID> \
     --labels <label_key>, ...
  ```

  The command contains the following parameters:

  * `--id`: Node group ID. You can [get it with the list](node-group-list.md#list) of node groups in the {{ managed-k8s-name }} cluster.
  * `--labels`: Keys of the {{ k8s }} labels to remove. You can specify one or multiple labels separated by commas.

- {{ TF }} {#tf}

  To remove a {{ k8s }} label from a node group:

  1. Open the current {{ TF }} configuration file describing the {{ managed-k8s-name }} node group.

     For more on how to create such a file, see [{#T}](node-group-create.md).

  1. In the node group description, remove the {{ k8s }} labels you no longer need from `node_labels`.

  1. Make sure the configuration files are correct.

     {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

  1. Confirm resource changes.

     {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

     {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-nodes.md) %}

     For more information, see [this {{ TF }} provider guide]({{ tf-provider-k8s-nodegroup }}).

- API {#api}

  {% include [api-parameters-case](../../../_includes/managed-kubernetes/api-parameters-case.md) %}

  To remove a {{ k8s }} label from a node group, use the [update](../../managed-kubernetes/api-ref/NodeGroup/update.md) REST API method for the [NodeGroup](../../managed-kubernetes/api-ref/NodeGroup) resource or the [NodeGroupService/Update](../../managed-kubernetes/api-ref/grpc/NodeGroup/update.md) gRPC API call, and provide the following in the request:

  * New list of {{ k8s }} labels in the `nodeLabels` parameter. If you want to remove all the labels, provide `"nodeLabels": {}` in your request.
  * `nodeLabels` parameter to update in the `updateMask` parameter.

  {% include [Note API updateMask](../../../_includes/note-api-updatemask.md) %}

{% endlist %}
