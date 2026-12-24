1. [Navigate]({{ link-console-yq }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_yq_ru }}**.
1. In the left-hand panel, select **Connections**.
1. Click **Create new**.
1. In the window that opens, specify the {{ yds-full-name }} connection name in the **Name** field.
1. In the **Type** dropdown, select `{{ yds-name }}`.
1. In the **Cloud and Folder** field, specify the data source location.
1. In the **Database** dropdown, select the {{ ydb-full-name }} database where you created the {{ yds-full-name }} stream.
1. In the **Service account** field, select an existing service account or create a new one. Assign it the [`yds.editor`](../../data-streams/security/index.md#yds-editor) permissions required to read data.

   {% include [service accounts role](../../_includes/query/service-accounts-role.md) %}

1. Click **Create**.
