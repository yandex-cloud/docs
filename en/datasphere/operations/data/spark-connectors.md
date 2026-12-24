---
alternate:
  - href: en/datasphere/operations/data/spark-connectors.md
    type: text/markdown
    title: Markdown version
---
# Working with Spark connectors

In {{ ml-platform-name }}, you can use [Spark connectors](../../concepts/spark-connector.md) to work with existing or automatically created [{{ dataproc-full-name }}](../../../data-proc/) clusters.

## Getting started {#before-begin}

{% include [settings-for-dataproc](../../../_includes/datasphere/settings-for-data-processing.md) %}

## Creating a Spark connector {#create}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![spark-connector](../../../_assets/console-icons/route.svg) **Spark connector**.
1. Click **Create connector**.
1. In the **Name** field, enter a name for your connector. Follow these naming requirements:

   {% include [name-format](../../../_includes/name-format-2.md) %}

1. Under **{{ dataproc-full-name }} cluster**, select the cluster you plan to work with:

   * **Select cluster**: Select an existing {{ dataproc-name }} cluster or click **Create cluster in {{ dataproc-full-name }}** to go to {{ dataproc-name }} and create a new one. The {{ dataproc-name }} persistent cluster must have the `livy:livy.spark.deploy-mode : client` setting.
   * **Create temporary cluster**: Select this option to create a temporary {{ dataproc-name }} cluster. A temporary cluster will be created the first time you run computations in your project notebook.

1. Optionally, under **S3 settings**, specify the [static access key](../../../iam/operations/authentication/manage-access-keys.md#create-access-key) ID and the [secret](../../concepts/secrets.md) storing the secret part of the static key for the [S3 connector](../../concepts/s3-connector.md).

   **S3 settings** allows you to specify data for connecting to an S3 bucket. We recommend this when working with {{ objstorage-name }} buckets in any clusters, especially in {{ dataproc-name }} clusters without the HDFS option enabled.

1. Under **Spark settings**, select **Use default settings** to use the default {{ dataproc-name }} cluster settings or specify the *Key* and *Value* parameters to manually add or update the {{ dataproc-name }} cluster settings.

   {% note tip %}

   For {{ dataproc-name }} clusters without the HDFS option enabled, set `spark.hadoop.fs.s3a.fast.upload.buffer` = `bytebuffer`.

   For your own clusters with the Spark Connect connection type, set `dataproc:spark-connect` = `enabled`.

   {% endnote %}

1. Click **Create**. You will see a page with detailed info on the connector you created.

## Using a {{ dataproc-name }} cluster in a project {#usage}

{% include [dataproc-spark-connector](../../../_includes/datasphere/data-processing-spark-connector.md) %}

{% include [ui-before-begin](../../../_includes/datasphere/ui-before-begin.md) %}

1. Run any cell by selecting **Run** → **Run Selected Cells** or pressing **Shift** + **Enter**.
1. In the **Notebook VM configurations** window that opens, go to the **With {{ dataproc-full-name }} cluster** tab.
1. Select the required configuration and connector.
1. Click **Select**.

To disable the {{ dataproc-name }} temporary cluster created with the Spark connector, stop the notebook VM.

To stop paying for the {{ dataproc-name }} persistent cluster, [delete it](../../../data-proc/operations/cluster-delete.md) using the management console.

## Editing a Spark connector {#change}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![spark-connector](../../../_assets/console-icons/route.svg) **Spark connector**.
1. In the list of Spark connectors, select the one you want to edit. Click ![pencil](../../../_assets/console-icons/pencil-to-line.svg) **Edit**.
1. Edit the Spark connector by changing its name or parameters.
1. Click **Save**.

## Sharing a Spark connector {#share}

{% include [zones](../../../_includes/datasphere/zones.md) %}

To share a Spark connector within a community, you need the `Editor` role in the project and the `Developer` role in the community. To learn more about roles in {{ ml-platform-name }}, see [{#T}](../../security/index.md).

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![spark-connector](../../../_assets/console-icons/route.svg) **Spark connector**.
1. Select the Spark connector from the list.
1. Go to the **Access** tab.
1. Enable the visibility option next to the name of the community you want to share the Spark connector with.

To make a Spark connector available for use in a different project, the project admin needs to [add](../projects/use-shared-resource.md) that connector on the **Shared** tab.

## Deleting a Spark connector {#delete}

You can only delete a connector that is not available to any community.

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![spark-connector](../../../_assets/console-icons/route.svg) **Spark connector**.
1. In the list of Spark connectors, select the one you want to delete. Click **Delete**.
1. Click **Confirm**.

You will see a message saying that the connector has been deleted.

{% include [deletion-time](../../../_includes/datasphere/deletion-time.md) %}
