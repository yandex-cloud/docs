---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-clickhouse/cli-ref/v0/cluster/create/
alternate:
  - href: en/cli/cli-ref/managed-clickhouse/cli-ref/v0/cluster/create.md
    type: text/markdown
    title: Markdown version
---

# yc managed-clickhouse v0 cluster create

Create a ClickHouse cluster.

#### Command Usage

Syntax:

`yc managed-clickhouse v0 cluster create <CLUSTER-NAME> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--name` | `string`

Name of the ClickHouse cluster. ||
|| `--description` | `string`

Description of the cluster. ||
|| `--environment` | `string`

Environment to deploy the cluster in. Supported values: 'production', 'prestable'. ||
|| `--network-id` | `string`

Network id. ||
|| `--network-name` | `string`

Network name. ||
|| `--shard` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Configurations of the shards that should be created in the cluster.

Possible property names:

- `name`: Shard name.

- `disk-size-limit`: Disk size limit of the shard in the cluster (GB).

- `planned-usage-threshold`: Planned usage threshold of the shard in the cluster.

- `emergency-usage-threshold`: Emergency usage threshold of the shard in the cluster.

- `weight`: Weight of the shard in the cluster; an integer. ||
|| `--host` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Individual configurations for hosts that should be created with the ClickHouse cluster.

Possible property names:

- `zone-id`: ID of the availability zone where the new host should reside.

- `subnet-id`: ID of the subnet that the host should be created in.

- `subnet-name`: Name of the subnet that the host should be created in.

- `assign-public-ip`: Assign a public IP address to the host being added.

- `shard-name`: Host shard name.

- `type`: Type of the host to be created. Supported values: 'clickhouse', 'zookeeper', 'keeper'. ||
|| `--user` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Descriptions of database users to be created with the ClickHouse cluster.

Possible property names:

- `name`: Name of the ClickHouse user.

- `password`: Password of the ClickHouse user.

- `generate-password`: Generate password using Connection Manager.

- `connection-folder-id`: ID of the folder where connection for the user is created.

- `secret-folder-id`: ID of the folder where connection secret is created. ||
|| `--database` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Descriptions of databases to be created with the ClickHouse cluster.

Possible property names:

- `name`: Name of the ClickHouse database.

- `engine`: Engine of the ClickHouse database. Supported values: 'atomic', 'replicated'. ||
|| `--clickhouse-resource-preset` | `string`

Resource preset for computational resources available to a ClickHouse host (CPU, RAM etc.). ||
|| `--clickhouse-disk-type` | `string`

Storage type for a ClickHouse host. ||
|| `--clickhouse-disk-size` | `byteSize`

Storage volume available to a ClickHouse host in GB ||
|| `--zookeeper-resource-preset` | `string`

Resource preset for computational resources available to a ZooKeeper host (CPU, RAM etc.). ||
|| `--zookeeper-disk-type` | `string`

Storage type for the host. ||
|| `--zookeeper-disk-size` | `byteSize`

Storage volume available to a ZooKeeper host in GB ||
|| `--datalens-access` | Allow access for DataLens ||
|| `--websql-access` | Allow access for Web SQL ||
|| `--metrika-access` | Allow access for Yandex Metrika ||
|| `--serverless-access` | Allow access for Serverless ||
|| `--datatransfer-access` | Allow access for DataTransfer ||
|| `--yandexquery-access` | Allow access for Yandex Query ||
|| `--version` | `string`

Version of the ClickHouse server software. ||
|| `--backup-window-start` | `timeofday`

Start time for the daily backup in UTC timezone. Format: HH:MM:SS ||
|| `--cloud-storage-move-factor` | `float`

When to move data to Yandex Object Storage. ||
|| `--cloud-storage-data-cache` | Whether to use cache for data on Yandex Object Storage. ||
|| `--cloud-storage-data-cache-max-size` | `byteSize`

Limit for cache for data on Yandex Object Storage. ||
|| `--cloud-storage-bucket-max-size` | `byteSize`

Maximum size of the Object Storage bucket used for hybrid storage. Must be greater than zero and cannot be decreased once set. ||
|| `--cloud-storage-prefer-not-to-merge` | Disable merge of data parts stored in Yandex Object Storage. ||
|| `--enable-sql-database-management` | Whether database management through SQL commands is enabled. ||
|| `--enable-sql-user-management` | Whether user management through SQL commands is enabled. ||
|| `--embedded-keeper` | Whether cluster should use embedded Keeper instead of Zookeeper. ||
|| `--backup-retain-period-days` | `int`

Auto backups retain period in days. ||
|| `--performance-diagnostics-enabled` | Whether to use Performance Diagnostics service in cluster. ||
|| `--performance-diagnostics-processes-refresh-interval` | `duration`

Time interval to collect data from system.processes table. ||
|| `--default-user-settings` | `key1=value1[,key2=value2][,"key3=val3a,val3b"]`

Settings that are applied to all users of the ClickHouse cluster by default. Acceptable keys:

- `readonly`: Restricts permissions for non-DDL queries. To restrict permissions for DDL queries, use **allow_ddl** instead.
* **0** - no restrictions.
* **1** - only read data queries are allowed.
* **2** - read data and change settings queries are allowed.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/permissions-for-queries#readonly).

- `allow_ddl`: Allows or denies DDL queries (e.g., **CREATE**, **ALTER**, **RENAME**, etc).

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/permissions-for-queries#allow_ddl).

- `allow_introspection_functions`: Enables or disables introspection functions for query profiling.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#allow_introspection_functions).

- `allow_reorder_prewhere_conditions`: When moving conditions from WHERE to PREWHERE, allow reordering them to optimize filtering

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/reference/settings/session-settings/allow#allow_reorder_prewhere_conditions).

- `async_socket_for_remote`: Enables asynchronous read from socket while executing remote query.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/reference/settings/session-settings/async#async_socket_for_remote).

- `async_query_sending_for_remote`: Enables asynchronous connection creation and query sending while executing remote query.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/reference/settings/session-settings/async#async_query_sending_for_remote).

