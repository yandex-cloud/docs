---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-postgresql/cli-ref/v0/cluster/update/
alternate:
  - href: ru/cli/cli-ref/managed-postgresql/cli-ref/v0/cluster/update.md
    type: text/markdown
    title: Markdown version
---

# yc managed-postgresql v0 cluster update

Update the specified PostgreSQL cluster

#### Command Usage

Syntax:

`yc managed-postgresql v0 cluster update <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

PostgreSQL cluster id. ||
|| `--name` | `string`

PostgreSQL cluster name. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--new-name` | `string`

New name for the cluster ||
|| `--description` | `string`

Cluster description. ||
|| `--labels` | `key=value[,key=value...]`

A list of label KEY=VALUE pairs to add. For example, to add two labels named 'foo' and 'bar', both with the value 'baz', use '--labels foo=baz,bar=baz'. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the PostgreSQL cluster. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
|| `--network-id` | `string`

Network id. ||
|| `--network-name` | `string`

Network name. ||
|| `--connection-pooling-mode` | `string`

Connection pooler pooling mode ||
|| `--connection-pool-discard` | Indicates whether client parameters should be discarded before using a server from the pool ||
|| `--client-tls-mode` | `string`

TLS mode for client connections to Odyssey. When omitted, empty or set to CLIENT_TLS_MODE_UNSPECIFIED, the current mode is preserved. CLIENT_TLS_MODE_ALLOW requires TLS for connections to hosts with public access and allows connections with or without TLS to other hosts. CLIENT_TLS_MODE_REQUIRE requires TLS for all client connections. Values: 'client-tls-mode-allow', 'client-tls-mode-require' ||
|| `--postgresql-version` | `string`

Version of PostgreSQL used in the cluster ||
|| `--resource-preset` | `string`

ID of the preset for computational resources available to a host ||
|| `--disk-size` | `byteSize`

Volume of the storage available to a host in GB ||
|| `--disk-type` | `string`

Type of the storage environment for a host ||
|| `--backup-window-start` | `timeofday`

Start time for the daily backup in UTC timezone. Format: HH:MM:SS ||
|| `--backup-retain-period-days` | `int`

Retention policy of automated backups. ||
|| `--datalens-access` | Allow access for DataLens ||
|| `--websql-access` | Allow access for Web SQL ||
|| `--serverless-access` | Allow access for Serverless ||
|| `--datatransfer-access` | Allow access for DataTransfer ||
|| `--yandexquery-access` | Allow access for Yandex Query ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance-window. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance-window. ||
|| `--performance-diagnostics` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Performance diagnostics settings

Possible property names:

- `enabled`: Enable or disable performance diagnostics

- `sessions-sampling-interval`: pg_stat_activity sampling interval

- `statements-sampling-interval`: pg_stat_statements sampling interval

- `advanced-mode`: Use advanced performance diagnostics mode ||
|| `--disk-size-autoscaling` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Disk size autoscaling settings

Possible property names:

- `disk-size-limit`: Set disk size limit

- `planned-usage-threshold`: Planned usage threshold

- `emergency-usage-threshold`: Emergency usage threshold ||
|| `--balancer-enabled` | Enable the internal PostgreSQL load balancer. Use --balancer-enabled=false to disable it. When updating a cluster, change balancer settings separately. ||
|| `--balancer-port` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Configure one load balancer port. For example, --balancer-port type=all-replicas-lag,policy=leastconn,max-lag=15. Repeat for different port types. The service assigns port numbers.

Possible property names:

- `type`: Port type. Values: 'master', 'all-replicas', 'cascade-replicas', 'all-replicas-lag' (required)

- `policy`: Load balancing policy. Choose round-robin, localized-round-robin or leastconn. (required)

- `max-lag`: Maximum replication lag in seconds for replica ports. Set to 0 to disable the lag check. ||
|| `--connection-manager` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Connection Manager cluster integration settings

Possible property names:

- `enabled`: Enable Connection Manager cluster integration. Can only be enabled.

- `connections-folder-id`: ID of the folder where connections for the cluster are created

- `secrets-folder-id`: ID of the folder where connection secrets are created. ||
|| `--managed-repack` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Managed pg_repack cluster settings

Possible property names:

- `enabled`: Enable or disable managed pg_repack for the cluster ||
|#

#### Global Flags

#|
||Flag | Description ||
|| `--profile` | `string`

Set the custom profile. ||
|| `--region` | `string`

Set the region. ||
|| `--cloud-id` | `string`

Set the ID of the cloud to use. ||
|| `--folder-id` | `string`

Set the ID of the folder to use. ||
|| `--folder-name` | `string`

Set the name of the folder to use (will be resolved to id). ||
|| `--debug` | Debug logging. ||
|| `--debug-grpc` | Debug gRPC logging. Very verbose, used for debugging connection problems. ||
|| `--no-user-output` | Disable printing user intended output to stderr. ||
|| `--pager` | `string`

Set the custom pager. ||
|| `--no-pager` | Do not pipe help output through a pager. ||
|| `--format` | `string`

Set the output format: text (default), yaml, json, json-rest. ||
|| `--retry` | `int`

Enable gRPC retries. By default, retries are enabled with maximum 5 attempts.
Pass 0 to disable retries. Pass any negative value for infinite retries.
Even infinite retries are capped with 2 minutes timeout. ||
|| `--timeout` | `string`

Set the timeout. ||
|| `--token` | `string`

Set the OAuth token to use. ||
|| `--jq` | `string`

Query to select values from the response using jq syntax ||
|| `--endpoint` | `string`

Set the Cloud API endpoint (host:port). ||
|| `--impersonate-service-account-id` | `string`

Set the ID of the service account to impersonate. ||
|| `--no-browser` | Disable opening browser for authentication. ||
|| `--query` | `string`

Query to select values from the response using jq syntax ||
|| `--print-metadata` | Print operation metadata along with result. ||
|| `--syntax` | `string`

Choose syntax option. ||
|| `--cli-auto-prompt` | `string[="on"]`

Enable interactive auto-prompt mode. Values: on, partial, off. Bare --cli-auto-prompt is equivalent to --cli-auto-prompt=on. ||
|| `--no-cli-auto-prompt` | Disable interactive auto-prompt mode (overrides --cli-auto-prompt, env and profile). ||
|| `-h`, `--help` | Display help for the command. ||
|#