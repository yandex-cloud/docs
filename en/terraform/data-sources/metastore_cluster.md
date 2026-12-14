---
subcategory: Managed Service for Hive Metastore™
alternate:
  - href: en/terraform/data-sources/metastore_cluster.md
    type: text/markdown
    title: Markdown version
---

# yandex_metastore_cluster (DataSource)

Managed Metastore cluster.

## Example usage

```terraform
//
// Get information about Metastore Cluster by name
//
data "yandex_metastore_cluster" "metastore_cluster_by_name" {
  name = "metastore-created-with-terraform"
}

//
// Get information about Metastore Cluster by id
//
data "yandex_metastore_cluster" "metastore_cluster_by_id" {
  id = "<metastore-cluster-id>"
}
```

## Arguments & Attributes Reference

- `cluster_config` [Block]. Hive Metastore cluster configuration.
  - `resource_preset_id` (*Read-Only*) (String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
  - `warehouse_config` [Block]. Warehouse configuration for Hive Metastore.
    - `s3` [Block]. S3-compatible storage configuration for warehouse.
      - `bucket` (*Read-Only*) (String). Name of the S3 bucket used as warehouse storage.
      - `path` (*Read-Only*) (String). Path prefix within the bucket for warehouse data.
- `created_at` (*Read-Only*) (String). The creation timestamp of the resource.
- `deletion_protection` (*Read-Only*) (Bool). The `true` value means that resource is protected from accidental deletion. By default is set to `false`.
- `description` (*Read-Only*) (String). The resource description.
- `endpoint_ip` (*Read-Only*) (String). IP address of Metastore server balancer endpoint.
- `folder_id` (*Read-Only*) (String). The folder identifier that resource belongs to. If it is not provided, the default provider `folder-id` is used.
- `id` (String). The resource identifier.
- `labels` (*Read-Only*) (Map Of String). A set of key/value label pairs which assigned to resource.
- `logging` [Block]. Monium configuration.
  - `min_level` (*Read-Only*) (String). Minimum level of messages that will be sent to Monium. Can be either `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` or `FATAL`. If not set then server default is applied (currently `INFO`).
  - `monium` [Block]. Enables delivery of cluster logs to the default Monium cluster.
- `maintenance_window` [Block]. Configuration of window for maintenance operations.
  - `day` (*Read-Only*) (String). Day of week for maintenance window. One of `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT`, `SUN`.
  - `hour` (*Read-Only*) (Number). Hour of day in UTC time zone (1-24) for maintenance window.
  - `type` (*Read-Only*) (String). Type of maintenance window. Can be either `ANYTIME` or `WEEKLY`. If `WEEKLY`, day and hour must be specified.
- `maintenance_windows` [Block]. Maintenance schedule in UTC.
  - `slot` [Block]. Weekly maintenance slots.
    - `allow_temporary_unavailability` (*Read-Only*) (Bool). Whether temporary unavailability is allowed during this maintenance slot.
    - `day` (*Read-Only*) (String). UTC weekday.
    - `duration` (*Read-Only*) (String). Slot duration.
    - `start_time` (*Read-Only*) (String). UTC start time in HH:MM:00 format.
  - `type` (*Read-Only*) (String). ANYTIME or WEEKLY.
- `name` (String). The resource name.
- `network_id` (*Read-Only*) (String). VPC network identifier which resource is attached.
- `security_group_ids` (*Read-Only*) (Set Of String). The list of security groups applied to resource or their components.
- `service_account_id` (*Read-Only*) (String). [Service account](https://yandex.cloud/docs/iam/concepts/users/service-accounts) with role `managed-metastore.integrationProvider`. For more information, see [documentation](https://yandex.cloud/docs/metadata-hub/concepts/metastore-impersonation).
- `status` (*Read-Only*) (String). Status of the cluster. Can be either `CREATING`, `STARTING`, `RUNNING`, `UPDATING`, `STOPPING`, `STOPPED`, `ERROR` or `STATUS_UNKNOWN`.
- `subnet_ids` (*Read-Only*) (Set Of String). The list of VPC subnets identifiers which resource is attached.
- `version` (String). Metastore server version.
- `timeouts` [Block]. 
  - `read` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Read operations occur during any refresh or planning operation when refresh is enabled.