- `connect_timeout`: Connection timeout in milliseconds.

  Default value: **10000** (10 seconds).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#connect_timeout).

- `connect_timeout_with_failover`: The timeout in milliseconds for connecting to a remote server for a Distributed table engine.

  Applies only if the cluster uses sharding and replication. If unsuccessful, several attempts are made to connect to various replicas.

  Default value: **1000** (1 second).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#connect_timeout_with_failover_ms).

- `connect_timeout_with_failover_secure`: The timeout in milliseconds for connecting to a remote server for a Distributed table engine, for secure connections.

  Applies only if the cluster uses sharding and replication. If unsuccessful, several attempts are made to connect to various replicas.

  Default value: **1000** (1 second).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#connect_timeout_with_failover_secure_ms).

- `connections_with_failover_max_tries`: The maximum number of connection attempts with each replica for the Distributed table engine.

  Default value: **3**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#connections_with_failover_max_tries).

- `receive_timeout`: Receive timeout in milliseconds.

  Default value: **300000** (5 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#receive_timeout).

- `send_timeout`: Send timeout in milliseconds.

  Default value: **300000** (5 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#send_timeout).

- `idle_connection_timeout`: Timeout to close idle TCP connections after specified time has elapsed, in milliseconds.

  Default value: **3600000** (1 hour).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#idle_connection_timeout).

- `timeout_before_checking_execution_speed`: Checks that the speed is not too low after the specified time has elapsed, in milliseconds. It is checked that execution speed
is not less that specified in **min_execution_speed** parameter.

  Default value: **60000** (1 minute).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#timeout_before_checking_execution_speed).

- `insert_quorum`: Enables or disables the quorum writes. If the value is less than **2**, then the quorum writes is disabled, otherwise it is enabled.

  When used, write quorum guarantees that ClickHouse has written data to the quorum of **insert_quorum** replicas with no errors
until the **insert_quorum_timeout** expires. All replicas in the quorum are in the consistent state, meaning that they contain
linearized data from the previous **INSERT** queries. Employ write quorum, if you need the guarantees that the written data
would not be lost in case of one or more replicas failure.

  You can use **select_sequential_consistency** setting to read the data written with write quorum.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#insert_quorum).

- `insert_quorum_timeout`: Quorum write timeout in milliseconds.

  If the write quorum is enabled in the cluster, this timeout expires and some data is not written to the **insert_quorum** replicas,
then ClickHouse will abort the execution of **INSERT** query and return an error. In this case, the client must send the query again
to write the data block into the same or another replica.

  Default value: **600000** (10 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#insert_quorum_timeout).

- `insert_quorum_parallel`: Enables or disables parallelism for quorum **INSERT** queries.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#insert_quorum_parallel).

- `select_sequential_consistency`: Determines the behavior of **SELECT** queries from replicated tables. If enabled, ClickHouse will terminate a query with error message in case
the replica does not have a chunk written with the quorum and will not read the parts that have not yet been written with the quorum.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#select_sequential_consistency).

- `replication_alter_partitions_sync`: Wait mode for asynchronous actions in **ALTER** queries on replicated tables.
* **0** - do not wait for replicas.
* **1** - only wait for own execution.
* **2** - wait for all replicas.

  Default value: **1**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#alter_sync).

- `lightweight_deletes_sync`: Wait mode for lightweight **DELETE** queries on replicated tables.
* **0** - do not wait for replicas.
* **1** - only wait for own execution.
* **2** - wait for all replicas.

  Default value: **2**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#lightweight_deletes_sync).

- `max_replica_delay_for_distributed_queries`: Max replica delay in milliseconds. If a replica lags more than the set value, this replica is not used and becomes a stale one.

  Default value: **300000** (5 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_replica_delay_for_distributed_queries).

- `fallback_to_stale_replicas_for_distributed_queries`: Enables or disables query forcing to a stale replica in case the actual data is unavailable.
If enabled, ClickHouse will choose the most up-to-date replica and force the query to use the data in this replica.
This setting can be used when doing **SELECT** query from a distributed table that points to replicated tables.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#fallback_to_stale_replicas_for_distributed_queries).

- `distributed_product_mode`: Determines the behavior of distributed subqueries.

  Default value: **DISTRIBUTED_PRODUCT_MODE_DENY**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#distributed_product_mode).

- `distributed_aggregation_memory_efficient`: Enables of disables memory saving mode when doing distributed aggregation.

  When ClickHouse works with a distributed query, external aggregation is done on remote servers.
Enable this setting to achieve a smaller memory footprint on the server that sourced such a distributed query.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#distributed_aggregation_memory_efficient).

- `distributed_ddl_task_timeout`: Timeout for DDL queries, in milliseconds.

  Default value: **180000** (3 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#distributed_ddl_task_timeout).

- `distributed_ddl_output_mode`: Determines the format of distributed DDL query result.

  Default value: **DISTRIBUTED_DDL_OUTPUT_MODE_THROW_ONLY_ACTIVE** for versions 26.3 and higher, **DISTRIBUTED_DDL_OUTPUT_MODE_THROW** for versions 26.2 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#distributed_ddl_output_mode).

- `skip_unavailable_shards`: Enables or disables silent skipping of unavailable shards.

  A shard is considered unavailable if all its replicas are also unavailable.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#skip_unavailable_shards).

- `use_hedged_requests`: Enables or disables hedged requests logic for remote queries.

  It allows to establish many connections with different replicas for query. New connection is enabled in case existent connection(s) with replica(s)
were not established within **hedged_connection_timeout** or no data was received within **receive_data_timeout**. Query uses the first connection
which send non empty progress packet, other connections are cancelled.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#use_hedged_requests).

- `hedged_connection_timeout_ms`: Connection timeout for establishing connection with replica for Hedged requests.

  Default value: **50**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#hedged_connection_timeout_ms).

- `load_balancing`: Algorithm of replicas selection that is used for distributed query processing.

  Default value: **LOAD_BALANCING_HOSTNAME_LONGEST_COMMON_PREFIX** for versions 26.6 and higher, **LOAD_BALANCING_RANDOM** for versions 26.5 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#load_balancing).

- `prefer_localhost_replica`: Enable or disable preferable using the localhost replica when processing distributed queries.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#prefer_localhost_replica).

- `compile_expressions`: Enable or disable expression compilation to native code.

  If you execute a lot of queries that contain identical expressions, then enable this setting.
As a result, such queries may be executed faster due to use of compiled expressions.

  Use this setting in combination with **min_count_to_compile_expression** setting.

  Default value: **true** for versions 25.5 and higher, **false** for versions 25.4 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#compile_expressions).

- `min_count_to_compile_expression`: How many identical expressions ClickHouse has to encounter before they are compiled.

  For the **0** value compilation is synchronous: a query waits for expression compilation process to complete prior to continuing execution.
It is recommended to set this value only for testing purposes.

  For all other values, compilation is asynchronous: the compilation process executes in a separate thread.
When a compiled expression is ready, it will be used by ClickHouse for eligible queries, including the ones that are currently running.

  Default value: **3**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_count_to_compile_expression).

- `max_block_size`: Sets the recommended maximum number of rows to include in a single block when loading data from tables.

  Blocks the size of **max_block_size** are not always loaded from the table: if ClickHouse determines that less data needs to be retrieved,
a smaller block is processed.

  The block size should not be too small to avoid noticeable costs when processing each block. It should also not be too large to ensure that
queries with a **LIMIT** clause execute quickly after processing the first block. When setting **max_block_size**, the goal should be to avoid
consuming too much memory when extracting a large number of columns in multiple threads and to preserve at least some cache locality.

  Default value: **65409**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_block_size).

- `min_insert_block_size_rows`: Limits the minimum number of rows in a block to be inserted in a table by **INSERT** query. Blocks that are smaller than the specified value,
will be squashed together into the bigger blocks. If set to **0**, block squashing is disabled.

  Default value: **1048449**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_insert_block_size_rows).

- `min_insert_block_size_bytes`: Limits the minimum number of bytes in a block to be inserted in a table by **INSERT** query. Blocks that are smaller than the specified value,
will be squashed together into the bigger blocks. If set to **0**, block squashing is disabled.

  Default value: **268402944**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_insert_block_size_bytes).

