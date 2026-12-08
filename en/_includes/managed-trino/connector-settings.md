* **URI**: URI for connection to the {{ metastore-name }} cluster in `thrift://<cluster_IP_address>:9083` format.

  To find out the IP address of your {{ metastore-name }} cluster:
    1. In the [management console]({{ link-console-main }}), select the folder.
    1. [Navigate]({{ link-console-main }}/link/metadata-hub) to **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
    1. Under **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}**, select **{{ ui-key.yacloud.metastore.label_metastore }}**.

  {% include [metastore version](metastore-version-catalog-create.md) %}

* **File storage**: File storage type. The available options are [{{ objstorage-full-name }}](../../storage/quickstart/overview.md) and external storage.

    {% include [objstorage-sa-roles](objstorage-sa-roles.md) %}

    For external storage, specify:

    * **Access key ID**: ID of an AWS-compatible static access key.
    * **Secret key**: Secret key of an AWS-compatible static access key.
    * **Endpoint**: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
    * **Region**: File storage region, e.g., `ru-central1`.
