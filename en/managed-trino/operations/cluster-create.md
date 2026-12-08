---
title: Creating a {{ TR }} cluster
description: Every {{ mtr-name }} cluster consists of a set of {{ TR }} components, each of which may have multiple instances. These instances may reside in different availability zones.
keywords:
  - creating a {{ TR }} cluster
  - '{{ TR }} cluster'
  - '{{ TR }}'
alternate:
  - href: en/managed-trino/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Creating a {{ TR }} cluster

Each {{ mtr-name }} cluster consists of {{ TR }} components: a [coordinator](../concepts/index.md#coordinator) and [workers](../concepts/index.md#workers), which may have multiple instances.

## Roles for creating a cluster {#roles}

To create a {{ mtr-name }} cluster, your {{ yandex-cloud }} account needs the following roles:

* [managed-trino.editor](../security.md#managed-trino-editor): To create a cluster.
* [{{ roles-vpc-user }}](../../vpc/security/index.md#vpc-user): To use the cluster [network](../../vpc/concepts/network.md#network).
* [{{ roles-logging-reader }}](../../logging/migration-to-monium.md): To view cluster logs.
* [logging.editor](../../logging/migration-to-monium.md): To manage cluster logging settings.
* [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user): To attach a service account to a cluster.

Make sure to assign the `managed-trino.integrationProvider` and `storage.editor` roles to the cluster's [service account](../../iam/concepts/users/service-accounts.md). The cluster will thus get the permissions it needs to work with user resources. For more information, see [Impersonation](../concepts/impersonation.md).

For more information about assigning roles, see [this {{ iam-full-name }} guide](../../iam/operations/roles/grant.md).

## Creating a cluster {#create-cluster}

{% list tabs group=instructions %}

- Management console {#console}

    1. In the [management console]({{ link-console-main }}), select the folder where you want to create a {{ mtr-name }} cluster.
    1. [Navigate]({{ link-console-main }}/link/managed-trino) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Click **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Under **{{ ui-key.yacloud.mdb.forms.section_base }}**:

        1. Give the cluster a name. The name must be unique within the folder.
        1. Optionally, enter a description for the cluster.
        1. Optionally, create [labels](../../resource-manager/concepts/labels.md):

            1. Click **{{ ui-key.yacloud.component.label-set.button_add-label }}**.
            1. Enter a label in `key: value` format.
            1. Press **Enter**.

        1. Select an existing [service account](../../iam/concepts/users/service-accounts.md) or [create a new one](../../iam/operations/sa/create.md).

            Make sure to assign the `managed-trino.integrationProvider` and `storage.editor` roles to the service account.

        1. Select a [{{ TR }} version](../concepts/versions.md#available-versions).

            {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

    1. Under **{{ ui-key.yacloud.mdb.forms.section_network-settings }}**:

        1. Select a [network](../../vpc/operations/network-create.md), [subnet](../../vpc/operations/subnet-create.md), and [security group](../../vpc/concepts/security-groups.md) for the cluster.
        1. Optionally, enable the **{{ ui-key.yacloud.trino.label_private-access }}** parameter to make the cluster accessible only via a [service connection](../concepts/network.md#private-endpoint).

            {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

    1. Optionally, under **Retry policy**, specify the [fault-tolerant query execution](../concepts/retry-policy.md) parameters:

        {% note warning %}

        This setting affects query performance.

        {% endnote %}

        1. Select an **Object type for retry**.

           * **Task**: Retries the intermediate task within the query that caused worker failure.
           * **Query**: Retries all [stages of the query](../concepts/index.md#query-execution) where worker failure occurred.

        1. Optionally, specify additional parameters in `key: value` format in the **Retry parameters** field. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).
        1. Optionally, specify additional Exchange Manager storage parameters in `key: value` format in the **{{ ui-key.yacloud.trino.field_retry-storage-properties }}** field. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).
        1. Select **{{ ui-key.yacloud.trino.field_retry-storage-type }}** for Exchange Manager:

            * `serviceS3`: Service bucket on the {{ mtr-name }} side.
            * `s3`: User's [{{ objstorage-name }} bucket](../../storage/concepts/bucket.md). In the **{{ ui-key.yacloud.trino.field_retry-storage-s3-bucket }}** field, enter a name for the bucket. Make sure to grant the [storage.editor](../../storage/security/index.md#storage-editor) role to the cluster's [service account](../../iam/concepts/users/service-accounts.md).

            For more on storage types, see [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

    1. Configure the [coordinator](../concepts/index.md#coordinator) and [workers](../concepts/index.md#workers).

        {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

    1. Optionally, under **{{ ui-key.yacloud.trino.title_catalogs }}**, add [{{ TR }} catalogs](../concepts/index.md#catalog). You can do this either when creating the cluster or later. For more information, see [Creating a {{ TR }} catalog](catalog-create.md).
    1. Optionally, under **{{ ui-key.yacloud.trino.ClusterView.RBACView.label_rbac-settings_o2F64 }}**, set [rules for access to cluster objects](../concepts/access-control.md). For details, see [{#T}](../operations/access-control.md).
    1. Optionally, under **{{ ui-key.yacloud.trino.section_resource-management }}**, [configure the resource groups](../concepts/access-control.md). For details, see [{#T}](manage-resource-groups.md).
    1. Under **{{ ui-key.yacloud.mdb.forms.section_additional }}**:

        1. Optionally, enable cluster deletion protection.
        1. Optionally, select cluster [maintenance](../concepts/maintenance.md) time:

            {% include [Maintenance window](../../_includes/mdb/console/maintenance-window-description.md) %}

        1. Optionally, set the TLS properties.

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

           Upload one or more user certificates in PEM format:

           * Self-signed certificate.
           * Certificate issued by a third-party certification authority with a chain of intermediate certificates. You must upload the certificate together with its certificate chain in one field.

              {% cut "Example" %}

              ```text
              -----BEGIN CERTIFICATE-----
              <certificate>
              -----END CERTIFICATE-----
              -----BEGIN CERTIFICATE-----
              <intermediate_certificate_1>
              -----END CERTIFICATE-----
              ...
              -----BEGIN CERTIFICATE-----
              <intermediate_certificate_n>
              -----END CERTIFICATE-----
              -----BEGIN CERTIFICATE-----
              <root_certificate>
              -----END CERTIFICATE-----
              ```

              {% endcut %}

           {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

        1. Optionally, configure logging:

            1. Enable the **{{ ui-key.yacloud.logging.field_logging }}** setting.
            1. Select the log destination:

                * **{{ ui-key.yacloud.common.folder }}**: Select a folder from the list. Logs will be written to the selected folder's default log group.
                * **{{ ui-key.yacloud.logging.label_group }}**: Select a [log group](../../logging/migration-to-monium.md) from the list or create a new one.

            1. Select **{{ ui-key.yacloud.logging.label_minlevel }}** from the list.

    1. Click **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To create a {{ mtr-name }} cluster:

    1. Check whether the folder has any subnets for cluster hosts:

        ```bash
        yc vpc subnet list
        ```

        If there are no subnets in the folder, [create the right ones](../../vpc/operations/subnet-create.md) in {{ vpc-short-name }}.

    1. View the description of the CLI command for creating a cluster:

        ```bash
        {{ yc-mdb-tr }} cluster create --help
        ```

    1. Specify the cluster properties in this command (the example does not show all that are available):

        ```bash
        {{ yc-mdb-tr }} cluster create \
           --name <cluster_name> \
           --version <version> \
           --service-account-id <service_account_ID> \
           --subnet-ids <list_of_subnet_IDs> \
           --security-group-ids <list_of_security_group_IDs> \
           --private-access \
           --coordinator resource-preset-id=<class_of_computing_resources> \
           --worker resource-preset-id=<class_of_computing_resources>,count=<number_of_workers> \
           --deletion-protection \
           --trusted-certs-from-files <list_of_certificate_paths>
        ```

        Where:

        * `--name`: Cluster name. It must be unique within the folder.
        * `--version`: {{ TR }} version.

          {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

        * `--service-account-id`: Service account ID.
        * `--subnet-ids`: List of subnet IDs.
        * `--security-group-ids`: List of security group IDs.
        * `--private-access`: Private access to the cluster. Use this parameter to make the cluster accessible only via a [service connection](../concepts/network.md#private-endpoint).

          {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `--coordinator`: [Coordinator](../concepts/index.md#coordinator) configuration.

            * `resource-preset-id`: [Class of the coordinator's computing resources](../concepts/instance-types.md).

        * `--worker`: [Worker](../concepts/index.md#workers) configuration:

            * `resource-preset-id`: [Class of the worker's computing resources](../concepts/instance-types.md).
            * `count`: Fixed number of workers.
            * `minCount`: Minimum number of workers for autoscaling.
            * `maxCount`: Maximum number of workers for autoscaling.

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            Specify either a fixed number of workers (`count`), or minimum and maximum number of workers (`minCount`, `maxCount`) for automatic scaling.

        * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

            Even with deletion protection on, one can still connect to the cluster manually and delete it.

        * `--trusted-certs-from-files`: List of certificate paths, separated by commas.

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

           {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

           {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

    1. Set these logging parameters to activate sending {{ TR }} logs to [{{ cloud-logging-full-name }}](../../logging/migration-to-monium.md):

        ```bash
        {{ yc-mdb-tr }} cluster create <cluster_name> \
           ...
           --log-enabled \
           --log-folder-id <folder_ID> \
           --log-min-level <logging_level>
        ```

        Where:

        * `--log-enabled`: Enables logging.
        * `--log-folder-id`: Folder ID. Logs will be written to the default [log group](../../logging/migration-to-monium.md) for this folder.
        * `--log-group-id`: Custom log group ID. Logs will be written to this group.

            You can specify either `--log-folder-id` or `--log-group-id` but not both.

        * `--log-min-level`: Minimum logging level. Possible values: `TRACE`, `DEBUG`, `INFO` (default), `WARN`, `ERROR`, and `FATAL`.

    1. To enable a [fault-tolerant query execution](../concepts/retry-policy.md) policy, specify these parameters:

        ```bash
        {{ yc-mdb-tr }} cluster create <cluster_name> \
           ...
           --retry-policy-enabled \
           --retry-policy \
           --retry-policy-additional-properties <list_of_additional_retry_policy_parameters> \
           --retry-policy-exchange-manager-service-s3 \
           --retry-policy-exchange-manager-s3-bucket <user_bucket_name> \
           --retry-policy-exchange-manager-additional-properties <list_of_additional_storage_parameters>
        ```

        Where:

        * `--retry-policy-enabled`: Enables the retry policy.
        * `--retry-policy`: Query retry method. The possible values are as follows:

            * `task`: Retries the intermediate task within the query that caused worker failure.
            * `query`: Retries all [stages of the query](../concepts/index.md#query-execution) in which the worker failed.

        * `--retry-policy-additional-properties`: Additional query retry parameters in `<key>=<value>` format. Learn more about parameters in [this {{ TR }} guide]({{ tr.docs }}/admin/fault-tolerant-execution.html#advanced-configuration).
        * Exchange Manager storage parameters. Specify either of these two parameters:

            * `--retry-policy-exchange-manager-service-s3`: Employ a service bucket on the {{ mtr-name }} side.
            * `--retry-policy-exchange-manager-s3-bucket`: Employ the user's [{{ objstorage-name }} bucket](../../storage/concepts/bucket.md). Name the bucket. Make sure to grant the [storage.editor](../../storage/security/index.md#storage-editor) role to the cluster's [service account](../../iam/concepts/users/service-accounts.md).

            For more on storage types, see [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

        * `--retry-policy-exchange-manager-additional-properties`: Additional storage parameters in `<key>=<value>` format. Learn more about parameters in [this {{ TR }} guide]({{ tr.docs }}/admin/fault-tolerant-execution.html#id1).

    1. To add the settings of query execution and resource allocation for queries, specify this parameter:

        ```bash
        {{ yc-mdb-tr }} cluster create <cluster_name> \
           ...
           --query-properties <list_of_settings>
        ```

        Where:

        * `--query-properties`: Settings of query execution and cluster resource allocation for queries in `<key>=<value>` format.

          Learn more about the [settings of cluster resource allocation for queries]({{ tr.docs }}/admin/properties-resource-management.html) and [query execution settings]({{ tr.docs }}/admin/properties-query-management.html).

    1. To set up a [maintenance window](../concepts/maintenance.md) (including for disabled clusters), provide the relevant value in the `--maintenance-window` parameter:

        ```bash
        {{ yc-mdb-tr }} cluster create <cluster_name> \
           ...
           --maintenance-window type=<maintenance_type>,`
                               `day=<day_of_week>,`
                               `hour=<sequence_number_of_hour_interval> \
        ```

        Where `type` is the maintenance type:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

    1. To configure [cluster object access rules](../concepts/access-control.md), create a file named `access_control.yaml` defining the rules and provide its name in the `--access-control-from-file` parameter:

        ```bash
        {{ yc-mdb-tr }} cluster create <cluster_name> \
           ...
           --access-control-from-file access_control.yaml
        ```

       For details, see [{#T}](../operations/access-control.md).

- {{ TF }} {#tf}

    {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../_includes/terraform-install.md) %}

    To create a {{ mtr-name }} cluster:

    1. In the configuration file, describe the resources you are creating:

        * {{ mtr-name }} cluster: Cluster description.

        * {{ mtr-name }} catalog: Catalog description.

        * {% include [Terraform network description](../../_includes/mdb/terraform/network.md) %}

        * {% include [Terraform subnet description](../../_includes/mdb/terraform/subnet.md) %}

        {% include [Terraform cluster parameters description](../../_includes/managed-trino/terraform/cluster-parameters.md) %}

        {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

    1. To create [{{ TR }} catalogs](../concepts/index.md#catalog) in the cluster, add the required number of `yandex_trino_catalog` resources to the configuration file. You can do this either when creating the cluster or later. For more information, see [Creating a {{ TR }} catalog](catalog-create.md).

    1. To enable sending {{ TR }} logs to [{{ cloud-logging-full-name }}](../../logging/migration-to-monium.md), add the `logging` section to the cluster description:

        {% include [Terraform logging parameters description](../../_includes/managed-trino/terraform/logging-parameters.md) %}

    1. To enable a [fault-tolerant query execution](../concepts/retry-policy.md) policy, add a `retry_policy` section to the cluster description:

        {% include [Terraform retry policy parameters description](../../_includes/managed-trino/terraform/retry-policy-parameters.md) %}

    1. To specify the settings of query execution and resource allocation for queries, add the `query_properties` section to the cluster description:

        {% include [Terraform query properties description](../../_includes/managed-trino/terraform/query-properties.md) %}

    1. To set the [maintenance](../concepts/maintenance.md) window that will also apply to stopped clusters, add the `maintenance_window` section to the cluster description:

        {% include [Terraform maintenance window parameters description](../../_includes/managed-trino/terraform/maintenance-window-parameters.md) %}

    1. Set the TLS parameters:

       {% include [tls description](../../_includes/managed-trino/terraform/tls.md) %}

    1. To set [access rules for cluster objects](../concepts/access-control.md), add the `yandex_trino_access_control` resource with the list of rules to the cluster description. For details, see [{#T}](../operations/access-control.md).

    1. Make sure the settings are correct.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Confirm resource changes.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

    For more information about the resources you can create with {{ TF }}, see [this provider guide]({{ tf-provider-mtr }}).

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Create a file named `body.json` and paste the following code into it:

       {% note info %}

       This example does not use all available parameters. For a complete list of parameters, see [this API article](../api-ref/Cluster/create.md#yandex.cloud.trino.v1.CreateClusterRequest).

       {% endnote %}

        ```json
        {
          "folderId": "<folder_ID>",
          "name": "<cluster_name>",
          "description": "<cluster_description>",
          "labels": { <label_list> },
          "trino": {
            "coordinatorConfig": {
              "resources": {
                "resourcePresetId": "<class_of_computing_resources>"
              }
            },
            "workerConfig": {
              "resources": {
                "resourcePresetId": "<class_of_computing_resources>"
              },
              "scalePolicy": {
                "autoScale": {
                  "minCount": "<minimum_number_of_instances>",
                  "maxCount": "<maximum_number_of_instances>"
                }
              }
            },
            "retryPolicy": {
              "policy": "<object_type_for_retry>",
              "exchangeManager": {
                "storage": {
                  "serviceS3": {},
                  "s3": {
                    "bucket": "<user_bucket_name>"
                  }
                },
                "additionalProperties": {<additional_storage_parameters>}
              },
              "additionalProperties": {<additional_retry_parameters>}
            },
            "version": "<version>",
            "resourceManagement": {
              "query": {
                "properties": {
                  <query_execution_settings>,
                  <settings_of_cluster_resource_allocation_for_queries>
                }
              }
            },
            "tls": {
              "trustedCertificates": [ <list_of_certificates> ]
            },
            "accessControl": { <access_rule_configuration> }
          },
          "network": {
            "subnetIds": [ <list_of_subnet_IDs> ],
            "securityGroupIds": [ <list_of_security_group_IDs> ],
            "privateAccess": {
              "enabled": "<enable_private_access_to_cluster>"
            }
          },
          "deletionProtection": "<deletion_protection>",
          "serviceAccountId": "<service_account_ID>",
          "logging": {
            "enabled": "<use_of_logging>",
            "folderId": "<folder_ID>",
            "minLevel": "<logging_level>"
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<day_of_week>",
              "hour": "<sequence_number_of_hour_interval>"
          }
        }
        ```

        Where:

        * `folderId`: Folder ID. You can get it with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).
        * `name`: Cluster name.
        * `description`: Cluster description.
        * `labels`: List of labels provided in `"<key>": "<value>"` format.
        * `trino`: Configuration of {{ TR }} cluster [components](../concepts/index.md#cluster-architecture).

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            * `coordinatorConfig`: Coordinator configuration.

               * `resources.resourcePresetId`: [Class of the coordinator's computing resources](../concepts/instance-types.md).

            * `workerConfig`: Worker configuration.

               * `resources.resourcePresetId`: [Class of the worker's computing resources](../concepts/instance-types.md).

               * `scalePolicy`: Worker scaling policy:

                  * `fixedScale`: Fixed scaling policy.

                     * `count`: Number of workers.

                  * `autoScale`: Autoscaling policy.

                      * `minCount`: Minimum number of workers.
                      * `maxCount`: Maximum number of workers.

                  Specify either `fixedScale` or `autoScale`.

            * `retryPolicy`: [Fault-tolerant query execution](../concepts/retry-policy.md) parameters.

               * `policy`: Query retry method. The possible values are as follows:

                  * `TASK`: Retries the intermediate task within the query that caused worker failure.
                  * `QUERY`: Retries all [stages of the query](../concepts/index.md#query-execution) in which the worker failed.

               * `exchangeManager.storage`: Bucket type used as Exchange Manager storage. Specify either of these two parameters:

                  * `serviceS3`: Use a service bucket on the {{ mtr-name }} side. `"serviceS3": {}`: Leave the object empty.
                  * `s3.bucket`: The name of the user's [{{ objstorage-name }} bucket](../../storage/concepts/bucket.md). Make sure to grant the [storage.editor](../../storage/security/index.md#storage-editor) role to the cluster's [service account](../../iam/concepts/users/service-accounts.md).

                  Lear more about storage types [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

               * `exchangeManager.additionalProperties`: Additional Exchange Manager storage parameters in `key: value` format. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

               * `additionalProperties`: Additional parameters in `key: value` format. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

            * `version`: {{ TR }} version.

               {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

            * `resourceManagement.query.properties`: Settings of query execution and cluster resource allocation for queries in `key:value` format.

              Learn more about the [settings of cluster resource allocation for queries]({{ tr.docs }}/admin/properties-resource-management.html) and [query execution settings]({{ tr.docs }}/admin/properties-query-management.html).

            * `tls`: TLS parameters.

               {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

               * `trustedCertificates`: Comma-separated list of certificates.

                  {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

               {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

            * `accessControl`: Configuration of [cluster object access rules](../concepts/access-control.md). For details, see [{#T}](../operations/access-control.md).

        * `network`: Network settings:

            * `subnetIds`: List of subnet IDs.
            * `securityGroupIds`: List of security group IDs.
            * `privateAccess.enabled`: Private access to the cluster, `true` or `false`. Enable this parameter to make the cluster accessible only via a [service connection](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletionProtection`: Enables cluster protection against accidental deletion. The possible values are `true` or `false`.

            Even with deletion protection on, one can still connect to the cluster manually and delete it.

        * `serviceAccountId`: Service account ID.
        * `logging`: Logging parameters:

            * `enabled`: Enables logging. Logs generated by {{ TR }} components will be sent to {{ cloud-logging-full-name }}. The possible values are `true` or `false`.
            * `minLevel`: Minimum logging level. The possible values are `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, and `FATAL`.
            * `folderId`: Folder ID. Logs will be written to the default [log group](../../logging/migration-to-monium.md) for this folder.
            * `logGroupId`: Custom log group ID. Logs will be written to this group.

            Specify either `folderId` or `logGroupId`.

        * `maintenanceWindow`: [Maintenance window](../concepts/maintenance.md) schedule (including for disabled clusters). Provide one of these two properties:

            * `anytime`: Maintenance takes place at any time.
            * `weeklyMaintenanceWindow`: Maintenance takes place once a week at the specified time:

                * `day`: Day of week, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                * `hour`: UTC hour interval, from `1` to `24`.

                  > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

    1. Call the [create](../api-ref/Cluster/create.md) REST API method for the [Cluster](../api-ref/Cluster/index.md) resource, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters' \
            --data '@body.json'
        ```

    1. View the [server response](../api-ref/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Create a file named `body.json` and paste the following code into it:

       {% note info %}

       This example does not use all available parameters. For a complete list of parameters, see [this API article](../api-ref/grpc/Cluster/create.md#yandex.cloud.trino.v1.CreateClusterRequest).

       {% endnote %}

        ```json
        {
          "folder_id": "<folder_ID>",
          "name": "<cluster_name>",
          "description": "<cluster_description>",
          "labels": { <label_list> },
          "trino": {
            "coordinator_config": {
              "resources": {
                "resource_preset_id": "<class_of_computing_resources>"
              }
            },
            "worker_config": {
              "resources": {
                "resource_preset_id": "<class_of_computing_resources>"
              },
              "scale_policy": {
                "auto_scale": {
                  "min_count": "<minimum_number_of_instances>",
                  "max_count": "<maximum_number_of_instances>"
                }
              }
            },
            "retry_policy": {
              "policy": "<object_type_for_retry>",
              "exchange_manager": {
                "storage": {
                  "service_s3": "",
                  "s3": {
                    "bucket": "<user_bucket_name>"
                  }
                },
                "additional_properties": {<additional_storage_parameters>}
              },
              "additional_properties": {<additional_retry_parameters>}
            },
            "version": "<version>",
            "resource_management": {
              "query": {
                "properties": {
                  <query_execution_settings>,
                  <settings_of_cluster_resource_allocation_for_queries>
                }
              }
            },
            "tls": {
              "trusted_certificates": [ <list_of_certificates> ]
            },
            "access_control": { <access_rule_configuration> }
          },
          "network": {
            "subnet_ids": [ <list_of_subnet_IDs> ],
            "security_group_ids": [ <list_of_security_group_IDs> ],
            "private_access": {
              "enabled": "<enable_private_access_to_cluster>"
            }
          },
          "deletion_protection": "<deletion_protection>",
          "service_account_id": "<service_account_ID>",
          "logging": {
            "enabled": "<use_of_logging>",
            "folder_id": "<folder_ID>",
            "min_level": "<logging_level>"
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<day_of_week>",
              "hour": "<sequence_number_of_hour_interval>"
          }
        }
        ```

        Where:

        * `folder_id`: Folder ID. You can get it with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).
        * `name`: Cluster name.
        * `description`: Cluster description.
        * `labels`: List of labels provided in `"<key>": "<value>"` format.
        * `trino`: Configuration of {{ TR }} cluster [components](../concepts/index.md#cluster-architecture).

            {% include [host-resources-note](../../_includes/managed-trino/host-resources-note.md) %}

            * `coordinator_config`: Coordinator configuration.

               * `resources.resource_preset_id`: [Class of the coordinator's computing resources](../concepts/instance-types.md).

            * `worker_config`: Worker configuration.

               * `resources.resource_preset_id`: [Class of the worker's computing resources](../concepts/instance-types.md).

               * `scale_policy`: Worker scaling policy:

                   * `fixed_scale`: Fixed scaling policy.

                      * `count`: Number of workers.

                   * `auto_scale`: Autoscaling policy.

                      * `min_count`: Minimum number of workers.
                      * `max_count`: Maximum number of workers.

                    Specify either `fixed_scale` or `auto_scale`.

            * `retry_policy`: [Fault-tolerant query execution](../concepts/retry-policy.md) parameters.

               * `policy`: Query retry method. The possible values are as follows:

                  * `TASK`: Retries the intermediate task within the query that caused worker failure.
                  * `QUERY`: Retries all [stages of the query](../concepts/index.md#query-execution) in which the worker failed.

               * `exchange_manager.storage`: Bucket type used as Exchange Manager storage. Specify either of these two parameters:

                  * `service_s3`: Use a service bucket on the {{ mtr-name }} side. `"service_s3": ""`: Leave empty.
                  * `s3.bucket`: The name of the user's [{{ objstorage-name }} bucket](../../storage/concepts/bucket.md). Make sure to grant the [storage.editor](../../storage/security/index.md#storage-editor) role to the cluster's [service account](../../iam/concepts/users/service-accounts.md).

                  Lear more about storage types [{#T}](../concepts/retry-policy.md#exchange-manager-storage).

               * `exchange_manager.additional_properties`: Additional Exchange Manager storage parameters in `key: value` format. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

               * `additional_properties`: Additional parameters in `key: value` format. Learn more about parameters in [this {{ TR }} guide](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

            * `version`: {{ TR }} version.

               {% include [change-version-note](../../_includes/managed-trino/change-version-note.md) %}

            * `resource_management.query.properties`: Settings of query execution and cluster resource allocation for queries in `key:value` format.

              Learn more about the [settings of cluster resource allocation for queries]({{ tr.docs }}/admin/properties-resource-management.html) and [query execution settings]({{ tr.docs }}/admin/properties-query-management.html).

            * `tls`: TLS parameters.

               {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#tls) %}

               * `trusted_certificates`: Comma-separated list of certificates.

                  {% include notitle [tls](../../_includes/managed-trino/cluster-settings.md#cert-list) %}

               {% include notitle [tls-pg-ch](../../_includes/managed-trino/cluster-settings.md#tls-pg-ch) %}

            * `access_control`: Configuration of [cluster object access rules](../concepts/access-control.md). For details, see [{#T}](../operations/access-control.md).

        * `network`: Network settings:

            * `subnet_ids`: List of subnet IDs.
            * `security_group_ids`: List of security group IDs.
            * `private_access.enabled`: Private access to the cluster, `true` or `false`. Enable this parameter to make the cluster accessible only via a [service connection](../../managed-trino/concepts/network.md#private-endpoint).

               {% include [unchangeable-private-access](../../_includes/managed-trino/unchangeable-private-access.md) %}

        * `deletion_protection`: Enables cluster protection against accidental deletion. The possible values are `true` or `false`.

            Even with deletion protection on, one can still connect to the cluster manually and delete it.

        * `service_account_id`: Service account ID.
        * `logging`: Logging parameters:

            * `enabled`: Enables logging. Logs generated by {{ TR }} components will be sent to {{ cloud-logging-full-name }}. The possible values are `true` or `false`.
            * `min_level`: Minimum logging level. The possible values are `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR`, and `FATAL`.
            * `folder_id`: Folder ID. Logs will be written to the default [log group](../../logging/migration-to-monium.md) for this folder.
            * `log_group_id`: Custom log group ID. Logs will be written to this group.

            Specify either `folder_id` or `log_group_id`.

        * `maintenance_window`: [Maintenance window](../concepts/maintenance.md) schedule (including for disabled clusters). Provide one of these two properties:

            * `anytime`: Maintenance takes place at any time.
            * `weekly_maintenance_window`: Maintenance takes place once a week at the specified time:

                * `day`: Day of week, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                * `hour`: UTC hour interval, from `1` to `24`.

                  > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

    1. Call the [ClusterService/Create](../api-ref/grpc/Cluster/create.md) gRPC API method, e.g., via the following {{ api-examples.grpc.tool }} request:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-trino }}:{{ port-https }} \
            yandex.cloud.trino.v1.ClusterService.Create \
            < body.json
        ```

    1. Check the [server response](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

{% endlist %}

## Examples {#examples}

{% list tabs group=instructions %}

- CLI {#cli}

    Create a {{ mtr-name }} cluster with the following test specifications:

    * Name: `mytr`.
    * Service account: `ajev56jp96ji********`.
    * Subnet: `{{ subnet-id }}`.
    * Security group: `{{ security-group }}`.
    * [Class of the coordinator's computing resources](../concepts/instance-types.md): `c4-m16`.
    * Four workers with [computing resource class](../concepts/instance-types.md) `c4-m16`.
    * Accidental deletion protection enabled.

    Run this command:

    ```bash
    {{ yc-mdb-tr }} cluster create \
       --name mytr \
       --service-account-id ajev56jp96ji******** \
       --subnet-ids {{ subnet-id }} \
       --security-group-ids {{ security-group }} \
       --coordinator resource-preset-id=c4-m16 \
       --worker resource-preset-id=c4-m16,count=4 \
       --deletion-protection
    ```

- {{ TF }} {#tf}

    Create a {{ mtr-name }} cluster and its supporting network, using the following test specifications:

    * Name: `mytr`.
    * Service account: `ajev56jp96ji********`.
    * Network: `mtr-network`.
    * Subnet: `mtr-subnet`. The subnet availability zone is `ru-central1-a`; the range is `10.1.0.0/16`.
    * [Class of the coordinator's computing resources](../concepts/instance-types.md): `c4-m16`.
    * Four workers with [computing resource class](../concepts/instance-types.md) `c4-m16`.
    * Accidental deletion protection enabled.

    The configuration file for this cluster is as follows:

    ```hcl
    resource "yandex_trino_cluster" "mytr" {
      name                = "mytr"
      service_account_id  = "ajev56jp96ji********"
      deletion_protection = true
      subnet_ids          = [yandex_vpc_subnet.mtr-subnet.id]

      coordinator = {
        resource_preset_id = "c4-m16"
      }

      worker = {
        fixed_scale = {
          count = 4
        }
        resource_preset_id = "c4-m16"
      }
    }

    resource "yandex_vpc_network" "mtr-network" {
      name = "mtr-network"
    }

    resource "yandex_vpc_subnet" "mtr-subnet" {
      name           = "mtr-subnet"
      zone           = "ru-central1-a"
      network_id     = yandex_vpc_network.mtr-network.id
      v4_cidr_blocks = ["10.1.0.0/16"]
    }
    ```

{% endlist %}