- `max_insert_block_size`: The size of blocks (in a count of rows) to form for insertion into a table.

  This setting only applies in cases when the server forms the blocks. For example, for an **INSERT** via the HTTP interface, the server parses
the data format and forms blocks of the specified size. But when using clickhouse-client, the client parses the data itself, and
the **max_insert_block_size** setting on the server does not affect the size of the inserted blocks. The setting also does not have a purpose
when using **INSERT SELECT**, since data is inserted using the same blocks that are formed after **SELECT**.

  Default value: **1048449**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_insert_block_size).

- `max_partitions_per_insert_block`: When inserting data, ClickHouse calculates the number of partitions in the inserted block.
If the number of partitions is more than **max_partitions_per_insert_block**, ClickHouse throws an exception.

  Default value: **100**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/query-complexity#settings-max_partitions_per_insert_block).

- `min_bytes_to_use_direct_io`: Limits the minimum number of bytes to enable unbuffered direct reads from disk (Direct I/O). If set to **0**, Direct I/O is disabled.

  By default, ClickHouse does not read data directly from disk, but relies on the filesystem and its cache instead. Such reading strategy
is effective when the data volume is small. If the amount of the data to read is huge, it is more effective to read directly from the disk,
bypassing the filesystem cache.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_bytes_to_use_direct_io).

- `use_uncompressed_cache`: Determines whether to use the cache of uncompressed blocks, or not.

  Using this cache can significantly reduce latency and increase the throughput when a huge amount of small queries is to be processed.
Enable this setting for the users who instantiates small queries frequently.

  This setting has effect only for tables of the MergeTree family.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#use_uncompressed_cache).

- `merge_tree_max_rows_to_use_cache`: Limits the maximum size in rows of the request that can use the cache of uncompressed data. The cache is not used for requests larger than the specified value.

  Use this setting in combination with **use_uncompressed_cache** setting.

  Default value: **1048576**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#merge_tree_max_rows_to_use_cache).

- `merge_tree_max_bytes_to_use_cache`: Limits the maximum size in bytes of the request that can use the cache of uncompressed data. The cache is not used for requests larger than the specified value.

  Use this setting in combination with **use_uncompressed_cache** setting.

  Default value: **2013265920** (1920 MiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#merge_tree_max_bytes_to_use_cache).

- `merge_tree_min_rows_for_concurrent_read`: Limits the minimum number of rows to be read from a file to enable concurrent read.
If the number of rows to be read exceeds this value, then ClickHouse will try to use a few threads to read from a file concurrently.

  This setting has effect only for tables of the MergeTree family.

  Default value: **163840**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#merge_tree_min_rows_for_concurrent_read).

- `merge_tree_min_bytes_for_concurrent_read`: Limits the number of bytes to be read from a file to enable concurrent read.
If the number of bytes to be read exceeds this value, then ClickHouse will try to use a few threads to read from a file concurrently.

  This setting has effect only for tables of the MergeTree family.

  Default value: **251658240** (240 MiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#merge_tree_min_bytes_for_concurrent_read).

- `max_bytes_before_external_group_by`: Sets the threshold of RAM consumption (in bytes) after that the temporary data, collected during the **GROUP BY** operation,
should be flushed to disk to limit the RAM consumption. If set to **0**, **GROUP BY** in the external memory is disabled.

  By default, aggregation is done by employing hash table that resides in RAM. A query can result in aggregation of huge data
volumes that can lead to memory exhaustion and abortion of the query (see the **max_memory_usage** setting). For such queries,
you can use this setting to force ClickHouse to do flushing and complete aggregation successfully.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_before_external_group_by).

- `max_bytes_ratio_before_external_group_by`: The ratio of available memory that is allowed for GROUP BY. Once reached, external memory is used for aggregation.

  For example, if set to 0.6, GROUP BY will allow using 60% of the available memory (to server/user/merges) at the beginning of the execution, after that, it will start using external aggregation.

  Default value: **0** for versions 24.12 and lower, **0.5** for versions 25.1 and higher.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_ratio_before_external_group_by).

