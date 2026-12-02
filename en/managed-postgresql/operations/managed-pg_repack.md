---
title: Data repacking in {{ mpg-full-name }}
description: Follow this guide to repack tables and indexes in {{ mpg-name }}.
alternate:
  - href: en/managed-postgresql/operations/managed-pg_repack.md
    type: text/markdown
    title: Markdown version
---

# Data repacking in {{ mpg-name }}

{% note info %}

Before performing operations related to repacking tables and indexes, make sure the repacking capability is enabled in the cluster. If required, [enable](./update.md#change-additional-settings) this option in the cluster settings.

{% endnote %}

Repacking tables and indexes eliminates _data bloat_.


You can view the state of tables and indexes in your [management console]({{ link-console-main }}), the **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}** tab of the cluster management page, or in [{{ monium-full-name }}](../../monium/index.yaml).

[Learn more about monitoring the {{ PG }} cluster state](monitoring.md).

## Getting a list of recommended objects for repacking {#recomendations-repack}

You can only get a list of recommended objects for repacking using the management console.

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. On the page that opens, go to the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_recomendations_vRLWf }}** tab.
    
      The tab displays objects recommended for repacking, i.e., those with the highest level of bloat.

      It shows up to 10 objects per database and up to 1,000 objects for the entire cluster. The list includes only objects with a bloat percentage greater than 5% or a bloat size over 1 GB. You can also [repack objects that are not in the recommended list](#start-repack-not-recommended).

{% endlist %}

### Sorting a list of objects recommended for repacking {#sort-recomendations-repack}

To sort objects recommended for repacking, on the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_recomendations_vRLWf }}** tab, select:

* Under **Object type**, the type of displayed object. Here are available options: **Table**, **Index**, or **All** objects.
* Under **Top by**, the metric to sort objects by. Here are available options: **Size** of bloated data (in bytes) or **Percentage** of bloated data to the total object size.
* Under **Database**, the database housing the objects.

