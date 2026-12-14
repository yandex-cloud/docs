---
subcategory: Managed Service for Hive Metastore™
alternate:
  - href: ru/terraform/resources/metastore_cluster.md
    type: text/markdown
    title: Markdown version
---

# yandex_metastore_cluster (Resource)

Managed Metastore cluster.

## Example usage

```terraform
//
// Create a new Metastore Cluster.
//
resource "yandex_metastore_cluster" "my_metastore_cluster" {
  name               = "metastore-created-with-terraform"
  subnet_ids         = [yandex_vpc_subnet.a.id]
  security_group_ids = [yandex_vpc_security_group.metastore-sg.id]
  service_account_id = yandex_iam_service_account.for-metastore.id

  cluster_config = {
    resource_preset_id = "c2-m8"
    warehouse_config = {
      s3 = {
        bucket = "my-metastore-warehouse"
        path   = "data/warehouse"
      }
    }
  }

  version = "4.2"

  maintenance_window = {
    type = "WEEKLY"
    day  = "MON"
    hour = 12
  }

  description = "My awesome Metastore"

  logging = {
    monium    = {}
    min_level = "INFO"
  }
}
```

## Arguments & Attributes Reference

- `cluster_config` [Block]. Hive Metastore cluster configuration.
  - `resource_preset_id` (**Required**)(String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
  - `warehouse_config` [Block]. Warehouse configuration for Hive Metastore. Required for HMS version 4.2+.
    - `s3` [Block]. S3-compatible storage configuration for warehouse.
      - `bucket` (**Required**)(String). Name of the S3 bucket used as warehouse storage.
      - `path` (String). Path prefix within the bucket for warehouse data.
- `created_at` (*Read-Only*) (String). The creation timestamp of the resource.
- `deletion_protection` (Bool). The `true` value means that resource is protected from accidental deletion. By default is set to `false`.
- `description` (String). The resource description.
- `endpoint_ip` (*Read-Only*) (String). IP address of Metastore server balancer endpoint.
- `folder_id` (String). The folder identifier that resource belongs to. If it is not provided, the default provider `folder-id` is used.
- `id` (*Read-Only*) (String). The resource identifier.
- `labels` (Map Of String). A set of key/value label pairs which assigned to resource.
- `logging` [Block]. Monium logging configuration. Omit this attribute to disable log delivery.
  - `min_level` (String). Minimum level of messages that will be sent to Monium. Can be either `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` or `FATAL`. If not set then server default is applied (currently `INFO`).
  - `monium` [Block]. Enables delivery of cluster logs to the default Monium cluster.
- `maintenance_window` [Block]. Configuration of window for maintenance operations.
  - `day` (String). Day of week for maintenance window. One of `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN`.
  - `hour` (Number). Hour of day in UTC time zone (1-24) for maintenance window.
  - `type` (String). Type of maintenance window. Can be either `ANYTIME` or `WEEKLY`. If `WEEKLY`, day and hour must be specified.
- `maintenance_windows` [Block]. Maintenance schedule. Conflicts with maintenance_window. Times are UTC. Omitting both attributes preserves the existing schedule; set ANYTIME explicitly to remove time restrictions.
  - `slot` [Block]. Unordered weekly slots. Must not overlap, including across the end of the week. At least one slot must permit temporary unavailability.
    - `allow_temporary_unavailability` (Bool). Whether temporary unavailability is allowed during this maintenance slot. Defaults to false. Must be true for at least one weekly slot.
    - `day` (**Required**)(String). UTC weekday: MON, TUE, WED, THU, FRI, SAT or SUN.
    - `duration` (**Required**)(String). Duration from 1h through 24h with minute precision, for example 3h or 90m.
    - `start_time` (**Required**)(String). UTC start time in HH:MM:00 format, with minute precision.
  - `type` (**Required**)(String). ANYTIME or WEEKLY. ANYTIME forbids slots; WEEKLY requires at least one.
- `name` (**Required**)(String). The resource name.
- `network_id` (*Read-Only*) (String). VPC network identifier which resource is attached.
- `security_group_ids` (Set Of String). The list of security groups applied to resource or their components.
- `service_account_id` (**Required**)(String). [Service account](https://yandex.cloud/docs/iam/concepts/users/service-accounts) with role `managed-metastore.integrationProvider`. For more information, see [documentation](https://yandex.cloud/docs/metadata-hub/concepts/metastore-impersonation).
- `status` (*Read-Only*) (String). Status of the cluster. Can be either `CREATING`, `STARTING`, `RUNNING`, `UPDATING`, `STOPPING`, `STOPPED`, `ERROR` or `STATUS_UNKNOWN`.
- `subnet_ids` (**Required**)(Set Of String). The list of VPC subnets identifiers which resource is attached.
- `version` (String). Metastore server version.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).

## Import

The resource can be imported by using their `resource ID`. For getting it you can use Yandex Cloud [Web Console](https://console.yandex.cloud) or Yandex Cloud [CLI](https://yandex.cloud/docs/cli/quickstart).

```shell
# terraform import yandex_metastore_cluster.<resource Name> <resource Id>
terraform import yandex_metastore_cluster.my_metastore_cluster <cluster-id>
```