- `max_bytes_ratio_before_external_sort`: The ratio of available memory that is allowed for ORDER BY. Once reached, external sort is used.

  For example, if set to 0.6, ORDER BY will allow using 60% of available memory (to server/user/merges) at the beginning of the execution, after that, it will start using external sort.

  Note, that max_bytes_before_external_sort is still respected, spilling to disk will be done only if the sorting block is bigger then max_bytes_before_external_sort.

  Default value: **0** for versions 24.12 and lower, **0.5** for versions 25.1 and higher.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_ratio_before_external_sort).

- `max_bytes_before_external_sort`: Sets the threshold of RAM consumption (in bytes) after that the temporary data, collected during the **ORDER BY** operation,
should be flushed to disk to limit the RAM consumption. If set to **0**, **ORDER BY** in the external memory is disabled.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_before_external_sort).

- `group_by_two_level_threshold`: Sets the threshold of the number of keys, after that the two-level aggregation should be used. **0** means threshold is not set.

  Default value: **100000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#group_by_two_level_threshold).

- `group_by_two_level_threshold_bytes`: Sets the threshold of the number of bytes, after that the two-level aggregation should be used. **0** means threshold is not set.

  Default value: **50000000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#group_by_two_level_threshold_bytes).

- `deduplicate_blocks_in_dependent_materialized_views`: Enables or disables the deduplication check for materialized views that receive data from replicated tables.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#deduplicate_blocks_in_dependent_materialized_views).

- `local_filesystem_read_method`: Method of reading data from local filesystem.

  The LOCAL_FILESYSTEM_READ_METHOD_IO_URING is experimental and does not work for Log, TinyLog, StripeLog, File, Set and Join, and
other tables with append-able files in presence of concurrent reads and writes.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#local_filesystem_read_method).

- `remote_filesystem_read_method`: Method of reading data from remote filesystem.

  Default value: **REMOTE_FILESYSTEM_READ_METHOD_THREADPOOL**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#remote_filesystem_read_method).

- `priority`: Sets the priority of a query.
* **0** - priorities are not used.
* **1** - the highest priority.
* and so on. The higher the number, the lower a query's priority.

  If ClickHouse is working with the high-priority queries, and a low-priority query enters, then the low-priority query
is paused until higher-priority queries are completed.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#priority).

- `max_threads`: Limits the maximum number of threads to process the request. If set to **0**, the number of threads is calculated automatically based on the number of available CPU cores.

  The setting applies to threads that perform the same stages of the query processing pipeline in parallel. It does not take threads that read data from remote servers into account.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_threads).

- `max_insert_threads`: The maximum number of threads to execute the **INSERT SELECT** query.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_insert_threads).

- `max_memory_usage`: Limits the maximum memory usage (in bytes) for processing of a single user's query on a single server. **0** means unlimited.

  This limitation is enforced for any user's single query on a single server.

  If you use **max_bytes_before_external_group_by** or **max_bytes_before_external_sort** setting, then it is recommended to set
their values twice as low as **max_memory_usage** setting value.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_memory_usage).

- `max_memory_usage_for_user`: Limits the maximum memory usage (in bytes) for processing of user's queries on a single server. **0** means unlimited.

  This limitation is enforced for all queries that belong to one user and run simultaneously on a single server.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_memory_usage_for_user).

- `memory_overcommit_ratio_denominator`: It represents the soft memory limit when the hard limit is reached on the global level.
This value is used to compute the overcommit ratio for the query. **0** means skip the query.

  Default value: **1073741824** (1 GiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#memory_overcommit_ratio_denominator).

- `memory_overcommit_ratio_denominator_for_user`: It represents the soft memory limit when the hard limit is reached on the user level.
This value is used to compute the overcommit ratio for the user. **0** means skip the query.

  Default value: **1073741824** (1 GiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#memory_overcommit_ratio_denominator_for_user).

- `memory_usage_overcommit_max_wait_microseconds`: Maximum time thread will wait for memory to be freed in the case of memory overcommit. If the timeout is reached and memory is not freed, an exception is thrown.

  Default value: **5000000** (5 seconds).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#memory_usage_overcommit_max_wait_microseconds).

- `max_network_bandwidth`: The maximum speed of data exchange over the network in bytes per second for a query. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_network_bandwidth).

- `max_network_bandwidth_for_user`: The maximum speed of data exchange over the network in bytes per second for all concurrently running user queries. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_network_bandwidth_for_user).

- `max_network_bytes`: Limits the data volume (in bytes) that is received or transmitted over the network when executing a query.
This setting applies to every individual query.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_network_bytes).

- `max_remote_read_network_bandwidth`: The maximum speed of data exchange over the network in bytes per second for read.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_remote_read_network_bandwidth).

- `max_remote_write_network_bandwidth`: The maximum speed of data exchange over the network in bytes per second for write.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_remote_write_network_bandwidth).

- `max_temporary_data_on_disk_size_for_query`: The maximum amount of data consumed by temporary files on disk in bytes for all concurrently running queries. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/query-complexity#settings_max_temporary_data_on_disk_size_for_query).

- `max_temporary_data_on_disk_size_for_user`: The maximum amount of data consumed by temporary files on disk in bytes for all concurrently running user queries. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/query-complexity#settings_max_temporary_data_on_disk_size_for_user).

- `max_concurrent_queries_for_user`: The maximum number of simultaneously processed queries per user. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_concurrent_queries_for_user).

- `force_index_by_date`: Disables query execution if the index cannot be used by date.

  This setting has effect only for tables of the MergeTree family.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#force_index_by_date).

- `force_primary_key`: Disables query execution if indexing by the primary key cannot be used.

  This setting has effect only for tables of the MergeTree family.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#force_primary_key).

- `max_rows_to_read`: Limits the maximum number of rows that can be read from a table when running a query.  **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/query-complexity#max-rows-to-read).

- `max_bytes_to_read`: Limits the maximum number of bytes (uncompressed data) that can be read from a table when running a query.  **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/query-complexity#max-bytes-to-read).

