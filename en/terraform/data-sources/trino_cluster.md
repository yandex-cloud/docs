---
subcategory: Managed Service for Trino
alternate:
  - href: en/terraform/data-sources/trino_cluster.md
    type: text/markdown
    title: Markdown version
---

# yandex_trino_cluster (DataSource)

Managed Trino cluster.

## Example usage

```terraform
//
// Get information about Trino cluster by name
//
data "yandex_tirno_cluster" "trino_cluster_by_name" {
  name = "trino-created-with-terraform"
}

//
// Get information about Trino cluster by id
//
data "yandex_trino_cluster" "tirno_cluster_by_id" {
  id = "<trino-cluster-id>"
}
```

## Arguments & Attributes Reference

- `additional_properties` (*Read-Only*) (Map Of String). Additional Trino configuration properties as key-value pairs.
- `coordinator` [Block]. Configuration of `coordinator` instances.
  - `resource_preset_id` (*Read-Only*) (String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
- `created_at` (*Read-Only*) (String). The creation timestamp of the resource.
- `deletion_protection` (*Read-Only*) (Bool). The `true` value means that resource is protected from accidental deletion.
- `description` (*Read-Only*) (String). The resource description.
- `event_listeners` [Block]. Event listeners configuration.
  - `data_catalog` [Block]. Data Catalog event listener configuration.
- `folder_id` (String). The folder identifier that resource belongs to. If it is not provided, the default provider `folder-id` is used.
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
- `private_access` (*Read-Only*) (Bool). Enables access to the cluster only via private endpoint.
- `query_properties` (*Read-Only*) (Map Of String). Query properties configuration.
- `resource_groups_json` (*Read-Only*) (String). Resource groups configuration as a json.
- `retry_policy` [Block]. Configuration for retry policy, specifying the spooling storage destination and other settings.
  - `additional_properties` (*Read-Only*) (Map Of String). Additional properties.
  - `exchange_manager` [Block]. Configuration for exchange manager.
    - `additional_properties` (*Read-Only*) (Map Of String). Additional properties.
    - `s3` [Block]. Use user Object Storage bucket as exchange manager.
      - `bucket` (*Read-Only*) (String). Name of the Object Storage bucket used as exchange manager storage.
    - `service_s3` [Block]. Use S3 created on service side as exchange manager.
  - `policy` (*Read-Only*) (String). Retry policy level
- `security_group_ids` (*Read-Only*) (Set Of String). The list of security groups applied to resource or their components.
- `service_account_id` (*Read-Only*) (String). [Service account](https://yandex.cloud/docs/iam/concepts/users/service-accounts) which linked to the resource. For more information, see [documentation](https://yandex.cloud/docs/managed-trino/concepts/impersonation).
- `subnet_ids` (*Read-Only*) (Set Of String). The list of VPC subnets identifiers which resource is attached.
- `tls` [Block]. Configuration for TLS.
  - `trusted_certificates` (*Read-Only*) (List Of String). Trusted CA-certificates. Each element should contain single self-signed CA-certificate or chain of CA-certificates where first certificate if leaf and last certificate is self-signed root.
- `version` (*Read-Only*) (String). Trino version. Format: "Number".
- `worker` [Block]. Configuration of worker instances.
  - `auto_scale` [Block]. A scaling policy that dynamically adjusts the number of worker instances based on the cluster's workload.
    - `max_count` (*Read-Only*) (Number). The maximum number of worker instances.
    - `min_count` (*Read-Only*) (Number). The minimum number of worker instances.
    - `scaling_config` [Block]. Autoscaling settings. Settings that are not specified use the service defaults.
      - `cpu_utilization_target` (*Read-Only*) (Number). Target average CPU utilization of workers, in percent.
      - `drain_timeout` (*Read-Only*) (String). How long a worker selected for removal is given to finish its tasks.
      - `query_memory_utilization_target` (*Read-Only*) (Number). Target utilization of the worker query memory pool, in percent.
      - `scale_down_stabilization_window` (*Read-Only*) (String). How long the load must stay low before the number of workers is reduced.
      - `scale_to_zero_idle_timeout` (*Read-Only*) (String). How long the last worker stays after the last query. Applies only when `min_count` is 0. The last worker never stops earlier than `scale_down_stabilization_window` allows.
  - `fixed_scale` [Block]. A fixed scaling policy that specifies a fixed number of worker instances.
    - `count` (*Read-Only*) (Number). Specifies the number of worker instances.
  - `resource_preset_id` (*Read-Only*) (String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
- `timeouts` [Block]. 
  - `read` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Read operations occur during any refresh or planning operation when refresh is enabled.


