[Документация Yandex Cloud](../../../../../../index.md) > [Интерфейс командной строки](../../../../../index.md) > [Справочник (англ.)](../../../../index.md) > [managed-redis](../../index.md) > [v0](../index.md) > [cluster](index.md) > update-config

# yc managed-redis v0 cluster update-config

Update the specified Redis cluster config

#### Command Usage

Syntax:

`yc managed-redis v0 cluster update-config <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

Redis cluster id. ||
|| `--name` | `string`

Redis cluster name. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--set` | `key1=value1[,key2=value2][,"key3=val3a,val3b"]`

Set Redis cluster parameters. Can be used multiple times. Acceptable keys:

- `maxmemory_policy`: Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](../../../../../../managed-valkey/concepts/instance-types.md).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `timeout`: Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed.

- `password`: Authentication password.

- `databases`: Number of database buckets on a single redis-server process.

- `slowlog_log_slower_than`: Threshold for logging slow requests to server in microseconds (log only slower than it).

- `slowlog_max_len`: Max slow requests number to log.

- `notify_keyspace_events`: String setting for pub\sub functionality.

- `client_output_buffer_limit_pubsub.hard_limit`: Total limit in bytes.

- `client_output_buffer_limit_pubsub.soft_limit`: Limit in bytes during certain time period.

- `client_output_buffer_limit_pubsub.soft_seconds`: Seconds for soft limit.

- `client_output_buffer_limit_normal.hard_limit`: Total limit in bytes.

- `client_output_buffer_limit_normal.soft_limit`: Limit in bytes during certain time period.

- `client_output_buffer_limit_normal.soft_seconds`: Seconds for soft limit.

- `maxmemory_percent`: Share of the host RAM used as the Valkey maxmemory limit, in percent.

- `lua_time_limit`: Maximum time in milliseconds for Lua scripts, 0 - disabled mechanism

- `repl_backlog_size_percent`: Replication backlog size as a percentage of the host RAM.

- `cluster_require_full_coverage`: Controls whether all hash slots must be covered by nodes.

- `cluster_allow_reads_when_down`: Allows read operations when cluster is down.

- `cluster_allow_pubsubshard_when_down`: Permits Pub/Sub shard operations when cluster is down.

- `lfu_decay_time`: The time, in minutes, that must elapse in order for the key counter to be divided by two (or decremented if it has a value less <= 10).

- `lfu_log_factor`: Determines how the frequency counter represents key hits.

- `turn_before_switchover`: Allows to turn before switchover in RDSync

- `allow_data_loss`: Allows some data to be lost in favor of faster switchover/restart

- `use_luajit`: Use JIT for lua scripts and functions

- `io_threads_allowed`: Allow valkey to use io-threads. When enabled, the number of threads is
derived from the host class; when disabled, a single thread is used.

- `zset_max_listpack_entries`: Controls max number of entries in zset before conversion from memory-efficient listpack to CPU-efficient hash table and skiplist.

- `aof_max_size_percent`: AOF maximum size as a percentage of the host disk size.

- `activedefrag`: Enable active (online) memory defragmentation

- `audit_log`: Enable/disable audit logs for Valkey

- `rebalance_enabled`: Enables automatic slot rebalancing when shards are added or deleted.

- `hash_max_listpack_entries`: Controls max number of entries in hash before conversion from memory-efficient listpack to CPU-efficient hash table.

- `hash_max_listpack_value`: Controls max value size in hash before conversion from memory-efficient listpack to CPU-efficient hash table.

- `list_max_listpack_size`: Controls max size of a listpack in list before creating a new listpack node.

- `set_max_listpack_entries`: Controls max number of entries in set before conversion from memory-efficient listpack to CPU-efficient hash table.

- `set_max_listpack_value`: Controls max value size in set before conversion from memory-efficient listpack to CPU-efficient hash table.

- `zset_max_listpack_value`: Controls max value size in zset before conversion from memory-efficient listpack to CPU-efficient hash table and skiplist.

- `prefer_forkless`: Prefer forkless RDB saves and full replication syncs when eligible (Valkey 9.2+).
Disabled by default. Enabling reserves four additional bytes per key. Changing this setting requires a restart. ||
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