- `read_overflow_mode`: Determines the behavior on exceeding limits while reading the data.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#read_overflow_mode).

- `max_rows_to_group_by`: Limits the maximum number of unique keys received from aggregation. **0** means unlimited.
This setting lets you limit RAM consumption when aggregating.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_to_group_by).

- `group_by_overflow_mode`: Determines the behavior on exceeding limits while doing aggregation.

  Default value: **GROUP_BY_OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#group_by_overflow_mode).

- `max_rows_to_sort`: Limits the maximum number of rows that can be read from a table for sorting. **0** means unlimited.
This setting lets you to limit RAM consumption when sorting

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_to_sort).

- `max_bytes_to_sort`: Limits the maximum number of bytes (uncompressed data) that can be read from a table for sorting. **0** means unlimited.
This setting lets you to limit RAM consumption when sorting

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_to_sort).

- `sort_overflow_mode`: Determines the behavior on exceeding limits while sorting.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#sort_overflow_mode).

- `max_result_rows`: Limits the number of rows in the result. **0** means unlimited.

  This limitation is also checked for subqueries and parts of distributed queries that run on remote servers.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_result_rows).

- `max_result_bytes`: Limits the result size in bytes (uncompressed data). **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_result_bytes).

- `result_overflow_mode`: Determines the behavior on exceeding limits while forming result.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#result_overflow_mode).

- `max_rows_in_distinct`: Limits the maximum number of different rows in the state, which is used for performing **DISTINCT**. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_in_distinct).

- `max_bytes_in_distinct`: Limits the maximum number of bytes (uncompressed data) in the state, which is used for performing **DISTINCT**. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_in_distinct).

- `distinct_overflow_mode`: Determines the behavior on exceeding limits while performing **DISTINCT**.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#distinct_overflow_mode).

- `max_rows_to_transfer`: Limits the maximum number of rows that can be passed to a remote server or saved in a temporary table when using **GLOBAL IN\|JOIN**. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_to_transfer).

- `max_bytes_to_transfer`: Limits the maximum number of bytes (uncompressed data) that can be passed to a remote server or saved in a temporary table when using **GLOBAL IN\|JOIN**.
**0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_to_transfer).

- `transfer_overflow_mode`: Determines the behavior on exceeding limits while transfering data.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#transfer_overflow_mode).

- `max_execution_time`: Limits the maximum query execution time in milliseconds. **0** means unlimited.

  The timeout is checked and the query can stop only in designated places during data processing.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_execution_time).

- `timeout_overflow_mode`: Determines the behavior on exceeding limits of execution time.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#timeout_overflow_mode).

- `max_rows_in_set`: Limits on the maximum number of rows in the set resulting from the execution of the **IN** section. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_in_set).

- `max_bytes_in_set`: Limits on the maximum number of bytes (uncompressed data) in the set resulting from the execution of the **IN** section. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_in_set).

- `set_overflow_mode`: Determines the behavior on exceeding max_rows_in_set or max_bytes_in_set limit.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#set_overflow_mode).

- `max_rows_in_join`: Limits the maximum number of rows in the hash table that is used when joining tables. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_rows_in_join).

- `max_bytes_in_join`: Limits the maximum number of bytes in the hash table that is used when joining tables. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_bytes_in_join).

- `join_overflow_mode`: Determines the behavior on exceeding max_rows_in_join or max_bytes_in_join limit.

  Default value: **OVERFLOW_MODE_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#join_overflow_mode).

- `max_columns_to_read`: Limits the maximum number of columns that can be read from a table in a single query. **0** means unlimited.
If the query requires to read more columns to complete, then it will be aborted.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_columns_to_read).

- `max_temporary_columns`: Limits the maximum number of temporary columns that must be kept in RAM simultaneously when running a query, including constant columns. **0** means unlimited.
If the query generates more than the specified number of temporary columns in memory as a result of intermediate calculation, then it will be aborted.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_temporary_columns).

- `max_temporary_non_const_columns`: Limits the maximum number of temporary columns that must be kept in RAM simultaneously when running a query, not including constant columns. **0** means unlimited.
If the query generates more than the specified number of temporary columns in memory as a result of intermediate calculation, then it will be aborted.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_temporary_non_const_columns).

- `max_query_size`: Limits the size of the part of a query that can be transferred to RAM for parsing with the SQL parser, in bytes.

  Data in the **VALUES** clause of **INSERT** queries is processed by a separate stream parser (that consumes O(1) RAM) and not affected by this restriction.

  Default value: **262144** (256 KiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_query_size).

- `max_ast_depth`: Limits the maximum depth of query syntax tree.

  Executing a big and complex query may result in building a syntax tree of enormous depth.
By using this setting, you can prohibit execution of over-sized or non-optimized queries for huge tables.

  Default value: **1000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_ast_depth).

- `max_ast_elements`: Limits the maximum size of query syntax tree in number of nodes.

  Executing a big and complex query may result in building a syntax tree of enormous size.
By using this setting, you can prohibit execution of over-sized or non-optimized queries for huge tables.

  Default value: **50000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_ast_elements).

- `max_expanded_ast_elements`: Limits the maximum size of query syntax tree in number of nodes after expansion of aliases and the asterisk values.

  Executing a big and complex query may result in building a syntax tree of enormous size.
By using this setting, you can prohibit execution of over-sized or non-optimized queries for huge tables.

  Default value: **500000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_expanded_ast_elements).

- `max_parser_depth`: Limits maximum recursion depth in the recursive descent parser. Allows controlling the stack size. If set to **0**, recursion depth is unlimited.

  Default value: **1000**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_parser_depth).

- `min_execution_speed`: Minimal execution speed in rows per second. Checked on every data block when timeout_before_checking_execution_speed expires.
If the execution speed is lower, an exception is thrown. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_execution_speed).

- `min_execution_speed_bytes`: Minimal execution speed in bytes per second. Checked on every data block when timeout_before_checking_execution_speed expires.
If the execution speed is lower, an exception is thrown. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#min_execution_speed_bytes).

