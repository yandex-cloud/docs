---
title: Migrating {{ CH }} cluster hosts to a different availability zone
description: Follow this guide to migrate {{ CH }} cluster hosts to a different availability zone.
alternate:
  - href: en/managed-clickhouse/operations/host-migration.md
    type: text/markdown
    title: Markdown version
---

# Migrating {{ CH }} cluster hosts to a different availability zone


{{ CH }} and {{ ZK }} hosts of a {{ mch-name }} cluster reside in {{ yandex-cloud }} [availability zones](../../overview/concepts/geo-scope.md). Follow this guide to migrate {{ CH }} and {{ ZK }} hosts to a different availability zone. If you want to migrate hosts with built-in {{ CK }}, contact [support]({{ link-console-support }}).

## Migrating {{ CH }} hosts {#clickhouse-hosts}

1. Make sure the migration will only move [replicated tables](../concepts/replication.md#replicated-tables) on the `ReplicatedMergeTree` family engine.

   Non-replicated tables will be lost during migration.

1. If the cluster does not have a coordination service, [enable](update.md#enable-coordination) one. Without a coordination service, you will not be able to add new hosts to [shards](../concepts/sharding.md) and perform migration. If your cluster uses built-in {{ CK }}, you only need to enable the coordination service for the production environment.
1. [Create a subnet](../../vpc/operations/subnet-create.md) in your target availability zone.
1. Add a host to your cluster:

   {% list tabs group=instructions %}

   - Management console {#console}

      1. In the [management console]({{ link-console-main }}), select the folder containing the cluster.
      1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
      1. Click the name of the cluster you need, and then go to **Cluster** → **{{ ui-key.yacloud.mdb.cluster.hosts.label_title }}**.
      1. Click **{{ ui-key.yacloud.mdb.cluster.hosts.action_add-host }}**.
      1. Specify the following host settings:

         * Target availability zone for your hosts.
         * New subnet.
         * To make the host accessible from outside {{ yandex-cloud }}, select **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}**.

      1. Click **{{ ui-key.yacloud.mdb.hosts.dialog.button_choose }}**.

   - CLI {#cli}

      {% include [cli-install](../../_includes/cli-install.md) %}

      {% include [default-catalogue](../../_includes/default-catalogue.md) %}

      Run this command:

      ```bash
      {{ yc-mdb-ch }} hosts add \
         --cluster-name <cluster_name> \
         --host type=clickhouse,`
               `zone-id=<availability_zone>,`
               `subnet-id=<new_subnet_ID>,`
               `assign-public-ip=<allow_public_access_to_host>
      ```

      You can get the cluster name with the [list of clusters in the folder](cluster-list.md#list-clusters). In the `zone-id` argument, specify the target availability zone for your hosts.

   
   - {{ TF }} {#tf}

      1. In the {{ TF }} infrastructure configuration file, add a new {{ CH }} host to the `hosts` section:

         ```hcl
         resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
           ...
           hosts = {
             ...
             <host_name> = {
               type             = "CLICKHOUSE"
               zone             = "<availability_zone>"
               subnet_id        = "<new_subnet_ID>"
               assign_public_ip = <allow_public_access_to_host>
               shard_name       = "<shard_name>"
             }
           }
         }
         ```

         In the `zone` argument, specify the target availability zone for your hosts.

      1. Make sure the settings are correct.

         {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

      1. Confirm updating the resources.

         {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


   - REST API {#api}

      1. [Get an IAM token for API authentication](../api-ref/authentication.md) and place it in an environment variable:

         {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

      1. Call the [Cluster.AddHosts](../api-ref/Cluster/addHosts.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

         ```bash
         curl \
             --request POST \
             --header "Authorization: Bearer $IAM_TOKEN" \
             --header "Content-Type: application/json" \
             --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters/<cluster_ID>/hosts:batchCreate' \
             --data '{
                       "hostSpecs": [
                         {
                           "type": "CLICKHOUSE",
                           "zoneId": "<availability_zone>",
                           "subnetId": "<subnet_ID>",
                           "assignPublicIp": <allow_public_access_to_host>
                         }
                       ]
                     }'
         ```

         Where `hostSpecs` is the array of settings for the new hosts. Each array element contains the configuration for a single host and has the following structure:

         * `type`: Host type, which is always `CLICKHOUSE` for {{ CH }} hosts.
         * `zoneId`: Availability zone.
         * `subnetId`: Subnet ID.
         * `assignPublicIp`: Internet access to the host via a public IP address, `true` or `false`.

         You can get the cluster ID with the [list of clusters in the folder](./cluster-list.md#list-clusters).

      1. View the [server response](../api-ref/Cluster/addHosts.md#yandex.cloud.operation.Operation) to make sure your request was successful.

   - gRPC API {#grpc-api}

      1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

         {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

      1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
      1. Call the [ClusterService.AddHosts](../api-ref/grpc/Cluster/addHosts.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

         ```bash
         grpcurl \
             -format json \
             -import-path ~/cloudapi/ \
             -import-path ~/cloudapi/third_party/googleapis/ \
             -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
             -rpc-header "Authorization: Bearer $IAM_TOKEN" \
             -d '{
                     "cluster_id": "<cluster_ID>",
                     "host_specs": [
                         {
                             "type": "CLICKHOUSE",
                             "zone_id": "<availability_zone>",
                             "subnet_id": "<subnet_ID>",
                             "assign_public_ip": <allow_public_access_to_host>
                         }
                     ]
                 }' \
             {{ api-host-mdb }}:{{ port-https }} \
             yandex.cloud.mdb.clickhouse.v1.ClusterService.AddHosts
         ```

         Where `host_specs` is the array of settings for the new hosts. Each array element contains the configuration for a single host and has the following structure:

         * `type`: Host type, which is always `CLICKHOUSE` for {{ CH }} hosts.
         * `zone_id`: Availability zone.
         * `subnet_id`: Subnet ID.
         * `assign_public_ip`: Internet access to the host via a public IP address, `true` or `false`.

         You can get the cluster ID with the [list of clusters in the folder](./cluster-list.md#list-clusters).

      1. View the [server response](../api-ref/grpc/Cluster/addHosts.md#yandex.cloud.operation.Operation) to make sure your request was successful.

   {% endlist %}

1. To connect to the database after migration, specify the new host’s FQDN in your backend or client, e.g., in your application code or graphical IDE. Delete the original host's FQDN in the source availability zone.

   You can get this FQDN from the list of hosts in your cluster:

   ```bash
   {{ yc-mdb-ch }} hosts list --cluster-name <cluster_name>
   ```

   You will see the FQDN under `NAME` in the command output. Alternatively, you can connect using a [special FQDN](connect/fqdn.md#auto).

1. Delete the hosts in the source availability zone:

   {% list tabs group=instructions %}

   - Management console {#console}

      1. In the [management console]({{ link-console-main }}), select the folder containing the cluster.
      1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
      1. Click the name of the cluster you need, and then go to **Cluster** → **{{ ui-key.yacloud.mdb.cluster.hosts.label_title }}**.
      1. Click ![image](../../_assets/console-icons/ellipsis.svg) in row with the host in question, select ![image](../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**, and confirm the deletion.

   - CLI {#cli}

      Run the following command for each host:

      ```bash
      {{ yc-mdb-ch }} hosts delete <host_FQDN> --cluster-name <cluster_name>
      ```

      
   - {{ TF }} {#tf}

      1. In your {{ TF }} infrastructure configuration file, delete the {{ CH }} host with the source availability zone from the `hosts` section.
      1. Make sure the settings are correct.

         {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

      1. Type `yes` and press **Enter**.

         {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


   - REST API {#api}

      {% include [delete-hosts-for-migration](../../_includes/mdb/mch/api/delete-hosts-for-migration-rest.md) %}

   - gRPC API {#grpc-api}

      {% include [delete-hosts-for-migration](../../_includes/mdb/mch/api/delete-hosts-for-migration-grpc.md) %}

   {% endlist %}

1. Wait for the cluster state to change to **Alive**. In the management console, [go]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**. You can check the cluster state in the **{{ ui-key.yacloud.mdb.clusters.column_availability }}** column.

## Migrating {{ ZK }} hosts {#zookeeper-hosts}

1. [Create a subnet](../../vpc/operations/subnet-create.md) in your target availability zone.
1. Add a host to your cluster:

   {% list tabs group=instructions %}

   - Management console {#console}

      1. In the [management console]({{ link-console-main }}), select the folder containing the cluster.
      1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
      1. Click the name of the cluster you need, and then go to **Cluster** → **{{ ui-key.yacloud.mdb.cluster.hosts.label_title }}**.
      1. Click **{{ ui-key.yacloud.mdb.cluster.hosts.button_add-zookeeper }}**.
      1. Specify the new subnet and the availability zone to move the hosts to.
      1. Click **{{ ui-key.yacloud.mdb.hosts.dialog.button_choose }}**.

   - CLI {#cli}

      {% include [cli-install](../../_includes/cli-install.md) %}

      {% include [default-catalogue](../../_includes/default-catalogue.md) %}

      Run this command:

      ```bash
      {{ yc-mdb-ch }} hosts add \
         --cluster-name <cluster_name> \
         --host type=zookeeper,`
               `zone-id=<availability_zone>,`
               `subnet-id=<new_subnet_ID>,`
               `assign-public-ip=<allow_public_access_to_host>
      ```

      You can get the cluster name with the [list of clusters in the folder](cluster-list.md#list-clusters). In the `zone-id` argument, specify the target availability zone for your hosts.

   
   - {{ TF }} {#tf}

      1. In the {{ TF }} infrastructure configuration file, add a new {{ ZK }} host to the `hosts` section:

         ```hcl
         resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
           ...
           hosts = {
             ...
             <host_name> = {
               type      = "ZOOKEEPER"
               zone      = "<availability_zone>"
               subnet_id = "<new_subnet_ID>"
             }
           }
         }
         ```

         In the `zone` parameter, specify the target availability zone for your hosts.

      1. Make sure the settings are correct.

         {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

      1. Confirm updating the resources.

         {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


   - REST API {#api}

      1. [Get an IAM token for API authentication](../api-ref/authentication.md) and place it in an environment variable:

         {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

      1. Call the [Cluster.AddHosts](../api-ref/Cluster/addHosts.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

         ```bash
         curl \
             --request POST \
             --header "Authorization: Bearer $IAM_TOKEN" \
             --header "Content-Type: application/json" \
             --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters/<cluster_ID>/hosts:batchCreate' \
             --data '{
                       "hostSpecs": [
                         {
                           "type": "ZOOKEEPER",
                           "zoneId": "<availability_zone>",
                           "subnetId": "<subnet_ID>",
                           "assignPublicIp": <allow_public_access_to_host>
                         }
                       ]
                     }'
         ```

         Where `hostSpecs` is the array of settings for the new host. Each array element contains the configuration for a single host and has the following structure:

         * `type`: Host type, `ZOOKEEPER`.
         * `zoneId`: Availability zone.
         * `subnetId`: Subnet ID.
         * `assignPublicIp`: Internet access to the host via a public IP address, `true` or `false`.

         You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

      1. Check the [server response](../api-ref/Cluster/addHosts.md#yandex.cloud.operation.Operation) to make sure your request was successful.

   - gRPC API {#grpc-api}

      1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

         {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

      1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
      1. Call the [ClusterService.AddHosts](../api-ref/grpc/Cluster/addHosts.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

         ```bash
         grpcurl \
             -format json \
             -import-path ~/cloudapi/ \
             -import-path ~/cloudapi/third_party/googleapis/ \
             -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
             -rpc-header "Authorization: Bearer $IAM_TOKEN" \
             -d '{
                     "cluster_id": "<cluster_ID>",
                     "host_specs": [
                         {
                             "type": "ZOOKEEPER",
                             "zone_id": "<availability_zone>",
                             "subnet_id": "<subnet_ID>",
                             "assign_public_ip": <allow_public_access_to_host>
                         }
                     ]
                 }' \
             {{ api-host-mdb }}:{{ port-https }} \
             yandex.cloud.mdb.clickhouse.v1.ClusterService.AddHosts
         ```

         Where `host_specs` is the array of settings for the new hosts. Each element of the `host_specs` array contains settings for a single host and has the following structure:

         * `type`: `ZOOKEEPER` host type.
         * `zone_id`: Availability zone.
         * `subnet_id`: Subnet ID.
         * `assign_public_ip`: Internet access to the host via a public IP address, `true` or `false`.

         You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

      1. View the [server response](../api-ref/grpc/Cluster/addHosts.md#yandex.cloud.operation.Operation) to make sure your request was successful.

   {% endlist %}

1. Delete the hosts in the source availability zone:

   {% list tabs group=instructions %}

   - Management console {#console}

      1. In the [management console]({{ link-console-main }}), select the folder containing the cluster.
      1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
      1. Click the name of the cluster you need, and then go to **Cluster** → **{{ ui-key.yacloud.mdb.cluster.hosts.label_title }}**.
      1. Click ![image](../../_assets/console-icons/ellipsis.svg) in row with the host in question, select ![image](../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**, and confirm the deletion.

   - CLI {#cli}

      Run the following command for each host:

      ```bash
      {{ yc-mdb-ch }} hosts delete <host_FQDN> --cluster-name <cluster_name>
      ```

   
   - {{ TF }} {#tf}

      1. In your {{ TF }} infrastructure configuration file, delete the {{ ZK }} host with the source availability zone from the `hosts` section.
      1. Make sure the settings are correct.

         {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

      1. Type `yes` and press **Enter**.

         {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

   
   - REST API {#api}

      {% include [delete-hosts-for-migration](../../_includes/mdb/mch/api/delete-hosts-for-migration-rest.md) %}

   - gRPC API {#grpc-api}

      {% include [delete-hosts-for-migration](../../_includes/mdb/mch/api/delete-hosts-for-migration-grpc.md) %}

   {% endlist %}

1. Wait for the cluster state to change to **Alive**. In the management console, [go]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**. You can check the cluster state in the **{{ ui-key.yacloud.mdb.clusters.column_availability }}** column.

{% include [migration-in-data-transfer](../../_includes/data-transfer/migration-in-data-transfer.md) %}

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
