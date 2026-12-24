---
alternate:
  - href: en/datasphere/operations/data/s3-connectors.md
    type: text/markdown
    title: Markdown version
---
# Connecting to an S3 storage

You can manage your S3 object storage connection by using the **S3 Connector** resource on your project page in the {{ ml-platform-name }} interface.

To connect to an object storage from the notebook code, follow [this guide](connect-to-s3.md).

{% include [fuse-disclaimer](../../../_includes/datasphere/fuse-disclaimer.md) %}

## Getting started {#before-begin}

Get an access key from your S3 storage provider. To do this in [{{ objstorage-full-name }}](../../../storage/), follow these steps:

1. [Create a service account](../../../iam/operations/sa/create.md).
1. [Assign](../../../iam/operations/sa/assign-role-for-sa.md) the new account a [role](../../../storage/security/) with either read or read and write permissions.
1. [Create an access key](../../../iam/operations/authentication/manage-access-keys.md#create-access-key) for the service account.

## Creating an S3 connector {#create}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Optionally, in the top-right corner, click **Create resource**. In the pop-up window, select **Secret** and [create a secret](secrets.md#create) with the secret part of the static access key for your service account. You can also create a secret when creating your S3 connection.
1. In the top-right corner, click **Create resource**. In the pop-up window, select **S3 Connector**.
1. Fill in the fields as follows:
   * **Name**: Name of the new connector. Follow these naming requirements:

     {% include [name-format](../../../_includes/name-format-2.md) %}

   * **Description**: Description of the new connector. This is an optional parameter.
   * **Endpoint**: Storage host. For {{ objstorage-name }}, set it to `https://{{ s3-storage-host }}/`.
   * **Bucket**: Name of the storage bucket.

     {% note warning %}

     Do not use buckets with periods in their names for connection. Learn more about buckets [here](../../../storage/concepts/bucket.md).

     {% endnote %}

   * **Mount name**: Name of the volume for mounting the bucket into the project file system. Make sure to follow these naming requirements:

     {% include [name-format](../../../_includes/name-format.md) %}

   * **Static access key ID**: ID of the static access key used to connect to the storage.
   * **Static access key**: In the list, select a [secret](../../concepts/secrets.md) that contains the secret part of the static access key or create a new secret.
   * **Mode**: Object storage access mode, **Read only** or **Read and write**.
1. Click **Create**.

{% include [s3-connectors-nat-gateway](../../../_includes/datasphere/s3-connectors-nat-gateway.md) %}

## Attaching an S3 storage to a project {#mount}

Go to the S3 connector page and click **Activate**. Once activated, the bucket will be available in the `/s3/` folder of the {{ jlab }}Lab file browser, and you will be able to view it as a file system.

## Using an S3 storage in a project {#usage}

You can access files in the connected bucket from your project code. Select the file you need in the mounted S3 storage on the **S3 Mounts** ![S3 Mounts](../../../_assets/datasphere/bucket.svg) tab, right-click it, and select **Copy path**. This will copy the file path to the clipboard. Paste the copied path wherever you need in the project.

## Detaching an S3 storage {#unmount}

1. On the project page, under **Project resources**, click **S3 Connector**.
1. Select the connector and go to the resource page.
1. Click **Deactivate** in the top-right corner of the page.

You can re-attach the S3 storage to your project whenever you need it.

## Sharing an S3 connector {#share}

{% include [zones](../../../_includes/datasphere/zones.md) %}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![dataset](../../../_assets/console-icons/bucket.svg) **S3 Connector**.
1. Select the S3 connector from the list.
1. Go to the **Access** tab.
1. Enable the visibility option next to the name of the community you want to share the S3 connector with.

To make an S3 connector available for use in a different project, the project admin needs to [add](../projects/use-shared-resource.md) that connector on the **Shared** tab.

## Deleting an S3 connector {#delete}

You can only delete a [deactivated](#unmount) connector that is not available to any community.

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![secret](../../../_assets/console-icons/bucket.svg) **S3 Connector**.
1. Next to the S3 storage, click ![options](../../../_assets/console-icons/ellipsis.svg) and select **Delete**.
1. Click **Confirm**.

You will see a message saying that the secret has been deleted.

{% include [deletion-time](../../../_includes/datasphere/deletion-time.md) %}
