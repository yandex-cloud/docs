---
title: How to create a {{ CH }} cluster
description: Follow this guide to create a {{ CH }} cluster with one or multiple database hosts.
alternate:
  - href: en/managed-clickhouse/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Creating a {{ CH }} cluster



A {{ CH }} cluster consists of one or more database hosts. If the cluster consists of multiple hosts, you can set up [replication](../concepts/replication.md) between them. Use one of the [coordination services](../concepts/coordination-system.md) for replication: {{ CK }} or {{ ZK }}.

For more information on how to choose a coordination service, see [{#T}](../concepts/coordination-system.md#coordination-system-selection).

{% note warning %}

With the coordination service disabled, you can only create a cluster consisting of a single host or multiple single-host [shards](../concepts/sharding.md).

{% endnote %}

{% include [note-pricing-zk-ck](../../_includes/mdb/mch/note-pricing-zk-ck.md) %}


{% include [Connection Manager](../../_includes/mdb/connman-cluster-create.md) %}



## Roles for creating a cluster {#roles}

To create and use a {{ mch-name }} cluster, your {{ yandex-cloud }} account needs the following roles:

* {% include [roles-mch-editor](../../_includes/mdb/mch/roles-mch-editor.md) %}
* {% include [roles-vpc-user](../../_includes/mdb/roles-vpc-user.md) %}
* {% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-create-cluster.md) %}

To attach your service account to a cluster, e.g., to [use {{ objstorage-full-name }}](s3-access.md), make sure your {{ yandex-cloud }} account has the [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) role or higher.

For more information about assigning roles, see [this {{ iam-full-name }} guide](../../iam/operations/roles/grant.md).


## Creating a cluster with {{ CK }} {#create-cluster}


{% list tabs group=instructions %}

- Management console {#console}



  To create a {{ mch-name }} cluster with the {{ CK }} coordination service:

  1. In the [management console]({{ link-console-main }}), select the folder where you want to create your database cluster.
  1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Click **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
  1. Select the cluster configuration.
  1. Under **{{ ui-key.yacloud.mdb.forms.section_base }}**:

      1. Enter a name for the cluster in the **{{ ui-key.yacloud.mdb.forms.base_field_name }}** field. The cluster name must be unique within the folder.
      1. Optionally, enter a description for the cluster.
      1. Select the environment where you want to create your cluster (you cannot change the environment once the cluster is created):
          * `PRODUCTION`: For stable versions of your applications.
          * `PRESTABLE`: For testing purposes. The prestable environment is similar to the production environment and likewise covered by an SLA, but it is the first to get new features, improvements, and bug fixes. In the prestable environment, you can test new versions for compatibility with your application.
      1. Select the [{{ CH }} version](../concepts/update-policy.md) the {{ mch-name }} cluster will use from the **{{ ui-key.yacloud.mdb.forms.base_field_version }}** drop-down list. For most clusters, we recommend selecting the latest LTS version.

  1. Under **{{ ui-key.yacloud.mdb.forms.new_section_resource }}**:

      * Select the platform, VM type, and host class. The latter determines the technical specifications of the VMs the database hosts will be deployed on. All available options are listed under [Host classes](../concepts/instance-types.md). When you change the host class for a cluster, the specifications of all existing instances also change.

      
      * Select the [disk type](../concepts/storage.md).

        {% include [storages-step-settings](../../_includes/mdb/settings-storages.md) %}


      * Select the size of your data and backup disk. For details on how backups consume storage space, see [Backups](../concepts/backup.md).

      * Optionally, configure [automatic increase of storage size](../concepts/storage.md#autoscaling) for {{ CH }}:

          {% include [disk-size-autoscaling-console](../../_includes/mdb/mch/disk-size-autoscaling-console.md) %}

          The automatic storage size increase settings for {{ CH }} apply to all existing shards. If you add a new shard, it will use the settings of the oldest shard.

  
  1. Under **{{ ui-key.yacloud.mdb.forms.section_network-settings }}**, select the cloud network to host your cluster and security groups for cluster network traffic. You may need to additionally [set up security groups](connect/index.md#configuring-security-groups) to be able connect to the cluster.


  1. Optionally, under **{{ ui-key.yacloud.clickhouse.cluster.title_cluster-shards-settings }}**:

      * Enable **{{ ui-key.yacloud.clickhouse.cluster.field_cluster-sharding }}** to create a cluster with multiple [shards](../concepts/sharding.md) from the outset. You can add shards either when creating or updating a cluster.

      * Set up shards created together with the cluster. To edit the shard settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in the line with its number:

          * **{{ ui-key.yacloud.mdb.forms.base_field_shard-name }}** and its **{{ ui-key.yacloud.mdb.forms.base_field_shard-weight }}**.

              The default shard weight is `100`.
                
              For more details on how shard weight affects data distribution, see [this section](../concepts/sharding.md#shard-weight).

          * **{{ ui-key.yacloud.clickhouse.cluster.field_shard-resources-type }}** of shard hosts:

              * **{{ ui-key.yacloud.clickhouse.cluster.value_shard-resources-type-default }}**: Hosts will inherit the cluster configuration.

              * **{{ ui-key.yacloud.clickhouse.cluster.value_shard-resources-type-override }}**: Set the host class, storage settings, and DBMS settings for all shard hosts.

      To add shards to a cluster, click **{{ ui-key.yacloud.clickhouse.cluster.add_shard-btn }}**.

      To delete a shard, click the ![xmark](../../_assets/console-icons/xmark.svg) icon in the line with its number:

  1. Under **{{ ui-key.yacloud.mdb.forms.section_host }}**:

      * Set up database hosts created together with the cluster. To edit the host settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in the line with its number:

          * **{{ ui-key.yacloud.mdb.cluster.hosts.host_column_zone }}**: Select the [availability zone](../../overview/concepts/geo-scope.md).

          
          * **{{ ui-key.yacloud.mdb.hosts.dialog.field_subnetworks }}**: Specify a [subnet](../../vpc/concepts/network.md#subnet) in the selected availability zone.

          * **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}**: Allow [access](connect/index.md) to the host from the internet.


          * If cluster [sharding](../concepts/sharding.md) is enabled, select a shard.

          To add hosts to your cluster, click **{{ ui-key.yacloud.mdb.forms.button_add-host }}**.

          To delete a host, click the ![xmark](../../_assets/console-icons/xmark.svg) icon in the line with its number:

      * Select a [coordination service](../concepts/coordination-system.md): **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-separated-clickhouse-keeper }}** or **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-embedded-clickhouse-keeper }}**.

      In a production environment, only **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-separated-clickhouse-keeper }}** is supported for clusters with two or more hosts. This ensures [high availability](../concepts/high-availability.md) of the cluster. In a prestable environment, a cluster with **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-embedded-clickhouse-keeper }}** may contain one, three, or more hosts.

      {% include [ClickHouse Keeper can't turn off](../../_includes/mdb/mch/note-ck-no-turn-off.md) %}

  1. If **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-separated-clickhouse-keeper }}** is selected, configure the following settings:

      * Under **{{ ui-key.yacloud.clickhouse.cluster.section_clickhouse-keeper-resource }}**, select the platform, VM type, and [host class](../concepts/instance-types.md).
      * Under **{{ ui-key.yacloud.clickhouse.cluster.section_clickhouse-keeper-disk }}**, select the [disk type](../concepts/storage.md) and storage size. Optionally, configure [automatic increase of storage size](../concepts/storage.md#autoscaling) for {{ CK }}.
      * Under **{{ ui-key.yacloud.clickhouse.cluster.section_clickhouse-keeper-hosts }}**, change the settings of the automatically added {{ CK }} hosts as appropriate.

          To edit the host settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in its line.

          * **{{ ui-key.yacloud.mdb.cluster.hosts.host_column_zone }}**: Select the [availability zone](../../overview/concepts/geo-scope.md).

          
          * **{{ ui-key.yacloud.mdb.hosts.dialog.field_subnetworks }}**: Select the [subnet](../../vpc/concepts/network.md#subnet) in the selected availability zone.


  1. Under **{{ ui-key.yacloud.mdb.forms.section_settings }}**:

      * If you want to manage cluster users via SQL, select **{{ ui-key.yacloud.mdb.forms.database_field_sql-user-management }}** from the drop-down list in the **{{ ui-key.yacloud.common.enabled }}** field and enter the `admin` password. This disables user management through other interfaces.

          Otherwise, select **{{ ui-key.yacloud.common.disabled }}**.


      * If you want to manage databases via SQL, select **{{ ui-key.yacloud.common.enabled }}** from the drop-down list in the **{{ ui-key.yacloud.mdb.forms.database_field_sql-database-management }}** field. This disables database management through other interfaces. This field is inactive if user management via SQL is disabled.

          Otherwise, select **{{ ui-key.yacloud.common.disabled }}**.

          {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

      * Specify a username.

          {% include [user-name-limits](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

      
      * Specify a user password:

          * **{{ ui-key.yacloud.component.password-input.label_button-enter-manually }}**: Select this option to set your own password. It must be from 8 to 128 characters long.

          * **{{ ui-key.yacloud.component.password-input.label_button-generate }}**: Select this option to generate a password using {{ connection-manager-name }}.

          To view the password, after you create a cluster, navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}** and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.


      * Specify a database name. The database name may include Latin letters, numbers, and underscores. It may be up to 63 characters long. You cannot create a database named `default`.

      * Select the database engine:

          * `Atomic`, the default option, supports the non-blocking `DROP TABLE` and `RENAME TABLE` operations and atomic `EXCHANGE TABLES` operations.
          * `Replicated` supports table metadata replication across all database replicas. The set of tables and their schemas will be the same for all replicas.

              It is only available in [replicated](../concepts/replication.md) clusters.

          You can only set the engine when creating a database and cannot change it later.

      * If necessary, turn on and set up a [hybrid storage](../concepts/storage.md#hybrid-storage-features) for the cluster:

          {% include [hybrid-storage-settings-console](../../_includes/mdb/mch/hybrid-storage-settings-console.md) %}

          {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

      * If necessary, configure [database settings](../concepts/settings-list.md#server-level-settings). You can do it later.

          Using the {{ yandex-cloud }} interfaces, you can manage a limited number of settings. Using SQL queries, you can [specify the {{ CH }} settings at the query level](change-query-level-settings.md).

  1. Specify the cluster service settings, if required:

      {% include [mch-extra-settings](../../_includes/mdb/mch/extra-settings-web-console.md) %}

  1. Click **{{ ui-key.yacloud.mdb.forms.button_create }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  To create a {{ mch-name }} cluster with the built-in {{ CK }} coordination service:

  
  1. Check whether the folder has any subnets for cluster hosts:

      ```bash
      yc vpc subnet list
      ```

     If there are no subnets in the folder, [create the right ones](../../vpc/operations/subnet-create.md) in {{ vpc-short-name }}.


  1. View the description of the CLI command for creating a cluster:

      ```bash
      {{ yc-mdb-ch }} cluster create --help
      ```

  1. Specify the cluster properties in this command (the example does not show all that are available):

      
      ```bash
      {{ yc-mdb-ch }} cluster create \
        --name <cluster_name> \
        --environment <environment> \
        --network-name <network_name> \
        --shard name=<shard_name>,weight=<shard_weight> \
        --host type=clickhouse,`
              `zone-id=<availability_zone>,`
              `subnet-id=<subnet_ID>,`
              `assign-public-ip=<public_access_to_host>,`
              `shard-name=<shard_name> \
        --clickhouse-resource-preset <host_class> \
        --clickhouse-disk-type <disk_type> \
        --clickhouse-disk-size <storage_size_in_GB> \
        --embedded-keeper true \
        --user name=<username>,password=<user_password> \
        --database name=<DB_name> \
        --security-group-ids <list_of_security_group_IDs> \
        --websql-access=<access_from_WebSQL> \
        --deletion-protection
      ```


      Where:

      * `--environment`: Cluster environment, `prestable` or `production`.
      * `--shard`: [Shard](../concepts/sharding.md) properties, such as name and [weight](../concepts/sharding.md#shard-weight). The default shard weight is `100`.

        To create a cluster with multiple shards from the outset, specify the `--shard` flag as many times as needed. If you do not specify this flag, the new cluster will have a single shard named `shard1`.

      * `--host`: Host settings:
        * `type`: Host type, `clickhouse`.
        * `zone-id`: Availability zone.

        
        * `subnet-id`: Subnet ID. Specify if the selected availability zone has two or more subnets.
        * `assign-public-ip`: Internet access to the host via a public IP address, `true` or `false`.

          {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}


        * `shard-name`: Name of the shard the host will reside in.

        
        {% include [zk-hosts-details](../../_includes/mdb/mch/api/zk-hosts-details.md) %}


        Specify a separate `--host` flag for each host.

      * `--clickhouse-resource-preset`: {{ CH }} [host class](../concepts/instance-types.md).
      * `--clickhouse-disk-type`: {{ CH }} [disk type](../concepts/storage.md).
      * `--clickhouse-disk-size`: {{ CH }} storage size in GB.

      * `--embedded-keeper`: Use of the built-in {{ CK }} [coordination service](../concepts/coordination-system.md), `true` or `false`.

          In a production environment, the built-in coordination service is not supported for a cluster with two or more hosts. In a prestable environment, a cluster with the built-in coordination service may contain one, three, or more hosts.

          {% include [ClickHouse Keeper can't turn off](../../_includes/mdb/mch/note-ck-no-turn-off.md) %}

      * `--user`: Contains the {{ CH }} user `name` and `password`.

        {% include [user-name-limits](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

        The password must be from 8 to 128 characters long.

        
        {% note info %}

        You can also generate a password using {{ connection-manager-name }}. To do this, edit the command, specifying the user properties as follows:

        ```bash
          --user name=<username>,generate-password=true
        ```

        To view the password, select the new cluster in the [management console]({{ link-console-main }}), navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}**, and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.

        {% endnote %}


      
      * `--security-group-ids`: Security group IDs, comma-separated.

          {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


      * `--websql-access`: Enables [SQL queries](web-sql-query.md) against cluster databases from the {{ yandex-cloud }} management console using {{ websql-full-name }}. The default value is `false`.

      * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

        {% include [Deletion protection limits](../../_includes/mdb/deletion-protection-limits-db.md) %}

      You can manage cluster users and databases via SQL.

      {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

      1. To enable [user management via SQL](../concepts/user-access-rights.md#sql-user-management):

         * Set `--enable-sql-user-management` to `true`.
         * Set a password for `admin` in the `--admin-password` parameter.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --enable-sql-user-management true \
           --admin-password "<admin_password>"
         ```


      1. To enable [database management via SQL](./databases.md#sql-database-management):

         * Set `--enable-sql-user-management` and `--enable-sql-database-management` to `true`.
         * Set a password for `admin` in the `--admin-password` parameter.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --enable-sql-user-management true \
           --enable-sql-database-management true \
           --admin-password "<admin_user_password>"
         ```

      
      1. To encrypt the disk with a [custom KMS key](../../kms/concepts/key.md), provide `--disk-encryption-key-id <KMS_key_ID>`.

         To learn more about disk encryption, see [Storage](../concepts/storage.md#disk-encryption).

      1. To allow access to the cluster from [{{ sf-full-name }}](../../functions/concepts/index.md), provide `--serverless-access`. For more information about access setup, see [this {{ sf-name }} guide](../../functions/operations/database-connection.md).


      1. To allow access to the cluster from [{{ yq-full-name }}](../../query/concepts/index.md), provide the `--yandexquery-access=true` parameter. This feature is at the [Preview](../../overview/concepts/launch-stages.md) stage.


      1. To [configure hybrid storage](../concepts/storage.md#hybrid-storage-settings):

         * Set `--cloud-storage` to `true` to enable hybrid storage.

            {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

         * Provide the hybrid storage settings in the relevant parameters:

            ```bash
            {{ yc-mdb-ch }} cluster create \
               ...
               --cloud-storage=true \
               --cloud-storage-data-cache=<file_storage> \
               --cloud-storage-data-cache-max-size=<memory_size_in_bytes> \
               --cloud-storage-move-factor=<share_of_free_space> \
               --cloud-storage-prefer-not-to-merge=<merging_data_parts>
              ...
            ```

            Where:

            {% include [Hybrid Storage settings CLI](../../_includes/mdb/mch/hybrid-storage-settings-cli.md) %}

      1. To configure automatic {{ CH }} storage expansion settings, use the `--disk-size-autoscaling` flag:

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --disk-size-autoscaling clickhouse-disk-size-limit=<maximum_storage_size_in_GB>,`
                                  `clickhouse-planned-usage-threshold=<scheduled_expansion_threshold_in_percent>,`
                                  `clickhouse-emergency-usage-threshold=<immediate_expansion_threshold_in_percent>
           ...
         ```

         Where:

         * `clickhouse-disk-size-limit`: Maximum {{ CH }} storage size, in GB.
         * `clickhouse-planned-usage-threshold`: {{ CH }} storage utilization threshold to trigger an increase during the next maintenance window, in percent. The default value is `0` (auto increase disabled).

           The valid values range from `0` to `100`.

         * `clickhouse-emergency-usage-threshold`: Utilization threshold for the {{ CH }} storage capacity, in percent, to trigger an immediate increase. The default value is `0` (auto increase disabled).

           The valid values range from `0` to `100`.

         {% note warning %}

         * If you specify both thresholds for {{ CH }}, `clickhouse-emergency-usage-threshold` must not be less than `clickhouse-planned-usage-threshold`.

         * When using `clickhouse-planned-usage-threshold`, make sure to set up a [maintenance window](../concepts/maintenance.md).

         {% endnote %}

         The automatic storage expansion settings specified for {{ CH }} apply to all shards. To use individual settings for a particular shard, provide the same parameters in the `--shard` flag.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --shard name=<shard_name>,`
                  `disk-size-limit=<maximum_storage_size_in_GB>,`
                  `planned-usage-threshold=<scheduled_expansion_threshold_in_percent>,`
                  `emergency-usage-threshold=<immediate_expansion_threshold_in_percent>
           ...
         ```

      1. To set a [maintenance window](../concepts/maintenance.md), use the `--maintenance-window` flag:

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --maintenance-window type=<maintenance_type>,`
                               `day=<day_of_week>,`
                               `hour=<sequence_number_of_hour_interval>
                               
           ...
         ```

         Where `--maintenance-window` defines the maintenance window settings:

         * `type`: Maintenance window type. The valid values include:

           {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}


- {{ TF }} {#tf}

  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  To create a {{ mch-name }} cluster with the built-in {{ CK }} coordination service:

    1. In the command line, navigate to the directory that will contain the {{ TF }} configuration files describing your infrastructure. If there is no such directory, create one.

    1. {% include [terraform-install](../../_includes/terraform-install.md) %}

    1. Create a configuration file describing the [cloud network](../../vpc/concepts/network.md#network) and [subnets](../../vpc/concepts/network.md#subnet).
        * Network: Description of the [cloud network](../../vpc/concepts/network.md#network) to host the cluster. If you already have a network in place, you do not need to describe it again.
        * Subnets: Description of the [subnets](../../vpc/concepts/network.md#network) to connect the cluster hosts to. If you already have suitable subnets, you do not need to describe them again.

        Below is an example of a configuration file describing a single-subnet cloud network:

        ```hcl
        resource "yandex_vpc_network" "<network_name_in_{{ TF }}>" {
          name = "<network_name>"
        }

        resource "yandex_vpc_subnet" "<subnet_name_in_{{ TF }}>" {
          name           = "<subnet_name>"
          zone           = "<availability_zone>"
          network_id     = yandex_vpc_network.<network_name_in_{{ TF }}>.id
          v4_cidr_blocks = ["<subnet>"]
        }
        ```

    1. Create a configuration file describing the cluster resources to create:

       * Database cluster: Description of the cluster and its hosts. Optionally, here:
          * Specify the [DBMS server-level settings](../concepts/settings-list.md#server-level-settings). You can also provide them later.
          * Enable cluster protection against accidental deletion.

             {% include [Deletion protection limits](../../_includes/mdb/deletion-protection-limits-db.md) %}

       * Database: Cluster database description.
       * User: Cluster user description. Optionally, specify the [DBMS user-level settings](../concepts/settings-list.md#dbms-user-settings) here. You can also provide them later.

          Using the {{ yandex-cloud }} interfaces, you can manage a limited number of settings. Using SQL queries, you can [specify the {{ CH }} settings at the query level](change-query-level-settings.md).

       Below is an example structure of a configuration file describing a cluster of three {{ CH }} hosts:

       ```hcl
       resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
         name                = "<cluster_name>"
         environment         = "PRESTABLE"
         network_id          = yandex_vpc_network.<network_name_in_{{ TF }}>.id
         security_group_ids  = ["<list_of_security_group_IDs>"]
         embedded_keeper     = true
         deletion_protection = <cluster_deletion_protection>

         clickhouse = {
           resources = {
             resource_preset_id = "<host_class>"
             disk_type_id       = "<disk_type>"
             disk_size          = <storage_size_in_GB>
           }
         }

         shards = {
           "<shard_name>" = {
             weight = <shard_weight>
           }
         }

         hosts = {
           "<host_1_name>" = {
             type             = "CLICKHOUSE"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
             assign_public_ip = <public_access_to_host>
             shard_name       = "<shard_name>"
           }

           "<host_2_name>" = {
             type             = "CLICKHOUSE"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
             assign_public_ip = <public_access_to_host>
             shard_name       = "<shard_name>"
           }

           "<host_3_name>" = {
             type             = "CLICKHOUSE"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
             assign_public_ip = <public_access_to_host>
             shard_name       = "<shard_name>"
           }
         }
       }

       resource "yandex_mdb_clickhouse_database" "<DB_name>" {
         cluster_id = yandex_mdb_clickhouse_cluster_v2.<cluster_name>.id
         name       = "<DB_name>"
       }

       resource "yandex_mdb_clickhouse_user" "<username>" {
         cluster_id = yandex_mdb_clickhouse_cluster_v2.<cluster_name>.id
         name       = "<username>"
         password   = "<user_password>"
         permission {
           database_name = yandex_mdb_clickhouse_database.<DB_name>.name
         }
         settings {
           <parameter_1_name> = <value_1>
           <parameter_2_name> = <value_2>
           ...
         }
       }
       ```

       Where:

       * `embedded_keeper`: Use of the built-in {{ CK }} [coordination service](../concepts/coordination-system.md), `true` or `false`.

          In a production environment, the built-in coordination service is not supported for a cluster with two or more hosts. In a prestable environment, a cluster with the built-in coordination service may contain one, three, or more hosts.

          {% include [zk-hosts-details](../../_includes/mdb/mch/api/zk-hosts-details.md) %}

          {% include [ClickHouse Keeper can't turn off](../../_includes/mdb/mch/note-ck-no-turn-off.md) %}

       * `deletion_protection`: Cluster deletion protection, `true` or `false`.

       * `shards`: Cluster [shards](../concepts/sharding.md) as an associative array of elements. The key specifies the shard name, and the value includes the `weight` parameter, i.e., the [shard weight](../concepts/sharding.md#shard-weight). The default shard weight is `100`.

       * `hosts`: Cluster hosts as an associative array of elements. The key specifies the host name, and the value, the host parameters. Each element in the array has the following structure:

          * `type`: Host type, `CLICKHOUSE`.
          * `zone`: [Availability zone](../../overview/concepts/geo-scope.md).
          * `subnet_id`: [Subnet ID](../../vpc/concepts/network.md#subnet).
          * `assign_public_ip`: Public access to the {{ CH }} host, `true` or `false`.

            {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}

          * `shard_name`: Shard name.

       For a user, specify the following:

       * `name` and `password`: {{ CH }} username and password, respectively.

          {% include [user-name](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

          It must be from 8 to 128 characters long.

          
          {% note info %}

          You can also generate a password using {{ connection-manager-name }}. Do it by specifying `generate_password = true` instead of `"password" = "<user_password>"`.

          To view the password, select the new cluster in the [management console]({{ link-console-main }}), navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}**, and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.

          {% endnote %}


       * `permission`: List of databases the user must have access to.

       1. {% include [Maintenance window](../../_includes/mdb/mch/terraform/maintenance-window.md) %}

       1. To enable access from other services and allow [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}, add the `access` section with the settings you need:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            access = {
              data_lens    = <access_from_{{ datalens-name }}>
              metrika      = <access_from_Metrica_and_AppMetrica>
              serverless   = <access_from_Cloud_Functions>
              yandex_query = <access_from_Yandex_Query>
              web_sql      = <run_SQL_queries_from_management_console>
            }
            ...
          }
          ```

          Where:

          * `data_lens`: Access from {{ datalens-name }}, `true` or `false`.
          * `metrika`: Access from Yandex Metrica and AppMetrica, `true` or `false`.
          * `serverless`: Access from {{ sf-name }}, `true` or `false`.
          * `yandex_query`: Access from {{ yq-full-name }}, `true` or `false`.
          * `web_sql`: Running SQL queries from the management console, `true` or `false`.

       1. You can manage cluster users and databases via SQL.

          {% include notitle [SQL Management can't be switched off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

          *  {% include notitle [Enable SQL user management with Terraform](../../_includes/mdb/mch/terraform/sql-management-users.md) %}

          * {% include notitle [Enable SQL database management with Terraform](../../_includes/mdb/mch/terraform/sql-management-databases.md) %}

       1. To encrypt the disk with a [custom KMS key](../../kms/concepts/key.md), add the `disk_encryption_key_id` parameter:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            disk_encryption_key_id = <KMS_key_ID>
            ...
          }
          ```

          To learn more about disk encryption, see [Storage](../concepts/storage.md#disk-encryption).

       1. To enable and set up a [hybrid storage](../concepts/storage.md#hybrid-storage-settings), add the `cloud_storage` section:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            cloud_storage = {
              enabled             = true
              move_factor         = <share_of_free_space>
              data_cache_enabled  = <cache_data>
              data_cache_max_size = <maximum_memory_in_bytes>
              prefer_not_to_merge = <disable_merging_data_parts>
            }
          }
          ```

          Where:

          * `enabled`: Enables hybrid storage.

          {% include [tf-hybrid-storage-settings](../../_includes/mdb/mch/api/grpc-cloud-storage-settings.md) %}

       For more information about the resources you can create with {{ TF }}, see [this provider guide]({{ tf-provider-mch }}).

    1. Validate your {{ TF }} configuration:

       {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Create a cluster:

       {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

       {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

    {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}


- REST API {#api}

    To create a {{ mch-name }} cluster with the built-in {{ CK }} coordination service:

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [Cluster.Create](../api-ref/Cluster/create.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        1. Create a file named `body.json` and paste the following code into it (the example does not show all the available properties):

            
            ```json
            {
              "folderId": "<folder_ID>",
              "name": "<cluster_name>",
              "environment": "<environment>",
              "networkId": "<network_ID>",
              "securityGroupIds": [
                "<security_group_1_ID>",
                "<security_group_2_ID>",
                ...
                "<security_group_N_ID>"
              ],
              "configSpec": {
                "version": "<{{ CH }}_version>",
                "embeddedKeeper": true,
                "clickhouse": {
                  "resources": {
                    "resourcePresetId": "<{{ CH }}_host_class>",
                    "diskSize": "<storage_size_in_bytes>",
                    "diskTypeId": "<disk_type>"
                  },
                  "diskSizeAutoscaling": {
                    "plannedUsageThreshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergencyUsageThreshold": "<immediate_expansion_threshold_in_percent>",
                    "diskSizeLimit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "access": {
                  "dataLens": <access_from_{{ datalens-name }}>,
                  "webSql": <run_SQL_queries_from_management_console>,
                  "metrika": <access_from_Metrica_and_AppMetrica>,
                  "serverless": <access_from_Cloud_Functions>,
                  "dataTransfer": <access_from_Data_Transfer>,
                  "yandexQuery": <access_from_Yandex_Query>
                },
                "cloudStorage": {
                  "enabled": <hybrid_storage_use>,
                  "moveFactor": "<share_of_free_space>",
                  "dataCacheEnabled": <temporary_file_storage>,
                  "dataCacheMaxSize": "<maximum_memory_for_file_storage>",
                  "preferNotToMerge": <disabling_data_part_merging>
                },
                "adminPassword": "<admin_user_password>",
                "sqlUserManagement": <user_management_via_SQL>,
                "sqlDatabaseManagement": <database_management_via_SQL>
              },
              "databaseSpecs": [
                {
                  "name": "<DB_name>",
                  "engine": "<database_engine>"
                },
                { <similar_settings_for_database_2> },
                { ... },
                { <similar_settings_for_database_N> }
              ],
              "userSpecs": [
                {
                  "name": "<username>",
                  "password": "<user_password>",
                  "permissions": [
                    {
                      "databaseName": "<DB_name>"
                    }
                  ]
                },
                { <similar_settings_for_user_2> },
                { ... },
                { <similar_settings_for_user_N> }
              ],
              "hostSpecs": [
                {
                  "zoneId": "<availability_zone>",
                  "type": "<host_type>",
                  "subnetId": "<subnet_ID>",
                  "assignPublicIp": <public_access_to_host>,
                  "shardName": "<shard_name>"
                },
                { <similar_settings_for_host_2> },
                { ... },
                { <similar_settings_for_host_N> }
              ],
              "shardSpecs": [
                {
                  "name": "<shard_name>",
                  "configSpec": {
                    "clickhouse": {
                      "weight": "<shard_weight>", 
                      "resources": {
                        "resourcePresetId": "<host_class_in_shard>",
                        "diskSize": "<storage_size_in_bytes>",
                        "diskTypeId": "<disk_type>"
                      },
                      "diskSizeAutoscaling": {
                        "plannedUsageThreshold": "<scheduled_expansion_threshold_in_percent>",
                        "emergencyUsageThreshold": "<immediate_expansion_threshold_in_percent>",
                        "diskSizeLimit": "<maximum_storage_size_in_bytes>"
                      },
                      "config": {
                        <DBMS_settings>
                      }
                    }
                  }
                },
                { <similar_set_of_settings_for_shard_2> },
                { ... },
                { <similar_set_of_settings_for_shard_N> }
              ],
              "deletionProtection": <cluster_deletion_protection>,
              "maintenanceWindow": {
                "weeklyMaintenanceWindow": {
                  "day": "<day_of_week>",
                  "hour": "<sequence_number_of_hour_interval>"
                }
              }
            }
            ```


            Where:

            * `name`: Cluster name.
            * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.
            * `networkId`: ID of the [network](../../vpc/concepts/network.md) where the cluster will be deployed.

            
            * `securityGroupIds`: [Security group](../../vpc/concepts/security-groups.md) IDs as an array of strings. Each string is a security group ID.

                {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


            * `configSpec`: Cluster configuration:

                * `version`: {{ CH }} version, {{ versions.api.str }}.
                * `embeddedKeeper`: Use of the built-in {{ CK }} [coordination service](../concepts/coordination-system.md), `true` or `false`.

                   In a production environment, the built-in coordination service is not supported for a cluster with two or more hosts. In a prestable environment, a cluster with the built-in coordination service may contain one, three, or more hosts.

                   {% include [ClickHouse Keeper can't turn off](../../_includes/mdb/mch/note-ck-no-turn-off.md) %}

                * `clickhouse`: {{ CH }} configuration:

                    * `resources.resourcePresetId`: [Host class](../concepts/instance-types.md) ID. You can get the list of available host classes with their IDs by calling the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.diskSize`: Disk size, in bytes.
                    * `resources.diskTypeId`: [Disk type](../concepts/storage.md).
                    * `diskSizeAutoscaling`: Automatic storage expansion settings for {{ CH }}:

                      {% include [disk-size-autoscaling-rest-ch](../../_includes/mdb/mch/disk-size-autoscaling-rest-ch.md) %}

                * `access`: Settings enabling cluster access from other services and [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}:

                    {% include [rest-access-settings](../../_includes/mdb/mch/api/rest-access-settings.md) %}

                * `cloudStorage`: [Hybrid storage](../concepts/storage.md#hybrid-storage-features) settings:

                    * `enabled`: Enable hybrid storage in the cluster if it is disabled, `true` or `false`. The default value is `false` (disabled).

                        {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

                    {% include [rest-cloud-storage-settings](../../_includes/mdb/mch/api/rest-cloud-storage-settings.md) %}

                * `sql...` and `adminPassword`: Group of settings for user and database management via SQL:

                    * `adminPassword`: `admin` password.
                    * `sqlUserManagement`: [User management via SQL](../concepts/user-access-rights.md#sql-user-management), `true` or `false`.
                    * `sqlDatabaseManagement`: [Database management via SQL](./databases.md#sql-database-management), `true` or `false`. For that, you also need to enable user management via SQL.


                    {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

            * `databaseSpecs`: Database settings as an array of elements, one per database. Each element has the following structure:

                * `name`: Database name.
                * `engine`: Database engine. The possible values are:

                  {% include [database-engine-api](../../_includes/mdb/mch/database-engine-api.md) %}

            * `userSpecs`: User settings as an array of elements, one per user. Each element has the following structure:

                {% include [rest-user-specs](../../_includes/mdb/mch/api/rest-user-specs.md) %}

            * `hostSpecs`: Cluster host settings as an array of elements, one per host. Each element has the following structure:

                * `type`: Host type, `CLICKHOUSE`.
                * `zoneId`: [Availability zone](../../overview/concepts/geo-scope.md).

                
                * `subnetId`: [Subnet](../../vpc/concepts/network.md#subnet) ID.


                * `shardName`: [Shard](../concepts/sharding.md) name. This setting is only relevant for `CLICKHOUSE` hosts.

                
                * `assignPublicIp`: Internet access to the host via a public IP address, `true` or `false`.

                   {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}

                {% include [zk-hosts-details](../../_includes/mdb/mch/api/zk-hosts-details.md) %}


            * `shardSpecs`: Shard settings as an array of elements, one per shard. If you skip this section in the request, the new cluster will have a single shard named `shard1`. You can specify the following settings:

                * `name`: Shard name.
                * `weight`: [Shard weight](../concepts/sharding.md#shard-weight). The default value is `100`.

                * `configSpec.clickhouse`: Shard host configuration, i.e., including host class, storage settings, and DBMS settings. If you skip the shard host configuration, it will be inherited from the cluster configuration.

            * `deletionProtection`: Cluster deletion protection, `true` or `false`. The default value is `false`.

                {% include [deletion-protection-limits-db](../../_includes/mdb/deletion-protection-limits-db.md) %}

            * `maintenanceWindow`: [Maintenance window](../concepts/maintenance.md) settings, including for stopped clusters. Select one of these options:

                * `anytime`: Any time (default).
                * `weeklyMaintenanceWindow`: On schedule:
                    * `day`: Day of week in `DDD` format, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                    * `hour`: UTC hour interval. The valid values range from `1` to `24`.

                      > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

            
            You can get the folder ID with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).


        1. Run this request:

            ```bash
            curl \
              --request POST \
              --header "Authorization: Bearer $IAM_TOKEN" \
              --header "Content-Type: application/json" \
              --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters' \
              --data '@body.json'
            ```

    1. View the [server response](../api-ref/Cluster/create.md#responses) to make sure your request was successful.

- gRPC API {#grpc-api}

    To create a {{ mch-name }} cluster with the built-in {{ CK }} coordination service:

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Call the [ClusterService.Create](../api-ref/grpc/Cluster/create.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

        1. Create a file named `body.json` and paste the following code into it (the example does not show all the available properties):

            
            ```json
            {
              "folder_id": "<folder_ID>",
              "name": "<cluster_name>",
              "environment": "<environment>",
              "network_id": "<network_ID>",
              "security_group_ids": [
                "<security_group_1_ID>",
                "<security_group_2_ID>",
                ...
                "<security_group_N_ID>"
              ],
              "config_spec": {
                "version": "<{{ CH }}_version>",
                "embedded_keeper": true,
                "clickhouse": {
                  "resources": {
                    "resource_preset_id": "<{{ CH }}_host_class>",
                    "disk_size": "<storage_size_in_bytes>",
                    "disk_type_id": "<disk_type>"
                  },
                  "disk_size_autoscaling": {
                    "planned_usage_threshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergency_usage_threshold": "<immediate_expansion_threshold_in_percent>",
                    "disk_size_limit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "access": {
                  "data_lens": <access_from_{{ datalens-name }}>,
                  "web_sql": <run_SQL_queries_from_management_console>,
                  "metrika": <access_from_Metrica_and_AppMetrica>,
                  "serverless": <access_from_Cloud_Functions>,
                  "data_transfer": <access_from_Data_Transfer>,
                  "yandex_query": <access_from_Yandex_Query>
                },
                "cloud_storage": {
                  "enabled": <hybrid_storage_use>,
                  "move_factor": "<share_of_free_space>",
                  "data_cache_enabled": <temporary_file_storage>,
                  "data_cache_max_size": "<maximum_memory_for_file_storage>",
                  "prefer_not_to_merge": <disabling_data_part_merging>
                },
                "admin_password": "<admin_user_password>",
                "sql_user_management": <user_management_via_SQL>,
                "sql_database_management": <database_management_via_SQL>
              },
              "database_specs": [
                {
                  "name": "<DB_name>",
                  "engine": "<database_engine>"
                },
                { <similar_settings_for_database_2> },
                { ... },
                { <similar_settings_for_database_N> }
              ],
              "user_specs": [
                {
                  "name": "<username>",
                  "password": "<user_password>",
                  "permissions": [
                    {
                      "database_name": "<DB_name>"
                    }
                  ]
                },
                { <similar_settings_for_user_2> },
                { ... },
                { <similar_settings_for_user_N> }
              ],
              "host_specs": [
                {
                  "zone_id": "<availability_zone>",
                  "type": "<host_type>",
                  "subnet_id": "<subnet_ID>",
                  "assign_public_ip": <public_access_to_host>,
                  "shard_name": "<shard_name>"
                },
                { <similar_settings_for_host_2> },
                { ... },
                { <similar_settings_for_host_N> }
              ],
              "shard_specs": [
                {
                  "name": "<shard_name>",
                  "config_spec": {
                    "clickhouse": {
                      "weight": "<shard_weight>",
                      "resources": {
                        "resource_preset_id": "<host_class>",
                        "disk_size": "<storage_size_in_bytes>",
                        "disk_type_id": "<disk_type>"
                      },
                      "disk_size_autoscaling": {
                        "planned_usage_threshold": "<scheduled_expansion_threshold_in_percent>",
                        "emergency_usage_threshold": "<immediate_expansion_threshold_in_percent>",
                        "disk_size_limit": "<maximum_storage_size_in_bytes>"
                      },
                      "config": {
                        <DBMS_settings>
                      }
                    }
                  }
                },
                { <similar_set_of_settings_for_shard_2> },
                { ... },
                { <similar_set_of_settings_for_shard_N> }
              ],
              "deletion_protection": <cluster_deletion_protection>,
              "maintenance_window": {
                "weekly_maintenance_window": {
                  "day": "<day_of_week>",
                  "hour": "<sequence_number_of_hour_interval>"
                }
              }
            ```


            Where:

            * `name`: Cluster name.
            * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.

            * `network_id`: ID of the [network](../../vpc/concepts/network.md) where the cluster will be deployed.

            
            * `security_group_ids`: [Security group](../../vpc/concepts/security-groups.md) IDs as an array of strings. Each string is a security group ID.

                {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


            * `config_spec`: Cluster configuration:

                * `version`: {{ CH }} version, {{ versions.api.str }}.

                * `embedded_keeper`: Use of the built-in {{ CK }} [coordination service](../concepts/coordination-system.md), `true` or `false`.

                    In a production environment, the built-in coordination service is not supported for a cluster with two or more hosts. In a prestable environment, a cluster with the built-in coordination service may contain one, three, or more hosts.

                    {% include [ClickHouse Keeper can't turn off](../../_includes/mdb/mch/note-ck-no-turn-off.md) %}

                * `clickhouse`: {{ CH }} configuration:

                    * `resources.resource_preset_id`: [Host class](../concepts/instance-types.md) ID. You can get the list of available host classes with their IDs using the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.disk_size`: Disk size, in bytes.
                    * `resources.disk_type_id`: [Disk type](../concepts/storage.md).

                    * `disk_size_autoscaling`: Automatic storage expansion settings for {{ CH }}:

                        {% include [disk-size-autoscaling-grpc-ch](../../_includes/mdb/mch/disk-size-autoscaling-grpc-ch.md) %}

                * `access`: Settings enabling cluster access from other services and [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}:

                    {% include [grpc-access-settings](../../_includes/mdb/mch/api/grpc-access-settings.md) %}

                * `cloud_storage`: [Hybrid storage](../concepts/storage.md#hybrid-storage-features) settings:

                    * `enabled`: Enable hybrid storage in the cluster if it is disabled, `true` or `false`. The default value is `false` (disabled).

                        {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

                    {% include [grpc-cloud-storage-settings](../../_includes/mdb/mch/api/grpc-cloud-storage-settings.md) %}

                * `sql...` and `admin_password`: Group of settings for user and database management via SQL:

                    * `admin_password`: `admin` password.
                    * `sql_user_management`: [User management via SQL](../concepts/user-access-rights.md#sql-user-management), `true` or `false`.
                    * `sql_database_management`: [Database management via SQL](./databases.md#sql-database-management), `true` or `false`. For that, you also need to enable user management via SQL.


                    {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

            * `database_specs`: Database settings as an array of elements, one per database. Each element has the following structure:

                * `name`: Database name.
                * `engine`: Database engine. The possible values are as follows:

                  {% include [database-engine-api](../../_includes/mdb/mch/database-engine-api.md) %}

            * `user_specs`: User settings as an array of elements, one per user. Each element has the following structure:

                {% include [grpc-user-specs](../../_includes/mdb/mch/api/grpc-user-specs.md) %}

            * `host_specs`: Cluster host settings as an array of elements, one per host. Each element has the following structure:

                * `type`: Host type, `CLICKHOUSE`.
                * `zone_id`: [Availability zone](../../overview/concepts/geo-scope.md).

                
                * `subnet_id`: [Subnet](../../vpc/concepts/network.md#subnet) ID.


                * `shard_name`: [Shard](../concepts/sharding.md) name. This setting is only relevant for `CLICKHOUSE` hosts.

                
                * `assign_public_ip`: Internet access to the host via a public IP address, `true` or `false`.

                   {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}

                {% include [zk-hosts-details](../../_includes/mdb/mch/api/zk-hosts-details.md) %}


            * `shard_specs`: Shard settings as an array of elements, one per shard. If you skip this section in the request, the new cluster will have a single shard named `shard1`. You can specify the following settings:

                * `name`: Shard name.
                * `weight`: [Shard weight](../concepts/sharding.md#shard-weight). The default value is `100`.

                * `config_spec.clickhouse`: Shard host configuration, i.e., including host class, storage settings, and DBMS settings. If you skip the shard host configuration, it will be inherited from the cluster configuration.

            * `deletion_protection`: Cluster deletion protection, `true` or `false`. The default value is `false`.

                {% include [deletion-protection-limits-db](../../_includes/mdb/deletion-protection-limits-db.md) %}

            * `maintenance_window`: [Maintenance window](../concepts/maintenance.md) settings, including for stopped clusters. Select one of these options:

              * `anytime`: Any time (default).
              * `weekly_maintenance_window`: On schedule:
                  * `day`: Day of week in `DDD` format, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                  * `hour`: UTC hour interval. The valid values range from `1` to `24`.

                    > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

            
            You can get the folder ID with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).


        1. Run this query:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d @ \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.ClusterService.Create \
              < body.json
            ```

    1. Check the [server response](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

{% endlist %}

## Creating a cluster with {{ ZK }} {#create-cluster-zk}

{% list tabs group=instructions %}

- Management console {#console}

  To create a {{ mch-name }} cluster with the {{ ZK }} coordination service:

  1. In the [management console]({{ link-console-main }}), select the folder where you want to create your database cluster.
  1. [Navigate]({{ link-console-main }}/link/managed-clickhouse) to **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Click **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
  1. Enter a cluster name in the **{{ ui-key.yacloud.mdb.forms.base_field_name }}** field. The cluster name must be unique within the folder.
  1. Select the environment where you want to create your cluster (you cannot change the environment once the cluster is created):
      * `PRODUCTION`: For stable versions of your applications.
      * `PRESTABLE`: For testing purposes. The prestable environment is similar to the production environment and likewise covered by an SLA, but it is the first to get new features, improvements, and bug fixes. In the prestable environment, you can test new versions for compatibility with your application.
  1. Select the [{{ CH }} version](../concepts/update-policy.md) the {{ mch-name }} cluster will use from the **{{ ui-key.yacloud.mdb.forms.base_field_version }}** drop-down list. For most clusters, we recommend selecting the latest LTS version.

  1. Under **{{ ui-key.yacloud.mdb.forms.new_section_resource }}**:

      * Select the platform, VM type, and host class. The latter determines the technical specifications of the VMs the database hosts will be deployed on. All available options are listed under [Host classes](../concepts/instance-types.md). When you change the host class for a cluster, the specifications of all existing instances also change.

      
      * Select the [disk type](../concepts/storage.md).

        {% include [storages-step-settings](../../_includes/mdb/settings-storages.md) %}


      * Select the size of your data and backup disk. For details on how backups consume storage space, see [Backups](../concepts/backup.md).

      * Optionally, configure [automatic increase of storage size](../concepts/storage.md#autoscaling) for {{ CH }}:

        {% include [disk-size-autoscaling-console](../../_includes/mdb/mch/disk-size-autoscaling-console.md) %}

        The automatic storage size increase settings for {{ CH }} apply to all existing shards. If you add a new shard, it will use the settings of the oldest shard.

  
  1. Under **{{ ui-key.yacloud.mdb.forms.section_network-settings }}**, select the cloud network to host your cluster and security groups for cluster network traffic. You may need to additionally [set up security groups](connect/index.md#configuring-security-groups) to be able connect to the cluster.


    1. Optionally, under **{{ ui-key.yacloud.clickhouse.cluster.title_cluster-shards-settings }}**:

        * Enable **{{ ui-key.yacloud.clickhouse.cluster.field_cluster-sharding }}** to create a cluster with multiple [shards](../concepts/sharding.md) from the outset. You can also add shards after you create a cluster.

        * Set up shards created together with the cluster. To edit the shard settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in the line with its number:

            * **{{ ui-key.yacloud.mdb.forms.base_field_shard-name }}** and its **{{ ui-key.yacloud.mdb.forms.base_field_shard-weight }}**.

                The default shard weight is `100`.
                
                For more details on how shard weight affects data distribution, see [this section](../concepts/sharding.md#shard-weight).

            * **{{ ui-key.yacloud.clickhouse.cluster.field_shard-resources-type }}** of shard hosts:

                * **{{ ui-key.yacloud.clickhouse.cluster.value_shard-resources-type-default }}**: Hosts will inherit the cluster configuration.

                * **{{ ui-key.yacloud.clickhouse.cluster.value_shard-resources-type-override }}**: Set the host class, storage settings, and DBMS settings for all shard hosts.

        To add shards to a cluster, click **{{ ui-key.yacloud.clickhouse.cluster.add_shard-btn }}**.

  1. Under **{{ ui-key.yacloud.mdb.forms.section_host }}**:

      * Set up database hosts created together with the cluster. To edit the host settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in the line with its number:

        * **{{ ui-key.yacloud.mdb.cluster.hosts.host_column_zone }}**: Select the [availability zone](../../overview/concepts/geo-scope.md).

        
        * **{{ ui-key.yacloud.mdb.hosts.dialog.field_subnetworks }}**: Specify a [subnet](../../vpc/concepts/network.md#subnet) in the selected availability zone.
        * **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}**: Allow [access](connect/index.md) to the host from the internet.


        * If cluster [sharding](../concepts/sharding.md) is enabled, select a shard.

        To add hosts to your cluster, click **{{ ui-key.yacloud.mdb.forms.button_add-host }}**.

      * Select the **{{ ui-key.yacloud.clickhouse.cluster.value_coordination-service-zookeeper }}** [coordination service](../concepts/coordination-system.md).

  1. Under **{{ ui-key.yacloud.mdb.forms.section_zookeeper-resource }}**, select the platform, VM type, and [host class](../concepts/instance-types.md) for your {{ ZK }} hosts.

  1. Under **{{ ui-key.yacloud.mdb.forms.section_zookeeper-disk }}**, select the [disk type](../concepts/storage.md) and storage size. Optionally, configure [automatic increase of storage size](../concepts/storage.md#autoscaling) for {{ ZK }} hosts.

  1. Under **{{ ui-key.yacloud.mdb.forms.section_zookeeper-hosts }}**, change the settings of the automatically added {{ ZK }} hosts as appropriate.

      To edit the host settings, click the ![pencil](../../_assets/console-icons/pencil.svg) icon in its line.

      * **{{ ui-key.yacloud.mdb.cluster.hosts.host_column_zone }}**: Select the [availability zone](../../overview/concepts/geo-scope.md).

      
      * **{{ ui-key.yacloud.mdb.hosts.dialog.field_subnetworks }}**: Select the [subnet](../../vpc/concepts/network.md#subnet) in the selected availability zone.


  1. Under **{{ ui-key.yacloud.mdb.forms.section_settings }}**:

      * If you want to manage cluster users via SQL, select **{{ ui-key.yacloud.common.enabled }}** from the drop-down list in the **{{ ui-key.yacloud.mdb.forms.database_field_sql-user-management }}** field and enter the `admin` password. This disables user management through other interfaces.

        Otherwise, select **{{ ui-key.yacloud.common.disabled }}**.


      * If you want to manage databases via SQL, select **{{ ui-key.yacloud.common.enabled }}** from the drop-down list in the **{{ ui-key.yacloud.mdb.forms.database_field_sql-database-management }}** field. This disables database management through other interfaces. This field is inactive if user management via SQL is disabled.

        Otherwise, select **{{ ui-key.yacloud.common.disabled }}**.

        {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

      * Specify a username.

        {% include [user-name-limits](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

      
      * Specify a user password:

        * **{{ ui-key.yacloud.component.password-input.label_button-enter-manually }}**: Select this option to set your own password. It must be from 8 to 128 characters long.

        * **{{ ui-key.yacloud.component.password-input.label_button-generate }}**: Select this option to generate a password using {{ connection-manager-name }}.

        To view the password, after you create a cluster, navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}** and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.


      * Specify a database name. The database name may include Latin letters, numbers, and underscores. It may be up to 63 characters long. You cannot create a database named `default`.

      * Select the database engine:

        * `Atomic`, the default option, supports the non-blocking `DROP TABLE` and `RENAME TABLE` operations and atomic `EXCHANGE TABLES` operations.
        * `Replicated` supports table metadata replication across all database replicas. The set of tables and their schemas will be the same for all replicas.

          It is only available in [replicated](../concepts/replication.md) clusters.

        You can only set the engine when creating a database and cannot change it later.

      * If necessary, turn on and set up a [hybrid storage](../concepts/storage.md#hybrid-storage-features) for the cluster:

        {% include [hybrid-storage-settings-console](../../_includes/mdb/mch/hybrid-storage-settings-console.md) %}

        {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

      * If necessary, configure [database settings](../concepts/settings-list.md#server-level-settings). You can do it later.

        Using the {{ yandex-cloud }} interfaces, you can manage a limited number of settings. Using SQL queries, you can [specify the {{ CH }} settings at the query level](change-query-level-settings.md).

  1. Specify the cluster service settings, if required:

      {% include [mch-extra-settings](../../_includes/mdb/mch/extra-settings-web-console.md) %}

  1. Click **{{ ui-key.yacloud.mdb.forms.button_create }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  To create a {{ mch-name }} cluster with the {{ ZK }} coordination service:

  
  1. Check whether the folder has any subnets for cluster hosts:

      ```bash
      yc vpc subnet list
      ```

     If there are no subnets in the folder, [create the right ones](../../vpc/operations/subnet-create.md) in {{ vpc-short-name }}.


  1. View the description of the CLI command for creating a cluster:

      ```bash
      {{ yc-mdb-ch }} cluster create --help
      ```

  1. Specify the cluster properties in this command (the example does not show all that are available):

      
      ```bash
      {{ yc-mdb-ch }} cluster create \
        --name <cluster_name> \
        --environment <environment> \
        --network-name <network_name> \
        --shard name=<shard_name>,weight=<shard_weight> \
        --host type=<host_type>,`
              `zone-id=<availability_zone>,`
              `subnet-id=<subnet_ID>,`
              `assign-public-ip=<public_access_to_host>,`
              `shard-name=<shard_name> \
        --clickhouse-resource-preset <host_class> \
        --clickhouse-disk-type <disk type> \
        --clickhouse-disk-size <storage_size_in_GB> \
        --zookeeper-resource-preset <host_class> \
        --zookeeper-disk-type <disk type> \
        --zookeeper-disk-size <storage_size_in_GB> \
        --user name=<username>,password=<user_password> \
        --database name=<DB_name> \
        --security-group-ids <list_of_security_group_IDs> \
        --websql-access=<access_from_WebSQL> \
        --deletion-protection
      ```


      Where:

      * `--environment`: Cluster environment, `prestable` or `production`.
      * `--shard`: [Shard](../concepts/sharding.md) properties, such as name and [weight](../concepts/sharding.md#shard-weight). The default shard weight is `100`.

        To create a cluster with multiple shards from the outset, specify the `--shard` flag as many times as needed. If you do not specify this flag, the new cluster will have a single shard named `shard1`.

      * `--host`: Host settings:
        * `type`: Host type, `clickhouse` or `zookeeper`.
        * `zone-id`: Availability zone.

        
        * `subnet-id`: Subnet ID. Specify if the selected availability zone has two or more subnets.
        * `assign-public-ip`: Internet access to the host via a public IP address, `true` or `false`. This setting is only relevant for `CLICKHOUSE` hosts.

          {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}


        * `shard-name`: Name of the shard the host will reside in.

        Specify a separate `--host` flag for each host.

      * `--clickhouse-resource-preset`: {{ CH }} [host class](../concepts/instance-types.md).
      * `--clickhouse-disk-type`: {{ CH }} [disk type](../concepts/storage.md).
      * `--clickhouse-disk-size`: {{ CH }} storage size in GB.
      * `--zookeeper-resource-preset`: {{ ZK }} [host class](../concepts/instance-types.md).
      * `--zookeeper-disk-type`: {{ ZK }} [disk type](../concepts/storage.md).
      * `--zookeeper-disk-size`: {{ ZK }} storage size in GB.
      * `--user`: Contains the {{ CH }} user `name` and `password`.

        {% include [user-name-limits](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

        The password must be from 8 to 128 characters long.

        
        {% note info %}

        You can also generate a password using {{ connection-manager-name }}. To do this, edit the command, specifying the user properties as follows:

        ```bash
          --user name=<username>,generate-password=true
        ```

        To view the password, select the new cluster in the [management console]({{ link-console-main }}), navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}**, and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.

        {% endnote %}


      
      * `--security-group-ids`: Security group IDs, comma-separated.

          {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


      * `--websql-access`: Enables [SQL queries](web-sql-query.md) against cluster databases from the {{ yandex-cloud }} management console using {{ websql-full-name }}. The default value is `false`.

      * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

        {% include [deletion-protection-limits-db](../../_includes/mdb/deletion-protection-limits-db.md) %}

      You can manage cluster users and databases via SQL.

      {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

      1. To enable [user management via SQL](../concepts/user-access-rights.md#sql-user-management):

         * Set `--enable-sql-user-management` to `true`.
         * Set a password for `admin` in the `--admin-password` parameter.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --enable-sql-user-management true \
           --admin-password "<admin_password>"
         ```


      1. To enable [database management via SQL](./databases.md#sql-database-management):

         * Set `--enable-sql-user-management` and `--enable-sql-database-management` to `true`.
         * Set a password for `admin` in the `--admin-password` parameter.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --enable-sql-user-management true \
           --enable-sql-database-management true \
           --admin-password "<admin_user_password>"
         ```

      
      1. To encrypt the disk with a [custom KMS key](../../kms/concepts/key.md), provide `--disk-encryption-key-id <KMS_key_ID>`.

         To learn more about disk encryption, see [Storage](../concepts/storage.md#disk-encryption).

      1. To allow access to the cluster from [{{ sf-full-name }}](../../functions/concepts/index.md), provide `--serverless-access`. For more information about access setup, see [this {{ sf-name }} guide](../../functions/operations/database-connection.md).


      1. To allow access to the cluster from [{{ yq-full-name }}](../../query/concepts/index.md), provide the `--yandexquery-access=true` parameter. This feature is at the [Preview](../../overview/concepts/launch-stages.md) stage.


      1. To [configure hybrid storage](../concepts/storage.md#hybrid-storage-settings):

         * Set `--cloud-storage` to `true` to enable hybrid storage.

            {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

         * Provide the hybrid storage settings in the relevant parameters:

            ```bash
            {{ yc-mdb-ch }} cluster create \
               ...
               --cloud-storage=true \
               --cloud-storage-data-cache=<file_storage> \
               --cloud-storage-data-cache-max-size=<memory_size_in_bytes> \
               --cloud-storage-move-factor=<share_of_free_space> \
               --cloud-storage-prefer-not-to-merge=<merging_data_parts>
              ...
            ```

            Where:

            {% include [Hybrid Storage settings CLI](../../_includes/mdb/mch/hybrid-storage-settings-cli.md) %}

      1. To configure automatic expansion settings for your {{ CH }} and {{ ZK }} storages, use the `--disk-size-autoscaling` flag:

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --disk-size-autoscaling clickhouse-disk-size-limit=<maximum_storage_size_in_GB>,`
                                  `clickhouse-planned-usage-threshold=<scheduled_expansion_threshold_in_percent>,`
                                  `clickhouse-emergency-usage-threshold=<immediate_expansion_threshold_in_percent>,`
                                  `zookeeper-disk-size-limit=<maximum_storage_size_in_GB>,`
                                  `zookeeper-planned-usage-threshold=<scheduled_expansion_threshold_in_percent>,`
                                  `zookeeper-emergency-usage-threshold=<immediate_expansion_threshold_in_percent>
           ...
         ```

         Where `--disk-size-autoscaling` defines the automatic storage size increase settings:

         {% include [disk-size-autoscaling-cli](../../_includes/mdb/mch/disk-size-autoscaling-cli.md) %}

         The automatic storage expansion settings specified for {{ CH }} apply to all shards. To use individual settings for a particular shard, provide the same parameters in the `--shard` flag.

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --shard name=<shard_name>,`
                  `disk-size-limit=<maximum_storage_size_in_GB>,`
                  `planned-usage-threshold=<scheduled_expansion_threshold_in_percent>,`
                  `emergency-usage-threshold=<immediate_expansion_threshold_in_percent>
           ...
         ```

      1. To set a [maintenance window](../concepts/maintenance.md), use the `--maintenance-window` flag:

         ```bash
         {{ yc-mdb-ch }} cluster create \
           ...
           --maintenance-window type=<maintenance_type>,`
                               `day=<day_of_week>,`
                               `hour=<sequence_number_of_hour_interval>
                               
           ...
         ```

         Where `--maintenance-window` defines the maintenance window settings:

         * `type`: Maintenance window type. The valid values include:

           {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}        


- {{ TF }} {#tf}

  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  To create a {{ mch-name }} cluster with the {{ ZK }} coordination service:

    1. In the command line, navigate to the directory that will contain the {{ TF }} configuration files describing your infrastructure. If there is no such directory, create one.

    1. {% include [terraform-install](../../_includes/terraform-install.md) %}

    1. Create a configuration file describing the [cloud network](../../vpc/concepts/network.md#network) and [subnets](../../vpc/concepts/network.md#subnet).
        * Network: Description of the [cloud network](../../vpc/concepts/network.md#network) to host the cluster. If you already have a network in place, you do not need to describe it again.
        * Subnets: Description of the [subnets](../../vpc/concepts/network.md#network) to connect the cluster hosts to. If you already have suitable subnets, you do not need to describe them again.

       Below is an example of a configuration file describing a single-subnet cloud network:

       ```hcl
       resource "yandex_vpc_network" "<network_name_in_{{ TF }}>" {
         name = "<network_name>"
       }

       resource "yandex_vpc_subnet" "<subnet_name_in_{{ TF }}>" {
         name           = "<subnet_name>"
         zone           = "<availability_zone>"
         network_id     = yandex_vpc_network.<network_name_in_{{ TF }}>.id
         v4_cidr_blocks = ["<subnet>"]
       }
       ```

    1. Create a configuration file describing the cluster resources to create:

       * Database cluster: Description of the cluster and its hosts. Optionally, here:
          * Specify the [DBMS server-level settings](../concepts/settings-list.md#server-level-settings). You can also provide them later.
          * Enable cluster protection against accidental deletion.

             {% include [Deletion protection limits](../../_includes/mdb/deletion-protection-limits-db.md) %}

       * Database: Cluster database description.
       * User: Cluster user description. Optionally, specify the [DBMS user-level settings](../concepts/settings-list.md#dbms-user-settings) here. You can also provide them later.

          Using the {{ yandex-cloud }} interfaces, you can manage a limited number of settings. Using SQL queries, you can [specify the {{ CH }} settings at the query level](change-query-level-settings.md).

       Below is an example structure of a configuration file describing a cluster of two {{ CH }} hosts and three {{ ZK }} hosts:

       ```hcl
       resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
         name                = "<cluster_name>"
         environment         = "<environment>"
         network_id          = yandex_vpc_network.<network_name_in_{{ TF }}>.id
         security_group_ids  = ["<list_of_security_group_IDs>"]
         deletion_protection = <cluster_deletion_protection>

         clickhouse = {
           resources = {
             resource_preset_id = "<host_class>"
             disk_type_id       = "<disk_type>"
             disk_size          = <storage_size_in_GB>
           }
         }

         zookeeper = {
           resources = {
             resource_preset_id = "<host_class>"
             disk_type_id       = "<disk_type>"
             disk_size          = <storage_size_in_GB>
           }
         }

         shards = {
           "<shard_name>" = {
             weight = <shard_weight>
           }
         }

         hosts = {
           "<host_1_name>" = {
             type             = "CLICKHOUSE"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
             assign_public_ip = <public_access_to_host>
             shard_name       = "<shard_name>"
           }

           "<host_2_name>" = {
             type             = "CLICKHOUSE"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
             assign_public_ip = <public_access_to_host>
             shard_name       = "<shard_name>"
           }

           "<host_3_name>" = {
             type             = "ZOOKEEPER"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
           }

           "<host_4_name>" = {
             type             = "ZOOKEEPER"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
           }

           "<host_5_name>" = {
             type             = "ZOOKEEPER"
             zone             = "<availability_zone>"
             subnet_id        = yandex_vpc_subnet.<subnet_name_in_{{ TF }}>.id
           }
         }
       }

       resource "yandex_mdb_clickhouse_database" "<DB_name>" {
         cluster_id = yandex_mdb_clickhouse_cluster_v2.<cluster_name>.id
         name       = "<DB_name>"
       }

       resource "yandex_mdb_clickhouse_user" "<username>" {
         cluster_id = yandex_mdb_clickhouse_cluster_v2.<cluster_name>.id
         name       = "<username>"
         password   = "<user_password>"
         permission {
           database_name = yandex_mdb_clickhouse_database.<DB_name>.name
         }
         settings {
           <parameter_1_name> = <value_1>
           <parameter_2_name> = <value_2>
           ...
         }
       }
       ```

       Where:

       * `deletion_protection`: Cluster deletion protection, `true` or `false`.

       * `shards`: Cluster [shards](../concepts/sharding.md) as an associative array of elements. The key specifies the shard name, and the value includes the `weight` parameter, i.e., the [shard weight](../concepts/sharding.md#shard-weight). The default shard weight is `100`.
       
       * `hosts`: Cluster hosts as an associative array of elements. The key specifies the host name, and the value, the host parameters. Each element in the array has the following structure:

          * `type`: Host type, `CLICKHOUSE` or `ZOOKEEPER`.
          * `zone`: [Availability zone](../../overview/concepts/geo-scope.md).
          * `subnet_id`: [Subnet ID](../../vpc/concepts/network.md#subnet).
          * `assign_public_ip`: Public access to the {{ CH }} host, `true` or `false`. This setting is only relevant for `CLICKHOUSE` hosts.

            {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}

          * `shard_name`: Shard name. This setting is only relevant for `CLICKHOUSE` hosts.

       For a user, specify the following:

       * `name` and `password`: {{ CH }} username and password, respectively.

          {% include [user-name](../../_includes/mdb/mch/note-info-user-name-and-pass-limits.md) %}

          It must be from 8 to 128 characters long.

          
          {% note info %}

          You can also generate a password using {{ connection-manager-name }}. Do it by specifying `generate_password = true` instead of `"password" = "<user_password>"`.

          To view the password, select the new cluster in the [management console]({{ link-console-main }}), navigate to **{{ ui-key.yacloud.clickhouse.cluster.switch_users }}**, and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.

          {% endnote %}


       * `permission`: List of databases the user must have access to.

       1. {% include [Maintenance window](../../_includes/mdb/mch/terraform/maintenance-window.md) %}

       1. To enable access from other services and allow [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}, add the `access` section with the settings you need:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            access = {
              data_lens    = <access_from_{{ datalens-name }}>
              metrika      = <access_from_Metrica_and_AppMetrica>
              serverless   = <access_from_Cloud_Functions>
              yandex_query = <access_from_Yandex_Query>
              web_sql      = <run_SQL_queries_from_management_console>
            }
            ...
          }
          ```

          Where:

          * `data_lens`: Access from {{ datalens-name }}, `true` or `false`.
          * `metrika`: Access from Yandex Metrica and AppMetrica, `true` or `false`.
          * `serverless`: Access from {{ sf-name }}, `true` or `false`.
          * `yandex_query`: Access from {{ yq-full-name }}, `true` or `false`.
          * `web_sql`: Running SQL queries from the management console, `true` or `false`.

       1. You can manage cluster users and databases via SQL.

          {% include notitle [SQL Management can't be switched off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

          * {% include notitle [Enable SQL user management with Terraform](../../_includes/mdb/mch/terraform/sql-management-users.md) %}

          * {% include notitle [Enable SQL database management with Terraform](../../_includes/mdb/mch/terraform/sql-management-databases.md) %}

       1. To encrypt the disk with a [custom KMS key](../../kms/concepts/key.md), add the `disk_encryption_key_id` parameter:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            disk_encryption_key_id = <KMS_key_ID>
            ...
          }
          ```

          To learn more about disk encryption, see [Storage](../concepts/storage.md#disk-encryption).

       1. To enable and set up a [hybrid storage](../concepts/storage.md#hybrid-storage-settings), add the `cloud_storage` section:

          ```hcl
          resource "yandex_mdb_clickhouse_cluster_v2" "<cluster_name>" {
            ...
            cloud_storage = {
              enabled             = true
              move_factor         = <share_of_free_space>
              data_cache_enabled  = <cache_data>
              data_cache_max_size = <maximum_memory_in_bytes>
              prefer_not_to_merge = <disable_merging_data_parts>
            }
          }
          ```

          Where:

          * `enabled`: Enables hybrid storage.

          {% include [tf-hybrid-storage-settings](../../_includes/mdb/mch/api/grpc-cloud-storage-settings.md) %}

       For more information about the resources you can create with {{ TF }}, see [this provider guide]({{ tf-provider-mch }}).

    1. Validate your {{ TF }} configuration:

       {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Create a cluster:

       {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

       {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

    {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}


- REST API {#api}

    To create a {{ mch-name }} cluster with the {{ ZK }} coordination service:

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [Cluster.Create](../api-ref/Cluster/create.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        1. Create a file named `body.json` and paste the following code into it (the example does not show all the available properties):

            
            ```json
            {
              "folderId": "<folder_ID>",
              "name": "<cluster_name>",
              "environment": "<environment>",
              "networkId": "<network_ID>",
              "securityGroupIds": [
                "<security_group_1_ID>",
                "<security_group_2_ID>",
                ...
                "<security_group_N_ID>"
              ],
              "configSpec": {
                "version": "<{{ CH }}_version>",
                "clickhouse": {
                  "resources": {
                    "resourcePresetId": "<host_class>",
                    "diskSize": "<storage_size_in_bytes>",
                    "diskTypeId": "<disk_type>"
                  },
                  "diskSizeAutoscaling": {
                    "plannedUsageThreshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergencyUsageThreshold": "<immediate_expansion_threshold_in_percent>",
                    "diskSizeLimit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "zookeeper": {
                  "resources": {
                    "resourcePresetId": "<host_class>",
                    "diskSize": "<storage_size_in_bytes>",
                    "diskTypeId": "<disk_type>"
                  },
                  "diskSizeAutoscaling": {
                    "plannedUsageThreshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergencyUsageThreshold": "<immediate_expansion_threshold_in_percent>",
                    "diskSizeLimit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "access": {
                  "dataLens": <access_from_{{ datalens-name }}>,
                  "webSql": <run_SQL_queries_from_management_console>,
                  "metrika": <access_from_Metrica_and_AppMetrica>,
                  "serverless": <access_from_Cloud_Functions>,
                  "dataTransfer": <access_from_Data_Transfer>,
                  "yandexQuery": <access_from_Yandex_Query>
                },
                "cloudStorage": {
                  "enabled": <hybrid_storage_use>,
                  "moveFactor": "<share_of_free_space>",
                  "dataCacheEnabled": <temporary_file_storage>,
                  "dataCacheMaxSize": "<maximum_memory_for_file_storage>",
                  "preferNotToMerge": <disabling_data_part_merging>
                },
                "adminPassword": "<admin_user_password>",
                "sqlUserManagement": <user_management_via_SQL>,
                "sqlDatabaseManagement": <database_management_via_SQL>
              },
              "databaseSpecs": [
                {
                  "name": "<DB_name>",
                  "engine": "<database_engine>"
                },
                { <similar_settings_for_database_2> },
                { ... },
                { <similar_settings_for_database_N> }
              ],
              "userSpecs": [
                {
                  "name": "<username>",
                  "password": "<user_password>",
                  "permissions": [
                    {
                      "databaseName": "<DB_name>"
                    }
                  ]
                },
                { <similar_settings_for_user_2> },
                { ... },
                { <similar_settings_for_user_N> }
              ],
              "hostSpecs": [
                {
                  "zoneId": "<availability_zone>",
                  "type": "<host_type>",
                  "subnetId": "<subnet_ID>",
                  "assignPublicIp": <public_access_to_host>,
                  "shardName": "<shard_name>"
                },
                { <similar_settings_for_host_2> },
                { ... },
                { <similar_settings_for_host_N> }
              ],
              "shardSpecs": [
                {
                  "name": "<shard_name>",
                  "configSpec": {
                    "clickhouse": {
                      "weight": "<shard_weight>", 
                      "resources": {
                        "resourcePresetId": "<host_class_in_shard>",
                        "diskSize": "<storage_size_in_bytes>",
                        "diskTypeId": "<disk_type>"
                      },
                      "diskSizeAutoscaling": {
                        "plannedUsageThreshold": "<scheduled_expansion_threshold_in_percent>",
                        "emergencyUsageThreshold": "<immediate_expansion_threshold_in_percent>",
                        "diskSizeLimit": "<maximum_storage_size_in_bytes>"
                      },
                      "config": {
                        <DBMS_settings>
                      }
                    }
                  }
                },
                { <similar_set_of_settings_for_shard_2> },
                { ... },
                { <similar_set_of_settings_for_shard_N> }
              ],
              "deletionProtection": <cluster_deletion_protection>,
              "maintenanceWindow": {
                "weeklyMaintenanceWindow": {
                  "day": "<day_of_week>",
                  "hour": "<sequence_number_of_hour_interval>"
                }
              }
            }
            ```


            Where:

            * `name`: Cluster name.
            * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.
            * `networkId`: ID of the [network](../../vpc/concepts/network.md) where the cluster will be deployed.

            
            * `securityGroupIds`: [Security group](../../vpc/concepts/security-groups.md) IDs as an array of strings. Each string is a security group ID.

                {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


            * `configSpec`: Cluster configuration:

                * `version`: {{ CH }} version, {{ versions.api.str }}.
                * `clickhouse`: {{ CH }} configuration:

                    * `resources.resourcePresetId`: [Host class](../concepts/instance-types.md) ID. You can get the list of available host classes with their IDs by calling the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.diskSize`: Disk size, in bytes.
                    * `resources.diskTypeId`: [Disk type](../concepts/storage.md).

                    * `diskSizeAutoscaling`: Automatic storage expansion settings for {{ CH }}:

                      {% include [disk-size-autoscaling-rest-ch](../../_includes/mdb/mch/disk-size-autoscaling-rest-ch.md) %}

                * `zookeeper`: [{{ ZK }}](../concepts/coordination-system.md#zk) configuration:

                    * `resources.resourcePresetId`: Host class ID. You can get the list of available host classes with their IDs using the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.diskSize`: Disk size, in bytes.
                    * `resources.diskTypeId`: [Disk type](../concepts/storage.md).

                    * `diskSizeAutoscaling`: Automatic storage expansion settings for {{ ZK }}:

                      {% include [disk-size-autoscaling-rest-zk](../../_includes/mdb/mch/disk-size-autoscaling-rest-zk.md) %}

                * `access`: Settings enabling cluster access from other services and [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}:

                    {% include [rest-access-settings](../../_includes/mdb/mch/api/rest-access-settings.md) %}

                * `cloudStorage`: [Hybrid storage](../concepts/storage.md#hybrid-storage-features) settings:

                    * `enabled`: Enable hybrid storage in the cluster if it is disabled, `true` or `false`. The default value is `false` (disabled).

                        {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

                    {% include [rest-cloud-storage-settings](../../_includes/mdb/mch/api/rest-cloud-storage-settings.md) %}

                * `sql...` and `adminPassword`: Group of settings for user and database management via SQL:

                    * `adminPassword`: `admin` password.
                    * `sqlUserManagement`: [User management via SQL](../concepts/user-access-rights.md#sql-user-management), `true` or `false`.
                    * `sqlDatabaseManagement`: [Database management via SQL](./databases.md#sql-database-management), `true` or `false`. For that, you also need to enable user management via SQL.


                    {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

            * `databaseSpecs`: Database settings as an array of elements, one per database. Each element has the following structure:

                * `name`: Database name.
                * `engine`: Database engine. The possible values are:

                  {% include [database-engine-api](../../_includes/mdb/mch/database-engine-api.md) %}

            * `userSpecs`: User settings as an array of elements, one per user. Each element has the following structure:

                {% include [rest-user-specs](../../_includes/mdb/mch/api/rest-user-specs.md) %}

            * `hostSpecs`: Cluster host settings as an array of elements, one per host. Each element has the following structure:

                * `type`: Host type, `CLICKHOUSE` or `ZOOKEEPER`.
                * `zoneId`: [Availability zone](../../overview/concepts/geo-scope.md).

                
                * `subnetId`: [Subnet](../../vpc/concepts/network.md#subnet) ID.


                * `shardName`: [Shard](../concepts/sharding.md) name. This setting is only relevant for `CLICKHOUSE` hosts.

                
                * `assignPublicIp`: Internet access to the host via a public IP address, `true` or `false`. This setting is only relevant for `CLICKHOUSE` hosts.

                   {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}


            * `shardSpecs`: Shard settings as an array of elements, one per shard. If you skip this section in the request, the new cluster will have a single shard named `shard1`. You can specify the following settings:

                * `name`: Shard name.
                * `weight`: [Shard weight](../concepts/sharding.md#shard-weight). The default value is `100`.

                * `configSpec.clickhouse`: Shard host configuration, i.e., including host class, storage settings, and DBMS settings. If you skip the shard host configuration, it will be inherited from the cluster configuration.

            * `deletionProtection`: Cluster deletion protection, `true` or `false`. The default value is `false`.

                {% include [deletion-protection-limits-db](../../_includes/mdb/deletion-protection-limits-db.md) %}

            * `maintenanceWindow`: [Maintenance window](../concepts/maintenance.md) settings, applying to both running and stopped clusters. Select one of these options:

                * `anytime`: Any time (default).
                * `weeklyMaintenanceWindow`: On schedule:
                    * `day`: Day of week in `DDD` format, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                    * `hour`: UTC hour interval. The valid values range from `1` to `24`.

                      > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

            
            You can get the folder ID with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).


        1. Run this request:

            ```bash
            curl \
              --request POST \
              --header "Authorization: Bearer $IAM_TOKEN" \
              --header "Content-Type: application/json" \
              --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters' \
              --data '@body.json'
            ```

    1. View the [server response](../api-ref/Cluster/create.md#responses) to make sure your request was successful.

- gRPC API {#grpc-api}

    To create a {{ mch-name }} cluster with the {{ ZK }} coordination service:

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Call the [ClusterService.Create](../api-ref/grpc/Cluster/create.md) method, e.g., via the following {{ api-examples.grpc.tool }} request:

        1. Create a file named `body.json` and paste the following code into it (the example does not show all the available properties):

            
            ```json
            {
              "folder_id": "<folder_ID>",
              "name": "<cluster_name>",
              "environment": "<environment>",
              "network_id": "<network_ID>",
              "security_group_ids": [
                "<security_group_1_ID>",
                "<security_group_2_ID>",
                ...
                "<security_group_N_ID>"
              ],
              "config_spec": {
                "version": "<{{ CH }}_version>",
                "clickhouse": {
                  "resources": {
                    "resource_preset_id": "<host_class>",
                    "disk_size": "<storage_size_in_bytes>",
                    "disk_type_id": "<disk_type>"
                  },
                  "disk_size_autoscaling": {
                    "planned_usage_threshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergency_usage_threshold": "<immediate_expansion_threshold_in_percent>",
                    "disk_size_limit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "zookeeper": {
                  "resources": {
                    "resource_preset_id": "<host_class>",
                    "disk_size": "<storage_size_in_bytes>",
                    "disk_type_id": "<disk_type>"
                  },
                  "disk_size_autoscaling": {
                    "planned_usage_threshold": "<scheduled_expansion_threshold_in_percent>",
                    "emergency_usage_threshold": "<immediate_expansion_threshold_in_percent>",
                    "disk_size_limit": "<maximum_storage_size_in_bytes>"
                  }
                },
                "access": {
                  "data_lens": <access_from_{{ datalens-name }}>,
                  "web_sql": <run_SQL_queries_from_management_console>,
                  "metrika": <access_from_Metrica_and_AppMetrica>,
                  "serverless": <access_from_Cloud_Functions>,
                  "data_transfer": <access_from_Data_Transfer>,
                  "yandex_query": <access_from_Yandex_Query>
                },
                "cloud_storage": {
                  "enabled": <hybrid_storage_use>,
                  "move_factor": "<share_of_free_space>",
                  "data_cache_enabled": <temporary_file_storage>,
                  "data_cache_max_size": "<maximum_memory_for_file_storage>",
                  "prefer_not_to_merge": <disabling_data_part_merging>
                },
                "admin_password": "<admin_user_password>",
                "sql_user_management": <user_management_via_SQL>,
                "sql_database_management": <database_management_via_SQL>
              },
              "database_specs": [
                {
                  "name": "<DB_name>",
                  "engine": "<database_engine>"
                },
                { <similar_settings_for_database_2> },
                { ... },
                { <similar_settings_for_database_N> }
              ],
              "user_specs": [
                {
                  "name": "<username>",
                  "password": "<user_password>",
                  "permissions": [
                    {
                      "database_name": "<DB_name>"
                    }
                  ]
                },
                { <similar_settings_for_user_2> },
                { ... },
                { <similar_settings_for_user_N> }
              ],
              "host_specs": [
                {
                  "zone_id": "<availability_zone>",
                  "type": "<host_type>",
                  "subnet_id": "<subnet_ID>",
                  "assign_public_ip": <public_access_to_host>,
                  "shard_name": "<shard_name>"
                },
                { <similar_settings_for_host_2> },
                { ... },
                { <similar_settings_for_host_N> }
              ],
              "shard_specs": [
                {
                  "name": "<shard_name>",
                  "config_spec": {
                    "clickhouse": {
                      "weight": "<shard_weight>",
                      "resources": {
                        "resource_preset_id": "<host_class>",
                        "disk_size": "<storage_size_in_bytes>",
                        "disk_type_id": "<disk_type>"
                      },
                      "disk_size_autoscaling": {
                        "planned_usage_threshold": "<scheduled_expansion_threshold_in_percent>",
                        "emergency_usage_threshold": "<immediate_expansion_threshold_in_percent>",
                        "disk_size_limit": "<maximum_storage_size_in_bytes>"
                      },
                      "config": {
                        <DBMS_settings>
                      }
                    }
                  }
                },
                { <similar_set_of_settings_for_shard_2> },
                { ... },
                { <similar_set_of_settings_for_shard_N> }
              ],
              "deletion_protection": <cluster_deletion_protection>,
              "maintenance_window": {
                "weekly_maintenance_window": {
                  "day": "<day_of_week>",
                  "hour": "<sequence_number_of_hour_interval>"
                }
              }
            ```


            Where:

            * `name`: Cluster name.
            * `environment`: Cluster environment, `PRODUCTION` or `PRESTABLE`.

            * `network_id`: ID of the [network](../../vpc/concepts/network.md) where the cluster will be deployed.

            
            * `security_group_ids`: [Security group](../../vpc/concepts/security-groups.md) IDs as an array of strings. Each string is a security group ID.

                {% include [note-sg](../../_includes/mdb/mch/note-sg.md) %}


            * `config_spec`: Cluster configuration:

                * `version`: {{ CH }} version, {{ versions.api.str }}.

                * `clickhouse`: {{ CH }} configuration:

                    * `resources.resource_preset_id`: [Host class](../concepts/instance-types.md) ID. You can get the list of available host classes with their IDs using the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.disk_size`: Disk size, in bytes.
                    * `resources.disk_type_id`: [Disk type](../concepts/storage.md).

                    * `disk_size_autoscaling`: Automatic storage expansion settings for {{ CH }}:

                        {% include [disk-size-autoscaling-grpc-ch](../../_includes/mdb/mch/disk-size-autoscaling-grpc-ch.md) %}

                * `zookeeper`: [{{ ZK }}](../concepts/coordination-system.md#zk) configuration:

                    * `resources.resource_preset_id`: Host class ID. You can get the list of available host classes with their IDs using the [ResourcePreset.list](../api-ref/ResourcePreset/list.md) method.
                    * `resources.disk_size`: Disk size, in bytes.
                    * `resources.disk_type_id`: [Disk type](../concepts/storage.md).

                    * `disk_size_autoscaling`: Automatic storage expansion settings for {{ ZK }}:

                        {% include [disk-size-autoscaling-grpc-zk](../../_includes/mdb/mch/disk-size-autoscaling-grpc-zk.md) %}

                * `access`: Settings enabling cluster access from other services and [running SQL queries from the management console](web-sql-query.md) using {{ websql-full-name }}:

                    {% include [grpc-access-settings](../../_includes/mdb/mch/api/grpc-access-settings.md) %}

                * `cloud_storage`: [Hybrid storage](../concepts/storage.md#hybrid-storage-features) settings:

                    * `enabled`: Enable hybrid storage in the cluster if it is disabled, `true` or `false`. The default value is `false` (disabled).

                        {% include [Hybrid Storage cannot be switched off](../../_includes/mdb/mch/hybrid-storage-cannot-be-switched-off.md) %}

                    {% include [grpc-cloud-storage-settings](../../_includes/mdb/mch/api/grpc-cloud-storage-settings.md) %}

                * `sql...` and `admin_password`: Group of settings for user and database management via SQL:

                    * `admin_password`: `admin` password.
                    * `sql_user_management`: [User management via SQL](../concepts/user-access-rights.md#sql-user-management), `true` or `false`.
                    * `sql_database_management`: [Database management via SQL](./databases.md#sql-database-management), `true` or `false`. For that, you also need to enable user management via SQL.


                    {% include [SQL-management-can't-be-switched-off](../../_includes/mdb/mch/note-sql-db-and-users-create-cluster.md) %}

            * `database_specs`: Database settings as an array of elements, one per database. Each element has the following structure:

                * `name`: Database name.
                * `engine`: Database engine. The possible values are as follows:

                  {% include [database-engine-api](../../_includes/mdb/mch/database-engine-api.md) %}

            * `user_specs`: User settings as an array of elements, one per user. Each element has the following structure:

                {% include [grpc-user-specs](../../_includes/mdb/mch/api/grpc-user-specs.md) %}

            * `host_specs`: Cluster host settings as an array of elements, one per host. Each element has the following structure:

                * `type`: Host type, `CLICKHOUSE` or `ZOOKEEPER`.
                * `zone_id`: [Availability zone](../../overview/concepts/geo-scope.md).

                
                * `subnet_id`: [Subnet](../../vpc/concepts/network.md#subnet) ID.


                * `shard_name`: [Shard](../concepts/sharding.md) name. This setting is only relevant for `CLICKHOUSE` hosts.

                
                * `assign_public_ip`: Internet access to the host via a public IP address, `true` or `false`. This setting is only relevant for `CLICKHOUSE` hosts.

                   {% include [mch-public-access-sg](../../_includes/mdb/mch/note-public-access-sg-rule.md) %}


            * `shard_specs`: Shard settings as an array of elements, one per shard. If you skip this section in the request, the new cluster will have a single shard named `shard1`. You can specify the following settings:

                * `name`: Shard name.
                * `weight`: [Shard weight](../concepts/sharding.md#shard-weight). The default value is `100`.

                * `config_spec.clickhouse`: Shard host configuration, i.e., including host class, storage settings, and DBMS settings. If you skip the shard host configuration, it will be inherited from the cluster configuration.

            * `deletion_protection`: Cluster deletion protection, `true` or `false`. The default value is `false`.

                {% include [deletion-protection-limits-db](../../_includes/mdb/deletion-protection-limits-db.md) %}

            `maintenance_window`: [Maintenance window](../concepts/maintenance.md) settings, applying to both running and stopped clusters. Select one of these options:

              * `anytime`: Any time (default).
              * `weekly_maintenance_window`: On schedule:
                  * `day`: Day of week in `DDD` format, i.e., `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, or `SUN`.
                  * `hour`: UTC hour interval. The valid values range from `1` to `24`.

                    > For example, `1` stands for the interval from `00:00` to `01:00`, and `5`, from `04:00` to `05:00`.

            
            You can get the folder ID with the [list of folders in the cloud](../../resource-manager/operations/folder/get-id.md).


        1. Run this query:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d @ \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.ClusterService.Create \
              < body.json
            ```

    1. View the [server response](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

{% endlist %}


## Creating a cluster copy {#duplicate}

You can create a {{ CH }} cluster with the settings of another one created earlier. Do this by importing the original {{ CH }} cluster configuration into {{ TF }}. This way, you can either create an identical copy or use the imported configuration as the baseline and modify it as needed. The import feature is handy when the original {{ CH }} cluster has a lot of settings and you need to create a similar one.

To create a {{ CH }} cluster copy:

{% list tabs group=instructions %}

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
    1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
    1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}

    1. In your current working directory, create a `.tf` file with the following contents:

        ```hcl
        resource "yandex_mdb_clickhouse_cluster_v2" "old" { }
        ```

    1. Save the ID of the original {{ CH }} cluster to an environment variable:

        ```bash
        export CLICKHOUSE_CLUSTER_ID=<cluster_ID>
        ```

        You can get the ID with the [list of clusters in the folder](../../managed-clickhouse/operations/cluster-list.md#list-clusters).

    1. Import the original {{ CH }} cluster settings to the {{ TF }} configuration:

        ```bash
        terraform import yandex_mdb_clickhouse_cluster_v2.old ${CLICKHOUSE_CLUSTER_ID}
        ```

    1. Get the imported configuration:

        ```bash
        terraform show
        ```

    1. Copy it from your terminal and paste it into the `.tf` file.
    1. Create a new directory `imported-cluster` and move your configuration file there.
    1. Modify the configuration so that you can use it to create a new cluster:

        * Specify the new cluster name in the `resource` string and in the `name` argument.
        * Delete the `created_at`, `cluster_id`, and `id` arguments.
        * In the host descriptions, delete `fqdn`.
        * Under `clickhouse.config.merge_tree`, if the `max_bytes_to_merge_at_max_space_in_pool`, `max_parts_in_total`, and `number_of_free_entries_in_pool_to_execute_mutation` parameters are set to `0`, delete them.
        * Under `clickhouse.config.kafka`, set `sasl_password` or delete this parameter.
        * Under `clickhouse.config.rabbitmq`, set `password` or delete this parameter.
        * If the `maintenance_window` section has `type = "ANYTIME"`, delete the `hour` parameter.
        * Delete all `user` sections (if any). Use `yandex_mdb_clickhouse_user` resource to add database users.
        * Optionally, make further changes if you need a customized configuration.

    1. In the `imported-cluster` directory, [get the authentication credentials](../../tutorials/infrastructure-management/terraform-quickstart.md#get-credentials).

    1. In the same directory, [configure and initialize the provider](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). Instead of manually creating the provider configuration file, you can [download it](https://github.com/yandex-cloud-examples/yc-terraform-provider-settings/blob/main/provider.tf).

    1. Move the configuration file to the `imported-cluster` directory and [specify the arguments](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). If you have not added the authentication credentials to environment variables, specify them in the configuration file.

    1. Validate your {{ TF }} configuration:

        ```bash
        terraform validate
        ```

        {{ TF }} will display any configuration errors detected in your files.

    1. Create the required infrastructure:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

        {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

    {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}

{% endlist %}


## Examples {#examples}

### Creating a single-host cluster {#creating-a-single-host-cluster}

{% list tabs group=instructions %}

- CLI {#cli}

  Create a {{ mch-name }} cluster with the following test specifications:

  
  * Name: `mych`.
  * Environment: `production`.
  * Network: `{{ network-name }}`.
  * Security group: `{{ security-group }}`.
  * One {{ CH }} `{{ host-class }}` host in the `{{ subnet-id }}` subnet, in the `{{ region-id }}-a` availability zone.
  * Network SSD storage (`{{ disk-type-example }}`): 20 GB.
  * User: `user1`, password: `user1user1`.
  * Database: `db1`.
  * Cluster protection against accidental deletion: Enabled.


  Run this command:

  
  ```bash
  {{ yc-mdb-ch }} cluster create \
    --name mych \
    --environment=production \
    --network-name {{ network-name }} \
    --clickhouse-resource-preset {{ host-class }} \
    --host type=clickhouse,zone-id={{ region-id }}-a,subnet-id={{ subnet-id }} \
    --clickhouse-disk-size 20 \
    --clickhouse-disk-type {{ disk-type-example }} \
    --user name=user1,password=user1user1 \
    --database name=db1 \
    --security-group-ids {{ security-group }} \
    --deletion-protection
  ```



- {{ TF }} {#tf}

  Create a {{ mch-name }} cluster and its network with the following test specifications:

  * Name: `mych`.
  * Environment: `PRESTABLE`.
  * Cloud ID: `{{ tf-cloud-id }}`.
  * Folder ID: `{{ tf-folder-id }}`.
  * New cloud network: `cluster-net`.
  * New [default security group](connect/index.md#configuring-security-groups) named `cluster-sg` in the `cluster-net` network. The group must allow connections to any cluster host from any network (including the internet) on ports `8443` and `9440`.
  * One shard, `shard1`.
  * One `{{ host-class }}` host in `shard1`. The host resides in the new subnet, `cluster-subnet-{{ region-id }}-a`.

    Subnet parameters:
    * Address range: `172.16.1.0/24`.
    * Network: `cluster-net`.
    * Availability zone: `{{ region-id }}-a`.

  * Network SSD storage (`{{ disk-type-example }}`): 32 GB.
  * Database name: `db1`.
  * User: `user1`, password: `user1user1`.
  * Maintenance takes place at any time.

  The configuration files for this cluster are as follows:

  1. Configuration file with a description of the provider settings:

      {% include [terraform-provider](../../_includes/mdb/terraform-provider.md) %}

  1. Configuration file with a description of the cloud network and subnet:

      {% include [terraform-mdb-single-network](../../_includes/mdb/terraform-single-network.md) %}

  1. Configuration file with a description of the security group:

      {% include [terraform-mch-sg](../../_includes/mdb/mch/terraform/security-groups.md) %}

  1. Configuration file with a description of the cluster and its host:

      {% include [terraform-mch-single-host-single-shard](../../_includes/mdb/mch/terraform/single-host-single-shard.md) %}


{% endlist %}

### Creating a sharded cluster {#creating-a-sharded-cluster}

{% list tabs group=instructions %}

- CLI {#cli}

  Create a {{ mch-name }} cluster with the following test specifications:

  
  * Name: `mych`.
  * Environment: `production`.
  * Network: `{{ network-name }}`.
  * Security group: `{{ security-group }}`.
  * Three `{{ host-class }}` class {{ CH }} hosts residing in different shards and different subnets:

      * In `shard1`, subnet ID `e9bhbia2scnk********`, availability zone `{{ region-id }}-a`.
      * In `shard2`, subnet ID `e2lfqbm5nt9r********`, availability zone `{{ region-id }}-b`.
      * In `shard3`, subnet ID `fl8beqmjckv8********`, availability zone `{{ region-id }}-d`.

  * Network SSD storage (`{{ disk-type-example }}`): 20 GB.
  * User: `user1`, password: `user1user1`.
  * Database: `db1`.
  * Cluster protection against accidental deletion: Enabled.


  Run this command:

  
  ```bash
  {{ yc-mdb-ch }} cluster create \
    --name mych \
    --environment=production \
    --network-name {{ network-name }} \
    --shard name=shard1,weight=1 \
    --shard name=shard2,weight=1 \
    --shard name=shard3,weight=1 \
    --host type=clickhouse,zone-id={{ region-id }}-a,subnet-id=e9bhbia2scnk********,shard-name=shard1 \
    --host type=clickhouse,zone-id={{ region-id }}-b,subnet-id=e2lfqbm5nt9r********,shard-name=shard2 \
    --host type=clickhouse,zone-id={{ region-id }}-d,subnet-id=fl8beqmjckv8********,shard-name=shard3 \
    --clickhouse-resource-preset {{ host-class }} \
    --clickhouse-disk-type {{ disk-type-example }} \
    --clickhouse-disk-size 20 \
    --user name=user1,password=user1user1 \
    --database name=db1 \
    --security-group-ids {{ security-group }} \
    --deletion-protection
  ```



- {{ TF }} {#tf}

  Create a {{ mch-name }} cluster and its network with the following test specifications:

  * Name: `mych`.
  * Environment: `PRESTABLE`.
  * Cloud ID: `{{ tf-cloud-id }}`.
  * Folder ID: `{{ tf-folder-id }}`.
  * New cloud network: `cluster-net`.

  * Three `{{ host-class }}` class {{ CH }} hosts residing in different shards and in new subnets belonging to the `cluster-net` network:

      * In `shard1`, subnet `cluster-subnet-{{ region-id }}-a` (range `172.16.1.0/24`, availability zone `{{ region-id }}-a`).
      * In `shard2`, subnet `cluster-subnet-{{ region-id }}-b` (range `172.16.2.0/24`, availability zone `{{ region-id }}-b`).
      * In `shard3`, subnet `cluster-subnet-{{ region-id }}-d` (range `172.16.3.0/24`, availability zone `{{ region-id }}-d`).

  * New [default security group](connect/index.md#configuring-security-groups) named `cluster-sg` in the `cluster-net` network. The group must allow connections to any cluster host from any network (including the internet) on ports `8443` and `9440`.
  * Network SSD storage (`{{ disk-type-example }}`) for each of the {{ CH }} hosts: 20 GB.
  * Database name: `db1`.
  * User: `user1`, password: `user1user1`.
  * Maintenance takes place at any time.

  The configuration files for this cluster are as follows:

  1. Configuration file with a description of the provider settings:

      {% include [terraform-provider](../../_includes/mdb/terraform-provider.md) %}

  1. Configuration file with a description of the cloud network and subnets:

      {% include [terraform-mdb-multiple-networks](../../_includes/mdb/terraform-multiple-networks.md) %}

  1. Configuration file with a description of the security group:

      {% include [terraform-mch-sg](../../_includes/mdb/mch/terraform/security-groups.md) %}

  1. Configuration file with a description of the cluster and its hosts:

      {% include [example-sharded-cluster](../../_includes/mdb/mch/terraform/example-sharded-cluster.md) %}


{% endlist %}

### Creating a cluster with the {{ ZK }} coordination service {#creating-a-multi-host-cluster}


{% list tabs group=instructions %}

- CLI {#cli}

  Create a {{ mch-name }} cluster with the following test specifications:

  
  * Name: `ch-zk`.
  * Environment: `production`.
  * Network: `{{ network-name }}`.
  * Security group: `{{ security-group }}`.
  * Three {{ CH }} hosts of class `{{ host-class }}` residing in subnets across three different availability zones:

    * In subnet with ID `e9bhbia2scnk********` in the `{{ region-id }}-a` availability zone
    * In subnet with ID `e2lfqbm5nt9r********` in the `{{ region-id }}-b` availability zone
    * In subnet with ID `fl8beqmjckv8********` in the `{{ region-id }}-d` availability zone

  * Three {{ ZK }} hosts of class `{{ zk-host-class }}` residing in subnets across three different availability zones:

    * In subnet with ID `e9bhbia2scnk********` in the `{{ region-id }}-a` availability zone
    * In subnet with ID `e2lfqbm5nt9r********` in the `{{ region-id }}-b` availability zone
    * In subnet with ID `fl8beqmjckv8********` in the `{{ region-id }}-d` availability zone

  * Network SSD storage (`{{ disk-type-example }}`) for each of the {{ CH }} cluster hosts: 32 GB.
  * Network SSD storage (`{{ disk-type-example }}`) for each of the {{ ZK }} cluster hosts: 10 GB.
  * User: `user1`, password: `user1user1`.
  * Database: `db1`.
  * Accidental deletion protection enabled.


  Run this command:

  
  ```bash
  {{ yc-mdb-ch }} cluster create \
    --name ch-zk \
    --environment=production \
    --network-name {{ network-name }} \
    --host type=clickhouse,zone-id={{ region-id }}-a,subnet-id=e9bhbia2scnk******** \
    --host type=clickhouse,zone-id={{ region-id }}-b,subnet-id=e2lfqbm5nt9r******** \
    --host type=clickhouse,zone-id={{ region-id }}-d,subnet-id=fl8beqmjckv8******** \
    --host type=zookeeper,zone-id={{ region-id }}-a,subnet-id=e9bhbia2scnk******** \
    --host type=zookeeper,zone-id={{ region-id }}-b,subnet-id=e2lfqbm5nt9r******** \
    --host type=zookeeper,zone-id={{ region-id }}-d,subnet-id=fl8beqmjckv8******** \
    --clickhouse-resource-preset {{ host-class }} \
    --clickhouse-disk-size 32 \
    --clickhouse-disk-type {{ disk-type-example }} \
    --zookeeper-resource-preset {{ zk-host-class }} \
    --zookeeper-disk-size 10 \
    --zookeeper-disk-type {{ disk-type-example }} \
    --user name=user1,password=user1user1 \
    --database name=db1 \
    --security-group-ids {{ security-group }} \
    --deletion-protection
  ```



- {{ TF }} {#tf}

  Create a {{ mch-name }} cluster with the following test specifications:

  * Name: `mych`.
  * Environment: `PRESTABLE`.
  * Cloud ID: `{{ tf-cloud-id }}`.
  * Folder ID: `{{ tf-folder-id }}`.
  * New cloud network: `cluster-net`.

  * One shard, `shard1`, to house all {{ CH }} hosts.
  * Three {{ CH }} `{{ host-class }}` hosts and three {{ ZK }} `{{ zk-host-class }}` hosts (for [replication](../concepts/replication.md)).

    One {{ CH }} and one {{ ZK }} host will be added to each new subnet:

    * `cluster-subnet-{{ region-id }}-a`: `172.16.1.0/24`, availability zone: `{{ region-id }}-a`.
    * `cluster-subnet-{{ region-id }}-b`: `172.16.2.0/24`, availability zone: `{{ region-id }}-b`.
    * `cluster-subnet-{{ region-id }}-d`: `172.16.3.0/24`, availability zone: `{{ region-id }}-d`.

    These subnets will belong to the `cluster-net` network.

  * New [default security group](connect/index.md#configuring-security-groups) named `cluster-sg` in the `cluster-net` network. The group must allow connections to any cluster host from any network (including the internet) on ports `8443` and `9440`.
  * Network SSD storage (`{{ disk-type-example }}`) for each of the {{ CH }} cluster hosts: 32 GB.
  * Network SSD storage (`{{ disk-type-example }}`) for each of the {{ ZK }} cluster hosts: 10 GB.
  * Database name: `db1`.
  * User: `user1`, password: `user1user1`.
  * Maintenance takes place at any time.

  The configuration files for this cluster are as follows:

  1. Configuration file with a description of the provider settings:

      {% include [terraform-provider](../../_includes/mdb/terraform-provider.md) %}

  1. Configuration file with a description of the cloud network and subnets:

      {% include [terraform-mdb-multiple-networks](../../_includes/mdb/terraform-multiple-networks.md) %}

  1. Configuration file with a description of the security group:

      {% include [terraform-mch-sg](../../_includes/mdb/mch/terraform/security-groups.md) %}

  1. Configuration file with a description of the cluster and its hosts:

      {% include [terraform-mch-multiple-hosts-single-shard](../../_includes/mdb/mch/terraform/multiple-hosts-single-shard.md) %}


{% endlist %}

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
