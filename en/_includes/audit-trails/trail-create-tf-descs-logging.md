Specify only one destination: `storage_destination`, `logging_destination`, or `data_stream_destination`.

* `logging_destination`: Uploading logs to a {{ cloud-logging-full-name }} [group](../../logging/migration-to-monium.md).

    Replace the `storage_destination` section in the template:

    ```hcl
    logging_destination {
      log_group_id = "<log_group_ID>"
    }
    ```

    * `log_group_id`: [ID of the log group](../../logging/migration-to-monium.md) for the trail to save audit logs to.
* `storage_destination`: Uploading logs to a {{ objstorage-full-name }} [bucket](../../storage/concepts/bucket.md):

    * `log_group_id`: Name of the bucket for the trail to save audit logs to.
    * `object_prefix`: [Prefix](../../storage/concepts/object.md#folder) to assign to the objects with audit logs within the bucket. It is an optional parameter used in the [full name](../../audit-trails/concepts/format.md#log-file-name) of the audit log file.

        {% include [note-bucket-prefix](note-bucket-prefix.md) %}

    * `aggregation_period`: Event aggregation period when exporting to the {{ objstorage-full-name }} bucket. It specifies the interval between exports of accumulated events to the bucket. For example, when set to `10m`, the events will be exported approximately once every ten minutes. This is an optional setting. The valid values range from `1m` to `1h`, inclusive. The default value is `5m`.

* `data_stream_destination`: Uploading logs to a [data stream](../../data-streams/concepts/glossary.md#stream-concepts) in {{ yds-full-name }}:

    Replace the `storage_destination` section in the template:

    ```hcl
    data_stream_destination {
      database_id = "<database_ID>"
      stream_name = "<data_stream_name>"
      codec       = "RAW"
    }
    ```

    * `stream_name`: Name of the data stream for the trail to save audit logs to.
    * `database_id`: ID of the {{ ydb-full-name }} database used by {{ yds-name }}.
    * `codec`: Event compression method when writing to {{ yds-name }}. The possible values are `RAW` (no compression, default), `GZIP`, and `ZSTD`. Enable compression if you expect an event flow greater than 1 MB/s.
