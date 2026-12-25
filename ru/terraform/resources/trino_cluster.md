---
subcategory: Managed Service for Trino
alternate:
  - href: ru/terraform/resources/trino_cluster.md
    type: text/markdown
    title: Markdown version
---

# yandex_trino_cluster (Resource)

Managed Trino cluster.

## Example usage

```terraform
resource "yandex_trino_cluster" "trino" {
  name               = "trino-created-with-terraform"
  service_account_id = yandex_iam_service_account.trino.id
  subnet_ids         = [yandex_vpc_subnet.a.id, yandex_vpc_subnet.b.id, yandex_vpc_subnet.d.id]

  logging = {
    monium = {}
  }

  coordinator = {
    resource_preset_id = "c8-m32"
  }

  worker = {
    fixed_scale = {
      count = 4
    }
    resource_preset_id = "c4-m16"
  }


  additional_properties = {
    "sql.default-schema" = "default"
  }

  event_listeners = {
    data_catalog = {}
  }

  retry_policy = {
    additional_properties = {
      fault-tolerant-execution-max-task-split-count = 1024
    }
    policy = "TASK"
    exchange_manager = {
      additional_properties = {
        exchange.sink-buffer-pool-min-size = 16
      }
      service_s3 = {}
    }
  }

  # resource_groups = file("resource-groups.json")
  resource_groups = jsonencode(
    {
      "rootGroups" : [
        {
          "name" : "global",
          "softMemoryLimit" : "80%",
          "hardConcurrencyLimit" : 100,
          "maxQueued" : 1000,
          "schedulingPolicy" : "weighted",
          "subGroups" : [
            {
              "name" : "adhoc",
              "softMemoryLimit" : "10%",
              "hardConcurrencyLimit" : 50,
              "maxQueued" : 1,
              "schedulingWeight" : 10,
              "subGroups" : [
                {
                  "name" : "other",
                  "softMemoryLimit" : "10%",
                  "hardConcurrencyLimit" : 2,
                  "maxQueued" : 1,
                  "schedulingWeight" : 10,
                  "schedulingPolicy" : "weighted_fair",
                  "subGroups" : [
                    {
                      "name" : "$${USER}",
                      "softMemoryLimit" : "10%",
                      "hardConcurrencyLimit" : 1,
                      "maxQueued" : 100
                    }
                  ]
                }
              ]
            }
          ]
        },
        {
          "name" : "admin",
          "softMemoryLimit" : "100%",
          "hardConcurrencyLimit" : 50,
          "maxQueued" : 100,
          "schedulingPolicy" : "query_priority"
        }
      ],
      "selectors" : [
        {
          "user" : "bob",
          "userGroup" : "admin",
          "queryType" : "DATA_DEFINITION",
          "source" : "jdbc#(?<toolname>.*)",
          "clientTags" : [
            "hipri"
          ],
          "group" : "admin"
        },
        {
          "group" : "global.adhoc.other.$${USER}"
        }
      ],
      "cpuQuotaPeriod" : "1h"
    }
  )


  query_properties = {
    "query.max-memory-per-node"     = "7GB"
    "memory.heap-headroom-per-node" = "31%"
    "query.max-memory"              = "13GB"
    "query.max-total-memory"        = "21GB"
  }

  maintenance_window = {
    day  = "MON"
    hour = 15
    type = "ANYTIME"
  }
}
```
```terraform
//
// Create a new Trino cluster with worker autoscaling.
//
resource "yandex_trino_cluster" "trino_autoscaling" {
  name               = "trino-with-autoscaling"
  service_account_id = yandex_iam_service_account.trino.id
  subnet_ids         = [yandex_vpc_subnet.a.id]

  coordinator = {
    resource_preset_id = "c8-m32"
  }

  worker = {
    auto_scale = {
      min_count = 0
      max_count = 8

      scaling_config = {
        cpu_utilization_target          = 70
        query_memory_utilization_target = 80
        scale_down_stabilization_window = "10m"
        scale_to_zero_idle_timeout      = "30m"
        drain_timeout                   = "20m"
      }
    }
    resource_preset_id = "c4-m16"
  }
}
```

## Arguments & Attributes Reference

