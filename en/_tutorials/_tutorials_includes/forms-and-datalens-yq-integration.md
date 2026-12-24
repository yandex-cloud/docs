{% list tabs group=instruction %}

- {{ yq-name }} UI {#yquery}

  1. Open the [management console]({{ link-console-main }}).
  1. [Navigate]({{ link-console-yq }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_yq_ru }}**.
  1. In the **Connections** tab, click ![info](../../_assets/console-icons/plus.svg) **Create new**.
  1. Create a connection with the following parameters:
      * **Name**: `forms-connection`.
      * **Type**: `{{ objstorage-name }}`.
      * **Bucket**: Name of the bucket.
      * **Service account**: `forms-integration-sa`.
  1. In the window that opens, set the data binding parameters:
      * **Type**: `{{ objstorage-name }}`.
      * **Connection**: `forms-connection`.
      * **Path**: `/<form_ID>/`.
        You can copy the ID:
          * Under **{{ ui-key.yacloud.storage.bucket.switch_files }}** in the {{ objstorage-name }} bucket. The name of the folder containing the file with results of the completed form matches the form ID.
          * In the address bar of the [{{ forms-name }} interface]({{ link-forms-b2b }}), on the form viewing or editing page.        
      * **Format**: `json_each-row`.
      * **Columns**: Create columns for the fields you specified in the form.
        If you want {{ yq-name }} to define columns automatically, click **Detect columns**.

{% endlist %}