## Getting a list of active repack operations {#active-repack}

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. On the page that opens, go to the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_active-repacks_hjUWj }}** tab.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  To get a list of active repack operations, run this command:

  ```bash
  yc managed-postgresql repack list-running \
    --cluster-name=<cluster_name>
  ```

  Where `kf_cluster_name` is the {{ mkf-name }} cluster name. Instead of the cluster name, you can provide its ID in the `--cluster-id` parameter.

  You can get the cluster name and ID in the with the [list of clusters in the folder](cluster-list.md#list-clusters).

- REST API {#api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Use the [ManagedRepack.ListRunningRepacks](../api-ref/ManagedRepack/listRunningRepacks.md) method and run a request, e.g., through {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-postgresql/v1/clusters/<cluster_ID>:managedRepack_list_running'
      ```

      You can get the cluster ID in the with the [list of clusters in the folder](cluster-list.md#list-clusters).
  1. Check the [server response](../api-ref/ManagedRepack/listRunningRepacks.md#yandex.cloud.mdb.postgresql.v1.ListRunningRepacksResponse) to make sure your request was successful.

- gRPC API {#grpc-api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Call the [ManagedRepackService.ListRunningRepacks](../api-ref/grpc/ManagedRepack/listRunningRepacks.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/postgresql/v1/managed_repack_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.postgresql.v1.ManagedRepackService.ListRunningRepacks
      ```
     
      You can get the cluster ID in the with the [list of clusters in the folder](cluster-list.md#list-clusters).

  1. Check the [server response](../api-ref/grpc/ManagedRepack/listRunningRepacks.md#yandex.cloud.mdb.postgresql.v1.ListRunningRepacksResponse) to make sure your request was successful.

{% endlist %}

## Starting the repack process for a recommended object {#start-repack}

You can start repacking one or more objects. To repack multiple objects, they must be of the same type.

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. On the page that opens, go to the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_recomendations_vRLWf }}** tab.
  1. Select one or more objects to repack and click **{{ ui-key.yacloud.postgresql.DataRepack.TopBloatObjects.action_start-repack_7ccLM }}** at the bottom of the screen.
  1. Confirm starting the repack operation.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. [Get](#recomendations-repack) a list of recommended objects for repacking.
  1. {% include [repack-cli-step](../../_includes/mdb/mpg/repack-cli-step.md) %}

- REST API {#api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. [Get](#recomendations-repack) a list of recommended objects for repacking.
  1. {% include [repack-rest-step](../../_includes/mdb/mpg/repack-rest-step.md) %}  
  1. Check the [server response](../api-ref/ManagedRepack/launchRepack.md#yandex.cloud.mdb.postgresql.v1.LaunchRepackResponse) to make sure your request was successful.

- gRPC API {#grpc-api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. [Get](#recomendations-repack) a list of recommended objects for repacking.
  1. {% include [repack-grpc-step](../../_includes/mdb/mpg/repack-grpc-step.md) %}
  1. Check the [server response](../api-ref/grpc/ManagedRepack/launchRepack.md#yandex.cloud.mdb.postgresql.v1.LaunchRepackResponse) to make sure your request was successful.

{% endlist %}

## Starting the repack process for an object not mentioned in the recommended list {#start-repack-not-recommended}

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. Click **{{ ui-key.yacloud.postgresql.DataRepack.StartRepackFormDialog.action_start-repack_tnJdP }}** in the top-right corner of the page.
  1. Select the type of the object to repack and specify one or more object names.
  1. Click **{{ ui-key.yacloud.postgresql.DataRepack.StartRepackFormDialog.action_start-repack_tnJdP }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  {% include [repack-cli-step](../../_includes/mdb/mpg/repack-cli-step.md) %}

- REST API {#api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. [Get](#recomendations-repack) a list of recommended objects for repacking.
  1. {% include [repack-rest-step](../../_includes/mdb/mpg/repack-rest-step.md) %}  
  1. Check the [server response](../api-ref/ManagedRepack/launchRepack.md#yandex.cloud.mdb.postgresql.v1.LaunchRepackResponse) to make sure your request was successful.

- gRPC API {#grpc-api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. [Get](#recomendations-repack) a list of recommended objects for repacking.
  1. {% include [repack-grpc-step](../../_includes/mdb/mpg/repack-grpc-step.md) %}  
  1. Check the [server response](../api-ref/grpc/ManagedRepack/launchRepack.md#yandex.cloud.mdb.postgresql.v1.LaunchRepackResponse) to make sure your request was successful.

{% endlist %}

## Canceling a repack operation {#cancel-repack}

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. On the page that opens, go to the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_active-repacks_hjUWj }}** tab.
  1. In the repack operation row, click ![icon](../../_assets/console-icons/ellipsis.svg) and select **{{ ui-key.yacloud.postgresql.DataRepack.StartRepackFormDialog.action_cancel_4wAmZ }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. [Get](#active-repack) a list of active repack operations.
  1. Run this command:

      ```bash
      yc managed-postgresql repack terminate \
        --cluster-name <cluster_name> \
        --launch-id <execution_ID>
      ```

      Where:
      * `--cluster-name`: {{ mpg-full-name }} cluster name. Instead of the cluster name, you can provide its ID in the `--cluster-id` parameter.
            
          You can get the cluster name and ID in the with the [list of clusters in the folder](cluster-list.md#list-clusters).
      * `--launch-id`: [ID](#active-repack) of the repack run you want to stop.

- REST API {#api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. [Get](#active-repack) a list of active repack operations.
  1. Use the [ManagedRepack.TerminateRepack](../api-ref/ManagedRepack/terminateRepack.md) method and run a request, e.g., through {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-mdb }}/managed-postgresql/v1/clusters/<cluster_ID>:managedRepack_terminate' \
        --data '{
                  "launchId": "<execution_ID>"
                }'
      ```

      Where:
      * `<cluster_ID>`: The cluster ID, which you can get with the [list of clusters in the folder](cluster-list.md#list-clusters).
      * `launchId`: [ID](#active-repack) of the repack run that want to stop.
  1. Check the [server response](../api-ref/ManagedRepack/terminateRepack.md#google.protobuf.Empty) to make sure your request was successful.

- gRPC API {#grpc-api}

  1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. [Get](#active-repack) a list of active repack operations.
  1. Call the [ManagedRepackService.TerminateRepack](../api-ref/grpc/ManagedRepack/terminateRepack.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/postgresql/v1/managed_repack_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "launch_id": "<execution_ID>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.postgresql.v1.ManagedRepackService.TerminateRepack
      ```

      Where:
      * `cluster_id`: The cluster ID, which you can get with the [list of clusters in the folder](cluster-list.md#list-clusters).
      * `launch_id`: [ID](#active-repack) of the repack run that want to stop.
  1. Check the [server response](../api-ref/grpc/ManagedRepack/terminateRepack.md#google.protobuf.Empty) to make sure your request was successful.

{% endlist %}

## Viewing active repack logs {#log-repack}

You can only view the logs of an active repack using the management console.

{% list tabs group=instructions %}

- Management console {#console}

  1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
  1. Click the name of your cluster and select the **{{ ui-key.yacloud.postgresql.cluster.switch_data-repack }}** tab.
  1. On the page that opens, go to the **{{ ui-key.yacloud.postgresql.DataRepack.DataRepackPageContent.title_active-repacks_hjUWj }}** tab.
  1. In the repack operation row, click ![icon](../../_assets/console-icons/ellipsis.svg) and select **{{ ui-key.yacloud.postgresql.DataRepack.RunningRepacks.action_goto-logs_5Ng11 }}**.

      On the page that opens, you will see `REPACK` logs for the period from the repack operation start to the current time. To see details of a specific event, click its entry in the list.

{% endlist %}

To view the logs of completed repacks, use [this guide](cluster-logs.md).