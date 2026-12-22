---
subcategory: Managed Service for Apache Kafka®
alternate:
  - href: ru/terraform/resources/mdb_kafka_connector.md
    type: text/markdown
    title: Markdown version
---

# yandex_mdb_kafka_connector (Resource)

Manages a connector of a Kafka cluster within the Yandex Cloud. For more information, see [the official documentation](https://yandex.cloud/docs/managed-kafka/concepts).

## Example usage

```terraform
//
// Create a new MDB Kafka Connector.
//
resource "yandex_mdb_kafka_connector" "my_conn" {
  cluster_id = yandex_mdb_kafka_cluster.my_cluster.id
  name       = "replication"
  tasks_max  = 3
  properties = {
    refresh.topics.enabled = "true"
  }
  connector_config_mirrormaker {
    topics             = "data.*"
    replication_factor = 1
    source_cluster {
      alias = "source"
      external_cluster {
        bootstrap_servers = "somebroker1:9091,somebroker2:9091"
        sasl_username     = "someuser"
        sasl_password     = "somepassword"
        sasl_mechanism    = "SCRAM-SHA-512"
        security_protocol = "SASL_SSL"
      }
    }
    target_cluster {
      alias = "target"
      this_cluster {}
    }
  }
}

resource "yandex_mdb_kafka_connector" "checkpoint" {
  cluster_id = yandex_mdb_kafka_cluster.my_cluster.id
  name       = "mirror-checkpoint"

  connector_config_mirror_checkpoint {
    source_connector_name = yandex_mdb_kafka_connector.my_conn.name
    groups                = ["orders-reader", "billing-reader"]
  }
}

resource "yandex_mdb_kafka_connector" "connector" {
  cluster_id = yandex_mdb_kafka_cluster.my_cluster.id
  name       = "s3-sink"
  tasks_max  = 3
  properties = {
    "key.converter"                  = "org.apache.kafka.connect.storage.StringConverter"
    "value.converter"                = "org.apache.kafka.connect.json.JsonConverter"
    "value.converter.schemas.enable" = "false"
    "format.output.type"             = "jsonl"
    "file.name.template"             = "dir1/dir2/not_var{{topic}}-not_var{{partition:padding=true}}-not_var{{start_offset:padding=true}}.gz"
    "timestamp.timezone"             = "Europe/Moscow"
  }
  connector_config_s3_sink {
    topics                = "data.*"
    file_compression_type = "gzip"
    file_max_records      = 100
    s3_connection {
      bucket_name = "somebucket"
      external_s3 {
        endpoint          = "storage.yandexcloud.net"
        access_key_id     = "some_access_key_id"
        secret_access_key = "some_secret_access_key"
      }
    }
  }
}

resource "yandex_mdb_kafka_connector" "iceberg_static" {
  cluster_id = yandex_mdb_kafka_cluster.my_cluster.id
  name       = "iceberg-sink-static"
  tasks_max  = 2
  properties = {
    "key.converter"   = "org.apache.kafka.connect.storage.StringConverter"
    "value.converter" = "org.apache.kafka.connect.json.JsonConverter"
  }
  connector_config_iceberg_sink {
    topics        = "topic1,topic2,topic3"
    control_topic = "iceberg-control"

    metastore_connection {
      catalog_uri = "thrift://metastore.example.com:9083"
      warehouse   = "s3a://my-bucket/warehouse"
    }

    s3_connection {
      external_s3 {
        endpoint          = "https://storage.yandexcloud.net"
        access_key_id     = "some_access_key_id"
        secret_access_key = "some_secret_access_key"
        region            = "ru-central1"
      }
    }

    static_tables {
      tables = "db.table1,db.table2,db.table3"
    }

    tables_config {
      default_commit_branch    = "main"
      default_id_columns       = "id"
      default_partition_by     = "year(timestamp),month(timestamp)"
      evolve_schema_enabled    = true
      schema_force_optional    = false
      schema_case_insensitive  = true
    }

    control_config {
      group_id_prefix      = "cg-iceberg"
      commit_interval_ms   = 300000
      commit_timeout_ms    = 30000
      commit_threads       = 4
      transactional_prefix = "txn-"
    }
  }
}

resource "yandex_iam_service_account" "iceberg_dedicated" {
  name = "iceberg-dedicated"
}

resource "yandex_storage_bucket" "iceberg_dedicated" {
  bucket    = "my-dedicated-iceberg-bucket"
  folder_id = yandex_iam_service_account.iceberg_dedicated.folder_id
}

resource "yandex_storage_bucket_iam_binding" "iceberg_dedicated" {
  bucket  = yandex_storage_bucket.iceberg_dedicated.bucket
  role    = "storage.editor"
  members = ["serviceAccount:${yandex_iam_service_account.iceberg_dedicated.id}"]
}

resource "yandex_mdb_kafka_connector" "iceberg_dedicated" {
  depends_on = [yandex_storage_bucket_iam_binding.iceberg_dedicated]

  cluster_id = yandex_mdb_kafka_cluster.my_cluster.id
  name       = "iceberg-sink-dedicated"
  tasks_max  = 2

  placement {
    dedicated = true
  }

  connector_config_iceberg_sink {
    topics_regex  = "events.*"
    control_topic = "iceberg-control-dedicated"

    metastore_connection {
      catalog_uri = "thrift://metastore.example.com:9083"
      warehouse   = "s3a://${yandex_storage_bucket.iceberg_dedicated.bucket}/warehouse"
    }

    s3_connection {
      yandex_object_storage {
        bucket             = yandex_storage_bucket.iceberg_dedicated.bucket
        service_account_id = yandex_iam_service_account.iceberg_dedicated.id
      }
    }

    static_tables {
      tables = "db.events"
    }
  }
}

resource "yandex_mdb_kafka_cluster" "my_cluster" {
  name       = "foo"
  network_id = "c64vs98keiqc7f24pvkd"

  config {
    version = "3.9"
    zones   = ["ru-central1-a"]
    kafka {
      resources {
        resource_preset_id = "s2.micro"
        disk_type_id       = "network-hdd"
        disk_size          = 16
      }
    }
  }
}
```

## Arguments & Attributes Reference

- `cluster_id` (**Required**)(String). The ID of the Kafka cluster.
- `id` (String). 
- `name` (**Required**)(String). The resource name.
- `properties` (Map Of String). Additional properties for connector.
- `tasks_max` (Number). The number of the connector's parallel working tasks. Default is the number of brokers.
- `connector_config_iceberg_sink` [Block]. Settings for Iceberg Sink connector.
  - `control_topic` (String). Control topic name for Iceberg connector.
  - `topics` (String). The pattern for topic names to be written to Iceberg tables.
  - `topics_regex` (String). Regex pattern for topic names to be written to Iceberg tables.
  - `control_config` [Block]. Optional control settings.
    - `commit_interval_ms` (Number). Interval between commits in milliseconds. Default: 300000 (5 minutes)
    - `commit_threads` (Number). Number of threads for commit operations. Default: cores * 2
    - `commit_timeout_ms` (Number). Commit operation timeout in milliseconds. Default: 30000 (30 seconds)
    - `group_id_prefix` (String). Consumer group ID prefix for control topic. Default: 'cg-control'
    - `transactional_prefix` (String). Prefix for transactional operations. Default: ''
  - `dynamic_tables` [Block]. Dynamic table routing configuration. Cannot be changed after creation.
    - `route_field` (**Required**)(String). Field in the message to define the target table.
  - `metastore_connection` [Block]. Settings for connection to Hive Metastore.
    - `catalog_uri` (**Required**)(String). Thrift URI of Hive Metastore. Format: 'thrift://host:9083'
    - `warehouse` (**Required**)(String). Warehouse root directory in S3. Format: 's3a://bucket-name/path/to/warehouse'
  - `s3_connection` [Block]. Settings for connection to s3-compatible storage.
    - `external_s3` [Block]. Connection params for external s3-compatible storage.
      - `access_key_id` (String). ID of aws-compatible static key.
      - `endpoint` (**Required**)(String). URL of s3-compatible storage.
      - `region` (String). Region of s3-compatible storage.
      - `secret_access_key` (String). Secret key of aws-compatible static key.
    - `yandex_object_storage` [Block]. Connection to Yandex Object Storage using a service account (dedicated Iceberg Sink only).
      - `bucket` (**Required**)(String). Name of the Object Storage bucket.
      - `service_account_id` (**Required**)(String). ID of the service account used for access to Object Storage.
  - `static_tables` [Block]. Static table routing configuration. Cannot be changed after creation.
    - `tables` (**Required**)(String). List of tables, separated by ','.
  - `tables_config` [Block]. Optional table settings.
    - `default_commit_branch` (String). Default Git-like branch name for Iceberg commits. Default: 'main'
    - `default_id_columns` (String). List of columns used as identifiers for upsert operations, separated by ','.
    - `default_partition_by` (String). Comma-separated list of columns or transform expressions for table partitioning.
    - `evolve_schema_enabled` (Bool). Enable automatic schema evolution. Default: false
    - `schema_case_insensitive` (Bool). Enable case-insensitive field name matching. Default: false
    - `schema_force_optional` (Bool). Force all columns to be nullable. Default: false
- `connector_config_mirror_checkpoint` [Block]. Settings for MirrorCheckpoint connector.
  - `groups` (**Required**)(Set Of String). Consumer group names whose offsets are transferred, without regular expressions.
  - `offset_syncs_topic_location` (String). Offset mapping topic location: SOURCE, TARGET or OFFSET_SYNCS_TOPIC_LOCATION_UNSPECIFIED to inherit the source settings captured at creation.
  - `replication_policy` (String). Topic naming policy: DEFAULT adds the source alias, IDENTITY preserves names, REPLICATION_POLICY_UNSPECIFIED inherits the source settings captured at creation.
  - `source_connector_name` (**Required**)(String). Name of an existing MirrorMaker connector in the same cluster whose settings are copied at creation. Cannot be changed.
- `connector_config_mirrormaker` [Block]. Settings for MirrorMaker2 connector.
  - `replication_factor` (**Required**)(Number). Replication factor for topics created in target cluster.
  - `topics` (**Required**)(String). The pattern for topic names to be replicated.
  - `source_cluster` [Block]. Settings for source cluster.
    - `alias` (String). Name of the cluster. Used also as a topic prefix.
    - `external_cluster` [Block]. Connection settings for external cluster.
      - `bootstrap_servers` (**Required**)(String). List of bootstrap servers to connect to cluster.
      - `sasl_mechanism` (String). Type of SASL authentification mechanism to use.
      - `sasl_password` (String). Password to use in SASL authentification mechanism
      - `sasl_password_wo` (String). Password to use in SASL authentification mechanism. This attribute is write-only and is not stored in state. Requires `sasl_password_wo_version` to trigger updates. Write-only arguments are only supported in Terraform v1.11 or higher.
      - `sasl_password_wo_version` (Number). A version number for the write-only SASL password. Increment this to trigger a password update.
      - `sasl_username` (String). Username to use in SASL authentification mechanism.
      - `security_protocol` (String). Security protocol to use.
    - `this_cluster` [Block]. Using this section in the cluster definition (source or target) means it's this cluster.
  - `target_cluster` [Block]. Settings for target cluster.
    - `alias` (String). Name of the cluster. Used also as a topic prefix.
    - `external_cluster` [Block]. Connection settings for external cluster.
      - `bootstrap_servers` (**Required**)(String). List of bootstrap servers to connect to cluster.
      - `sasl_mechanism` (String). Type of SASL authentification mechanism to use.
      - `sasl_password` (String). Password to use in SASL authentification mechanism
      - `sasl_password_wo` (String). Password to use in SASL authentification mechanism. This attribute is write-only and is not stored in state. Requires `sasl_password_wo_version` to trigger updates. Write-only arguments are only supported in Terraform v1.11 or higher.
      - `sasl_password_wo_version` (Number). A version number for the write-only SASL password. Increment this to trigger a password update.
      - `sasl_username` (String). Username to use in SASL authentification mechanism.
      - `security_protocol` (String). Security protocol to use.
    - `this_cluster` [Block]. Using this section in the cluster definition (source or target) means it's this cluster.
- `connector_config_s3_sink` [Block]. Settings for S3 Sink connector.
  - `file_compression_type` (**Required**)(String). Compression type for messages. Cannot be changed.
  - `file_max_records` (Number). Max records per file.
  - `topics` (**Required**)(String). The pattern for topic names to be copied to s3 bucket.
  - `s3_connection` [Block]. Settings for connection to s3-compatible storage.
    - `bucket_name` (**Required**)(String). Name of the bucket in s3-compatible storage.
    - `external_s3` [Block]. Connection params for external s3-compatible storage.
      - `access_key_id` (String). ID of aws-compatible static key.
      - `endpoint` (**Required**)(String). URL of s3-compatible storage.
      - `region` (String). Region of s3-compatible storage. [Available region list](https://docs.aws.amazon.com/AWSJavaSDK/latest/javadoc/com/amazonaws/regions/Regions.html).
      - `secret_access_key` (String). Secret key of aws-compatible static key.
- `placement` [Block]. Connector placement settings. Cannot be changed after creation.
  - `dedicated` (**Required**)(Bool). Run the connector on dedicated Kafka Connect workers instead of broker hosts.

## Import

The resource can be imported by using their `resource ID`. For getting it you can use Yandex Cloud [Web Console](https://console.yandex.cloud) or Yandex Cloud [CLI](https://yandex.cloud/docs/cli/quickstart).

```shell
# terraform import yandex_mdb_kafka_connector.<resource Name> <resource Id>
terraform import yandex_mdb_kafka_connector.my_conn ...
```
