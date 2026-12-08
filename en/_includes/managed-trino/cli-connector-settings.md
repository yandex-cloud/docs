* `--cluster-id`: ID of the cluster where you are creating your {{ TR }} catalog. You can get the cluster ID with the [list of clusters](../../managed-trino/operations/cluster-list.md#list-clusters).
* `--metastore-hive-uri`: URI for connection to the {{ metastore-name }} cluster in `thrift://<cluster_IP_address>:9083` format.

  To find out the {{ metastore-name }} cluster IP address, select **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}** in the [management console]({{ link-console-main }}) and then select **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}** under **{{ ui-key.yacloud.metastore.label_metastore }}**.

  {% include [metastore version](metastore-version-catalog-create.md) %}

* `--filesystem-native-s3`: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

  {% include [objstorage-sa-roles](objstorage-sa-roles.md) %}

* `--filesystem-external-s3-aws-access-key`: ID of AWS-compatible static access key.
* `--filesystem-external-s3-aws-secret-key`: Secret key of AWS-compatible static access key.
* `--filesystem-external-s3-aws-endpoint`: File storage endpoint, e.g., `https://storage.yandexcloud.net`.
* `--filesystem-external-s3-aws-region`: File storage region, e.g., `ru-central1`.

  {% note info %}

  Specify either the `--filesystem-native-s3` flag to use an {{ objstorage-name }}, or flags of the `--filesystem-external-s3-aws` group to use an external storage.

  {% endnote %}