- `use_statistics`: Allows using statistics to optimize queries.
Preferred over **allow_statistics_optimize** because of consistency with **use_primary_key** and **use_skip_indexes**.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/reference/settings/session-settings/use-statistics#use_statistics).

- `use_statistics_for_part_pruning`: Use statistics to filter out parts during query execution.
When enabled, pruning in SELECT queries will use column statistics (e.g. MinMax statistics) to eliminate parts that cannot contain matching data before reading any data.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/reference/settings/session-settings/use-statistics#use_statistics_for_part_pruning).

- `refresh_statistics_interval`: The interval of refreshing statistics cache in seconds. If it is set to zero, the refreshing will be disabled.

  Default value: **0** for versions 25.11 and higher, **300** (5 minutes) for versions 26.2 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/ru/reference/settings/merge-tree-settings/refresh#refresh_statistics_interval).

- `input_format_values_interpret_expressions`: Enables or disables SQL parser if the fast stream parser cannot parse the data.

  Enable this setting, if the data that you want to insert into a table contains SQL expressions.

  For example, the stream parser is unable to parse a value that contains **now()** expression; therefore an **INSERT** query for this value
will fail and no data will be inserted into a table. With enabled SQL parser, this expression is parsed correctly: the **now()** expression
will be parsed as SQL function, interpreted, and the current date and time will be inserted into the table as a result.

  This setting has effect only if you use [Values](https://clickhouse.com/docs/en/interfaces/formats/#data-format-values) format when inserting data.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#input_format_values_interpret_expressions).

- `input_format_defaults_for_omitted_fields`: Enables or disables replacing omitted input values with default values of the respective columns when performing **INSERT** queries.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#input_format_defaults_for_omitted_fields).

- `input_format_null_as_default`: Enables or disables the initialization of **NULL** fields with default values, if data type of these fields is not nullable.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#input_format_null_as_default).

- `input_format_with_names_use_header`: Enables or disables checking the column order when inserting data.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#input_format_with_names_use_header).

- `output_format_json_quote_64bit_integers`: Enables or disables quoting of 64-bit integers in JSON output format.

  If this setting is enabled, then 64-bit integers (**UInt64** and **Int64**) will be quoted when written to JSON output
in order to maintain compatibility with the most of the JavaScript engines. Otherwise, such integers will not be quoted.

  Default value: **false** for versions 25.8 and higher, **true** for versions 25.7 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#output_format_json_quote_64bit_integers).

- `output_format_json_quote_denormals`: Enables special floating-point values (**+nan**, **-nan**, **+inf** and **-inf**) in JSON output format.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#output_format_json_quote_denormals).

- `date_time_input_format`: Specifies which of date time parsers to use.

  Default value: **DATE_TIME_INPUT_FORMAT_BASIC**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#date_time_input_format).

- `date_time_output_format`: Specifies which of date time output formats to use.

  Default value: **DATE_TIME_OUTPUT_FORMAT_SIMPLE**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#date_time_output_format).

- `low_cardinality_allow_in_native_format`: Allows or restricts using the LowCardinality data type with the Native format.

  LowCardinality columns (aka sparse columns) store data in more effective way, compared to regular columns, by using hash tables.
If data to insert suits this storage format, ClickHouse will place them into LowCardinality column.

  If you use a third-party ClickHouse client that can't work with LowCardinality columns, then this client will not be able to correctly interpret
the result of the query that asks for data stored in LowCardinality column. Disable this setting to convert LowCardinality column to regular column
when creating the result, so such clients will be able to process the result.

  Official ClickHouse client works with LowCardinality columns out-of-the-box.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#low_cardinality_allow_in_native_format).

- `empty_result_for_aggregation_by_empty_set`: Enables or disables returning of empty result when aggregating without keys (with **GROUP BY** operation absent) on empty set (e.g., **SELECT count(*) FROM table WHERE 0**).
* **true** - ClickHouse will return an empty result for such queries.
* **false** - ClickHouse will return a single-line result consisting of **NULL** values for aggregation functions, in accordance with SQL standard.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#empty_result_for_aggregation_by_empty_set).

- `format_regexp`: Regular expression (for Regexp format).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#format_regexp).

- `format_regexp_escaping_rule`: Field escaping rule (for Regexp format).

  Default value: **FORMAT_REGEXP_ESCAPING_RULE_RAW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#format_regexp_escaping_rule).

- `format_regexp_skip_unmatched`: Skip lines unmatched by regular expression (for Regexp format)

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#format_regexp_skip_unmatched).

- `input_format_parallel_parsing`: Enables or disables order-preserving parallel parsing of data formats. Supported only for TSV, TSKV, CSV and JSONEachRow formats.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#input_format_parallel_parsing).

- `input_format_import_nested_json`: Enables or disables the insertion of JSON data with nested objects.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#input_format_import_nested_json).

- `format_avro_schema_registry_url`: Avro schema registry URL.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/formats#format_avro_schema_registry_url).

- `data_type_default_nullable`: Allows data types without explicit modifiers **NULL** or **NOT NULL** in column definition will be Nullable.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#data_type_default_nullable).

- `http_connection_timeout`: HTTP connection timeout, in milliseconds.

  Default value: **1000** (1 second).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_connection_timeout).

- `http_receive_timeout`: HTTP receive timeout, in milliseconds.

  Default value: **30000** (30 seconds).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_receive_timeout).

- `http_send_timeout`: HTTP send timeout, in milliseconds.

  Default value: **30000** (30 seconds).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_send_timeout).

- `enable_http_compression`: Enables or disables data compression in HTTP responses.

  By default, ClickHouse stores data compressed. When executing a query, its result is uncompressed.
Use this setting to command ClickHouse to compress the result when sending it via HTTP.

  Enable this setting and add the **Accept-Encoding: &lt;compression method&gt;** HTTP header in a HTTP request to force compression of HTTP response from ClickHouse.

  ClickHouse support the following compression methods: **gzip**, **br** and **deflate**.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#enable_http_compression).

- `send_progress_in_http_headers`: Enables or disables progress notifications using **X-ClickHouse-Progress** HTTP header.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#send_progress_in_http_headers).