- `additional_properties` (Map Of String). Additional Trino configuration properties as key-value pairs.
- `coordinator` [Block]. Configuration of `coordinator` instances.
  - `resource_preset_id` (**Required**)(String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
- `created_at` (*Read-Only*) (String). The creation timestamp of the resource.
- `deletion_protection` (Bool). The `true` value means that resource is protected from accidental deletion.
- `description` (String). The resource description.
- `event_listeners` [Block]. Event listeners configuration.
  - `data_catalog` [Block]. Enables the Data Catalog event listener. Set to an empty object to enable it.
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
- `private_access` (Bool). Enables access to the cluster only via private endpoint.
- `query_properties` (Map Of String). Query properties configuration.
- `resource_groups_json` (String). Resource groups configuration as a Trino-like json. Note, that some fields are not supported in Managed Trino, refer to documentation for more details. We recommend using `jsonencode()` as it can help sidestep different issues with formatting, whitespace and other nuances inherent to JSON.
- `retry_policy` [Block]. Configuration for retry policy, specifying the spooling storage destination and other settings.
  - `additional_properties` (Map Of String). Additional properties.
  - `exchange_manager` [Block]. Configuration for exchange manager.
    - `additional_properties` (Map Of String). Additional properties.
    - `s3` [Block]. Use user Object Storage bucket as exchange manager.
      - `bucket` (**Required**)(String). Name of the Object Storage bucket used as exchange manager storage.
    - `service_s3` [Block]. Use S3 created on service side as exchange manager.
  - `policy` (**Required**)(String). Retry policy level
- `security_group_ids` (Set Of String). The list of security groups applied to resource or their components.
- `service_account_id` (**Required**)(String). [Service account](https://yandex.cloud/docs/iam/concepts/users/service-accounts) which linked to the resource. For more information, see [documentation](https://yandex.cloud/docs/managed-trino/concepts/impersonation).
- `subnet_ids` (**Required**)(Set Of String). The list of VPC subnets identifiers which resource is attached.
- `tls` [Block]. Configuration for TLS.
  - `trusted_certificates` (List Of String). Trusted CA-certificates. Each element should contain single self-signed CA-certificate or chain of CA-certificates where first certificate if leaf and last certificate is self-signed root.
- `version` (String). Trino version. Format: "Number".
- `worker` [Block]. Configuration of worker instances.
  - `auto_scale` [Block]. A scaling policy that dynamically adjusts the number of worker instances based on the cluster's workload.
    - `max_count` (**Required**)(Number). The maximum number of worker instances.
    - `min_count` (**Required**)(Number). The minimum number of worker instances.
    - `scaling_config` [Block]. Autoscaling settings. Settings that are not specified use the service defaults. Remove the block to reset all settings to the defaults.
      - `cpu_utilization_target` (Number). Target average CPU utilization of workers, in percent. Allowed values: from 10 to 100.
      - `drain_timeout` (String). How long a worker selected for removal is given to finish its tasks, for example `20m`. Allowed values: from 1 minute to 24 hours.
      - `query_memory_utilization_target` (Number). Target utilization of the worker query memory pool, in percent. Allowed values: from 30 to 100.
      - `scale_down_stabilization_window` (String). How long the load must stay low before the number of workers is reduced, for example `10m`. Allowed values: from 1 minute to 1 hour.
      - `scale_to_zero_idle_timeout` (String). How long the last worker stays after the last query, for example `30m`. Applies only when `min_count` is 0. The last worker never stops earlier than `scale_down_stabilization_window` allows. Allowed values: from 1 minute to 24 hours.
  - `fixed_scale` [Block]. A fixed scaling policy that specifies a fixed number of worker instances.
    - `count` (**Required**)(Number). Specifies the number of worker instances.
  - `resource_preset_id` (**Required**)(String). The identifier of the preset for computational resources available to an instance (CPU, memory etc.).
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).

## Import

The resource can be imported by using their `resource ID`. For getting it you can use Yandex Cloud [Web Console](https://console.yandex.cloud) or Yandex Cloud [CLI](https://yandex.cloud/docs/cli/quickstart).

```shell
# terraform import yandex_trino_cluster.<resource Name> <resource Id>
terraform import yandex_tirno_cluster.my_trino_cluster c9qk5**********h6a91
```
