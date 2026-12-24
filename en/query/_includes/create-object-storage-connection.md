1. In the [management console]({{ link-console-main }}), select the folder where you want to create a connection.
1. [Navigate]({{ link-console-yq }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_yq_ru }}**.
1. In the left-hand panel, select **Connections**.
1. Click ![info](../../_assets/console-icons/plus.svg) **Create new**.
1. Specify the connection settings:

   1. Under **General parameters**:

      * **Name**: {{ objstorage-short-name }} connection name.
      * **Type**: `{{ objstorage-name }}`.
  
   1. Under **Connection type parameters**:

      * **Bucket auth**: Select `Public` or `Private` depending on the type of read access to objects in the bucket.

        For a public bucket, specify a name in the **Bucket** field.
        For a private bucket:
        * Select **Cloud and Folder** where the data source is located.
        * Select an existing bucket or create a new one.
        * Select an existing [service account](../../iam/concepts/users/service-accounts.md) or create a new one. Assign it the [`storage.viewer`](../../storage/security/index.md#storage-viewer) role required to access the data.

          {% include [service accounts role](../../_includes/query/service-accounts-role.md) %}

1. Click **Create**.
