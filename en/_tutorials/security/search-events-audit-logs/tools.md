# Tools for working with audit logs

You can upload audit logs to a [{{ objstorage-full-name }}](../../../storage/) bucket, [{{ cloud-logging-full-name }}](../../../logging/migration-to-monium.md) log group, or data stream in [{{ yds-full-name }}](../../../data-streams/).

Depending on the log location, you need to use different tools to view them and search for events:

* [{{ yq-full-name }}](#tool-query)
* [{{ cloud-logging-name }}](#tool-logging)
* [jq](#tool-jq)

## {{ yq-full-name }} {#tool-query}

Use [{{ yq-name }}](../../../query/) to work with logs uploaded to a bucket or a data stream:

* If logs reside in a bucket, you can use [analytical](../../../query/concepts/batch-processing.md) {{ yql-short-name }} queries to analyze {{ yandex-cloud }} resource events.
* If logs reside in a data stream, use [streaming](../../../query/concepts/stream-processing.md) {{ yql-short-name }} queries to analyze {{ yandex-cloud }} resource events.

To use {{ yq-full-name }}, set up a data binding based on the target object:

{% list tabs group=instructions %}

- {{ objstorage-name }} bucket {#obj-storage}

    1. [Create a service account](../../../iam/operations/sa/create.md) named `bucket-yq-sa`.
    1. [Assign](../../../iam/operations/sa/assign-role-for-sa.md) the `bucket-yq-sa` service account the `storage.viewer` role for the folder containing the bucket with logs.
    1. Create a connection:

        1. In the [management console]({{ link-console-main }}), select the folder containing the trail that delivers logs to the bucket.
        1. [Navigate]({{ link-console-main }}/link/audit-trails) to **{{ ui-key.yacloud.iam.folder.dashboard.label_audit-trails }}**.
        1. Select the trail that delivers logs to the bucket.
        1. At the top right, click ![cube](../../../_assets/console-icons/cube.svg) **{{ ui-key.yacloud.audit-trails.button_process-in-yq }}**.
        1. Select **{{ ui-key.yacloud.common.resource-acl.label_service-account }}** `bucket-yq-sa`.
        1. Leave the other settings at their defaults.
        1. Click **{{ ui-key.yacloud.common.create }}**.

    1. In the window with data binding options, click **{{ ui-key.yacloud.common.create }}**.

    1. Run the appropriate [query](../../../audit-trails/tutorials/search-events-audit-logs/examples.md).

- {{ yds-name }} {#data-streams}

    1. [Create a service account](../../../iam/operations/sa/create.md) named `bucket-yq-sa`.
    1. [Assign](../../../iam/operations/sa/assign-role-for-sa.md) the `yds.editor` role to the `bucket-yq-sa` service account.
    1. [Create a connection](../../../query/operations/connection.md#create). Make sure to specify the settings for the **{{ yds-name }}** connection type.
    1. [Create a binding](../../../query/operations/binding.md).
    1. Run the appropriate [query](../../../audit-trails/tutorials/search-events-audit-logs/examples.md).

{% endlist %}

## {{ cloud-logging-name }} {#tool-logging}

Use [{{ cloud-logging-name }}](../../../logging/migration-to-monium.md) to work with logs uploaded to a log group.

You can filter logs using the [filter expression language](../../../logging/migration-to-monium.md) to analyze {{ yandex-cloud }} resource events.

To use {{ cloud-logging-name }}:

1. [Read logs in the log group](../../../logging/migration-to-monium.md).
1. [Filter](../../../audit-trails/tutorials/search-events-audit-logs/examples.md) the logs as needed.

## jq {#tool-jq}

Use [jq](https://jqlang.github.io/jq/) to work with logs uploaded to a bucket.

Buckets store logs as JSON files. This means you can analyze {{ yandex-cloud }} resource events by retrieving the events you need from the files using `jq` [filters](https://jqlang.github.io/jq/manual/).

To use `jq`:

1. Install and set up [s3fs](../../../storage/tools/s3fs.md) or [goofys](../../../storage/tools/goofys.md) to mount {{ objstorage-name }} buckets using [FUSE](https://en.wikipedia.org/wiki/Filesystem_in_Userspace).

1. Mount a bucket with audit logs to your file system using [s3fs](../../../storage/tools/s3fs.md#mounting-bucket) or [goofys](../../../storage/tools/goofys.md#bucket-mounting).

1. Install [jq](https://stedolan.github.io/jq).

1. Run the [command](../../../audit-trails/tutorials/search-events-audit-logs/examples.md) with the relevant `jq` filter.

{% note info %}

Example commands for log operations use `jq` together with `find`, where `find` provides all log files from the bucket for processing.

{% endnote %}
