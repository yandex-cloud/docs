---
editable: false
alternate:
  - href: ru/managed-valkey/api-ref/grpc/Cluster/list.md
    type: text/markdown
    title: Markdown version
---

# Managed Service for Redis API, gRPC: ClusterService.List

Retrieves the list of Valkey clusters that belong
to the specified folder.

## gRPC request

**rpc List ([ListClustersRequest](#yandex.cloud.mdb.redis.v1.ListClustersRequest)) returns ([ListClustersResponse](#yandex.cloud.mdb.redis.v1.ListClustersResponse))**

## ListClustersRequest {#yandex.cloud.mdb.redis.v1.ListClustersRequest}

```json
{
  "folder_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string"
}
```

#|
||Field | Description ||
|| folder_id | **string**

Required field. ID of the folder to list Valkey clusters in.
To get the folder ID, use a [yandex.cloud.resourcemanager.v1.FolderService.List](/docs/resource-manager/api-ref/grpc/Folder/list#List) request.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return. If the number of available
results is larger than `page_size`, the service returns a [ListClustersResponse.next_page_token](#yandex.cloud.mdb.redis.v1.ListClustersResponse)
that can be used to get the next page of results in subsequent list requests.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. To get the next page of results, set `page_token` to the [ListClustersResponse.next_page_token](#yandex.cloud.mdb.redis.v1.ListClustersResponse)
returned by the previous list request.

The maximum string length in characters is 100. ||
|| filter | **string**

A filter expression that filters clusters listed in the response.
The expression must specify:
1. The field name. Currently you can only use filtering with the [Cluster.name](#yandex.cloud.mdb.redis.v1.Cluster) field.
2. An `=` operator.
3. The value in double quotes (`"`). Must be 3-63 characters long and match the regular expression `[a-z]([-a-z0-9]{,61}[a-z0-9])?`.

The maximum string length in characters is 1000. ||
|#

## ListClustersResponse {#yandex.cloud.mdb.redis.v1.ListClustersResponse}

```json
{
  "clusters": [
    {
      "id": "string",
      "folder_id": "string",
      "created_at": "google.protobuf.Timestamp",
      "name": "string",
      "description": "string",
      "labels": "map<string, string>",
      "environment": "Environment",
      "monitoring": [
        {
          "name": "string",
          "description": "string",
          "link": "string"
        }
      ],
      "config": {
        "version": "string",
        // Includes only one of the fields `redis_config_5_0`, `redis_config_6_0`, `redis_config_6_2`, `redis_config_7_0`
        "redis_config_5_0": {
          "effective_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          },
          "user_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          },
          "default_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          }
        },
        "redis_config_6_0": {
          "effective_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          },
          "user_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          },
          "default_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            }
          }
        },
        "redis_config_6_2": {
          "effective_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          },
          "user_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          },
          "default_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          }
        },
        "redis_config_7_0": {
          "effective_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          },
          "user_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          },
          "default_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value"
          }
        },
        // end of the list of possible fields
        "resources": {
          "resource_preset_id": "string",
          "disk_size": "int64",
          "disk_type_id": "string"
        },
        "backup_window_start": "google.type.TimeOfDay",
        "access": {
          "data_lens": "bool",
          "web_sql": "bool"
        },
        "redis": {
          "effective_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value",
            "lua_time_limit": "google.protobuf.Int64Value",
            "repl_backlog_size_percent": "google.protobuf.Int64Value",
            "cluster_require_full_coverage": "google.protobuf.BoolValue",
            "cluster_allow_reads_when_down": "google.protobuf.BoolValue",
            "cluster_allow_pubsubshard_when_down": "google.protobuf.BoolValue",
            "lfu_decay_time": "google.protobuf.Int64Value",
            "lfu_log_factor": "google.protobuf.Int64Value",
            "turn_before_switchover": "google.protobuf.BoolValue",
            "allow_data_loss": "google.protobuf.BoolValue",
            "use_luajit": "google.protobuf.BoolValue",
            "io_threads_allowed": "google.protobuf.BoolValue",
            "zset_max_listpack_entries": "google.protobuf.Int64Value",
            "aof_max_size_percent": "google.protobuf.Int64Value",
            "activedefrag": "google.protobuf.BoolValue",
            "audit_log": "google.protobuf.BoolValue",
            "rebalance_enabled": "google.protobuf.BoolValue",
            "hash_max_listpack_entries": "google.protobuf.Int64Value",
            "hash_max_listpack_value": "google.protobuf.Int64Value",
            "list_max_listpack_size": "google.protobuf.Int64Value",
            "set_max_listpack_entries": "google.protobuf.Int64Value",
            "set_max_listpack_value": "google.protobuf.Int64Value",
            "zset_max_listpack_value": "google.protobuf.Int64Value",
            "prefer_forkless": "google.protobuf.BoolValue"
          },
          "user_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value",
            "lua_time_limit": "google.protobuf.Int64Value",
            "repl_backlog_size_percent": "google.protobuf.Int64Value",
            "cluster_require_full_coverage": "google.protobuf.BoolValue",
            "cluster_allow_reads_when_down": "google.protobuf.BoolValue",
            "cluster_allow_pubsubshard_when_down": "google.protobuf.BoolValue",
            "lfu_decay_time": "google.protobuf.Int64Value",
            "lfu_log_factor": "google.protobuf.Int64Value",
            "turn_before_switchover": "google.protobuf.BoolValue",
            "allow_data_loss": "google.protobuf.BoolValue",
            "use_luajit": "google.protobuf.BoolValue",
            "io_threads_allowed": "google.protobuf.BoolValue",
            "zset_max_listpack_entries": "google.protobuf.Int64Value",
            "aof_max_size_percent": "google.protobuf.Int64Value",
            "activedefrag": "google.protobuf.BoolValue",
            "audit_log": "google.protobuf.BoolValue",
            "rebalance_enabled": "google.protobuf.BoolValue",
            "hash_max_listpack_entries": "google.protobuf.Int64Value",
            "hash_max_listpack_value": "google.protobuf.Int64Value",
            "list_max_listpack_size": "google.protobuf.Int64Value",
            "set_max_listpack_entries": "google.protobuf.Int64Value",
            "set_max_listpack_value": "google.protobuf.Int64Value",
            "zset_max_listpack_value": "google.protobuf.Int64Value",
            "prefer_forkless": "google.protobuf.BoolValue"
          },
          "default_config": {
            "maxmemory_policy": "MaxmemoryPolicy",
            "timeout": "google.protobuf.Int64Value",
            "password": "string",
            "databases": "google.protobuf.Int64Value",
            "slowlog_log_slower_than": "google.protobuf.Int64Value",
            "slowlog_max_len": "google.protobuf.Int64Value",
            "notify_keyspace_events": "string",
            "client_output_buffer_limit_pubsub": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "client_output_buffer_limit_normal": {
              "hard_limit": "google.protobuf.Int64Value",
              "soft_limit": "google.protobuf.Int64Value",
              "soft_seconds": "google.protobuf.Int64Value"
            },
            "maxmemory_percent": "google.protobuf.Int64Value",
            "lua_time_limit": "google.protobuf.Int64Value",
            "repl_backlog_size_percent": "google.protobuf.Int64Value",
            "cluster_require_full_coverage": "google.protobuf.BoolValue",
            "cluster_allow_reads_when_down": "google.protobuf.BoolValue",
            "cluster_allow_pubsubshard_when_down": "google.protobuf.BoolValue",
            "lfu_decay_time": "google.protobuf.Int64Value",
            "lfu_log_factor": "google.protobuf.Int64Value",
            "turn_before_switchover": "google.protobuf.BoolValue",
            "allow_data_loss": "google.protobuf.BoolValue",
            "use_luajit": "google.protobuf.BoolValue",
            "io_threads_allowed": "google.protobuf.BoolValue",
            "zset_max_listpack_entries": "google.protobuf.Int64Value",
            "aof_max_size_percent": "google.protobuf.Int64Value",
            "activedefrag": "google.protobuf.BoolValue",
            "audit_log": "google.protobuf.BoolValue",
            "rebalance_enabled": "google.protobuf.BoolValue",
            "hash_max_listpack_entries": "google.protobuf.Int64Value",
            "hash_max_listpack_value": "google.protobuf.Int64Value",
            "list_max_listpack_size": "google.protobuf.Int64Value",
            "set_max_listpack_entries": "google.protobuf.Int64Value",
            "set_max_listpack_value": "google.protobuf.Int64Value",
            "zset_max_listpack_value": "google.protobuf.Int64Value",
            "prefer_forkless": "google.protobuf.BoolValue"
          }
        },
        "disk_size_autoscaling": {
          "planned_usage_threshold": "google.protobuf.Int64Value",
          "emergency_usage_threshold": "google.protobuf.Int64Value",
          "disk_size_limit": "google.protobuf.Int64Value"
        },
        "backup_retain_period_days": "google.protobuf.Int64Value",
        "modules": {
          "valkey_search": {
            "enabled": "bool",
            "reader_threads": "google.protobuf.Int64Value",
            "writer_threads": "google.protobuf.Int64Value",
            "version": "string"
          },
          "valkey_json": {
            "enabled": "bool",
            "version": "string"
          },
          "valkey_bloom": {
            "enabled": "bool",
            "version": "string"
          }
        },
        "full_version": "string",
        "tiered_storage_enabled": "google.protobuf.BoolValue",
        "shard_autoscaling_settings": {
          "enabled": "bool",
          "min_shards": "int64",
          "max_shards": "int64",
          "cpu_threshold": {
            "down_threshold": "google.protobuf.Int64Value",
            "up_threshold": "google.protobuf.Int64Value"
          },
          "memory_threshold": {
            "down_threshold": "google.protobuf.Int64Value",
            "up_threshold": "google.protobuf.Int64Value"
          },
          "network_threshold": {
            "down_threshold": "google.protobuf.Int64Value",
            "up_threshold": "google.protobuf.Int64Value"
          }
        },
        "monium_logs": {
          "enabled": "google.protobuf.BoolValue",
          "project": "string"
        }
      },
      "network_id": "string",
      "health": "Health",
      "status": "Status",
      "sharded": "bool",
      "maintenance_window": {
        // Includes only one of the fields `anytime`, `weekly_maintenance_window`
        "anytime": "AnytimeMaintenanceWindow",
        "weekly_maintenance_window": {
          "day": "WeekDay",
          "hour": "int64"
        }
        // end of the list of possible fields
      },
      "planned_operation": {
        "info": "string",
        "delayed_until": "google.protobuf.Timestamp"
      },
      "security_group_ids": [
        "string"
      ],
      "tls_enabled": "bool",
      "deletion_protection": "bool",
      "persistence_mode": "PersistenceMode",
      "announce_hostnames": "bool",
      "auth_sentinel": "bool",
      "disk_encryption_key_id": "google.protobuf.StringValue",
      "is_ha": "bool",
      "maintenance_windows": {
        // Includes only one of the fields `anytime`, `weekly_maintenance_schedule`
        "anytime": "AnytimeMaintenanceWindow",
        "weekly_maintenance_schedule": {
          "slots": [
            {
              "day": "DayOfWeek",
              "start_time": "google.type.TimeOfDay",
              "duration": "google.protobuf.Duration",
              "allow_temporary_unavailability": "bool"
            }
          ]
        }
        // end of the list of possible fields
      }
    }
  ],
  "next_page_token": "string"
}
```

#|
||Field | Description ||
|| clusters[] | **[Cluster](#yandex.cloud.mdb.redis.v1.Cluster)**

List of Valkey clusters. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests. If the number of results
is larger than [ListClustersRequest.page_size](#yandex.cloud.mdb.redis.v1.ListClustersRequest), use the `next_page_token` as the value
for the [ListClustersRequest.page_token](#yandex.cloud.mdb.redis.v1.ListClustersRequest) parameter in the next list request. Each subsequent
list request will have its own `next_page_token` to continue paging through the results. ||
|#

## Cluster {#yandex.cloud.mdb.redis.v1.Cluster}

Description of a Valkey cluster. For more information, see
the Managed Service for Valkey [documentation](/docs/managed-redis/concepts/).

#|
||Field | Description ||
|| id | **string**

ID of the Valkey cluster.
This ID is assigned by MDB at creation time. ||
|| folder_id | **string**

ID of the folder that the Valkey cluster belongs to. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. ||
|| name | **string**

Name of the Valkey cluster.
The name is unique within the folder. 1-63 characters long. ||
|| description | **string**

Description of the Valkey cluster. 0-256 characters long. ||
|| labels | **object** (map<**string**, **string**>)

Custom labels for the Valkey cluster as `key:value` pairs.
Maximum 64 per cluster. ||
|| environment | enum **Environment**

Deployment environment of the Valkey cluster.

- `PRODUCTION`: Stable environment with a conservative update policy:
only hotfixes are applied during regular maintenance.
- `PRESTABLE`: Environment with more aggressive update policy: new versions
are rolled out irrespective of backward compatibility. ||
|| monitoring[] | **[Monitoring](#yandex.cloud.mdb.redis.v1.Monitoring)**

Description of monitoring systems relevant to the Valkey cluster. ||
|| config | **[ClusterConfig](#yandex.cloud.mdb.redis.v1.ClusterConfig)**

Configuration of the Valkey cluster. ||
|| network_id | **string**

ID of the network that the cluster belongs to. ||
|| health | enum **Health**

Aggregated cluster health.

- `HEALTH_UNKNOWN`: Cluster is in unknown state (we have no data)
- `ALIVE`: Cluster is alive and well (all hosts are alive)
- `DEAD`: Cluster is inoperable (it cannot perform any of its essential functions)
- `DEGRADED`: Cluster is partially alive (it can perform some of its essential functions) ||
|| status | enum **Status**

Cluster status.

- `STATUS_UNKNOWN`: Cluster status is unknown.
- `CREATING`: Cluster is being created
- `RUNNING`: Cluster is running
- `ERROR`: Cluster failed
- `UPDATING`: Cluster is being updated.
- `STOPPING`: Cluster is stopping.
- `STOPPED`: Cluster stopped.
- `STARTING`: Cluster is starting. ||
|| sharded | **bool**

Valkey cluster mode on/off. ||
|| maintenance_window | **[MaintenanceWindow](#yandex.cloud.mdb.redis.v1.MaintenanceWindow)**

Deprecated. Use maintenance_windows instead.
Maintenance window for the cluster. ||
|| planned_operation | **[MaintenanceOperation](#yandex.cloud.mdb.redis.v1.MaintenanceOperation)**

Planned maintenance operation to be started for the cluster within the nearest `maintenance_window`. ||
|| security_group_ids[] | **string**

User security groups ||
|| tls_enabled | **bool**

TLS port and functionality on\off ||
|| deletion_protection | **bool**

Deletion Protection inhibits deletion of the cluster ||
|| persistence_mode | enum **PersistenceMode**

Persistence mode

- `ON`: Persistence is enabled on every host of the cluster: the append-only file
(AOF) is written on masters and replicas alike.
- `OFF`: Persistence is disabled: neither the append-only file (AOF) nor RDB
snapshots are written, all data is kept in memory only.
- `ON_REPLICAS`: The append-only file (AOF) is written on replicas only, masters do not
persist data to disk. ||
|| announce_hostnames | **bool**

Enable FQDN instead of ip ||
|| auth_sentinel | **bool**

Allows to use ACL users to auth in sentinel ||
|| disk_encryption_key_id | **[google.protobuf.StringValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/string-value)**

ID of the key to encrypt cluster disks. ||
|| is_ha | **bool**

Indicates whether the cluster topology is highly available as defined by the Yandex Cloud SLA for managed databases. ||
|| maintenance_windows | **[MaintenanceWindows](#yandex.cloud.mdb.v1.MaintenanceWindows)**

Maintenance windows. ||
|#

## Monitoring {#yandex.cloud.mdb.redis.v1.Monitoring}

Monitoring system.

#|
||Field | Description ||
|| name | **string**

Name of the monitoring system. ||
|| description | **string**

Description of the monitoring system. ||
|| link | **string**

Link to the monitoring system charts for the Valkey cluster. ||
|#

## ClusterConfig {#yandex.cloud.mdb.redis.v1.ClusterConfig}

#|
||Field | Description ||
|| version | **string**

Version of Valkey server software. ||
|| redis_config_5_0 | **[RedisConfigSet5_0](#yandex.cloud.mdb.redis.v1.config.RedisConfigSet5_0)**

Configuration of a Valkey 5.0 server.

Includes only one of the fields `redis_config_5_0`, `redis_config_6_0`, `redis_config_6_2`, `redis_config_7_0`.

Configuration for Valkey servers in the cluster. ||
|| redis_config_6_0 | **[RedisConfigSet6_0](#yandex.cloud.mdb.redis.v1.config.RedisConfigSet6_0)**

Configuration of a Valkey 6.0 server.

Includes only one of the fields `redis_config_5_0`, `redis_config_6_0`, `redis_config_6_2`, `redis_config_7_0`.

Configuration for Valkey servers in the cluster. ||
|| redis_config_6_2 | **[RedisConfigSet6_2](#yandex.cloud.mdb.redis.v1.config.RedisConfigSet6_2)**

Configuration of a Valkey 6.2 server.

Includes only one of the fields `redis_config_5_0`, `redis_config_6_0`, `redis_config_6_2`, `redis_config_7_0`.

Configuration for Valkey servers in the cluster. ||
|| redis_config_7_0 | **[RedisConfigSet7_0](#yandex.cloud.mdb.redis.v1.config.RedisConfigSet7_0)**

Configuration of a Valkey 7.0 server.

Includes only one of the fields `redis_config_5_0`, `redis_config_6_0`, `redis_config_6_2`, `redis_config_7_0`.

Configuration for Valkey servers in the cluster. ||
|| resources | **[Resources](#yandex.cloud.mdb.redis.v1.Resources)**

Resources allocated to Valkey hosts. ||
|| backup_window_start | **[google.type.TimeOfDay](https://github.com/googleapis/googleapis/blob/master/google/type/timeofday.proto)**

Time to start the daily backup, in the UTC timezone. ||
|| access | **[Access](#yandex.cloud.mdb.redis.v1.Access)**

Access policy to DB ||
|| redis | **[RedisConfigSet](#yandex.cloud.mdb.redis.v1.config.RedisConfigSet)**

Unified configuration of a Valkey cluster. Use this field for all currently
available versions. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.redis.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|| backup_retain_period_days | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Retain period of automatically created backup in days ||
|| modules | **[ValkeyModules](#yandex.cloud.mdb.redis.v1.ValkeyModules)**

Valkey modules settings ||
|| full_version | **string**

Full version of the server software, including the minor version. ||
|| tiered_storage_enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables tiered storage (disk + NVMe hot tier). Requires the tiered storage
edition: when the flag is set on creation, the cluster version is switched
to that edition. ||
|| shard_autoscaling_settings | **[ShardAutoscalingSettings](#yandex.cloud.mdb.redis.v1.ShardAutoscalingSettings)**

Shard autoscaling settings. When enabled, the cluster can automatically
add or delete shards based on resource utilization metrics. ||
|| monium_logs | **[MoniumLogs](#yandex.cloud.mdb.redis.v1.MoniumLogs)**

Monium logs shipping settings ||
|#

## RedisConfigSet5_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfigSet5_0}

#|
||Field | Description ||
|| effective_config | **[RedisConfig5_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0)**

Effective settings for a Valkey 5.0 cluster (a combination of settings
defined in `user_config` and `default_config`). ||
|| user_config | **[RedisConfig5_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0)**

User-defined settings for a Valkey 5.0 cluster. ||
|| default_config | **[RedisConfig5_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0)**

Default configuration for a Valkey 5.0 cluster. ||
|#

## RedisConfig5_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0}

Fields and structure of `RedisConfig` reflect Valkey configuration file
parameters.

#|
||Field | Description ||
|| maxmemory_policy | enum **MaxmemoryPolicy**

Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](/docs/managed-redis/concepts/instance-types).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `VOLATILE_LRU`: Try to remove less recently used (LRU) keys with `expire set`.
- `ALLKEYS_LRU`: Remove less recently used (LRU) keys.
- `VOLATILE_LFU`: Try to remove least frequently used (LFU) keys with `expire set`.
- `ALLKEYS_LFU`: Remove least frequently used (LFU) keys.
- `VOLATILE_RANDOM`: Try to remove keys with `expire set` randomly.
- `ALLKEYS_RANDOM`: Remove keys randomly.
- `VOLATILE_TTL`: Try to remove less recently used (LRU) keys with `expire set`
and shorter TTL first.
- `NOEVICTION`: Return errors when memory limit was reached and commands could require
more memory to be used. ||
|| timeout | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed.

Value must be greater than 0. ||
|| password | **string**

Authentication password.

The string length in characters must be 8-128. Value must match the regular expression ` [a-zA-Z0-9@=+?*.,!&#$^<>_-]{8,128} `. ||
|| databases | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of database buckets on a single redis-server process.

Value must be greater than 0. ||
|| slowlog_log_slower_than | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for logging slow requests to server in microseconds (log only slower than it).

The minimum value is 0. ||
|| slowlog_max_len | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Max slow requests number to log.

The minimum value is 0. ||
|| notify_keyspace_events | **string**

String setting for pub\sub functionality.

Value must match the regular expression ` [KEg$lshzxeAtm]{0,12} `. ||
|| client_output_buffer_limit_pubsub | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for pubsub operations. ||
|| client_output_buffer_limit_normal | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for clients. ||
|#

## ClientOutputBufferLimit {#yandex.cloud.mdb.redis.v1.config.RedisConfig5_0.ClientOutputBufferLimit}

#|
||Field | Description ||
|| hard_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Total limit in bytes.

The minimum value is 0. ||
|| soft_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit in bytes during certain time period.

The minimum value is 0. ||
|| soft_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Seconds for soft limit.

The minimum value is 0. ||
|#

## RedisConfigSet6_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfigSet6_0}

#|
||Field | Description ||
|| effective_config | **[RedisConfig6_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0)**

Effective settings for a Valkey 6.0 cluster (a combination of settings
defined in `user_config` and `default_config`). ||
|| user_config | **[RedisConfig6_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0)**

User-defined settings for a Valkey 6.0 cluster. ||
|| default_config | **[RedisConfig6_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0)**

Default configuration for a Valkey 6.0 cluster. ||
|#

## RedisConfig6_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0}

Fields and structure of `RedisConfig` reflect Valkey configuration file
parameters.

#|
||Field | Description ||
|| maxmemory_policy | enum **MaxmemoryPolicy**

Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](/docs/managed-redis/concepts/instance-types).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `VOLATILE_LRU`: Try to remove less recently used (LRU) keys with `expire set`.
- `ALLKEYS_LRU`: Remove less recently used (LRU) keys.
- `VOLATILE_LFU`: Try to remove least frequently used (LFU) keys with `expire set`.
- `ALLKEYS_LFU`: Remove least frequently used (LFU) keys.
- `VOLATILE_RANDOM`: Try to remove keys with `expire set` randomly.
- `ALLKEYS_RANDOM`: Remove keys randomly.
- `VOLATILE_TTL`: Try to remove less recently used (LRU) keys with `expire set`
and shorter TTL first.
- `NOEVICTION`: Return errors when memory limit was reached and commands could require
more memory to be used. ||
|| timeout | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed.

Value must be greater than 0. ||
|| password | **string**

Authentication password.

The string length in characters must be 8-128. Value must match the regular expression ` [a-zA-Z0-9@=+?*.,!&#$^<>_-]{8,128} `. ||
|| databases | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of database buckets on a single redis-server process.

Value must be greater than 0. ||
|| slowlog_log_slower_than | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for logging slow requests to server in microseconds (log only slower than it).

The minimum value is 0. ||
|| slowlog_max_len | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Max slow requests number to log.

The minimum value is 0. ||
|| notify_keyspace_events | **string**

String setting for pub\sub functionality.

Value must match the regular expression ` [KEg$lshzxeAtm]{0,13} `. ||
|| client_output_buffer_limit_pubsub | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for pubsub operations. ||
|| client_output_buffer_limit_normal | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for clients. ||
|#

## ClientOutputBufferLimit {#yandex.cloud.mdb.redis.v1.config.RedisConfig6_0.ClientOutputBufferLimit}

#|
||Field | Description ||
|| hard_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Total limit in bytes.

The minimum value is 0. ||
|| soft_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit in bytes during certain time period.

The minimum value is 0. ||
|| soft_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Seconds for soft limit.

The minimum value is 0. ||
|#

## RedisConfigSet6_2 {#yandex.cloud.mdb.redis.v1.config.RedisConfigSet6_2}

#|
||Field | Description ||
|| effective_config | **[RedisConfig6_2](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2)**

Effective settings for a Valkey 6.2 cluster (a combination of settings
defined in `user_config` and `default_config`). ||
|| user_config | **[RedisConfig6_2](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2)**

User-defined settings for a Valkey 6.2 cluster. ||
|| default_config | **[RedisConfig6_2](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2)**

Default configuration for a Valkey 6.2 cluster. ||
|#

## RedisConfig6_2 {#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2}

Fields and structure of `RedisConfig` reflect Valkey configuration file
parameters.

#|
||Field | Description ||
|| maxmemory_policy | enum **MaxmemoryPolicy**

Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](/docs/managed-redis/concepts/instance-types).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `VOLATILE_LRU`: Try to remove less recently used (LRU) keys with `expire set`.
- `ALLKEYS_LRU`: Remove less recently used (LRU) keys.
- `VOLATILE_LFU`: Try to remove least frequently used (LFU) keys with `expire set`.
- `ALLKEYS_LFU`: Remove least frequently used (LFU) keys.
- `VOLATILE_RANDOM`: Try to remove keys with `expire set` randomly.
- `ALLKEYS_RANDOM`: Remove keys randomly.
- `VOLATILE_TTL`: Try to remove less recently used (LRU) keys with `expire set`
and shorter TTL first.
- `NOEVICTION`: Return errors when memory limit was reached and commands could require
more memory to be used. ||
|| timeout | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed.

The minimum value is 0. ||
|| password | **string**

Authentication password.

The string length in characters must be 8-128. Value must match the regular expression ` [a-zA-Z0-9@=+?*.,!&#$^<>_-]{8,128} `. ||
|| databases | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of database buckets on a single redis-server process.

Value must be greater than 0. ||
|| slowlog_log_slower_than | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for logging slow requests to server in microseconds (log only slower than it).

The minimum value is 0. ||
|| slowlog_max_len | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Max slow requests number to log.

The minimum value is 0. ||
|| notify_keyspace_events | **string**

String setting for pub\sub functionality.

Value must match the regular expression ` [KEg$lshzxeAtm]{0,13} `. ||
|| client_output_buffer_limit_pubsub | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2.ClientOutputBufferLimit)**

Valkey connection output buffers limits for pubsub operations. ||
|| client_output_buffer_limit_normal | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2.ClientOutputBufferLimit)**

Valkey connection output buffers limits for clients. ||
|| maxmemory_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Valkey maxmemory percent

Acceptable values are 1 to 75, inclusive. ||
|#

## ClientOutputBufferLimit {#yandex.cloud.mdb.redis.v1.config.RedisConfig6_2.ClientOutputBufferLimit}

#|
||Field | Description ||
|| hard_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Total limit in bytes.

The minimum value is 0. ||
|| soft_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit in bytes during certain time period.

The minimum value is 0. ||
|| soft_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Seconds for soft limit.

The minimum value is 0. ||
|#

## RedisConfigSet7_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfigSet7_0}

#|
||Field | Description ||
|| effective_config | **[RedisConfig7_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0)**

Effective settings for a Valkey 7.0 cluster (a combination of settings
defined in `user_config` and `default_config`). ||
|| user_config | **[RedisConfig7_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0)**

User-defined settings for a Valkey 7.0 cluster. ||
|| default_config | **[RedisConfig7_0](#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0)**

Default configuration for a Valkey 7.0 cluster. ||
|#

## RedisConfig7_0 {#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0}

Fields and structure of `RedisConfig` reflect Valkey configuration file
parameters.

#|
||Field | Description ||
|| maxmemory_policy | enum **MaxmemoryPolicy**

Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](/docs/managed-redis/concepts/instance-types).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `VOLATILE_LRU`: Try to remove less recently used (LRU) keys with `expire set`.
- `ALLKEYS_LRU`: Remove less recently used (LRU) keys.
- `VOLATILE_LFU`: Try to remove least frequently used (LFU) keys with `expire set`.
- `ALLKEYS_LFU`: Remove least frequently used (LFU) keys.
- `VOLATILE_RANDOM`: Try to remove keys with `expire set` randomly.
- `ALLKEYS_RANDOM`: Remove keys randomly.
- `VOLATILE_TTL`: Try to remove less recently used (LRU) keys with `expire set`
and shorter TTL first.
- `NOEVICTION`: Return errors when memory limit was reached and commands could require
more memory to be used. ||
|| timeout | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed.

The minimum value is 0. ||
|| password | **string**

Authentication password.

The string length in characters must be 8-128. Value must match the regular expression ` [a-zA-Z0-9@=+?*.,!&#$^<>_-]{8,128} `. ||
|| databases | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of database buckets on a single redis-server process.

Value must be greater than 0. ||
|| slowlog_log_slower_than | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for logging slow requests to server in microseconds (log only slower than it).

The minimum value is 0. ||
|| slowlog_max_len | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Max slow requests number to log.

The minimum value is 0. ||
|| notify_keyspace_events | **string**

String setting for pub\sub functionality.

Value must match the regular expression ` [KEg$lshzxeAtm]{0,13} `. ||
|| client_output_buffer_limit_pubsub | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for pubsub operations. ||
|| client_output_buffer_limit_normal | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0.ClientOutputBufferLimit)**

Valkey connection output buffers limits for clients. ||
|| maxmemory_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Valkey maxmemory percent

Acceptable values are 1 to 75, inclusive. ||
|#

## ClientOutputBufferLimit {#yandex.cloud.mdb.redis.v1.config.RedisConfig7_0.ClientOutputBufferLimit}

#|
||Field | Description ||
|| hard_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Total limit in bytes.

The minimum value is 0. ||
|| soft_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit in bytes during certain time period.

The minimum value is 0. ||
|| soft_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Seconds for soft limit.

The minimum value is 0. ||
|#

## Resources {#yandex.cloud.mdb.redis.v1.Resources}

#|
||Field | Description ||
|| resource_preset_id | **string**

ID of the preset for computational resources available to a host (CPU, memory etc.).
To get the list of available presets, use a [ResourcePresetService.List](/docs/managed-redis/api-ref/grpc/ResourcePreset/list#List) request;
presets are also listed in the [documentation](/docs/managed-redis/concepts/instance-types). ||
|| disk_size | **int64**

Volume of the storage available to a host, in bytes. ||
|| disk_type_id | **string**

Type of the storage environment for the host.
Possible values:
* network-ssd - network SSD drive,
* local-ssd - local SSD storage. ||
|#

## Access {#yandex.cloud.mdb.redis.v1.Access}

#|
||Field | Description ||
|| data_lens | **bool**

Allow access for DataLens ||
|| web_sql | **bool**

Allow access for Web SQL. ||
|#

## RedisConfigSet {#yandex.cloud.mdb.redis.v1.config.RedisConfigSet}

#|
||Field | Description ||
|| effective_config | **[RedisConfig](#yandex.cloud.mdb.redis.v1.config.RedisConfig)**

Effective settings for a Valkey cluster (a combination of settings
defined in `user_config` and `default_config`). ||
|| user_config | **[RedisConfig](#yandex.cloud.mdb.redis.v1.config.RedisConfig)**

User-defined settings for a Valkey cluster. ||
|| default_config | **[RedisConfig](#yandex.cloud.mdb.redis.v1.config.RedisConfig)**

Default configuration for a Valkey cluster. ||
|#

## RedisConfig {#yandex.cloud.mdb.redis.v1.config.RedisConfig}

Fields and structure of `RedisConfig` reflect Valkey configuration file
parameters.

#|
||Field | Description ||
|| maxmemory_policy | enum **MaxmemoryPolicy**

Valkey key eviction policy for a dataset that reaches maximum memory,
available to the host. Valkey maxmemory setting depends on Managed
Service for Valkey [host class](/docs/managed-redis/concepts/instance-types).
All policies are described in detail in [Redis documentation](https://redis.io/topics/lru-cache).

- `VOLATILE_LRU`: Try to remove less recently used (LRU) keys with `expire set`.
- `ALLKEYS_LRU`: Remove less recently used (LRU) keys.
- `VOLATILE_LFU`: Try to remove least frequently used (LFU) keys with `expire set`.
- `ALLKEYS_LFU`: Remove least frequently used (LFU) keys.
- `VOLATILE_RANDOM`: Try to remove keys with `expire set` randomly.
- `ALLKEYS_RANDOM`: Remove keys randomly.
- `VOLATILE_TTL`: Try to remove less recently used (LRU) keys with `expire set`
and shorter TTL first.
- `NOEVICTION`: Return errors when memory limit was reached and commands could require
more memory to be used. ||
|| timeout | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time that Valkey keeps the connection open while the client is idle.
If no new command is sent during that time, the connection is closed. ||
|| password | **string**

Authentication password.

Value must match the regular expression ` [a-zA-Z0-9@=+?*.,!&#$^<>_%-]{0,128} `. ||
|| databases | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of database buckets on a single redis-server process.

Acceptable values are 1 to 2147483647, inclusive. ||
|| slowlog_log_slower_than | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for logging slow requests to server in microseconds (log only slower than it).

The minimum value is 10. ||
|| slowlog_max_len | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Max slow requests number to log.

The minimum value is 0. ||
|| notify_keyspace_events | **string**

String setting for pub\sub functionality.

Value must match the regular expression ` [KEg$lshzxeAtmdn]{0,15} `. ||
|| client_output_buffer_limit_pubsub | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig.ClientOutputBufferLimit)**

Valkey connection output buffers limits for pubsub operations. ||
|| client_output_buffer_limit_normal | **[ClientOutputBufferLimit](#yandex.cloud.mdb.redis.v1.config.RedisConfig.ClientOutputBufferLimit)**

Valkey connection output buffers limits for clients. ||
|| maxmemory_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Share of the host RAM used as the Valkey maxmemory limit, in percent.

Acceptable values are 1 to 75, inclusive. ||
|| lua_time_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum time in milliseconds for Lua scripts, 0 - disabled mechanism

Acceptable values are 0 to 5000, inclusive. ||
|| repl_backlog_size_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Replication backlog size as a percentage of the host RAM.

Acceptable values are 1 to 75, inclusive. ||
|| cluster_require_full_coverage | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Controls whether all hash slots must be covered by nodes. ||
|| cluster_allow_reads_when_down | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows read operations when cluster is down. ||
|| cluster_allow_pubsubshard_when_down | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Permits Pub/Sub shard operations when cluster is down. ||
|| lfu_decay_time | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The time, in minutes, that must elapse in order for the key counter to be divided by two (or decremented if it has a value less <= 10).

Acceptable values are 0 to 100000, inclusive. ||
|| lfu_log_factor | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Determines how the frequency counter represents key hits.

Acceptable values are 0 to 1000, inclusive. ||
|| turn_before_switchover | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows to turn before switchover in RDSync ||
|| allow_data_loss | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows some data to be lost in favor of faster switchover/restart ||
|| use_luajit | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Use JIT for lua scripts and functions ||
|| io_threads_allowed | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allow valkey to use io-threads. When enabled, the number of threads is
derived from the host class; when disabled, a single thread is used. ||
|| zset_max_listpack_entries | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max number of entries in zset before conversion from memory-efficient listpack to CPU-efficient hash table and skiplist.

Acceptable values are 32 to 2048, inclusive. ||
|| aof_max_size_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

AOF maximum size as a percentage of the host disk size.

Acceptable values are 1 to 99, inclusive. ||
|| activedefrag | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enable active (online) memory defragmentation ||
|| audit_log | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enable/disable audit logs for Valkey ||
|| rebalance_enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables automatic slot rebalancing when shards are added or deleted. ||
|| hash_max_listpack_entries | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max number of entries in hash before conversion from memory-efficient listpack to CPU-efficient hash table.

Acceptable values are 0 to 2048, inclusive. ||
|| hash_max_listpack_value | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max value size in hash before conversion from memory-efficient listpack to CPU-efficient hash table.

Acceptable values are 0 to 2048, inclusive. ||
|| list_max_listpack_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max size of a listpack in list before creating a new listpack node. ||
|| set_max_listpack_entries | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max number of entries in set before conversion from memory-efficient listpack to CPU-efficient hash table.

Acceptable values are 0 to 2048, inclusive. ||
|| set_max_listpack_value | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max value size in set before conversion from memory-efficient listpack to CPU-efficient hash table.

Acceptable values are 0 to 2048, inclusive. ||
|| zset_max_listpack_value | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls max value size in zset before conversion from memory-efficient listpack to CPU-efficient hash table and skiplist.

Acceptable values are 0 to 2048, inclusive. ||
|| prefer_forkless | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Prefer forkless RDB saves and full replication syncs when eligible (Valkey 9.2+).
Disabled by default. Enabling reserves four additional bytes per key. Changing this setting requires a restart. ||
|#

## ClientOutputBufferLimit {#yandex.cloud.mdb.redis.v1.config.RedisConfig.ClientOutputBufferLimit}

#|
||Field | Description ||
|| hard_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Total limit in bytes.

The minimum value is 0. ||
|| soft_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit in bytes during certain time period.

The minimum value is 0. ||
|| soft_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Seconds for soft limit.

The minimum value is 0. ||
|#

## DiskSizeAutoscaling {#yandex.cloud.mdb.redis.v1.DiskSizeAutoscaling}

#|
||Field | Description ||
|| planned_usage_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Amount of used storage for automatic disk scaling in the maintenance window, 0 means disabled, in percent.

Acceptable values are 0 to 100, inclusive. ||
|| emergency_usage_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Amount of used storage for immediately  automatic disk scaling, 0 means disabled, in percent.

Acceptable values are 0 to 100, inclusive. ||
|| disk_size_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit on how large the storage for database instances can automatically grow, in bytes. ||
|#

## ValkeyModules {#yandex.cloud.mdb.redis.v1.ValkeyModules}

Settings of the modules that extend the server with additional data types
and commands.

#|
||Field | Description ||
|| valkey_search | **[ValkeySearch](#yandex.cloud.mdb.redis.v1.ValkeySearch)**

valkey-search module settings: vector and full-text search. ||
|| valkey_json | **[ValkeyJson](#yandex.cloud.mdb.redis.v1.ValkeyJson)**

valkey-json module settings: the JSON data type and commands. ||
|| valkey_bloom | **[ValkeyBloom](#yandex.cloud.mdb.redis.v1.ValkeyBloom)**

valkey-bloom module settings: probabilistic data structures. ||
|#

## ValkeySearch {#yandex.cloud.mdb.redis.v1.ValkeySearch}

#|
||Field | Description ||
|| enabled | **bool**

Enable valkey-search module ||
|| reader_threads | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls the amount of threads executing queries.

The minimum value is 0. ||
|| writer_threads | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Controls the amount of threads processing index mutations.

The minimum value is 0. ||
|| version | **string**

Module version ||
|#

## ValkeyJson {#yandex.cloud.mdb.redis.v1.ValkeyJson}

#|
||Field | Description ||
|| enabled | **bool**

Enable valkey-json module ||
|| version | **string**

Module version ||
|#

## ValkeyBloom {#yandex.cloud.mdb.redis.v1.ValkeyBloom}

#|
||Field | Description ||
|| enabled | **bool**

Enable valkey-bloom module ||
|| version | **string**

Module version ||
|#

## ShardAutoscalingSettings {#yandex.cloud.mdb.redis.v1.ShardAutoscalingSettings}

#|
||Field | Description ||
|| enabled | **bool**

Whether shard autoscaling is enabled for the cluster.
When enabled, at least one of the thresholds must have a non-zero
[ShardAutoscalingThreshold.up_threshold](#yandex.cloud.mdb.redis.v1.ShardAutoscalingThreshold). ||
|| min_shards | **int64**

Minimum number of shards the cluster can scale down to.
Zero means unspecified; the API requires a positive value when autoscaling is enabled.

The minimum value is 0. ||
|| max_shards | **int64**

Maximum number of shards the cluster can scale up to.
Must be greater than or equal to `min_shards` and must not exceed
the maximum number of shards allowed for the cluster.
Zero means unspecified; the API requires a positive value when autoscaling is enabled.

The minimum value is 0. ||
|| cpu_threshold | **[ShardAutoscalingThreshold](#yandex.cloud.mdb.redis.v1.ShardAutoscalingThreshold)**

CPU utilization threshold. ||
|| memory_threshold | **[ShardAutoscalingThreshold](#yandex.cloud.mdb.redis.v1.ShardAutoscalingThreshold)**

Memory utilization threshold. ||
|| network_threshold | **[ShardAutoscalingThreshold](#yandex.cloud.mdb.redis.v1.ShardAutoscalingThreshold)**

Network utilization threshold. ||
|#

## ShardAutoscalingThreshold {#yandex.cloud.mdb.redis.v1.ShardAutoscalingThreshold}

Utilization thresholds of a single metric used by shard autoscaling.

#|
||Field | Description ||
|| down_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for downscaling, in percent. Must be lower than `up_threshold`.

Acceptable values are 0 to 100, inclusive. ||
|| up_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Threshold for upscaling

Acceptable values are 0 to 100, inclusive. ||
|#

## MoniumLogs {#yandex.cloud.mdb.redis.v1.MoniumLogs}

#|
||Field | Description ||
|| enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Whether cluster logs are shipped to Monium. If not set, the installation default is used. ||
|| project | **string**

Monium project to ship cluster logs to. If empty, the default project is used.

The maximum string length in characters is 64. Value must match the regular expression ` [a-zA-Z0-9_.-]* `. ||
|#

## MaintenanceWindow {#yandex.cloud.mdb.redis.v1.MaintenanceWindow}

A maintenance window settings.

#|
||Field | Description ||
|| anytime | **[AnytimeMaintenanceWindow](#yandex.cloud.mdb.redis.v1.AnytimeMaintenanceWindow)**

Maintenance operation can be scheduled anytime.

Includes only one of the fields `anytime`, `weekly_maintenance_window`.

The maintenance policy in effect. ||
|| weekly_maintenance_window | **[WeeklyMaintenanceWindow](#yandex.cloud.mdb.redis.v1.WeeklyMaintenanceWindow)**

Maintenance operation can be scheduled on a weekly basis.

Includes only one of the fields `anytime`, `weekly_maintenance_window`.

The maintenance policy in effect. ||
|#

## AnytimeMaintenanceWindow {#yandex.cloud.mdb.redis.v1.AnytimeMaintenanceWindow}

#|
||Field | Description ||
|| Empty | > ||
|#

## WeeklyMaintenanceWindow {#yandex.cloud.mdb.redis.v1.WeeklyMaintenanceWindow}

Weelky maintenance window settings.

#|
||Field | Description ||
|| day | enum **WeekDay**

Day of the week (in `DDD` format).

- `MON`: Monday.
- `TUE`: Tuesday.
- `WED`: Wednesday.
- `THU`: Thursday.
- `FRI`: Friday.
- `SAT`: Saturday.
- `SUN`: Sunday. ||
|| hour | **int64**

Hour of the day in UTC (in `HH` format).

Acceptable values are 1 to 24, inclusive. ||
|#

## MaintenanceOperation {#yandex.cloud.mdb.redis.v1.MaintenanceOperation}

A planned maintenance operation.

#|
||Field | Description ||
|| info | **string**

Information about this maintenance operation.

The maximum string length in characters is 256. ||
|| delayed_until | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Time until which this maintenance operation is delayed. ||
|#

## MaintenanceWindows {#yandex.cloud.mdb.v1.MaintenanceWindows}

Maintenance windows shared by all managed database services.

#|
||Field | Description ||
|| anytime | **[AnytimeMaintenanceWindow](#yandex.cloud.mdb.v1.AnytimeMaintenanceWindow)**

Maintenance operations can be scheduled anytime.

Includes only one of the fields `anytime`, `weekly_maintenance_schedule`. ||
|| weekly_maintenance_schedule | **[WeeklyMaintenanceSchedule](#yandex.cloud.mdb.v1.WeeklyMaintenanceSchedule)**

Maintenance operations can be scheduled during the specified weekly slots.

Includes only one of the fields `anytime`, `weekly_maintenance_schedule`. ||
|#

## AnytimeMaintenanceWindow {#yandex.cloud.mdb.v1.AnytimeMaintenanceWindow}

#|
||Field | Description ||
|| Empty | > ||
|#

## WeeklyMaintenanceSchedule {#yandex.cloud.mdb.v1.WeeklyMaintenanceSchedule}

#|
||Field | Description ||
|| slots[] | **[MaintenanceWindowSlot](#yandex.cloud.mdb.v1.MaintenanceWindowSlot)**

Weekly time slots during which maintenance operations can be scheduled.
At least one slot is required.

The number of elements must be greater than 0. ||
|#

## MaintenanceWindowSlot {#yandex.cloud.mdb.v1.MaintenanceWindowSlot}

#|
||Field | Description ||
|| day | enum **DayOfWeek**

Day of the week.

- `MONDAY`: The day-of-week of Monday.
- `TUESDAY`: The day-of-week of Tuesday.
- `WEDNESDAY`: The day-of-week of Wednesday.
- `THURSDAY`: The day-of-week of Thursday.
- `FRIDAY`: The day-of-week of Friday.
- `SATURDAY`: The day-of-week of Saturday.
- `SUNDAY`: The day-of-week of Sunday. ||
|| start_time | **[google.type.TimeOfDay](https://github.com/googleapis/googleapis/blob/master/google/type/timeofday.proto)**

Required field. Start time in UTC. ||
|| duration | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Required field. Slot duration. ||
|| allow_temporary_unavailability | **bool**

Allows maintenance operations that may cause temporary write unavailability. ||
|#