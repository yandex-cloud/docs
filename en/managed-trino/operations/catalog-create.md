---
title: Creating a {{ TR }} catalog
description: Follow this guide to create a catalog in a {{ mtr-name }} cluster.
alternate:
  - href: en/managed-trino/operations/catalog-create.md
    type: text/markdown
    title: Markdown version
---

# Creating a {{ TR }} catalog

## Roles for creating a {{ TR }} catalog {#roles}

To create a [{{ TR }} catalog](../concepts/index.md#catalog) with the [{{ connection-manager-name }}](../../metadata-hub/concepts/connection-manager.md) connection type, your {{ yandex-cloud }} account needs an additional role, [{{ roles-connection-manager-user }}](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user), to use connections from {{ connection-manager-name }}.

Make sure you assign the [{{ roles-connection-manager-user }}](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user) and [{{ roles-lockbox-payloadviewer }}](../../lockbox/security/index.md#lockbox-payloadViewer) roles to the cluster [service account](../../iam/concepts/users/service-accounts.md). The cluster will thus get the permissions it needs to work with connections from {{ connection-manager-name }}. For more information, see [Impersonation](../concepts/impersonation.md).

For more information about assigning roles, see [this {{ iam-full-name }} guide](../../iam/operations/roles/grant.md).

## Creating a {{ TR }} catalog {#create-catalog}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder.
  1. [Navigate]({{ link-console-main }}/link/managed-trino) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Click the cluster name.
  1. Navigate to the **{{ ui-key.yacloud.trino.title_catalogs }}** tab.
  1. Click **{{ ui-key.yacloud.trino.catalogs.create_action }}**.
  1. In the **{{ ui-key.yacloud.trino.catalogs.field_catalog-name }}** field, enter the catalog name, {{ TR }}.
  1. In the **{{ ui-key.yacloud.trino.catalogs.field_catalog-type }}** field, select the [connector](../concepts/index.md#connector) type.
  1. Configure [{{ TR }} catalog settings](#catalog-settings).
  1. Click **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. View the description of the CLI command for creating a {{ TR }} catalog:

        ```bash
        {{ yc-mdb-tr }} catalog create --help
        ```

    1. View the description of the CLI command for creating a {{ TR }} catalog with a specific connector:

        ```bash
        {{ yc-mdb-tr }} catalog create <connector_type> --help
        ```

    1. To create a {{ TR }} catalog, run this command:

        ```bash
        {{ yc-mdb-tr }} catalog create <connector_type> <{{ TR }}_catalog_name>
        ```

        In the command, you also need to provide the settings for your {{ TR }} catalog depending on the connector type. [Learn more about settings for various connector types](#catalog-settings).

- {{ TF }} {#tf}

    1. Open the current {{ TF }} configuration file with the infrastructure plan.

        To learn how to create this file, refer to [Creating a cluster](cluster-create.md).

    1. Add the `yandex_trino_catalog` resource:

        ```hcl
        resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
          name        = "<{{ TR }}_catalog_name>"
          cluster_id  = yandex_trino_cluster.<cluster_name>.id
          <connector_type> = {
            <{{ TR }}_catalog_settings>
          }
        }
        ```

        [Learn more about the {{ TR }} catalog settings](#catalog-settings) for various connector types.

    1. Make sure the settings are correct.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Confirm updating the resources.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [create](../api-ref/Catalog/create.md) REST API method for the [Catalog](../api-ref/Catalog/index.md) resource, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
            --data '{
                      "catalog": {
                        "name": "<{{ TR }}_catalog_name>",
                        "connector": {
                          "<connector_type>": {
                            <{{ TR }}_catalog_settings>
                          }
                        }
                      }
                    }'
        ```

        [Learn more about the {{ TR }}](#catalog-settings) catalog settings for various connector types.

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/Catalog/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Call the [CatalogService/Create](../api-ref/grpc/Catalog/create.md) gRPC API method, e.g., via the following {{ api-examples.grpc.tool }} request:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "cluster_id": "<cluster_ID>",
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "<connector_type>": {
                            <{{ TR }}_catalog_settings>
                      }
                    }
                  }
                }' \
            {{ api-host-trino }}:{{ port-https }} \
            yandex.cloud.trino.v1.CatalogService.Create
        ```

        [Learn more about the {{ TR }}](#catalog-settings) catalog settings for various connector types.

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/grpc/Catalog/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

{% endlist %}

## {{ TR }} catalog settings {#catalog-settings}

{{ TR }} catalog settings depend on the connector you select.

{% note info %}

Connectors marked with {{ preview-stage }} are at the preview stage. Their stability is not guaranteed.

{% endnote %}

### {{ CH }} connector {#ch}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### {{ connection-manager-name }} {#ch-connection-manager}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection ID**: Connection ID in {{ connection-manager-name }} for connection to the {{ CH }} cluster.

        To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * **Database**: DB name in the {{ CH }} cluster.
    * **Client parameters**: {{ CH }} client parameters in `key: value` format.

        {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create clickhouse <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --connection-manager-connection-id <connection_ID> \
      --connection-manager-database <DB_name> \
      --connection-manager-connection-properties <list_of_{{ CH }}_client_parameters> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ CH }} cluster.

      To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * `--connection-manager-database`: DB name in the {{ CH }} cluster.
    * `--connection-manager-connection-properties`: {{ CH }} client parameters in `key=value` format.

        {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      clickhouse = {
        connection_manager = {
          connection_id = "<connection_ID>"
          database      = "<DB_name>"
          connection_properties = {
            <list_of_{{ CH }}_client_settings>
          }
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ CH }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ CH }} cluster.
        * `connection_properties`: List of {{ CH }} client settings in `"key" = "value"` format.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "clickhouse": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<connection_ID>",
                            "database": "<DB_name>",
                            "connectionProperties": {
                              <list_of_{{ CH }}_client_settings>
                            }
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `connectionManager`: {{ connection-manager-name }} settings:

        * `connectionId`: Connection ID in {{ connection-manager-name }} for connecting to the {{ CH }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ CH }} cluster.
        * `connectionProperties`: List of {{ CH }} client settings in `"key": "value"` format.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "clickhouse": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<connection_ID>",
                        "database": "<DB_name>",
                        "connection_properties": {
                          <list_of_{{ CH }}_client_settings>
                        }
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ CH }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ CH }} cluster.
        * `connection_properties`: List of {{ CH }} client settings in `"key": "value"` format.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

#### Manual setup {#ch-on-premise}

{% list tabs group=instructions %}

- Management console {#console}

    * **URL**: URL for connecting to the {{ CH }} DB, in `jdbc:clickhouse://<host_address>:<port>/<DB_name>` format.
    * **Username**: Username for connecting to the {{ CH }} DB.
    * **Password**: User password for connection to the {{ CH }} DB.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create clickhouse <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the {{ CH }} DB, in the following format: `jdbc:clickhouse://<host_address>:<port>/<DB_name>`.
    * `--on-premise-user-name`: Username for connection to the {{ CH }} DB.
    * `--on-premise-password`: User password for connection to the {{ CH }} DB.
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      clickhouse = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connection to the {{ CH }} DB, in `jdbc:clickhouse://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ CH }} DB.
        * `password`: User password for connection to the {{ CH }} DB.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "clickhouse": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connection to the {{ CH }} DB, in `jdbc:clickhouse://<host_address>:<port>/<DB_name>` format.
        * `userName`: Username for connection to the {{ CH }} DB.
        * `password`: User password for connection to the {{ CH }} DB.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "clickhouse": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connection to the {{ CH }} DB, in `jdbc:clickhouse://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ CH }} DB.
        * `password`: User password for connection to the {{ CH }} DB.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/clickhouse.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### Delta Lake connector {#delta-lake}

{% list tabs group=instructions %}

- Management console {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/delta-lake.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create delta-lake <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --metastore-hive-uri <URI_for_connection> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <access_key_ID> \
      --filesystem-external-s3-aws-secret-key <secret_key> \
      --filesystem-external-s3-aws-endpoint <endpoint> \
      --filesystem-external-s3-aws-region <region> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/delta-lake.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      delta_lake = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<URI_for_connection>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/delta-lake.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "deltaLake": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<URI_for_connection>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/delta-lake.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "delta_lake": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<URI_for_connection>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/delta-lake.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### {{ GP }}/Cloudberry connector {{ preview-stage }} {#gp-clouberry}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

To enable [parallel data reading](../concepts/greenplum-connector.md#parallel-reading), assign read privileges for the `pg_catalog.gp_segment_configuration` table to the {{ GP }} user intended to run the connection:

```sql
GRANT SELECT ON pg_catalog.gp_segment_configuration TO <{{ GP }}_username>;
```

To enable [reading data directly from segments](../concepts/greenplum-connector.md#gpfdist-reading) over GPFDIST, assign the {{ GP }} user permissions to create external tables:

```sql
ALTER ROLE <{{ GP }}_username> CREATEEXTTABLE (type='writable');
```

{% note warning %}

Make sure to [enable access from {{ TR }}](../../managed-greenplum/operations/gpfdist/trino-access.md) in the {{ mgp-name }} cluster settings to ensure a secure connection over GPFDIST. Data between {{ GP }} segments and {{ TR }} workers is transmitted in encrypted form. Also, [configure cluster security groups](connect.md#security-groups-for-greenplum).

{% endnote %}

To learn more, see [{{ GP }}/Cloudberry connector](../concepts/greenplum-connector.md).

#### {{ connection-manager-name }} {#gp-clouberry-connection-manager}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection ID**: {{ GP }} cluster connection ID in {{ connection-manager-name }}.

        {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

    * **Database**: DB name in the {{ GP }} cluster.
    * **Additional settings**: Provide them in `key:value` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create greenplum <{{ TR }}_catalog_name> \
      --cluster-id <{{ TR }}_cluster_ID> \
      --connection-manager-connection-id <connection_ID> \
      --connection-manager-database <DB_name> \
      --connection-manager-connection-properties <list_of_{{ GP }}_client_settings> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the ID along with the [list of clusters](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id`: {{ GP }} cluster connection ID in {{ connection-manager-name }}.

        {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

    * `--connection-manager-database`: DB name in the {{ GP }} cluster.
    * `--connection-manager-connection-properties`: List of {{ GP }} client settings in `key=value` format.

        {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      greenplum = {
        connection_manager = {
          connection_id = "<connection_ID>"
          database      = "<DB_name>"
          connection_properties = {
            <list_of_{{ GP }}_client_settings>
          }
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: {{ GP }} cluster connection ID in {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database`: DB name in the {{ GP }} cluster.
        * `connection_properties`: List of {{ GP }} client settings in `"key" = "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<{{ TR }}_cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "greenplum": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<connection_ID>",
                            "database": "<DB_name>",
                            "connectionProperties": {
                              <list_of_{{ GP }}_client_settings>
                            }
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `connectionManager`: {{ connection-manager-name }} settings:

        * `connectionId`: {{ GP }} cluster connection ID in {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database`: DB name in the {{ GP }} cluster.
        * `connectionProperties`: List of {{ GP }} client settings in `"key": "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

    You can get the {{ TR }} cluster ID with the [list of clusters in the catalog](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<{{ TR }}_cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "greenplum": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<connection_ID>",
                        "database": "<DB_name>",
                        "connection_properties": {
                          <list_of_{{ GP }}_client_settings>
                        }
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: {{ GP }} cluster connection ID in {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database`: DB name in the {{ GP }} cluster.
        * `connection_properties`: List of {{ GP }} client settings in `"key": "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

    You can get the {{ TR }} cluster ID with the [list of clusters in the catalog](cluster-list.md#list-clusters).

{% endlist %}

#### Manual setup {#gp-cloudberry-on-premise}

{% list tabs group=instructions %}

- Management console {#console}

    * **URL**: URL for connecting to the {{ GP }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
    * **Username**: Username for connecting to the {{ GP }} DB.
    * **Password**: User password for connection to the {{ GP }} DB.
    * **Additional settings**: Provide them in `key:value` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create greenplum <{{ TR }}_catalog_name> \
      --cluster-id <{{ TR }}_cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the {{ GP }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
    * `--on-premise-user-name`: Username for connection to the {{ GP }} DB.
    * `--on-premise-password`: User password for connection to the {{ GP }} DB.
    * `--additional-properties`: Additional settings in `key=value` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      greenplum = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ GP }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ GP }} DB.
        * `password`: User password for connection to the {{ GP }} DB.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<{{ TR }}_cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "greenplum": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connecting to the {{ GP }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `userName`: Username for connection to the {{ GP }} DB.
        * `password`: User password for connection to the {{ GP }} DB.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

    You can get the {{ TR }} cluster ID with the [list of clusters in the catalog](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<{{ TR }}_cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "greenplum": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ GP }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ GP }} DB.
        * `password`: User password for connection to the {{ GP }} DB.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For the list of available settings, see [{{ GP }} connector](../concepts/greenplum-connector.md#settings).

    You can get the {{ TR }} cluster ID with the [list of clusters in the catalog](cluster-list.md#list-clusters).

{% endlist %}

### Hive connector {#hive}

{% note info %}

In catalogs with a Hive connector, {{ mtr-name }} overrides the default value of the [`hive.hive-views.run-as-invoker`]({{ tr.docs }}/connector/hive.html#hive-views) parameter from `false` to `true`. With this value, accessing Hive `VIEW` objects implies authorization under the user executing the query, not the one who created the view. Thus, [access control](../concepts/access-control.md) rules apply correctly and factor in the IAM groups of the user executing the query.

Where the `hive.hive-views.run-as-invoker` parameter value is explicitly specified in the catalog's additional settings, this value remains as is.

{% endnote %}

{% list tabs group=instructions %}

- Management console {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create hive <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --metastore-hive-uri <URI_for_connection> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <access_key_ID> \
      --filesystem-external-s3-aws-secret-key <secret_key> \
      --filesystem-external-s3-aws-endpoint <endpoint> \
      --filesystem-external-s3-aws-region <region> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      hive = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<URI_for_connection>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "hive": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<URI_for_connection>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "hive": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<URI_for_connection>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### Hudi connector {{ preview-stage }} {#hudi}

{% list tabs group=instructions %}

- Management console {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hudi.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create hudi <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --metastore-hive-uri <URI_for_connection> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <access_key_ID> \
      --filesystem-external-s3-aws-secret-key <secret_key> \
      --filesystem-external-s3-aws-endpoint <endpoint> \
      --filesystem-external-s3-aws-region <region> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hudi.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      hudi = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<URI_for_connection>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hive.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "hudi": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<URI_for_connection>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hudi.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "hudi": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<URI_for_connection>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/hudi.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### Iceberg connector {#iceberg}

Select the metadata storage type:

* [{{ metastore-name }}](#iceberg-hive-metastore).
* [REST Metastore](#iceberg-rest-metastore).

#### {{ metastore-name }} {#iceberg-hive-metastore}

{% list tabs group=instructions %}

- Management console {#console}

    * **Metastore type**: **Hive Metastore**.

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create iceberg <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --metastore-hive-uri <URI_for_connection> \
      --filesystem-native-s3 \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      iceberg = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<URI_for_connection>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "iceberg": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<URI_for_connection>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "iceberg": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<URI_for_connection>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

#### REST Metastore {#iceberg-rest-metastore}

The examples use a REST Catalog without authentication.

{% list tabs group=instructions %}

- Management console {#console}

    * **Metastore type**: **REST Metastore**.
    * **URI**: URL for connecting to the REST Catalog, e.g., `https://<REST_Catalog_address>`.
    * **File storage**: File storage type. The available options are [{{ objstorage-full-name }}](../../storage/quickstart/overview.md) and external storage.

        To interact with {{ objstorage-name }}, assign the `storage.editor` [role](../../storage/security/index.md#storage-editor) to the {{ mtr-name }} cluster's service account.

        For external storage, specify:

        * **Access key ID**: ID of an AWS-compatible static access key.
        * **Secret key**: Secret key of an AWS-compatible static access key.
        * **Endpoint**: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
        * **Region**: File storage region, e.g., `ru-central1`.

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create iceberg <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --metastore-rest-uri https://<REST_Catalog_address> \
      --filesystem-native-s3 \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--metastore-rest-uri`: URL for connecting to the REST Catalog.
    * `--filesystem-native-s3`: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

      To interact with {{ objstorage-name }}, assign the `storage.editor` [role](../../storage/security/index.md#storage-editor) to the {{ mtr-name }} cluster's service account.

    * `--filesystem-external-s3-aws-access-key`: ID of AWS-compatible static access key.
    * `--filesystem-external-s3-aws-secret-key`: Secret key of AWS-compatible static access key.
    * `--filesystem-external-s3-aws-endpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
    * `--filesystem-external-s3-aws-region`: File storage region, e.g., `ru-central1`.

      {% note info %}

      Specify either the `--filesystem-native-s3` flag to use an {{ objstorage-name }}, or flags of the `--filesystem-external-s3-aws` group to use an external storage.

      {% endnote %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      iceberg = {
        file_system = {
          s3 = {}
        }
        metastore = {
          rest_uri = "https://<REST_Catalog_address>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `file_system`: File storage type. Here are available options:

        * `s3`: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            To interact with {{ objstorage-name }}, assign the `storage.editor` [role](../../storage/security/index.md#storage-editor) to the {{ mtr-name }} cluster's service account.

        * `external_s3`: External storage. You need to specify additional parameters for this one:

            * `aws_access_key`: ID of AWS-compatible static access key.
            * `aws_secret_key`: Secret key of AWS-compatible static access key.
            * `aws_endpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
            * `aws_region`: File storage region, e.g., `ru-central1`.

    * `metastore.rest_uri`: URL for connecting to the REST Catalog.
    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "iceberg": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "rest": {
                            "uri": "https://<REST_Catalog_address>",
                            "authorization": {
                              "none": {}
                            }
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `filesystem`: File storage type. Here are available options:

        * `s3`: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            To interact with {{ objstorage-name }}, assign the `storage.editor` [role](../../storage/security/index.md#storage-editor) to the {{ mtr-name }} cluster's service account.

        * `externalS3`: External storage. You need to specify additional parameters for this one:

            * `awsAccessKey`: ID of AWS-compatible static access key.
            * `awsSecretKey`: Secret key of AWS-compatible static access key.
            * `awsEndpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
            * `awsRegion`: File storage region, e.g., `ru-central1`.

    * `metastore.rest.uri`: URL for connecting to the REST Catalog.
    * `metastore.rest.authorization.none`: {{ IBRG }} connection to the REST catalog without authentication.
    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "iceberg": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "rest": {
                        "uri": "https://<REST_Catalog_address>",
                        "authorization": {
                          "none": {}
                        }
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `filesystem`: File storage type. Here are available options:

        * `s3`: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            To interact with {{ objstorage-name }}, assign the `storage.editor` [role](../../storage/security/index.md#storage-editor) to the {{ mtr-name }} cluster's service account.

        * `external_s3`: External storage. You need to specify additional parameters for this one:

            * `aws_access_key`: ID of AWS-compatible static access key.
            * `aws_secret_key`: Secret key of AWS-compatible static access key.
            * `aws_endpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
            * `aws_region`: File storage region, e.g., `ru-central1`.

    * `metastore.rest.uri`: URL for connecting to the REST Catalog.
    * `metastore.rest.authorization.none`: {{ IBRG }} connection to the REST catalog without authentication.
    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/iceberg.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### Oracle connector {{ preview-stage }} {#oracle}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection type**: Manual setup.
    * **URL**: URL for connecting to the Oracle DB, in `jdbc:oracle:thin:@<host_address>:<port>:<SID>` format, where `SID` is the Oracle system ID.
    * **Username**: Username for connecting to the Oracle DB.
    * **Password**: User password for connection to the Oracle DB.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/oracle.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create oracle <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the Oracle DB, in `jdbc:oracle:thin:@<host_address>:<port>:<SID>`, where `SID` is the Oracle system ID.
    * `--on-premise-user-name`: Username for connection to the Oracle DB.
    * `--on-premise-password`: User password for connection to the Oracle DB.
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/oracle.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      oracle = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the Oracle DB, in `jdbc:oracle:thin:@<host_address>:<port>:<SID>` format, where `SID` is the Oracle system ID.
        * `user_name`: Username for connection to the Oracle DB.
        * `password`: User password for connection to the Oracle DB.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/oracle.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "oracle": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connecting to the Oracle DB, in `jdbc:oracle:thin:@<host_address>:<port>:<SID>` format, where `SID` is the Oracle system ID.
        * `userName`: Username for connection to the Oracle DB.
        * `password`: User password for connection to the Oracle DB.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/oracle.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "oracle": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the Oracle DB, in `jdbc:oracle:thin:@<host_address>:<port>:<SID>` format, where `SID` is the Oracle system ID.
        * `user_name`: Username for connection to the Oracle DB.
        * `password`: User password for connection to the Oracle DB.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/oracle.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### {{ PG }} connector {#pg}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### {{ connection-manager-name }} {#pg-connection-manager}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection ID**: Connection ID in {{ connection-manager-name }} for connection to the {{ PG }} cluster.

        To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * **Database**: DB name in the {{ PG }} cluster.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create postgresql <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --connection-manager-connection-id <connection_ID> \
      --connection-manager-database <DB_name> \
      --connection-manager-connection-properties <list_of_{{ PG }}_client_parameters> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ PG }} cluster.

        To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * `--connection-manager-database`: DB name in the {{ PG }} cluster.
    * `--connection-manager-connection-properties`: List of {{ PG }} client settings in `key=value` format.

        {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      postgresql = {
        connection_manager = {
          connection_id = "<connection_ID>"
          database      = "<DB_name>"
          connection_properties = {
            <list_of_{{ PG }}_client_settings>
          }
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ PG }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ PG }} cluster.
        * `connection_properties`: List of {{ PG }} client settings in `"key" = "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "postgresql": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<connection_ID>",
                            "database": "<DB_name>",
                            "connectionProperties": {
                              <list_of_{{ PG }}_client_settings>
                            }
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `connectionManager`: {{ connection-manager-name }} settings:

        * `connectionId`: Connection ID in {{ connection-manager-name }} for connecting to the {{ PG }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ PG }} cluster.
        * `connectionProperties`: List of {{ PG }} client settings in `"key": "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "postgresql": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<connection_ID>",
                        "database": "<DB_name>",
                        "connection_properties": {
                          <list_of_{{ PG }}_client_settings>
                        }
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ PG }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `database`: DB name in the {{ PG }} cluster.
        * `connection_properties`: List of {{ PG }} client settings in `"key": "value"` format.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

#### Manual setup {#pg-on-premise}

{% list tabs group=instructions %}

- Management console {#console}

    * **URL**: URL for connecting to the {{ PG }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
    * **Username**: Username for connecting to the {{ PG }} DB.
    * **Password**: User password for connection to the {{ PG }} DB.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create postgresql <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the {{ PG }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
    * `--on-premise-user-name`: Username for connection to the {{ PG }} DB.
    * `--on-premise-password`: User password for connection to the {{ PG }} DB.
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      postgresql = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ PG }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ PG }} DB.
        * `password`: User password for connection to the {{ PG }} DB.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "postgresql": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connecting to the {{ PG }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `userName`: Username for connection to the {{ PG }} DB.
        * `password`: User password for connection to the {{ PG }} DB.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "postgresql": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ PG }} DB, in `jdbc:postgresql://<host_address>:<port>/<DB_name>` format.
        * `user_name`: Username for connection to the {{ PG }} DB.
        * `password`: User password for connection to the {{ PG }} DB.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/postgresql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### {{ MY }} connector {{ preview-stage }} {#mysql}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### {{ connection-manager-name }} {#mysql-connection-manager}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection ID**: Connection ID in {{ connection-manager-name }} for connection to the {{ MY }} cluster.

        To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-mysql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * **Connection properties**: {{ MY }} connection settings in `key: value` format.

        {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create mysql <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --connection-manager-connection-id <connection_ID> \
      --connection-manager-connection-properties <{{ MY }}_connection_settings_list> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ MY }} cluster.

        To find out the connection ID:
        1. In the [management console]({{ link-console-main }}), select the folder.
        1. [Navigate]({{ link-console-main }}/link/managed-postgresql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

    * `--connection-manager-connection-properties`: List of {{ MY }} connection settings in `key=value` format.

       {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      mysql = {
        connection_manager = {
          connection_id = "<connection_ID>"
          connection_properties = {
            <{{ MY }}_connection_settings_list>
          }
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ MY }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-mysql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `connection_properties`: List of {{ MY }} connection settings in `"key" = "value"` format.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "mysql": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<connection_ID>",
                            "connectionProperties": {
                              <{{ MY }}_connection_settings_list>
                            }
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `connectionManager`: {{ connection-manager-name }} settings:

        * `connectionId`: Connection ID in {{ connection-manager-name }} for connecting to the {{ MY }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-mysql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `connectionProperties`: List of {{ MY }} connection settings in `"key": "value"` format.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "mysql": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<connection_ID>",
                        "connection_properties": {
                          <{{ MY }}_connection_settings_list>
                        }
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `connection_manager`: {{ connection-manager-name }} settings:

        * `connection_id`: Connection ID in {{ connection-manager-name }} for connecting to the {{ MY }} cluster.

            To find out the connection ID:
            1. In the [management console]({{ link-console-main }}), select the folder.
            1. [Navigate]({{ link-console-main }}/link/managed-mysql) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Click the cluster name and navigate to the **{{ ui-key.yacloud.connection-manager.label_connections }}** tab.

        * `connection_properties`: List of {{ MY }} connection settings in `"key": "value"` format.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

#### Manual setup {#mysql-on-premise}

{% list tabs group=instructions %}

- Management console {#console}

    * **URL**: URL for connecting to the {{ MY }} server, in `jdbc:mysql://<host_address>:<port>/` format. You do not need to specify a database name, {{ TR }} will automatically detect all available databases.
    * **Username**: Username for connection to the {{ MY }} server.
    * **Password**: User password for connection to the {{ MY }} server.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create mysql <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the {{ MY }} server, in `jdbc:mysql://<host_address>:<port>/` format. You do not need to specify a database name, {{ TR }} will automatically detect all available databases.
    * `--on-premise-user-name`: Username for connection to the {{ MY }} server.
    * `--on-premise-password`: User password for connection to the {{ MY }} server.
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      mysql = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ MY }} server, in `jdbc:mysql://<host_address>:<port>/` format. You do not need to specify a database name, {{ TR }} will automatically detect all available databases.
        * `user_name`: Username for connection to the {{ MY }} server.
        * `password`: User password for connection to the {{ MY }} server.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "mysql": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connecting to the {{ MY }} server, in `jdbc:mysql://<host_address>:<port>/` format. You do not need to specify a database name, {{ TR }} will automatically detect all available databases.
        * `userName`: Username for connection to the {{ MY }} server.
        * `password`: User password for connection to the {{ MY }} server.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "mysql": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the {{ MY }} server, in `jdbc:mysql://<host_address>:<port>/` format. You do not need to specify a database name, {{ TR }} will automatically detect all available databases.
        * `user_name`: Username for connection to the {{ MY }} server.
        * `password`: User password for connection to the {{ MY }} server.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/mysql.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### MS SQL Server connector {{ preview-stage }} {#ms-sql}

{% list tabs group=instructions %}

- Management console {#console}

    * **Connection type**: Manual setup.
    * **URL**: URL for connecting to the Microsoft SQL Server DB, in `jdbc:sqlserver://<host_address>:<port>;databaseName=<DB_name>` format.
    * **Username**: Username for connecting to the Microsoft SQL Server DB.
    * **Password**: User password for connection to the Microsoft SQL Server DB.
    * **Additional settings**: Provide in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/sqlserver.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create sqlserver <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --on-premise-connection-url <URL_for_connection> \
      --on-premise-user-name <username> \
      --on-premise-password <user_password> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--on-premise-connection-url`: URL for connecting to the Microsoft SQL Server DB, in `jdbc:sqlserver://<host_address>:<port>;databaseName=<DB_name>` format.
    * `--on-premise-user-name`: Username for connecting to the Microsoft SQL Server DB.
    * `--on-premise-password`: User password for connection to the Microsoft SQL Server DB.
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/sqlserver.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      sqlserver = {
        on_premise = {
          connection_url = "<URL_for_connection>"
          user_name      = "<username>"
          password       = "<user_password>"
        }
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the Microsoft SQL Server DB, in `jdbc:sqlserver://<host_address>:<port>;databaseName=<DB_name>` format.
        * `user_name`: Username for connecting to the Microsoft SQL Server DB.
        * `password`: User password for connection to the Microsoft SQL Server DB.

    * `additional_properties`: List of additional settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/sqlserver.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "sqlserver": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<URL_for_connection>",
                            "userName": "<username>",
                            "password": "<user_password>"
                          }
                        },
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where:

    * `onPremise`: Settings for connecting to the custom installation:

        * `connectionUrl`: URL for connecting to the Microsoft SQL Server DB, in `jdbc:sqlserver://<host_address>:<port>;databaseName=<DB_name>` format.
        * `userName`: Username for connecting to the Microsoft SQL Server DB.
        * `password`: User password for connection to the Microsoft SQL Server DB.

    * `additionalProperties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/sqlserver.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "sqlserver": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<URL_for_connection>",
                        "user_name": "<username>",
                        "password": "<user_password>"
                      }
                    },
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where:

    * `on_premise`: Settings for connecting to the custom installation:

        * `connection_url`: URL for connecting to the Microsoft SQL Server DB, in `jdbc:sqlserver://<host_address>:<port>;databaseName=<DB_name>` format.
        * `user_name`: Username for connecting to the Microsoft SQL Server DB.
        * `password`: User password for connection to the Microsoft SQL Server DB.

    * `additional_properties`: List of additional settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/sqlserver.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### TPC-DS connector {#tpc-ds}

The TPC-DS connector has no required settings. Optionally, you can configure advanced settings.

{% list tabs group=instructions %}

- Management console {#console}

    You can specify additional settings in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpcds.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create tpcds <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpcds.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      tpcds = {
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where `additional_properties` is a list of advanced settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpcds.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "tpcds": {
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where `additionalProperties` is a list of advanced settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpcds.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "tpcds": {
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where `additional_properties` is a list of advanced settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpcds.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

### TPC-H connector {#tpc-h}

The TPC-H connector has no required settings. Optionally, you can configure advanced settings.

{% list tabs group=instructions %}

- Management console {#console}

    You can specify additional settings in `key: value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpch.html).

- CLI {#cli}

    Command example:

    ```bash
    {{ yc-mdb-tr }} catalog create tpch <{{ TR }}_catalog_name> \
      --cluster-id <cluster_ID> \
      --additional-properties <list_of_additional_settings>
    ```

    Where:

    * `--cluster-id`: ID of the cluster you are creating the {{ TR }} catalog in. You can get the cluster ID with the [list of clusters](cluster-list.md#list-clusters).
    * `--additional-properties`: Additional settings in `key=value` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpch.html).

- {{ TF }} {#tf}

    Configuration example:

    ```hcl
    resource "yandex_trino_catalog" "<{{ TR }}_catalog_name>" {
      ...
      tpch = {
        additional_properties = {
          <list_of_additional_settings>
        }
      }
    }
    ```

    Where `additional_properties` is a list of advanced settings in `"key" = "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpch.html).

- REST API {#api}

    Command example:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<cluster_ID>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<{{ TR }}_catalog_name>",
                    "connector": {
                      "tpch": {
                        "additionalProperties": {
                          <list_of_additional_settings>
                        }
                      }
                    }
                  }
                }'
    ```

    Where `additionalProperties` is a list of advanced settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpch.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Command example:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<cluster_ID>",
              "catalog": {
                "name": "<{{ TR }}_catalog_name>",
                "connector": {
                  "tpch": {
                    "additional_properties": {
                      <list_of_additional_settings>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Where `additional_properties` is a list of advanced settings in `"key": "value"` format. For a list of available settings, see [this official guide]({{ tr.docs }}/connector/tpch.html).

    You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

{% endlist %}

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
