* `filesystem`: File storage type. Here are available options:

    * `s3`: [{{ objstorage-full-name }}](../../../storage/quickstart/overview.md).

        {% include [objstorage-sa-roles](../objstorage-sa-roles.md) %}

    * `external_s3`: External storage. You need to specify additional parameters for this one:

        * `aws_access_key`: ID of AWS-compatible static access key.
        * `aws_secret_key`: Secret key of AWS-compatible static access key.
        * `aws_endpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
        * `aws_region`: File storage region, e.g., `ru-central1`.

* `metastore.hive.uri`: URI for connection to the {{ metastore-name }} cluster in `thrift://<cluster_IP_address>:9083` format.

    To find out the {{ metastore-name }} cluster IP address, select **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}** in the [management console]({{ link-console-main }}) and then select **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}** under **{{ ui-key.yacloud.metastore.label_metastore }}**.

    {% include [metastore version](../metastore-version-catalog-create.md) %}
