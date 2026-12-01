---
title: How to create a {{ mgp-name }} cluster
description: Follow this guide to create a {{ mgp-full-name }} cluster.
alternate:
  - href: en/managed-greenplum/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Creating a cluster {{ mgp-name }}


A {{ mgp-name }} cluster consists of master hosts that get client queries and segment hosts that process and store data.

For more information, see [{#T}](../concepts/index.md).


## Roles for creating a cluster {#roles}

To create and use a {{ mgp-name }} cluster, your {{ yandex-cloud }} account needs the following roles:

* {% include [roles-mgp-editor](../../_includes/mdb/mgp/roles-mgp-editor.md) %}
* {% include [roles-vpc-user](../../_includes/mdb/roles-vpc-user.md) %}
* {% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-create-cluster.md) %}

For more information about assigning roles, see [this {{ iam-full-name }} guide](../../iam/operations/roles/grant.md).


## Creating a cluster {#create-cluster}

When creating a cluster, you can encrypt its disks using a custom KMS key. To do this, select `local-ssd` as the disk type for the master and segment hosts. Encryption may slightly reduce disk subsystem performance in some use scenarios. For more on conditions and required permissions, see [Disk encryption](../concepts/storage.md#disk-encryption).

{% list tabs group=instructions %}

- Management console {#console}

    To create a {{ mgp-name }} cluster:

    1. In the [management console]({{ link-console-main }}), select the folder where you want to create a database cluster.
    1. [Navigate]({{ link-console-main }}/link/managed-greenplum) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-greenplum }}**.
    1. Click **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Enter a name for the cluster. It must be unique within the folder.
    1. Optionally, enter a description for the cluster.
    1. Select the environment where you want to create your cluster (you cannot change the environment once the cluster is created):
        * `PRODUCTION`: For stable versions of your applications.
        * `PRESTABLE`: For testing purposes. The prestable environment is similar to the production environment and likewise covered by an SLA, but it is the first to get new features, improvements, and bug fixes. In the prestable environment, you can test new versions for compatibility with your application.
    1. Select the DBMS version.

    
    1. Optionally, select groups of [dedicated hosts](../../compute/concepts/dedicated-host.md) to place master hosts or segment hosts on dedicated hosts. You can assign groups to one of the two {{ mgp-name }} host types or to both of them at once.

        You must first [create](../../compute/operations/dedicated-host/create-host-group.md) a group of dedicated hosts in {{ compute-full-name }}.

        {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}


    1. Under **{{ ui-key.yacloud.mdb.forms.section_network }}**, select:

        * [Cloud network](../../vpc/concepts/network.md#network) to host the cluster.

        * [Security groups](../../vpc/concepts/security-groups.md) for the cluster's network traffic. You may need to additionally [set up security groups](connect/index.md#configuring-security-groups) to be able connect to the cluster.

        * [Availability zone](../../overview/concepts/geo-scope.md) and [subnet](../../vpc/concepts/network.md#subnet) to host the cluster. To create a new subnet, click **{{ ui-key.yacloud.mdb.forms.label_add-subnetwork }}** in the list of subnets.

           {% include [zone-cannot-be-changed](../../_includes/mdb/mgp/zone-cannot-be-changed.md) %}

           {% include [zone-d-disk-restrictions](../../_includes/mdb/ru-central1-d-local-ssd.md) %}

        
        * The **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}** option to enable connecting to the cluster from the internet.


    1. Optionally, enable **{{ ui-key.yacloud.greenplum.section_cloud-storage }}**.

        It enables [hybrid storage](../concepts/hybrid-storage.md). You cannot disable hybrid storage after you save your cluster settings.

        {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

    1. Specify the admin user credentials. This special user is required for managing the cluster and cannot be deleted. For more information, see [Users and roles](../concepts/cluster-users.md).

        * **{{ ui-key.yacloud.mdb.forms.database_field_user-login }}** may contain Latin letters, numbers, hyphens, and underscores, but cannot start with a hyphen. It must be from 1 to 32 characters long.

            {% include [reserved-usernames-note](../../_includes/mdb/mgp/reserved-usernames-note.md) %}

        * The **{{ ui-key.yacloud.mdb.forms.database_field_user-password }}** must be from 8 to 128 characters long.

    1. Specify additional cluster settings, if required:

        * {% include [Backup time](../../_includes/mdb/console/backup-time.md) %}
        * **{{ ui-key.yacloud.mdb.forms.maintenance-window-type }}**: [Maintenance](../concepts/maintenance.md) window settings:

            {% include [Maintenance window](../../_includes/mdb/console/maintenance-window-description.md) %}

        
        * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}**: Select an existing service account for accessing {{ yandex-cloud }} services or create a new one.
        * **{{ ui-key.yacloud.logging.field_logging }}**: Enables logging of cluster operations. You pay for log storage according to the {{ cloud-logging-full-name }} pricing policy. For logging, [assign](../../iam/operations/sa/assign-role-for-sa.md) the `logging.writer` role to the service account you selected.

          If you enable this option, configure the logging settings:

          * Specify the logging destination:

             * **{{ ui-key.yacloud.common.folder }}**: Log to the default log group for the selected folder.
             * **{{ ui-key.yacloud.logging.label_group }}**: Log either to a new [log group](../../logging/migration-to-monium.md) or one selected from the list.

          * Select the logs you need:

             * **Command Center logs**: Enables [Command Center](../concepts/command-center.md) logs.
             * **Greenplum logs**: Enables DBMS logging. Use [Log min messages](../concepts/settings-list.md#setting-log-min-messages) under **{{ ui-key.yacloud.mdb.forms.section_settings }}** to specify the logging level.


        
        * {% include [Datalens access](../../_includes/mdb/console/datalens-access.md) %}
        * {% include [Query access](../../_includes/mdb/console/query-access.md) %}
        * {% include [WebSQL access](../../_includes/mdb/console/websql-access.md) %}



        * {% include [Deletion protection](../../_includes/mdb/console/deletion-protection.md) %}

            {% include [deletion-protection-limits-data](../../_includes/mdb/deletion-protection-limits-data.md) %}

    1. Optionally, configure the operating mode and [connection pooler](../concepts/pooling.md) settings under **{{ ui-key.yacloud.mdb.forms.section_pooler }}**:

        {% include [Pooling mode](../../_includes/mdb/mgp/pooling-mode.md) %}

    1. Optionally, under **{{ ui-key.yacloud.greenplum.section_background-activities }}**, edit the settings for [routine maintenance operations](../concepts/maintenance.md#regular-ops):

        {% include [background activities](../../_includes/mdb/mgp/background-activities-console.md) %}

    1. Specify the master host properties on the **{{ ui-key.yacloud.greenplum.section_resource-master }}** tab. For the recommended configuration, see [Calculating the cluster configuration](../concepts/calculate-specs.md#master).

        * [{{ ui-key.yacloud.mdb.forms.section_resource }}](../concepts/instance-types.md): Defines the technical properties of the VMs on which the cluster's master hosts will be deployed.

        * Under **{{ ui-key.yacloud.mdb.forms.section_storage }}**, select the [disk type](../concepts/storage.md) and specify its size. The available disk types [depend](../concepts/storage.md) on the selected host class.

          {% include [warn-storage-resize](../../_includes/mdb/mgp/warn-storage-resize.md) %}

    1. Specify the properties of segment hosts on the **{{ ui-key.yacloud.greenplum.section_resource-segment }}** tab. For the recommended configuration, see [Calculating the cluster configuration](../concepts/calculate-specs.md#segment).

        * Number of segment hosts.
        * [Number of segments per host](../concepts/index.md). The maximum value of this setting depends on the host class.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * [Host class](../concepts/instance-types.md): Defines the technical properties of the VMs on which the cluster's segment hosts will be deployed.
        * Under **{{ ui-key.yacloud.mdb.forms.section_storage }}**, select the [disk type](../concepts/storage.md) and specify its size. The available disk types [depend](../concepts/storage.md) on the selected host class.

           {% include [warn-storage-resize](../../_includes/mdb/mgp/warn-storage-resize.md) %}

           * Select the storage size.

    1. If required, configure the [cluster-level DBMS settings](../concepts/settings-list.md#dbms-cluster-settings).

    1. Click **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To create a {{ mgp-name }} cluster:

    
    1. Check whether the folder has any subnets for cluster hosts:

        ```bash
        yc vpc subnet list
        ```

        If there are no subnets in the folder, [create the right ones](../../vpc/operations/subnet-create.md) in {{ vpc-short-name }}.


    1. View the description of the CLI command for creating a cluster:

        ```bash
        {{ yc-mdb-gp }} cluster create --help
        ```

    1. Specify the cluster properties in this command (the example does not show all that are available):

        
        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           --greenplum-version=<DBMS_version> \
           --environment=<environment> \
           --network-name=<network_name> \
           --user-name=<username> \
           --user-password=<user_password> \
           --master-config resource-id=<host_class>,`
                          `disk-size=<storage_size_in_GB>,`
                          `disk-type=<network-ssd|network-ssd-nonreplicated|local-ssd> \
           --segment-config resource-id=<host_class>,`
                          `disk-size=<storage_size_in_GB>,`
                          `disk-type=<network-ssd-nonreplicated|local-ssd> \
           --zone-id=<availability_zone> \
           --subnet-id=<subnet_ID> \
           --assign-public-ip=<enable_public_access_to_cluster_hosts> \
           --security-group-ids=<list_of_security_group_IDs> \
           --cloud-storage-enable=<use_hybrid_storage> \
           --deletion-protection
        ```

        {% note info %}

        The cluster name must be unique within a folder. It may contain Latin letters, numbers, hyphens, and underscores. The name may be up to 63 characters long.

        {% endnote %}

        Where:

        * `--greenplum-version`: DBMS version, {{ versions-gp.cli.str }} or {{ versions-cb.cli.str }}.
        * `--environment`: Environment:
            * `PRODUCTION`: For stable versions of your applications.
            * `PRESTABLE`: For testing purposes. The prestable environment is similar to the production environment and likewise covered by an SLA, but it is the first to get new features, improvements, and bug fixes. In the prestable environment, you can test new versions for compatibility with your application.
        * `--network-name`: [Network name](../../vpc/concepts/network.md#network).
        * `--user-name`: Username. It may contain Latin letters, numbers, hyphens, and underscores, and must start with a letter, number, or underscore. It must be from 1 to 32 characters long.
        * `--user-password`: Password. It must be from 8 to 128 characters long.
        * `--master-config` and `--segment-config`: Master and segment host configuration:
            * `resource-id`: [Host class](../concepts/instance-types.md).

                {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

            * `disk-size`: Storage size in GB.
            * `disk-type`: [Disk type](../concepts/storage.md):
                * `network-ssd` (for master hosts only)
                * `local-ssd`
                * `network-ssd-nonreplicated`

        * `--zone-id`: [Availability zone](../../overview/concepts/geo-scope.md).
        * `--subnet-id`: [Subnet ID](../../vpc/concepts/network.md#subnet). You need to specify the ID if the selected availability zone has two or more subnets.
        * `--assign-public-ip`: Flag used if [public access](../concepts/network.md#public-access-to-a-host) to the hosts is required, `true` or `false`.
        * `--security-group-ids`: List of [security group](../../vpc/concepts/security-groups.md) IDs.
        * `--cloud-storage-enable`: Use of [hybrid storage](../concepts/hybrid-storage.md). 

          Set to `true` to enable hybrid storage. You cannot disable hybrid storage after you save your cluster settings.

          {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}


            {% include [deletion-protection-limits-data](../../_includes/mdb/deletion-protection-limits-data.md) %}

    1. To set the start time for the backup, provide a value in `HH:MM:SS` format under `--backup-window-start`:

        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           ...
           --backup-window-start=<backup_start_time>
        ```

    
    1. Optionally, to create a cluster based on [dedicated host](../../compute/concepts/dedicated-host.md) groups, specify their IDs as a comma-separated list in the `--master-host-group-ids` and `--segment-host-group-ids` parameters:

        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           ...
           --master-host-group-ids=<IDs_of_dedicated_host_groups_for_master_hosts> \
           --segment-host-group-ids=<IDs_of_dedicated_host_groups_for_segment_hosts>
        ```

        You can assign groups to one of the two {{ mgp-name }} host types or to both of them at once.

        You must first [create](../../compute/operations/dedicated-host/create-host-group.md) a group of dedicated hosts in {{ compute-full-name }}.

        {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}


    1. To set up a [maintenance](../concepts/maintenance.md) window (including for disabled clusters), provide a value in the `--maintenance-window` parameter when creating your cluster:

        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           ...
           --maintenance-window type=<maintenance_type>,`
                               `day=<day_of_week>,`
                               `hour=<sequence_number_of_hour_interval> \
        ```

        Where `type` is the maintenance type:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

    
    1. To allow access to the cluster from different services, provide the `true` value in the relevant parameters when creating the cluster:

        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           ...
           --datalens-access=<allow_access_from_{{ datalens-name }}> \
           --yandexquery-access=<allow_access_from_Yandex_Query> \
           --websql-access=<allow_access_from_{{ websql-name }}>
        ```

        Available services:

        * `--datalens-access`: [{{ datalens-full-name }}](../../datalens/concepts/index.md)
        * `--yandexquery-access`: [{{ yq-full-name }}](../../query/concepts/index.md)
        * `--websql-access`: [{{ websql-full-name }}](../../websql/concepts/index.md)



    
    1. To enable [transferring logs to {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md), specify the following parameters when creating the cluster:

        ```bash
        {{ yc-mdb-gp }} cluster create <cluster_name> \
           ...
           --service-account <service_account_ID> \
           --log-enabled \
           --log-command-center-enabled \
           --log-greenplum-enabled \
           --log-pooler-enabled \
           --log-folder-id <folder_ID>
        ```

        Where:

        * `--service-account`: Service account ID.
        * `--log-enabled`: Enables log transfer. Required for other flags responsible for transferring specific logs, e.g., `--log-greenplum-enabled`.
        * `--log-command-center-enabled`: Transferring [Command Center](../concepts/command-center.md) logs.
        * `--log-greenplum-enabled`: Transferring DBMS logs.
        * `--log-pooler-enabled`: Transferring [connection pooler](../concepts/pooling.md) logs.
        * `--log-folder-id`: ID of the folder whose log group you want to use.
        * `--log-group-id`: ID of the log group to write logs to.

            Specify either `--log-folder-id` or `--log-group-id`.


- {{ TF }} {#tf}

  
  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}


  To create a {{ mgp-name }} cluster:

  1. In the command line, navigate to the directory that will contain the {{ TF }} configuration files describing your infrastructure. If there is no such directory, create one.

  
  1. {% include [terraform-install](../../_includes/terraform-install.md) %}

  1. Create a configuration file describing the [cloud network](../../vpc/concepts/network.md#network) and [subnets](../../vpc/concepts/network.md#subnet).

      The cluster is hosted on a cloud network. If you already have a network in place, you do not need to describe it again.

      Cluster hosts are located on the selected cloud network's subnets. If you already have suitable subnets, you do not need to describe them again.

      Below is an example of a configuration file describing a single-subnet cloud network:

      ```hcl
      resource "yandex_vpc_network" "<network_name_in_{{ TF }}>" { name = "<network_name>" }
      resource "yandex_vpc_subnet" "<subnet_name_in_{{ TF }}>" {
        name           = "<subnet_name>"
        zone           = "<availability_zone>"
        network_id     = yandex_vpc_network.<network_name_in_{{ TF }}>.id
        v4_cidr_blocks = ["<subnet>"]
      }
      ```


  1. Create a configuration file with a description of the cluster and its hosts.

      Here is an example of the configuration file structure:

      
      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<cluster_name_in_{{ TF }}>" {
        name                = "<cluster_name>"
        environment         = "<environment>"
        network_id          = yandex_vpc_network.<network_name_in_{{ TF }}>.id
        zone                = "<availability_zone>"
        subnet_id           = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
        assign_public_ip    = <enable_public_access_to_cluster_hosts>
        deletion_protection = <protect_cluster_from_deletion>
        version             = "<DBMS_version>"
        master_host_count   = <number_of_master_hosts>
        segment_host_count  = <number_of_segment_hosts>
        segment_in_host     = <number_of_segments_per_host>
        master_subcluster {
          resources {
            resource_preset_id = "<host_class>"
            disk_size          = <storage_size_in_GB>
            disk_type_id       = "<disk_type>"
          }
        }
        segment_subcluster {
          resources {
            resource_preset_id = "<host_class>"
            disk_size          = <storage_size_in_GB>
            disk_type_id       = "<disk_type>"
          }
        }

        access {
          data_lens    = <allow_access_from_{{ datalens-name }}>
          yandex_query = <allow_access_from_Yandex_Query>
        }

        cloud_storage {
          enable = <use_hybrid_storage>
        }

        user_name     = "<username>"
        user_password = "<password>"

        security_group_ids = ["<list_of_security_group_IDs>"]
      }
      ```




      Where:

      
      * `assign_public_ip`: Public access to cluster hosts, `true` or `false`.


      * `deletion_protection`: Cluster deletion protection, `true` or `false`.

          {% include [deletion-protection-limits-data](../../_includes/mdb/deletion-protection-limits-data.md) %}

      * `version`: DBMS version.
      * `master_host_count`: Number of master hosts, 2.
      * `segment_host_count`: Number of segment hosts, between 2 and 32.
      * `segment_in_host`: [Number of segments per host](../concepts/index.md). The maximum value of this setting depends on the host class.

          {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

      
      * `access.data_lens`: Access to the cluster from [{{ datalens-full-name }}](../../datalens/concepts/index.md), `true` or `false`.

      * `access.yandex_query`: Access to the cluster from [{{ yq-full-name }}](../../query/concepts/index.md), `true` or `false`.



      * `cloud_storage.enable`: Use of [hybrid storage](../concepts/hybrid-storage.md).

        Set to `true` to enable hybrid storage. You cannot disable hybrid storage after you save your cluster settings.

        {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

      For more information about the resources you can create with {{ TF }}, see [this provider guide]({{ tf-provider-mgp }}).

  
  1. Optionally, specify [dedicated host](../../compute/concepts/dedicated-host.md) groups to place master or segment hosts on dedicated hosts:

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<cluster_name_in_{{ TF }}>" {
        ...
        master_host_group_ids = [<IDs_of_dedicated_host_groups_for_master_hosts>]
        segment_host_group_ids = [<IDs_of_dedicated_host_groups_for_segment_hosts>]
        ...
      }
      ```

      You can assign groups to one of the two {{ mgp-name }} host types or to both of them at once.

      You must first [create](../../compute/operations/dedicated-host/create-host-group.md) a group of dedicated hosts in {{ compute-full-name }}.

      {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

  1. To enable [transferring logs to {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md), specify the following parameters:

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<cluster_name_in_{{ TF }}>" {
        ...
        service_account_id="<service_account_ID>"
        logging {
          enabled                = <enable_transferring_logs>
          command_center_enabled = <transfer_Yandex_Command_Center_logs>
          greenplum_enabled      = <transfer_DBMS_logs>
          pooler_enabled         = <transfer_connection_pooler_logs>
          folder_id              = "<folder_ID>"
        }
      }
      ```

      Where:

      * `service_account_id`: Service account ID.
      * `logging`: Log transfer settings:

          * `enabled`: Manages log transfer, `true` or `false`. To enable parameters responsible for transferring specific logs, provide the `true` value.
          * `command_center_enabled`: Transferring [Command Center](../concepts/command-center.md) logs, `true` or `false`.
          * `greenplum_enabled`: Transferring DBMS logs, `true` or `false`.
          * `pooler_enabled`: Transferring [connection pooler](../concepts/pooling.md) logs, `true` or `false`.
          * `folder_id`: ID of the folder whose log group you want to use.
          * `log_group_id`: ID of the log group to write logs to.

              Specify either `folder_id` or `log_group_id`.

  1. To set the [maintenance window](../concepts/maintenance.md#maintenance-window) that will also apply to stopped clusters, add the `maintenance_window` section to the cluster description:

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<cluster_name_in_{{ TF }}>" {
        ...
        maintenance_window {
          type = "<maintenance_type>"
          day  = "<day_of_week>"
          hour = <sequence_number_of_hour_interval>
        }
        ...
      }
      ```

      Where:

      {% include [terraform-maintenance-window](../../_includes/mdb/mgp/terraform-maintenance-window.md) %}


  1. Validate your {{ TF }} configuration:

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Create a cluster:

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

      {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Create a file named `body.json` and paste the following code into it:

        
        ```json
        {
          "folderId": "<folder_ID>",
          "name": "<cluster_name>",
          "environment": "<environment>",
          "config": {
            "version": "<DBMS_version>",
            "access": {
              "dataLens": <allow_access_from_{{ datalens-name }}>,
              "yandexQuery": <allow_access_from_Yandex_Query>
            },
            "zoneId": "<availability_zone>",
            "subnetId": "<subnet_ID>",
            "assignPublicIp": <enable_public_access_to_cluster_hosts>
          },
          "masterConfig": {
            "resources": {
              "resourcePresetId": "<host_class>",
              "diskSize": "<storage_size_in_bytes>",
              "diskTypeId": "<disk_type>"
            }
          },
          "segmentConfig": {
            "resources": {
              "resourcePresetId": "<host_class>",
              "diskSize": "<storage_size_in_bytes>",
              "diskTypeId": "<disk_type>"
            }
          },
          "masterHostCount": "<number_of_master_hosts>",
          "segmentHostCount": "<number_of_segment_hosts>",
          "segmentInHost": "<number_of_segments_per_host>",
          "userName": "<username>",
          "userPassword": "<user_password>",
          "networkId": "<network_ID>",
          "securityGroupIds": [
              "<security_group_1_ID>",
              "<security_group_2_ID>",
              ...
              "<security_group_N_ID>"
          ],
          "deletionProtection": <protect_cluster_from_deletion>,
          "configSpec": {
            "pool": {
              "mode": "<operation_mode>",
              "size": "<number_of_client_connections>",
              "clientIdleTimeout": "<client_timeout>",
              "idleInTransactionTimeout": "<client_timeout_during_transaction>"
            }
          },
          "cloudStorage": {
            "enable": <use_hybrid_storage>
          },
          "masterHostGroupIds": [
            "string"
          ],
          "segmentHostGroupIds": [
            "string"
          ],
          "serviceAccountId": "<service_account_ID>",
          "logging": {
            "enabled": "<enable_transferring_logs>",
            "commandCenterEnabled": "<transfer_Yandex_Command_Center_logs>",
            "greenplumEnabled": "<transfer_DBMS_logs>",
            "poolerEnabled": "<transfer_connection_pooler_logs>",
            "folderId": "<folder_ID>"
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
            "day": "<day_of_week>",
            "hour": "<sequence_number_of_hour_interval>"
            }
          }
        }
        ```




        Where:

        * `folderId`: Folder ID. You can get it from the [list of your cloud folders](../../resource-manager/operations/folder/get-id.md).
        * `name`: Cluster name.
        * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.
        * `config`: Cluster settings:

            * `version`: DBMS version.

            
            * `access`: Settings for access to the cluster from the following {{ yandex-cloud }} services:

                * `dataLens`: [{{ datalens-full-name }}](../../datalens/index.yaml), `true` or `false`.
                * `yandexQuery`: [{{ yq-full-name }}](../../query/concepts/index.md), `true` or `false`.



            * `zoneId`: [Availability zone](../../overview/concepts/geo-scope.md).
            * `subnetId`: [Subnet ID](../../vpc/concepts/network.md#subnet).
            * `assignPublicIp`: Public access to cluster hosts, `true` or `false`.

        * `masterConfig.resources`, `segmentConfig.resources`: Master and segment host configuration in the cluster:

            * `resourcePresetId`: [Host class](../concepts/instance-types.md).
            * `diskSize`: Disk size, in bytes.
            * `diskTypeId`: [Disk type](../concepts/storage.md).

        * `masterHostCount`: Number of master hosts, `1` or `2`.
        * `segmentHostCount`: Number of segment hosts, from `2` to `32`.
        * `segmentInHost`: [Number of segments per host](../concepts/index.md). The maximum value of this setting depends on the host class.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * `userName`: Username.
        * `userPassword`: User password.
        * `networkId`: ID of the [network](../../vpc/concepts/network.md#network) the cluster will be in.

        
        * `securityGroupIds`: [Security group](../concepts/network.md#security-groups) IDs.


        * `deletionProtection`: Cluster deletion protection, `true` or `false`.

            {% include [deletion-protection-limits-data](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `configSpec.pool`: [Connection pooler](../concepts/pooling.md) settings:

            * `mode`: Operation mode, `SESSION` or `TRANSACTION`.
            * `size`: Maximum number of client connections.
            * `clientIdleTimeout`: Idle timeout for a client connection, in seconds.
            * `idleInTransactionTimeout`: Idle timeout for a client connection with an open transaction (in seconds).

        * `cloudStorage.enable`: Use of [hybrid storage](../concepts/hybrid-storage.md).

            Set to `true` to enable hybrid storage. You cannot disable hybrid storage after you save your cluster settings.

            {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        
        * `masterHostGroupIds` and `segmentHostGroupIds`: IDs of [dedicated host](../../compute/concepts/dedicated-host.md) groups for master and segment hosts. This is an optional setting.

            You must first [create](../../compute/operations/dedicated-host/create-host-group.md) a group of dedicated hosts in {{ compute-full-name }}.

            {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

        * `serviceAccountId`: Service account ID.
        * `logging`: Settings for [transferring logs to {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md):

            * `enabled`: Manages log transfer, `true` or `false`. To enable parameters responsible for transferring specific logs, provide the `true` value.
            * `commandCenterEnabled`: Transferring [Command Center](../concepts/command-center.md) logs, `true` or `false`.
            * `greenplumEnabled`: Transferring DBMS logs, `true` or `false`.
            * `poolerEnabled`: Transferring [connection pooler](../concepts/pooling.md) logs, `true` or `false`.
            * `folderId`: ID of the folder whose log group you want to use.
            * `logGroupId`: ID of the log group to write logs to.

                Specify either `folderId` or `logGroupId`.


        * `maintenanceWindow`: [Maintenance window](../concepts/maintenance.md#maintenance-window) settings. Provide one of these parameters:

            * `anytime`: Allows performing maintenance at any time; default option.
            * `weeklyMaintenanceWindow`: Maintenance takes place once a week at the specified time:

                * `day`: Day of week, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                * `hour`: UTC hour interval, from `1` to `24`.

                  > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

    1. Call the [Cluster.Create](../api-ref/Cluster/create.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters' \
            --data "@body.json"
        ```

    1. Check the [server response](../api-ref/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Create a file named `body.json` and paste the following code into it:

        
        ```json
        {
          "folder_id": "<folder_ID>",
          "name": "<cluster_name>",
          "environment": "<environment>",
          "config": {
            "version": "<DBMS_version>",
            "access": {
              "data_lens": <allow_access_from_{{ datalens-name }}>,
              "yandex_query": <allow_access_from_Yandex_Query>
            },
            "zone_id": "<availability_zone>",
            "subnet_id": "<subnet_ID>",
            "assign_public_ip": <enable_public_access_to_cluster_hosts>
          },
          "master_config": {
            "resources": {
              "resource_preset_id": "<host_class>",
              "disk_size": "<storage_size_in_bytes>",
              "disk_type_id": "<disk_type>"
            }
          },
          "segment_config": {
            "resources": {
              "resource_preset_id": "<host_class>",
              "disk_size": "<storage_size_in_bytes>",
              "disk_type_id": "<disk_type>"
            }
          },
          "master_host_count": "<number_of_master_hosts>",
          "segment_host_count": "<number_of_segment_hosts>",
          "segment_in_host": "<number_of_segments_per_host>",
          "user_name": "<username>",
          "user_password": "<user_password>",
          "network_id": "<network_ID>",
          "security_group_ids": [
              "<security_group_1_ID>",
              "<security_group_2_ID>",
              ...
              "<security_group_N_ID>"
          ],
          "deletion_protection": <protect_cluster_from_deletion>
          "config_spec": {
            "pool": {
              "mode": "<operation_mode>",
              "size": "<number_of_client_connections>",
              "client_idle_timeout": "<client_timeout>",
              "idle_in_transaction_timeout": "<client_timeout_during_transaction>"
            }
          },
          "cloud_storage": {
            "enable": <use_hybrid_storage>
          },
          "master_host_group_ids": [
            "string"
          ],
          "segment_host_group_ids": [
            "string"
          ],
          "service_account_id": "<service_account_ID>",
          "logging": {
            "enabled": "<enable_transferring_logs>",
            "command_center_enabled": "<transfer_Yandex_Command_Center_logs>",
            "greenplum_enabled": "<transfer_DBMS_logs>",
            "pooler_enabled": "<transfer_connection_pooler_logs>",
            "folder_id": "<folder_ID>"
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<day_of_week>",
              "hour": "<sequence_number_of_hour_interval>"
            }
          }
        }
        ```




        Where:

        * `folder_id`: Folder ID. You can get it with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).
        * `name`: Cluster name.
        * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.
        * `config`: Cluster settings:

            * `version`: DBMS version.

            
            * `access`: Cluster settings for access to the following {{ yandex-cloud }} services:

                * `data_lens`: [{{ datalens-full-name }}](../../datalens/index.yaml), `true` or `false`.
                * `yandex_query`: [{{ yq-full-name }}](../../query/concepts/index.md), `true` or `false`.



            * `zone_id`: [Availability zone](../../overview/concepts/geo-scope.md).

            
            * `subnet_id`: [Subnet](../../vpc/concepts/network.md#subnet) ID.
            * `assign_public_ip`: Public access to cluster hosts, `true` or `false`.


        * `master_config.resources`, `segment_config.resources`: Master and segment host configuration in the cluster:

            * `resource_preset_id`: [Host class](../concepts/instance-types.md).
            * `disk_size`: Disk size, in bytes.
            * `disk_type_id`: [Disk type](../concepts/storage.md).

        * `master_host_count`: Number of master hosts, `1` or `2`.
        * `segment_host_count`: Number of segment hosts, from `2` to `32`.
        * `segment_in_host`: [Number of segments per host](../concepts/index.md). The maximum value of this setting depends on the host class.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * `user_name`: Username.
        * `user_password`: User password.
        * `network_id`: ID of the [network](../../vpc/concepts/network.md#network) the cluster will be in.

        
        * `security_group_ids`: [Security group](../concepts/network.md#security-groups) IDs.


        * `deletion_protection`: Cluster deletion protection, `true` or `false`.

            {% include [deletion-protection-limits-data](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `config_spec.pool`: [Connection pooler](../concepts/pooling.md) settings:

            * `mode`: Operation mode, `SESSION` or `TRANSACTION`.
            * `size`: Maximum number of client connections.
            * `client_idle_timeout`: Idle timeout for a client connection, in seconds.
            * `idle_in_transaction_timeout`: Idle timeout for a client connection with an open transaction (in seconds).

        * `cloud_storage.enable`: Use of [hybrid storage](../concepts/hybrid-storage.md).

            Set to `true` to enable hybrid storage. You cannot disable hybrid storage after you save your cluster settings.

            {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        
        * `master_host_group_ids` and `segment_host_group_ids`: IDs of [dedicated host](../../compute/concepts/dedicated-host.md) groups for master and segment hosts. This is an optional setting.

            You must first [create](../../compute/operations/dedicated-host/create-host-group.md) a group of dedicated hosts in {{ compute-full-name }}.

            {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

        * `service_account_id`: Service account ID.
        * `logging`: Settings for [transferring logs to {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md):

            * `enabled`: Manages log transfer, `true` or `false`. To enable parameters responsible for transferring specific logs, provide the `true` value.
            * `command_center_enabled`: Transferring [Command Center](../concepts/command-center.md) logs, `true` or `false`.
            * `greenplum_enabled`: Transferring DBMS logs, `true` or `false`.
            * `pooler_enabled`: Transferring [connection pooler](../concepts/pooling.md) logs, `true` or `false`.
            * `folder_id`: ID of the folder whose log group you want to use.
            * `log_group_id`: ID of the log group to write logs to.

                Specify either `folder_id` or `log_group_id`.


        * `maintenance_window`: [Maintenance window](../concepts/maintenance.md#maintenance-window) settings. Provide one of these parameters:

            * `anytime`: Allows performing maintenance at any time; default option.
            * `weekly_maintenance_window`: Maintenance takes place once a week at the specified time:

                * `day`: Day of week, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                * `hour`: UTC hour interval, from `1` to `24`.

                  > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

    1. Call the [ClusterService.Create](../api-ref/grpc/Cluster/create.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.ClusterService.Create \
            < body.json
        ```

    1. View the [server response](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

{% endlist %}

## Creating a cluster copy {#duplicate}

You can create a {{ mgp-name }} cluster with the settings of another one created earlier. Do this by importing the original {{ mgp-name }} cluster configuration into {{ TF }}. This way, you can either create an identical copy or use the imported configuration as the baseline and modify it as needed. The import feature is handy when the original {{ mgp-name }} cluster has a lot of settings and you need to create a similar one.

To create a {{ mgp-name }} cluster copy:

{% list tabs group=instructions %}

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
    1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
    1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}

    1. In the same working directory, place a `.tf` file with the following contents:

        ```hcl
        resource "yandex_mdb_greenplum_cluster" "old" { }
        ```

    1. Save the ID of the original {{ mgp-name }} cluster to an environment variable:

        ```bash
        export GREENPLUM_CLUSTER_ID=<cluster_ID>
        ```

        You can get the cluster ID from the [list of clusters in your folder](cluster-list.md#list-clusters).

    1. Import the original {{ mgp-name }} cluster settings to the {{ TF }} configuration:

        ```bash
        terraform import yandex_mdb_greenplum_cluster.old ${GREENPLUM_CLUSTER_ID}
        ```

    1. Get the imported configuration:

        ```bash
        terraform show
        ```

    1. Copy it from your terminal and paste it into the `.tf` file.
    1. Create a new directory `imported-cluster` and move your configuration file there.
    1. Modify the configuration so that you can use it to create a new cluster:

        * Specify the new cluster name in the `resource` string and the `name` parameter.
        * Delete the `created_at`, `health`, `id`, `status`, `master_hosts`, and `segment_hosts` parameters.
        * Add the `user_password` parameter.
        * If the `maintenance_window` section has `type = "ANYTIME"`, delete the `hour` parameter.
        * Optionally, make further changes if you need a customized configuration.

    1. [Get the authentication credentials](../../tutorials/infrastructure-management/terraform-quickstart.md#get-credentials) in the `imported-cluster` directory.

    1. In the same directory, [configure and initialize the provider](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). Instead of manually creating the provider configuration file, you can [download it](https://github.com/yandex-cloud-examples/yc-terraform-provider-settings/blob/main/provider.tf).

    1. Move the configuration file to the `imported-cluster` directory and [specify the arguments](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). If you have not set the authentication credentials as environment variables, specify them in the configuration file.

    1. Validate your {{ TF }} configuration:

        ```bash
        terraform validate
        ```

        {{ TF }} will display any configuration errors detected in your files.

    1. Create the required infrastructure:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

        {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

{% endlist %}

## Examples {#examples}

### Creating a cluster {#create-example}

{% list tabs group=instructions %}

- CLI {#cli}

    Create a {{ mgp-name }} cluster with the following test specifications:

    
    * Name: `gp-cluster`.
    * Version: `{{ versions-gp.cli.latest }}`.
    * Environment: `PRODUCTION`.
    * Network: `{{ network-name }}`.
    * User: `user1`.
    * Password: `user1user1`.
    * Master and segment hosts:

        * Class: `s2.medium`.
        * With 100 GB of local SSD (`local-ssd`) storage.

    * Availability zone: `{{ region-id }}-a`, subnet: `{{ subnet-id }}`.
    * With public access to hosts.
    * Security group: `{{ security-group }}`.
    * Deletion protection: Enabled.


    Run this command:

    
    ```bash
    {{ yc-mdb-gp }} cluster create \
       --name=gp-cluster \
       --greenplum-version={{ versions-gp.cli.latest }} \
       --environment=PRODUCTION \
       --network-name={{ network-name }} \
       --user-name=user1 \
       --user-password=user1user1 \
       --master-config resource-id=s2.medium,`
                      `disk-size=100,`
                      `disk-type=local-ssd \
       --segment-config resource-id=s2.medium,`
                       `disk-size=100,`
                       `disk-type=local-ssd \
       --zone-id={{ region-id }}-a \
       --subnet-id={{ subnet-id }} \
       --assign-public-ip=true \
       --security-group-ids={{ security-group }} \
       --deletion-protection
    ```


{% endlist %}

{% include [greenplum-trademark](../../_includes/mdb/mgp/trademark.md) %}