- `http_headers_progress_interval`: Minimum interval between progress notifications with **X-ClickHouse-Progress** HTTP header, in milliseconds.

  Default value: **100**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_headers_progress_interval_ms).

- `add_http_cors_header`: Adds CORS header in HTTP responses.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#add_http_cors_header).

- `cancel_http_readonly_queries_on_client_close`: Cancels HTTP read-only queries (e.g. **SELECT**) when a client closes the connection without waiting for the response.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#cancel_http_readonly_queries_on_client_close).

- `max_http_get_redirects`: Limits the maximum number of HTTP GET redirect hops. If set to **0**, no hops is allowed.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_http_get_redirects).

- `http_max_field_name_size`: Maximum length of field name in HTTP header.

  Default value: **4096** (4 KiB) for versions 26.4 and higher, **131072** (128 KiB) for versions 26.3 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_max_field_name_size).

- `http_max_field_value_size`: Maximum length of field value in HTTP header.

  Default value: **131072**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#http_max_field_value_size).

- `quota_mode`: Quota accounting mode.

  Default value: **QUOTA_MODE_DEFAULT**.

- `async_insert`: If enabled, data from **INSERT** query is stored in queue and later flushed to table in background.

  Default value: **true** for versions 26.3 and higher, **false** for versions 26.2 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#async_insert).

- `wait_for_async_insert`: Enables or disables waiting for processing of asynchronous insertion. If enabled, server returns OK only after the data is inserted.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#wait_for_async_insert).

- `wait_for_async_insert_timeout`: Timeout for waiting for processing asynchronous inserts, in seconds.

  Default value: **120** (2 minutes).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#wait_for_async_insert_timeout).

- `async_insert_max_data_size`: The maximum size of the unparsed data in bytes collected per query before being inserted.

  Default value: **10485760** (10 MiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#async_insert_max_data_size).

- `async_insert_busy_timeout`: Maximum time to wait before dumping collected data per query since the first data appeared.

  Default value: **200**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#async_insert_busy_timeout_max_ms).

- `async_insert_use_adaptive_busy_timeout`: Enables of disables adaptive busy timeout for asynchronous inserts.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#async_insert_use_adaptive_busy_timeout).

- `log_query_threads`: Enables or disables query threads logging to the the system.query_thread_log table.
This setting has effect only when **log_queries** setting is enabled.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#log_query_threads).

- `log_query_views`: Enables or disables query views logging to the the system.query_views_log table.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#log_query_views).

- `log_queries_probability`: Log queries with the specified probability.

  Default value: **1**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#log_queries_probability).

- `log_processors_profiles`: Enables or disables logging of processors level profiling data to the the system.processors_profile_log table.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#log_processors_profiles).

- `use_query_cache`: If turned on, **SELECT** queries may utilize the query cache.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#use_query_cache).

- `enable_reads_from_query_cache`: If turned on, results of **SELECT** queries are retrieved from the query cache.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#enable_reads_from_query_cache).

- `enable_writes_to_query_cache`: If turned on, results of **SELECT** queries are stored in the query cache.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#enable_writes_to_query_cache).

- `query_cache_min_query_runs`: Minimum number of times a **SELECT** query must run before its result is stored in the query cache.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_min_query_runs).

- `query_cache_min_query_duration`: Minimum duration in milliseconds a query needs to run for its result to be stored in the query cache.

  
Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_min_query_duration).

- `query_cache_ttl`: After this time in seconds entries in the query cache become stale.

  Default value: **60** (1 minute).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_ttl).

- `query_cache_max_entries`: The maximum number of query results the current user may store in the query cache. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_max_entries).

- `query_cache_max_size_in_bytes`: The maximum amount of memory (in bytes) the current user may allocate in the query cache. **0** means unlimited.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_max_size_in_bytes).

- `query_cache_tag`: A string which acts as a label for query cache entries. The same queries with different tags are considered different by the query cache.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_tag).

- `query_cache_share_between_users`: If turned on, the result of **SELECT** queries cached in the query cache can be read by other users.

  It is not recommended to enable this setting due to security reasons.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_share_between_users).

- `query_cache_nondeterministic_function_handling`: Controls how the query cache handles **SELECT** queries with non-deterministic functions like rand() or now().

  Default value: **QUERY_CACHE_NONDETERMINISTIC_FUNCTION_HANDLING_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_nondeterministic_function_handling).

- `query_cache_system_table_handling`: Controls how the query cache handles **SELECT** queries against system tables.

  Default value: **QUERY_CACHE_SYSTEM_TABLE_HANDLING_THROW**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#query_cache_system_table_handling).

- `count_distinct_implementation`: Specifies which of the uniq* functions should be used to perform the **COUNT(DISTINCT ...)** construction.

  Default value: **COUNT_DISTINCT_IMPLEMENTATION_UNIQ_EXACT**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#count_distinct_implementation).

- `joined_subquery_requires_alias`: Force joined subqueries and table functions to have aliases for correct name qualification.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#joined_subquery_requires_alias).

- `join_use_nulls`: Determines **JOIN** behavior on filling empty cells when merging tables. If enabled, the empty cells are filled with **NULL**.
Otherwise, the empty cells are filled with the default value of the corresponding field type.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#join_use_nulls).

- `transform_null_in`: Enables equality of **NULL** values for **IN** operator.

  By default, **NULL** values can't be compared because **NULL** means undefined value. Thus, comparison **expr = NULL** must always return false.
With this setting enabled **NULL = NULL** returns true for **IN** operator.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#transform_null_in).

- `insert_null_as_default`: Enables or disables the insertion of default values instead of **NULL** into columns with not nullable data type.

  If column type is not nullable and this setting is disabled, then inserting NULL causes an exception.
If column type is nullable, then NULL values are inserted as is, regardless of this setting.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#insert_null_as_default).

- `join_algorithm`: Specifies which JOIN algorithm to use.

  Default value: **JOIN_ALGORITHM_DIRECT,JOIN_ALGORITHM_HASH** for versions 26.11 and higher, **JOIN_ALGORITHM_DIRECT,JOIN_ALGORITHM_PARALLEL_HASH,JOIN_ALGORITHM_HASH** for versions from 24.12 to 26.10, **JOIN_ALGORITHM_DIRECT,JOIN_ALGORITHM_AUTO** for versions 24.11 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#join_algorithm).

