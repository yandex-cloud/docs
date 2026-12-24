---
subcategory: Managed Service for PostgreSQL
alternate:
  - href: ru/terraform/resources/mdb_postgresql_cluster_v2.md
    type: text/markdown
    title: Markdown version
---

# yandex_mdb_postgresql_cluster_v2 (Resource)

Manages a PostgreSQL cluster within the Yandex Cloud. For more information, see [the official documentation](https://cloud.yandex.com/docs/managed-postgresql/). [How to connect to the DB](https://yandex.cloud/docs/managed-postgresql/quickstart#connect). To connect, use port 6432. The port number is not configurable.

## Example usage

```terraform
//
// Create a new MDB PostgreSQL Cluster (v2).
//
resource "yandex_mdb_postgresql_cluster_v2" "my_v2_cluster" {
  name        = "test"
  environment = "PRESTABLE"
  network_id  = yandex_vpc_network.foo.id

  config {
    version = 17
    resources {
      resource_preset_id = "s2.micro"
      disk_type_id       = "network-ssd"
      disk_size          = 16
    }
    postgresql_config = {
      max_connections                = 395
      enable_parallel_hash           = true
      autovacuum_vacuum_scale_factor = 0.34
      default_transaction_isolation  = "TRANSACTION_ISOLATION_READ_COMMITTED"
      shared_preload_libraries       = "SHARED_PRELOAD_LIBRARIES_AUTO_EXPLAIN,SHARED_PRELOAD_LIBRARIES_PG_HINT_PLAN"
    }
  }

  maintenance_window = {
    type = "WEEKLY"
    day  = "SAT"
    hour = 12
  }

  hosts = {
    "host1d" = {
      zone      = "ru-central1-d"
      subnet_id = yandex_vpc_subnet.foo.id
    }
  }
}

// Auxiliary resources
resource "yandex_vpc_network" "foo" {}

resource "yandex_vpc_subnet" "foo" {
  zone           = "ru-central1-d"
  network_id     = yandex_vpc_network.foo.id
  v4_cidr_blocks = ["10.5.0.0/24"]
}
```
```terraform
// Enable the load balancer and limit replication lag on the ALL_REPLICAS_LAG port.
resource "yandex_mdb_postgresql_cluster_v2" "balanced" {
  name        = "balanced-postgresql"
  environment = "PRODUCTION"
  network_id  = yandex_vpc_network.balancer.id

  config {
    version = 17
    resources {
      resource_preset_id = "s2.micro"
      disk_type_id       = "network-ssd"
      disk_size          = 16
    }

    balancer_config = {
      enabled = true
      port_config = [
        {
          port_type        = "ALL_REPLICAS_LAG"
          balancing_policy = "LOCALIZED_ROUND_ROBIN"
          max_lag          = 10
        }
      ]
    }
  }

  hosts = {
    "host1a" = {
      zone      = "ru-central1-a"
      subnet_id = yandex_vpc_subnet.balancer.id
    }
  }
}

resource "yandex_vpc_network" "balancer" {}

resource "yandex_vpc_subnet" "balancer" {
  zone           = "ru-central1-a"
  network_id     = yandex_vpc_network.balancer.id
  v4_cidr_blocks = ["10.10.0.0/24"]
}
```
```terraform
//
// Create a new MDB PostgreSQL Cluster (v2).
//
resource "yandex_mdb_postgresql_cluster_v2" "scheduled_v2_cluster" {
  name        = "test"
  environment = "PRESTABLE"
  network_id  = yandex_vpc_network.foo.id

  config {
    version = 17
    resources {
      resource_preset_id = "s2.micro"
      disk_type_id       = "network-ssd"
      disk_size          = 16
    }
    postgresql_config = {
      max_connections                = 395
      enable_parallel_hash           = true
      autovacuum_vacuum_scale_factor = 0.34
      default_transaction_isolation  = "TRANSACTION_ISOLATION_READ_COMMITTED"
      shared_preload_libraries       = "SHARED_PRELOAD_LIBRARIES_AUTO_EXPLAIN,SHARED_PRELOAD_LIBRARIES_PG_HINT_PLAN"
    }
  }

  maintenance_windows = {
    type = "WEEKLY"
    slot = [
      {
        day                            = "MON"
        start_time                     = "02:30:00"
        duration                       = "3h"
        allow_temporary_unavailability = true
      },
      {
        day                            = "THU"
        start_time                     = "01:30:00"
        duration                       = "2h"
        allow_temporary_unavailability = false
      },
    ]
  }

  hosts = {
    "host1d" = {
      zone      = "ru-central1-d"
      subnet_id = yandex_vpc_subnet.foo.id
    }
  }
}

// Auxiliary resources
resource "yandex_vpc_network" "foo" {}

resource "yandex_vpc_subnet" "foo" {
  zone           = "ru-central1-d"
  network_id     = yandex_vpc_network.foo.id
  v4_cidr_blocks = ["10.5.0.0/24"]
}
```

## Arguments & Attributes Reference

- `deletion_protection` (Bool). The `true` value means that resource is protected from accidental deletion.
- `description` (String). Description of the PostgreSQL cluster.
- `disk_encryption_key_id` (String). ID of the KMS key for cluster disk encryption.
- `environment` (**Required**)(String). Deployment environment of the PostgreSQL cluster.
- `folder_id` (String). The folder identifier that resource belongs to. If it is not provided, the default provider `folder-id` is used.
- `hosts` [Block]. A host configuration of the PostgreSQL cluster.
  - `assign_public_ip` (Bool). Whether the host should get a public IP address.
  - `backup_priority` (Number). Priority of the host as a backup source. Backup is made from the host with the highest priority. Must be between 0 and 100.
  - `fqdn` (*Read-Only*) (String). The fully qualified domain name of the host.
  - `priority` (Number). Host priority in HA group. Must be between 0 and 100.
  - `replication_source` (*Read-Only*) (String). FQDN of the host that is used as a replication source. Resolved from replication_source_name.
  - `replication_source_name` (String). Label (map key) of the host to use as replication source. Use this during cluster creation when FQDNs are not yet known.
  - `subnet_id` (String). ID of the subnet where the host is located.
  - `zone` (**Required**)(String). The availability zone where the host is located.
- `id` (*Read-Only*) (String). The resource identifier.
- `labels` (Map Of String). A set of key/value label pairs which assigned to resource.
- `maintenance_window` [Block]. Legacy maintenance policy. Conflicts with maintenance_windows. Weekly hour 1 means 00:00 UTC and hour 24 means 23:00 UTC; each legacy window lasts one hour and allows temporary unavailability.
  - `day` (String). Day of the week (in DDD format). Allowed values: "MON", "TUE", "WED", "THU", "FRI", "SAT","SUN"
  - `hour` (Number). Hour of the day in UTC (in HH format). Allowed value is between 1 and 24.
  - `type` (String). Type of maintenance window. Can be either ANYTIME or WEEKLY. A day and hour of window need to be specified with weekly window.
- `maintenance_windows` [Block]. Maintenance schedule. Conflicts with maintenance_window. Times are UTC. Omitting both attributes preserves the existing schedule; set ANYTIME explicitly to remove time restrictions.
  - `slot` [Block]. Unordered weekly slots. Must not overlap, including across the end of the week. At least one slot must permit temporary unavailability.
    - `allow_temporary_unavailability` (Bool). Whether temporary unavailability is allowed during this maintenance slot. Defaults to false. Must be true for at least one weekly slot.
    - `day` (**Required**)(String). UTC weekday: MON, TUE, WED, THU, FRI, SAT or SUN.
    - `duration` (**Required**)(String). Duration from 1h through 24h with minute precision, for example 3h or 90m.
    - `start_time` (**Required**)(String). UTC start time in HH:MM:00 format, with minute precision.
  - `type` (**Required**)(String). ANYTIME or WEEKLY. ANYTIME forbids slots; WEEKLY requires at least one.
- `name` (**Required**)(String). Name of the PostgreSQL cluster. Provided by the client when the cluster is created.
- `network_id` (**Required**)(String). The `VPC Network ID` of subnets which resource attached to.
- `restore` [Block]. The cluster will be created from the specified backup.
  - `backup_id` (**Required**)(String). Backup ID. The cluster will be created from the specified backup. [How to get a list of PostgreSQL backups](https://yandex.cloud/docs/managed-postgresql/operations/cluster-backups).
  - `time` (String). Timestamp of the moment to which the PostgreSQL cluster should be restored. (Format: `2006-01-02T15:04:05` - UTC). When not set, current time is used.
  - `time_inclusive` (Bool). Flag that indicates whether a database should be restored to the first backup point available just after the timestamp specified in the [time] field instead of just before. Possible values:
* `false` (default) — the restore point refers to the first backup moment before [time].
* `true` — the restore point refers to the first backup point after [time].
- `security_group_ids` (Set Of String). The list of security groups applied to resource or their components.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
- `config` [Block]. Configuration of the PostgreSQL cluster.
  - `access` [Block]. Access policy to the PostgreSQL cluster.
    - `data_lens` (Bool). Allow access for Yandex DataLens.
    - `data_transfer` (Bool). Allow access for DataTransfer
    - `serverless` (Bool). Allow access for connection to managed databases from functions
    - `web_sql` (Bool). Allow access for SQL queries in the management console
    - `yandex_query` (Bool). Allow access for YandexQuery
  - `backup_retain_period_days` (Number). The period in days during which backups are stored.
  - `backup_window_start` [Block]. Time to start the daily backup, in the UTC timezone.
    - `hours` (Number). The hour at which backup will be started (UTC).
    - `minutes` (Number). The minute at which backup will be started.
  - `balancer_config` [Block]. PostgreSQL load balancer settings. Apply changes to the balancer separately from other cluster settings.
    - `enabled` (Bool). Whether the load balancer is enabled.
    - `port_config` [Block]. Subset of ports managed by Terraform. Removing a port from this list leaves its settings unchanged on the server. To disable the replication lag check, set `max_lag = 0` and apply the change before removing the port.
      - `balancing_policy` (**Required**)(String). Balancing policy. Supported values are `ROUND_ROBIN`, `LEASTCONN` and `LOCALIZED_ROUND_ROBIN`.
      - `max_lag` (Number). Maximum replication lag in seconds for replica ports. Zero disables the lag check.
      - `port` (*Read-Only*) (Number). Port number assigned by the service.
      - `port_type` (**Required**)(String). Type of connections routed to this port. Supported values are `MASTER`, `ALL_REPLICAS`, `CASCADE_REPLICAS` and `ALL_REPLICAS_LAG`. Each port type can be specified only once.
  - `client_tls_mode` (String). TLS mode for client connections. Accepted configuration values are CLIENT_TLS_MODE_ALLOW and CLIENT_TLS_MODE_REQUIRE. CLIENT_TLS_MODE_REQUIRE requires TLS for all connections. CLIENT_TLS_MODE_ALLOW permits connections without TLS only to hosts without public access. The API value is preserved in state. CLIENT_TLS_MODE_UNSPECIFIED means that no mode is explicitly set and the existing cluster follows the CLIENT_TLS_MODE_ALLOW rules. If omitted on creation, the API selects CLIENT_TLS_MODE_REQUIRE. Removing this setting preserves the recorded mode.
  - `connection_manager` [Block]. Connection Manager integration settings. If the block is omitted, the API enables the integration by default for newly created clusters. Disabling the integration is not supported: `enabled = false` is rejected.
    - `connections_folder_id` (String). ID of the folder where connections for the cluster are created. Defaults to the cluster's folder if not specified.
    - `enabled` (Bool). Indicates whether Connection Manager integration is enabled. Set to `true` to enable the integration. If omitted, the API enables the integration by default for newly created clusters. Disabling the integration is not supported: `enabled = false` is rejected.
    - `secrets_folder_id` (String). ID of the folder where connection secrets are created. Defaults to the cluster's folder if not specified.
  - `disk_size_autoscaling` [Block]. Cluster disk size autoscaling settings.
    - `disk_size_limit` (**Required**)(Number). The overall maximum for disk size (GB) that limits all autoscaling iterations. See the [documentation](https://yandex.cloud/en/docs/managed-postgresql/concepts/storage#auto-rescale) for details.
    - `emergency_usage_threshold` (Number). Threshold of storage usage (in percent) that triggers immediate automatic scaling of the storage. Zero value means disabled threshold.
    - `planned_usage_threshold` (Number). Threshold of storage usage (in percent) that triggers automatic scaling of the storage during the maintenance window. Zero value means disabled threshold.
  - `managed_repack` [Block]. Managed pg_repack settings.
    - `enabled` (Bool). Enable managed pg_repack for the cluster
  - `performance_diagnostics` [Block]. Cluster performance diagnostics settings. The structure is documented below.
    - `advanced_mode` (Bool). Switch performance diagnostics from standard to advanced mode
    - `enabled` (Bool). Enable performance diagnostics
    - `sessions_sampling_interval` (**Required**)(Number). Interval (in seconds) for pg_stat_activity sampling. Acceptable values are 1 to 86400, inclusive.
    - `statements_sampling_interval` (**Required**)(Number). Interval (in seconds) for pg_stat_statements sampling. Acceptable values are 1 to 86400, inclusive.
  - `pooler_config` [Block]. Configuration of the connection pooler.
    - `pool_discard` (Bool). Setting pool_discard parameter in Odyssey.
    - `pooling_mode` (String). Mode that the connection pooler is working in. See descriptions of all modes in the [documentation for Odyssey](https://github.com/yandex/odyssey/blob/master/documentation/configuration.md#pool-string.)
  - `postgresql_config` (Map Of String). PostgreSQL cluster configuration. For detailed information specific to your PostgreSQL version, please refer to the [API proto specifications](https://github.com/yandex-cloud/cloudapi/tree/master/yandex/cloud/mdb/postgresql/v1/config).
  - `version` (**Required**)(String). Version of the PostgreSQL cluster.
  - `resources` [Block]. Resources allocated to hosts of the PostgreSQL cluster.
    - `disk_size` (**Required**)(Number). Size of the disk in bytes.
    - `disk_type_id` (**Required**)(String). ID of the disk type that determines the disk performance characteristics.
    - `resource_preset_id` (**Required**)(String). ID of the resource preset that determines the number of CPU cores and memory size for the host.

## Import

The resource can be imported by using their `resource ID`. For getting it you can use Yandex Cloud [Web Console](https://console.yandex.cloud) or Yandex Cloud [CLI](https://yandex.cloud/docs/cli/quickstart).

```shell
# terraform import yandex_mdb_postgresql_cluster_v2.<resource Name> <resource Id>
terraform import yandex_mdb_postgresql_cluster_v2.my_v2_cluster ...
```
