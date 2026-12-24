---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-postgresql/cli-ref/v0/cluster/create/
alternate:
  - href: en/cli/cli-ref/managed-postgresql/cli-ref/v0/cluster/create.md
    type: text/markdown
    title: Markdown version
---

# yc managed-postgresql v0 cluster create

Create PostgreSQL cluster

#### Command Usage

Syntax:

`yc managed-postgresql v0 cluster create <CLUSTER-NAME> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--name` | `string`

Cluster name. ||
|| `--description` | `string`

Cluster description. ||
|| `--environment` | `string`

Cluster environment. Values: production, prestable. ||
|| `--network-id` | `string`

Network id. ||
|| `--network-name` | `string`

Network name. ||
|| `--host` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Individual configurations for hosts that should be created for the PostgresSQL cluster.

Possible property names:

- `zone-id`: ID of the availability zone where the host resides.

- `subnet-id`: ID of the subnet that the host should be created in.

- `subnet-name`: Name of the subnet that the host should be created in.

- `assign-public-ip`: Whether the host should get a public IP address on creation.

- `replication-source`: Host name of the host to be used as the replication source (for cascading replication).

- `priority`: Priority of the host as a replica.

- `backup-priority`: Priority of the host as a backup source. ||
|| `--user` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Descriptions of database users to be created in the PostgresSQL cluster.

Possible property names:

- `name`: Name of the PostgresSQL user.

- `password`: Password of the PostgresSQL user.

- `generate-password`: Generate password using Connection Manager.

- `permission`: Permission for PostgresSQL user.

- `conn-limit`: Number of connections available to the user.

- `lock-timeout`: Lock timeout in milliseconds.

- `log-min-duration-statement`: Log minimal duration statement in milliseconds.

- `temp-file-limit`: Temporary file limit in bytes.

- `default-transaction-isolation`: Default transaction isolation. Values: 'transaction-isolation-read-uncommitted', 'transaction-isolation-read-committed', 'transaction-isolation-repeatable-read', 'transaction-isolation-serializable'

- `synchronous-commit`: Synchronous commit. Values: 'synchronous-commit-on', 'synchronous-commit-off', 'synchronous-commit-local', 'synchronous-commit-remote-write', 'synchronous-commit-remote-apply'

- `log-statement`: Log statement. Values: 'log-statement-none', 'log-statement-ddl', 'log-statement-mod', 'log-statement-all'

- `statement-timeout`: Statement timeout in milliseconds.

- `idle-in-transaction-session-timeout`: Idle in transaction session timeout in milliseconds.

- `idle-session-timeout`: Idle session timeout in milliseconds.

- `wal-sender-timeout`: WAL sender timeout in milliseconds.

- `pgaudit.log`: Enable audit events for user

- `connection-folder-id`: ID of the folder where connection for the user is created.

- `secret-folder-id`: ID of the folder where connection secret is created. ||
|| `--database` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Descriptions of databases to be created in the PostgresSQL cluster.

Possible property names:

- `name`: Name of the PostgresSQL database.

- `owner`: Name of the user to be assigned as the owner of the database.

- `lc-collate`: POSIX locale for string sorting order.

- `lc-ctype`: POSIX locale for character classification. ||
|| `--datalens-access` | Allow access for DataLens ||
|| `--websql-access` | Allow access for Web SQL ||
|| `--serverless-access` | Allow access for Serverless ||
|| `--datatransfer-access` | Allow access for DataTransfer ||
|| `--yandexquery-access` | Allow access for Yandex Query ||
|| `--postgresql-version` | `string`

Version of PostgreSQL used in the cluster. Values: 19, 18, 17, 16, 15, 14, 19-1c, 18-1c, 17-1c, 16-1c, 15-1c, 14-1c ||
|| `--resource-preset` | `string`

ID of the preset for computational resources available to a host (CPU, memory etc.). ||
|| `--disk-size` | `byteSize`

Volume of the storage available to a host in GB. ||
|| `--disk-type` | `string`

Type of the storage environment for the host. ||
|| `--backup-window-start` | `timeofday`

Start time for the daily backup in UTC timezone. Format: HH:MM:SS ||
|| `--backup-retain-period-days` | `int`

Retention policy of automated backups. ||
|| `--client-tls-mode` | `string`

TLS mode for client connections to Odyssey. When omitted, empty or set to CLIENT_TLS_MODE_UNSPECIFIED, the server defaults to CLIENT_TLS_MODE_REQUIRE. CLIENT_TLS_MODE_ALLOW requires TLS for connections to hosts with public access and allows connections with or without TLS to other hosts. CLIENT_TLS_MODE_REQUIRE requires TLS for all client connections. Values: 'client-tls-mode-allow', 'client-tls-mode-require' ||
|| `--labels` | `key=value[,key=value...]`

A list of label KEY=VALUE pairs to add. For example, to add two labels named 'foo' and 'bar', both with the value 'baz', use '--labels foo=baz,bar=baz'. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the PostgreSQL cluster. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
|| `--host-group-ids` | `[]string`

A list of host groups to place VMs of cluster on. ||
|| `--disk-encryption-key-id` | `string`

ID of the KMS key for cluster disk encryption. ||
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

- `connections-folder-id`: ID of the folder where connections for the cluster are created

- `secrets-folder-id`: ID of the folder where connection secrets are created. ||
|| `--managed-repack` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Managed pg_repack cluster settings

Possible property names:

- `enabled`: Enable or disable managed pg_repack for the cluster ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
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