- `any_join_distinct_right_table_keys`: Enables legacy ClickHouse server behaviour in **ANY INNER\|LEFT JOIN** operations.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#any_join_distinct_right_table_keys).

- `allow_suspicious_low_cardinality_types`: Allows or restricts using LowCardinality with data types with fixed size of 8 bytes or less.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#allow_suspicious_low_cardinality_types).

- `flatten_nested`: Sets the data format of nested columns.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#flatten_nested).

- `memory_profiler_step`: Sets the step of memory profiler. Whenever query memory usage becomes larger than every next step in number of bytes the memory profiler
will collect the allocating stacktrace and will write it into trace_log. If set to **0**, memory profiler is disabled.

  Default value: **4194304**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#memory_profiler_step).

- `memory_profiler_sample_probability`: Collect random allocations and deallocations and write them into system.trace_log with MemorySample trace_type.
The probability is for every alloc/free regardless to the size of the allocation.

  Default value: **0**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#memory_profiler_sample_probability).

- `max_final_threads`: Sets the maximum number of parallel threads for the **SELECT** query data read phase with the **FINAL** modifier.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_final_threads).

- `max_read_buffer_size`: The maximum size of the buffer to read from the filesystem.

  Default value: **1048576** (1 MiB).

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#max_read_buffer_size).

- `insert_keeper_max_retries`: The setting sets the maximum number of retries for ClickHouse Keeper (or ZooKeeper) requests during insert into replicated MergeTree tables.
Only Keeper requests which failed due to network error, Keeper session timeout or request timeout are considered for retries.

  Default value: **20**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#insert_keeper_max_retries).

- `database_atomic_wait_for_drop_and_detach_synchronously`: When executing DROP or DETACH TABLE in Atomic database, wait for table data to be finally dropped or detached.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#database_atomic_wait_for_drop_and_detach_synchronously).

- `do_not_merge_across_partitions_select_final`: Enable or disable independent processing of partitions for **SELECT** queries with **FINAL**.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/guides/replacing-merge-tree#exploiting-partitions-with-replacingmergetree).

- `ignore_materialized_views_with_dropped_target_table`: Ignore materialized views with dropped target table during pushing to views.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#ignore_materialized_views_with_dropped_target_table).

- `enable_analyzer`: Enables or disables new query analyzer.
Starting from the ClickHouse version 26.9, old query analyzer is not supported and the setting is always enabled.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/guides/developer/understanding-query-execution-with-the-analyzer#analyzer).

- `s3_use_adaptive_timeouts`: Enables or disables adaptive timeouts for S3 requests.
* **true** - for all S3 requests first two attempts are made with low send and receive timeouts.
* **false** - all attempts are made with identical timeouts.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#s3_use_adaptive_timeouts).

- `final`: If enabled, automatically applies **FINAL** modifier to all tables in a query, to tables where **FINAL** is applicable,
including joined tables and tables in sub-queries, and distributed tables.

  Default value: **false**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#final).

- `use_hive_partitioning`: When enabled, ClickHouse will detect Hive-style partitioning in path (/name=value/) in file-like table engines
File/S3/URL/HDFS/AzureBlobStorage and will allow to use partition columns as virtual columns in the query.
These virtual columns will have the same names as in the partitioned path, but starting with _.

  Default value: **true** for versions 25.1 and higher, **false** for versions 24.12 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#use_hive_partitioning).

- `show_data_lake_catalogs_in_system_tables`: Enables or disables showing data lake catalogs in system tables.

  Default value: **false** for versions 25.10 and higher, **true** for versions 25.9 and lower.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#show_data_lake_catalogs_in_system_tables).

- `compatibility`: The compatibility setting causes ClickHouse to use the default settings of a previous version of ClickHouse,
where the previous version is provided as the setting. An empty value means that this setting is disabled.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#compatibility).

- `materialize_ttl_after_modify`: Apply TTL for old data, after ALTER MODIFY TTL query.

  Default value: **true**.

  For details, see [ClickHouse documentation](https://clickhouse.com/docs/operations/settings/settings#materialize_ttl_after_modify).

- `compile`: The setting is deprecated and has no effect.

- `min_count_to_compile`: The setting is deprecated and has no effect.

- `async_insert_threads`: The setting is deprecated and has no effect.

- `async_insert_stale_timeout`: The setting is deprecated and has no effect. ||
|| `--labels` | `key=value[,key=value...]`

A list of ClickHouse cluster labels as key-value pairs. ||
|| `--service-account` | `string`

Service account for the ClickHouse cluster. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the ClickHouse cluster. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
|| `--cloud-storage` | Whether to use Yandex Object Storage for storing ClickHouse data. ||
|| `--disk-encryption-key-id` | `string`

ID of the KMS key for cluster disk encryption. ||
|| `--admin-password` | `string`

Password for entity. Usage of --read-admin-password is more secure ||
|| `--read-admin-password` | Read password for entity from input ||
|| `--generate-admin-password` | Generate random password ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--disk-size-autoscaling` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Disk size autoscaling settings

Possible property names:

- `clickhouse-disk-size-limit`: Disk size limit of all shards in the cluster (GB).

- `clickhouse-planned-usage-threshold`: Planned usage threshold of all shards in the cluster.

- `clickhouse-emergency-usage-threshold`: Emergency usage threshold of all shards in the cluster.

- `zookeeper-disk-size-limit`: Set disk size limit for zookeeper subcluster (GB).

- `zookeeper-planned-usage-threshold`: Set planned usage threshold for zookeeper subcluster.

- `zookeeper-emergency-usage-threshold`: Set emergency usage threshold for zookeeper subcluster. ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance-window. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance-window. ||
|| `--connection-manager` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Connection Manager cluster integration settings

Possible property names:

- `connections-folder-id`: ID of the folder where connections for the cluster are created

- `secrets-folder-id`: ID of the folder where connection secrets are created. ||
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