---
title: Getting started with {{ metastore-full-name }}
description: In {{ metadata-hub-name }}, you can create {{ metastore-full-name }} clusters and use them to work with {{ dataproc-full-name }} clusters.
alternate:
  - href: en/metadata-hub/quickstart/metastore.md
    type: text/markdown
    title: Markdown version
---

# Getting started with {{ metastore-full-name }}


In {{ metadata-hub-name }}, you can [create {{ metastore-full-name }} clusters](#create-metastore-cluster) and [use them](#connect-metastore-to-dataproc) to work with {{ dataproc-full-name }} clusters.

## Getting started {#before-you-begin}

1. Navigate to the [management console]({{ link-console-main }}) and log in to {{ yandex-cloud }} or sign up if not signed up yet.

1. If you do not have a folder yet, create one:

   {% include [create-folder](../../_includes/create-folder.md) %}

1. To attach a [service account](../../iam/concepts/users/service-accounts.md) to an {{ metastore-name }} cluster, [assign](../../iam/operations/roles/grant.md) the [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) role or higher to your {{ yandex-cloud }} account.

    {% include [note-managing-roles](../../_includes/mdb/note-managing-roles.md) %}

1. [Set up a NAT gateway](../../vpc/operations/create-nat-gateway.md) in the subnet to host {{ metastore-name }} and {{ dataproc-name }} clusters.

1. [Create a security group](../../vpc/operations/security-group-create.md) for {{ metastore-name }} and {{ dataproc-name }} clusters.

1. [Add](../../vpc/operations/security-group-add-rule.md) {{ metastore-name }} cluster rules to the security group:

   * For incoming client traffic:

       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `30000-32767`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `0.0.0.0/0`.

   * For incoming load balancer traffic:

       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `10256`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-balancer }}`.

1. Add {{ dataproc-name }} cluster rules to the security group:

   * One inbound and one outbound rule for service traffic:

       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `{{ port-any }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}**/**{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-self }}`.

   * A separate rule for outgoing HTTPS traffic to all addresses. This will allow you to use {{ objstorage-full-name }} [buckets](../../storage/concepts/bucket.md), [UI Proxy](../../data-proc/concepts/interfaces.md), and [autoscaling](../../data-proc/concepts/autoscaling.md) of {{ dataproc-name }} subclusters.

       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `{{ port-https }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.common.label_tcp }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `0.0.0.0/0`.

   * Rule to allow NTP server access for time sync:

       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `123`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.common.label_udp }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
       * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `0.0.0.0/0`.

1. [Create a service account](../../iam/operations/sa/create.md#create-sa) with the `dataproc.agent`, `dataproc.provisioner`, `{{ roles.metastore.integrationProvider }}`, and `storage.editor` roles.

1. [Create an {{ objstorage-name }} bucket](../../storage/operations/buckets/create.md) to interact with a {{ dataproc-name }} cluster.

1. In the network you created earlier, [create a {{ dataproc-name }}](../../data-proc/operations/cluster-create.md#create) cluster. In the settings, specify:

   * `SPARK` and `YARN` services.
   * Service account you created earlier.
   * `spark:spark.sql.hive.metastore.sharedPrefixes` property with the `com.amazonaws,ru.yandex.cloud` value. It is required for PySpark jobs and integration with {{ metastore-name }}.
   * Bucket you created earlier.
   * Security group you configured earlier.

## Create a {{ metastore-name }} cluster {#create-metastore-cluster}

{% list tabs group=instructions %}

- Management console {#console}

    1. In the management console, go to the folder you created earlier.
    1. [Navigate]({{ link-console-main }}/link/metadata-hub) to **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
    1. Under **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}**, select **{{ ui-key.yacloud.metastore.label_metastore }}**.
    1. Click **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Enter a name for the cluster. It must be unique within the folder.
    1. Select a [service account](../../iam/concepts/users/service-accounts.md) under which the {{ metastore-name }} cluster will interact with other {{ yandex-cloud }} services, or [create](../../iam/operations/sa/create.md) a new one.
    1. Select the {{ metastore-name }} version you need.
    1. Under **{{ ui-key.yacloud.metastore.label_section-warehouse }}**, specify the bucket parameters for table data storage:

        * **{{ ui-key.yacloud.metastore.label_warehouse-bucket }}**: Name of the {{ objstorage-name }} bucket to store the {{ metastore-name }} (warehouse) data.
        * **{{ ui-key.yacloud.metastore.label_warehouse-path }}**: Path within the bucket that will be used to prefix the {{ metastore-name }} data. This is an optional setting.

    1. Under **{{ ui-key.yacloud.mdb.forms.section_network-settings }}**, select the network and subnet you created earlier. Specify the security group you configured previously.
    1. Under **{{ ui-key.yacloud.metastore.label_resource-preset }}**, select the [cluster configuration](../concepts/metastore.md#presets).
    1. Optionally, under **{{ ui-key.yacloud.logging.label_title }}**, enable logging, select the minimum logging level, and specify the folder or [log group](../../logging/migration-to-monium.md).
    1. If required, enable protection of the cluster from accidental deletion by a user.
    1. Click **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

## Connect the {{ metastore-name }} cluster to the {{ dataproc-name }} cluster {#connect-metastore-to-dataproc}

{% list tabs group=instructions %}

- Management console {#console}

    1. In the {{ dataproc-name }} cluster you created earlier, specify the following [property](../../data-proc/concepts/settings-list.md):

        ```text
        spark:spark.hive.metastore.uris : thrift://<{{ metastore-name }}_cluster_IP_address>:{{ port-metastore }}
        ```

        To find out the {{ metastore-name }} cluster IP address, select **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}** in the management console and then select **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}** under **{{ ui-key.yacloud.metastore.label_metastore }}**. Copy the **{{ ui-key.yacloud.metastore.field_metastore-endpoint-ip }}** column value for the cluster in question.

    1. Add the following outgoing traffic rule to the security group:

        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `{{ port-metastore }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `0.0.0.0/0`.

{% endlist %}

## What's next {#what-is-next}

* [Work with tables using {{ metastore-name }}](../tutorials/sharing-tables.md).
* [Use {{ metastore-name }} to move data between {{ dataproc-name }} clusters](../tutorials/metastore-import.md).
* [Store tabular data in {{ metastore-name }} when using {{ AF }}](../../data-proc/tutorials/airflow-automation.md).
* [Export and import Hive metadata in a {{ metastore-name }} cluster](../operations/metastore/export-and-import.md).

{% include [metastore-trademark](../../_includes/metadata-hub/metastore-trademark.md) %}
