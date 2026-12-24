---
editable: false
alternate:
  - href: en/storedoc/api-ref/grpc/Cluster/list.md
    type: text/markdown
    title: Markdown version
---

# Managed Service for MongoDB API, gRPC: ClusterService.List

Retrieves the list of StoreDoc Cluster resources that belong
to the specified folder.

## gRPC request

**rpc List ([ListClustersRequest](#yandex.cloud.mdb.mongodb.v1.ListClustersRequest)) returns ([ListClustersResponse](#yandex.cloud.mdb.mongodb.v1.ListClustersResponse))**

## ListClustersRequest {#yandex.cloud.mdb.mongodb.v1.ListClustersRequest}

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

Required field. ID of the folder to list StoreDoc clusters in.
To get the folder ID, use a [yandex.cloud.resourcemanager.v1.FolderService.List](/docs/resource-manager/api-ref/grpc/Folder/list#List) request.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return. If the number of available
results is larger than `page_size`, the service returns a [ListClustersResponse.next_page_token](#yandex.cloud.mdb.mongodb.v1.ListClustersResponse)
that can be used to get the next page of results in subsequent list requests.
Acceptable values are 0 to 1000, inclusive. Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. To get the next page of results, set `page_token`
to the [ListClustersResponse.next_page_token](#yandex.cloud.mdb.mongodb.v1.ListClustersResponse) returned by the previous list request.

The maximum string length in characters is 100. ||
|| filter | **string**

A filter expression that filters resources listed in the response.
The expression must specify:
1. The field name. Currently you can only use filtering with the [Cluster.name](#yandex.cloud.mdb.mongodb.v1.Cluster) field.
2. An `=` operator.
3. The value in double quotes (`"`). Must be 1-63 characters long and match the regular expression `[a-zA-Z0-9_-]+`.

The maximum string length in characters is 1000. ||
|#

## ListClustersResponse {#yandex.cloud.mdb.mongodb.v1.ListClustersResponse}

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
        "feature_compatibility_version": "string",
        // Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`
        "mongodb_3_6": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "enabled": "google.protobuf.BoolValue",
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "enabled": "google.protobuf.BoolValue",
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "enabled": "google.protobuf.BoolValue",
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_4_0": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_4_2": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_4_4": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_5_0": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_6_0": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_4_4_enterprise": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_5_0_enterprise": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "mongodb_6_0_enterprise": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        // end of the list of possible fields
        "backup_window_start": "google.type.TimeOfDay",
        "backup_retain_period_days": "google.protobuf.Int64Value",
        "performance_diagnostics": {
          "profiling_enabled": "bool"
        },
        "access": {
          "data_lens": "bool",
          "web_sql": "bool",
          "data_transfer": "bool"
        },
        "mongodb_config": {
          "mongod": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value",
                  "flow_control_target_lag_seconds": "google.protobuf.Int64Value",
                  "flow_control_warn_threshold_seconds": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_delay_ms": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_size": "google.protobuf.Int64Value",
                  "orphan_cleanup_delay_secs": "google.protobuf.Int64Value",
                  "persisted_chunk_cache_update_max_batch_size": "google.protobuf.Int64Value",
                  "range_deleter_batch_delay_ms": "google.protobuf.Int64Value",
                  "range_deleter_batch_size": "google.protobuf.Int64Value",
                  "mirror_reads": {
                    "sampling_rate": "google.protobuf.DoubleValue",
                    "max_time_ms": "google.protobuf.Int64Value"
                  },
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "allow_disk_use_by_default": "google.protobuf.BoolValue"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue",
                "change_stream_options": {
                  "pre_and_post_images": {
                    "expire_after_seconds": "google.protobuf.Int64Value"
                  }
                }
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value",
                  "flow_control_target_lag_seconds": "google.protobuf.Int64Value",
                  "flow_control_warn_threshold_seconds": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_delay_ms": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_size": "google.protobuf.Int64Value",
                  "orphan_cleanup_delay_secs": "google.protobuf.Int64Value",
                  "persisted_chunk_cache_update_max_batch_size": "google.protobuf.Int64Value",
                  "range_deleter_batch_delay_ms": "google.protobuf.Int64Value",
                  "range_deleter_batch_size": "google.protobuf.Int64Value",
                  "mirror_reads": {
                    "sampling_rate": "google.protobuf.DoubleValue",
                    "max_time_ms": "google.protobuf.Int64Value"
                  },
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "allow_disk_use_by_default": "google.protobuf.BoolValue"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue",
                "change_stream_options": {
                  "pre_and_post_images": {
                    "expire_after_seconds": "google.protobuf.Int64Value"
                  }
                }
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    },
                    "collection_config": {
                      "block_compressor": "Compressor"
                    },
                    "index_config": {
                      "prefix_compression": "google.protobuf.BoolValue"
                    }
                  },
                  "journal": {
                    "commit_interval": "google.protobuf.Int64Value"
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "security": {
                  "enable_encryption": "google.protobuf.BoolValue",
                  "kmip": {
                    "server_name": "string",
                    "port": "google.protobuf.Int64Value",
                    "server_ca": "string",
                    "client_certificate": "string",
                    "key_identifier": "string"
                  }
                },
                "audit_log": {
                  "filter": "string",
                  "runtime_configuration": "google.protobuf.BoolValue"
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "min_snapshot_history_window_in_seconds": "google.protobuf.Int64Value",
                  "flow_control_target_lag_seconds": "google.protobuf.Int64Value",
                  "flow_control_warn_threshold_seconds": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_delay_ms": "google.protobuf.Int64Value",
                  "migrate_clone_insertion_batch_size": "google.protobuf.Int64Value",
                  "orphan_cleanup_delay_secs": "google.protobuf.Int64Value",
                  "persisted_chunk_cache_update_max_batch_size": "google.protobuf.Int64Value",
                  "range_deleter_batch_delay_ms": "google.protobuf.Int64Value",
                  "range_deleter_batch_size": "google.protobuf.Int64Value",
                  "mirror_reads": {
                    "sampling_rate": "google.protobuf.DoubleValue",
                    "max_time_ms": "google.protobuf.Int64Value"
                  },
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "allow_disk_use_by_default": "google.protobuf.BoolValue"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue",
                "change_stream_options": {
                  "pre_and_post_images": {
                    "expire_after_seconds": "google.protobuf.Int64Value"
                  }
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongocfg": {
            "config": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongos": {
            "config": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          },
          "mongoinfra": {
            "config_mongos": {
              "effective_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              },
              "user_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              },
              "default_config": {
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value",
                  "compression": {
                    "compressors": [
                      "Compressor"
                    ]
                  }
                },
                "set_parameter": {
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "read_hedging_mode": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_max_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_connecting": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_replica_set_matching": "google.protobuf.StringValue",
                  "sharding_task_executor_pool_host_timeout_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_requirement_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_refresh_timeout_ms": "google.protobuf.Int64Value",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup": "google.protobuf.BoolValue",
                  "warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_max_size_for_config_servers": "google.protobuf.Int64Value",
                  "sharding_task_executor_pool_min_size_for_config_servers": "google.protobuf.Int64Value",
                  "redact_client_log_data": "google.protobuf.BoolValue",
                  "heartbeat_frequency_ms": "google.protobuf.Int64Value"
                },
                "audit_log": {
                  "filter": "string"
                },
                "chunk_size": "google.protobuf.Int64Value",
                "operation_profiling": {
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "slow_op_sample_rate": "google.protobuf.DoubleValue",
                  "filter": "string"
                },
                "balancer_config": {
                  "secondary_throttle": {
                    "enabled": "google.protobuf.BoolValue",
                    "write_concern": {
                      "nodes": "google.protobuf.Int64Value",
                      "majority": "google.protobuf.BoolValue",
                      "journal": "google.protobuf.BoolValue",
                      "timeout_ms": "google.protobuf.Int64Value"
                    }
                  },
                  "wait_for_delete": "google.protobuf.BoolValue",
                  "attempt_to_balance_jumbo_chunks": "google.protobuf.BoolValue"
                },
                "replication": {
                  "local_ping_threshold_ms": "google.protobuf.Int64Value"
                }
              }
            },
            "config_mongocfg": {
              "effective_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              },
              "user_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              },
              "default_config": {
                "storage": {
                  "wired_tiger": {
                    "engine_config": {
                      "cache_size_gb": "google.protobuf.DoubleValue",
                      "cache_size": "google.protobuf.DoubleValue"
                    }
                  }
                },
                "operation_profiling": {
                  "mode": "Mode",
                  "slow_op_threshold": "google.protobuf.Int64Value",
                  "filter": "string"
                },
                "net": {
                  "max_incoming_connections": "google.protobuf.Int64Value"
                },
                "set_parameter": {
                  "enable_flow_control": "google.protobuf.BoolValue",
                  "audit_authorization_success": "google.protobuf.BoolValue",
                  "redact_client_log_data": "google.protobuf.BoolValue"
                },
                "audit_log": {
                  "filter": "string"
                },
                "oplog": {
                  "max_size_percent": "google.protobuf.Int64Value",
                  "min_retention_hours": "google.protobuf.DoubleValue"
                },
                "chaining_allowed": "google.protobuf.BoolValue"
              }
            },
            "resources": {
              "resource_preset_id": "string",
              "disk_size": "int64",
              "disk_type_id": "string"
            },
            "disk_size_autoscaling": {
              "planned_usage_threshold": "google.protobuf.Int64Value",
              "emergency_usage_threshold": "google.protobuf.Int64Value",
              "disk_size_limit": "google.protobuf.Int64Value"
            }
          }
        },
        "full_version": "string",
        "autocompact_config": {
          "enabled": "bool",
          "target_free_space": "google.protobuf.Int64Value",
          "bloat_percent": "google.protobuf.DoubleValue",
          "compaction_type": "CompactionType"
        },
        "balancer_enabled": "bool",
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
      "deletion_protection": "bool",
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
|| clusters[] | **[Cluster](#yandex.cloud.mdb.mongodb.v1.Cluster)**

List of StoreDoc Cluster resources. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests. If the number of results
is larger than [ListClustersRequest.page_size](#yandex.cloud.mdb.mongodb.v1.ListClustersRequest), use the `next_page_token` as the value
for the [ListClustersRequest.page_token](#yandex.cloud.mdb.mongodb.v1.ListClustersRequest) parameter in the next list request. Each subsequent
list request will have its own `next_page_token` to continue paging through the results. ||
|#

## Cluster {#yandex.cloud.mdb.mongodb.v1.Cluster}

A managed StoreDoc cluster. For more information, see the [documentation](/docs/managed-mongodb/concepts).

#|
||Field | Description ||
|| id | **string**

ID of the StoreDoc cluster.
This ID is assigned by MDB at creation time. ||
|| folder_id | **string**

ID of the folder that the StoreDoc cluster belongs to. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. ||
|| name | **string**

Name of the StoreDoc cluster.
The name is unique within the folder. 1-63 characters long. ||
|| description | **string**

Description of the StoreDoc cluster. 0-256 characters long. ||
|| labels | **object** (map<**string**, **string**>)

Custom labels for the StoreDoc cluster as `` key:value `` pairs. Maximum 64 per resource. ||
|| environment | enum **Environment**

Deployment environment of the StoreDoc cluster.

- `PRODUCTION`: Stable environment with a conservative update policy: only hotfixes
are applied during regular maintenance.
- `PRESTABLE`: Environment with more aggressive update policy: new versions
are rolled out irrespective of backward compatibility. ||
|| monitoring[] | **[Monitoring](#yandex.cloud.mdb.mongodb.v1.Monitoring)**

Description of monitoring systems relevant to the StoreDoc cluster. ||
|| config | **[ClusterConfig](#yandex.cloud.mdb.mongodb.v1.ClusterConfig)**

Configuration of the StoreDoc cluster. ||
|| network_id | **string**

ID of the network that the cluster belongs to. ||
|| health | enum **Health**

Aggregated cluster health.

- `HEALTH_UNKNOWN`: State of the cluster is unknown ([Host.health](/docs/managed-mongodb/api-ref/grpc/Cluster/listHosts#yandex.cloud.mdb.mongodb.v1.Host) for every host in the cluster is UNKNOWN).
- `ALIVE`: Cluster is alive and well ([Host.health](/docs/managed-mongodb/api-ref/grpc/Cluster/listHosts#yandex.cloud.mdb.mongodb.v1.Host) for every host in the cluster is ALIVE).
- `DEAD`: Cluster is inoperable ([Host.health](/docs/managed-mongodb/api-ref/grpc/Cluster/listHosts#yandex.cloud.mdb.mongodb.v1.Host) for every host in the cluster is DEAD).
- `DEGRADED`: Cluster is working below capacity ([Host.health](/docs/managed-mongodb/api-ref/grpc/Cluster/listHosts#yandex.cloud.mdb.mongodb.v1.Host) for at least one host in the cluster is not ALIVE). ||
|| status | enum **Status**

Current state of the cluster.

- `STATUS_UNKNOWN`: Cluster state is unknown.
- `CREATING`: Cluster is being created.
- `RUNNING`: Cluster is running normally.
- `ERROR`: Cluster encountered a problem and cannot operate.
- `UPDATING`: Cluster is being updated.
- `STOPPING`: Cluster is stopping.
- `STOPPED`: Cluster stopped.
- `STARTING`: Cluster is starting. ||
|| sharded | **bool**

Indicates current sharding status of the cluster. ||
|| maintenance_window | **[MaintenanceWindow](#yandex.cloud.mdb.mongodb.v1.MaintenanceWindow)**

Deprecated. Use maintenance_windows instead.
Maintenance window for the cluster. ||
|| planned_operation | **[MaintenanceOperation](#yandex.cloud.mdb.mongodb.v1.MaintenanceOperation)**

Planned maintenance operation to be started for the cluster within the nearest `maintenance_window`. ||
|| security_group_ids[] | **string**

User security groups. ||
|| deletion_protection | **bool**

Deletion Protection inhibits deletion of the cluster ||
|| disk_encryption_key_id | **[google.protobuf.StringValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/string-value)**

ID of the key to encrypt cluster disks. ||
|| is_ha | **bool**

Indicates whether the cluster topology is highly available as defined by the Yandex Cloud SLA for managed databases. ||
|| maintenance_windows | **[MaintenanceWindows](#yandex.cloud.mdb.v1.MaintenanceWindows)**

Maintenance windows. ||
|#

## Monitoring {#yandex.cloud.mdb.mongodb.v1.Monitoring}

Monitoring system.

#|
||Field | Description ||
|| name | **string**

Name of the monitoring system. ||
|| description | **string**

Description of the monitoring system. ||
|| link | **string**

Link to the monitoring system charts for the StoreDoc cluster. ||
|#

## ClusterConfig {#yandex.cloud.mdb.mongodb.v1.ClusterConfig}

#|
||Field | Description ||
|| version | **string**

Version of StoreDoc server software. Possible values: `7.0`, `8.0`. ||
|| feature_compatibility_version | **string**

StoreDoc feature compatibility version. See usage details in [MongoDB documentation](https://docs.mongodb.com/manual/reference/command/setFeatureCompatibilityVersion/).
Possible values:
* `7.0` - persist data compatibility for version 7.0. After setting this option the data will not be compatible with 6.0 or lower.
* `8.0` - persist data compatibility for version 8.0. After setting this option the data will not be compatible with 7.0 or lower. ||
|| mongodb_3_6 | **[Mongodb3_6](#yandex.cloud.mdb.mongodb.v1.Mongodb3_6)**

Configuration and resource allocation for a StoreDoc 3.6 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_4_0 | **[Mongodb4_0](#yandex.cloud.mdb.mongodb.v1.Mongodb4_0)**

Configuration and resource allocation for a StoreDoc 4.0 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_4_2 | **[Mongodb4_2](#yandex.cloud.mdb.mongodb.v1.Mongodb4_2)**

Configuration and resource allocation for a StoreDoc 4.2 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_4_4 | **[Mongodb4_4](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4)**

Configuration and resource allocation for a StoreDoc 4.4 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_5_0 | **[Mongodb5_0](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0)**

Configuration and resource allocation for a StoreDoc 5.0 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_6_0 | **[Mongodb6_0](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0)**

Configuration and resource allocation for a StoreDoc 6.0 cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_4_4_enterprise | **[Mongodb4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise)**

Configuration and resource allocation for a StoreDoc 4.4 Enterprise cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_5_0_enterprise | **[Mongodb5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise)**

Configuration and resource allocation for a StoreDoc 5.0 Enterprise cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| mongodb_6_0_enterprise | **[Mongodb6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise)**

Configuration and resource allocation for a StoreDoc 6.0 Enterprise cluster.
Deprecated. Use `mongodb_config` instead.

Includes only one of the fields `mongodb_3_6`, `mongodb_4_0`, `mongodb_4_2`, `mongodb_4_4`, `mongodb_5_0`, `mongodb_6_0`, `mongodb_4_4_enterprise`, `mongodb_5_0_enterprise`, `mongodb_6_0_enterprise`.

Configuration for StoreDoc servers in the cluster. ||
|| backup_window_start | **[google.type.TimeOfDay](https://github.com/googleapis/googleapis/blob/master/google/type/timeofday.proto)**

Time to start the daily backup, in the UTC timezone. ||
|| backup_retain_period_days | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Retain period of automatically created backup in days ||
|| performance_diagnostics | **[PerformanceDiagnosticsConfig](#yandex.cloud.mdb.mongodb.v1.PerformanceDiagnosticsConfig)**

Performance Diagnostic ||
|| access | **[Access](#yandex.cloud.mdb.mongodb.v1.Access)**

Access policy to DB ||
|| mongodb_config | **[Mongodb](#yandex.cloud.mdb.mongodb.v1.Mongodb)**

Configuration and resource allocation for a StoreDoc cluster. ||
|| full_version | **string**

Full version ||
|| autocompact_config | **[AutoCompactConfig](#yandex.cloud.mdb.mongodb.v1.AutoCompactConfig)**

AutoCompact config ||
|| balancer_enabled | **bool**

Whether balancing is enabled by the user. False for non-sharded clusters.
Output only; change through SetBalancerStatus. Maintenance may temporarily
pause balancing. ||
|| monium_logs | **[MoniumLogs](#yandex.cloud.mdb.mongodb.v1.MoniumLogs)**

Monium logs shipping settings ||
|#

## Mongodb3_6 {#yandex.cloud.mdb.mongodb.v1.Mongodb3_6}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 3.6 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 3.6 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 3.6 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 3.6 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet3_6](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet3_6)**

Configuration for a mongod 3.6 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to StoreDoc hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet3_6}

#|
||Field | Description ||
|| effective_config | **[MongodConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6)**

Effective mongod settings for a StoreDoc 3.6 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6)**

User-defined mongod settings for a StoreDoc 3.6 cluster. ||
|| default_config | **[MongodConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6)**

Default mongod configuration for a StoreDoc 3.6 cluster. ||
|#

## MongodConfig3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v3.6/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Network)**

`net` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v3.6/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v3.6/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v3.6/reference/glossary/#term-zlib) compression. ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Storage.Journal}

#|
||Field | Description ||
|| enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Whether the journal is enabled or disabled.
Possible values:
* true (default) - the journal is enabled.
* false - the journal is disabled. ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig3_6.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Resources {#yandex.cloud.mdb.mongodb.v1.Resources}

#|
||Field | Description ||
|| resource_preset_id | **string**

ID of the preset for computational resources available to a host (CPU, memory etc.).
All available presets are listed in the [documentation](/docs/managed-mongodb/concepts/instance-types). ||
|| disk_size | **int64**

Volume of the storage available to a host, in bytes. ||
|| disk_type_id | **string**

Type of the storage environment for the host.
Possible values:
* network-hdd - network HDD drive,
* network-ssd - network SSD drive,
* local-ssd - local SSD storage. ||
|#

## DiskSizeAutoscaling {#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling}

#|
||Field | Description ||
|| planned_usage_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Amount of used storage for automatic disk scaling in the maintenance window, 0 means disabled, in percent. ||
|| emergency_usage_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Amount of used storage for immediately  automatic disk scaling, 0 means disabled, in percent. ||
|| disk_size_limit | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Limit on how large the storage for database instances can automatically grow, in bytes. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet3_6](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet3_6)**

Configuration for mongocfg 3.6 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet3_6}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6)**

Effective mongocfg settings for a StoreDoc 3.6 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6)**

User-defined mongocfg settings for a StoreDoc 3.6 cluster. ||
|| default_config | **[MongoCfgConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6)**

Default mongocfg configuration for a StoreDoc 3.6 cluster. ||
|#

## MongoCfgConfig3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Operation profiling level. For details, see [MongoDB documentation](https://docs.mongodb.com/v3.6/tutorial/manage-the-database-profiler/).

- `OFF`: The profiler is off and does not collect any data. This is the default
profiler level.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v3.6/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig3_6.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of incoming connections.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet3_6](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet3_6)**

Configuration for mongos 3.6 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet3_6}

#|
||Field | Description ||
|| effective_config | **[MongosConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6)**

Effective settings for a StoreDoc 3.6 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6)**

User-defined settings for a StoreDoc 3.6 cluster. ||
|| default_config | **[MongosConfig3_6](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6)**

Default configuration for a StoreDoc 3.6 cluster. ||
|#

## MongosConfig3_6 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig3_6.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of incoming connections.

Acceptable values are 10 to 32768, inclusive. ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb3_6.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet3_6](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet3_6)**

Configuration for mongos of mongoinfra 3.6 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet3_6](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet3_6)**

Configuration for mongocfg of mongoinfra 3.6 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb4_0 {#yandex.cloud.mdb.mongodb.v1.Mongodb4_0}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 4.0 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 4.0 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 4.0 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 4.0 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet4_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_0)**

Configuration for mongod 4.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_0}

#|
||Field | Description ||
|| effective_config | **[MongodConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0)**

Effective mongod settings for a StoreDoc 4.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0)**

User-defined mongod settings for a StoreDoc 4.0 cluster. ||
|| default_config | **[MongodConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0)**

Default mongod configuration for a StoreDoc 4.0 cluster. ||
|#

## MongodConfig4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v4.0/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Network)**

`net` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v4.0/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.0/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.0/reference/glossary/#term-zlib) compression. ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet4_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_0)**

Configuration for mongocfg 4.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_0}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0)**

Effective mongocfg settings for a StoreDoc 4.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0)**

User-defined mongocfg settings for a StoreDoc 4.0 cluster. ||
|| default_config | **[MongoCfgConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0)**

Default mongocfg configuration for a StoreDoc 4.0 cluster. ||
|#

## MongoCfgConfig4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v4.0/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet4_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_0)**

Configuration for mongos 4.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_0}

#|
||Field | Description ||
|| effective_config | **[MongosConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0)**

Effective mongos settings for a StoreDoc 4.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0)**

User-defined mongos settings for a StoreDoc 4.0 cluster. ||
|| default_config | **[MongosConfig4_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0)**

Default mongos configuration for a StoreDoc 4.0 cluster. ||
|#

## MongosConfig4_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb4_0.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet4_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_0)**

Configuration for mongos of mongoinfra 4.0 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet4_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_0)**

Configuration for mongocfg of mongoinfra 4.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb4_2 {#yandex.cloud.mdb.mongodb.v1.Mongodb4_2}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 4.2 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 4.2 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 4.2 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 4.2 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet4_2](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_2)**

Configuration for mongod 4.2 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_2}

#|
||Field | Description ||
|| effective_config | **[MongodConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2)**

Effective mongod settings for a StoreDoc 4.2 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2)**

User-defined mongod settings for a StoreDoc 4.2 cluster. ||
|| default_config | **[MongodConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2)**

Default mongod configuration for a StoreDoc 4.2 cluster. ||
|#

## MongodConfig4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v4.2/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Network)**

`net` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.SetParameter)**

`replication` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v4.2/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_2.SetParameter}

#|
||Field | Description ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet4_2](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_2)**

Configuration for mongocfg 4.2 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_2}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2)**

Effective mongocfg settings for a StoreDoc 4.2 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2)**

User-defined mongocfg settings for a StoreDoc 4.2 cluster. ||
|| default_config | **[MongoCfgConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2)**

Default mongocfg configuration for a StoreDoc 4.2 cluster. ||
|#

## MongoCfgConfig4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v4.2/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_2.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet4_2](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_2)**

Configuration for mongos 4.2 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_2}

#|
||Field | Description ||
|| effective_config | **[MongosConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2)**

Effective mongos settings for a StoreDoc 4.2 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2)**

User-defined mongos settings for a StoreDoc 4.2 cluster. ||
|| default_config | **[MongosConfig4_2](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2)**

Default mongos configuration for a StoreDoc 4.2 cluster. ||
|#

## MongosConfig4_2 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_2.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb4_2.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet4_2](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_2)**

Configuration for mongos of mongoinfra 4.2 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet4_2](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_2)**

Configuration for mongocfg of mongoinfra 4.2 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb4_4 {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 4.4 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 4.4 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 4.4 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 4.4 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet4_4](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_4)**

Configuration for mongod 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_4}

#|
||Field | Description ||
|| effective_config | **[MongodConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4)**

Effective mongod settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4)**

User-defined mongod settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongodConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4)**

Default mongod configuration for a StoreDoc 4.4 cluster. ||
|#

## MongodConfig4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v4.4/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Network)**

`net` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.SetParameter)**

`replication` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v4.4/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.4/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.4/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.4/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4.SetParameter}

#|
||Field | Description ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet4_4](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4)**

Configuration for mongocfg 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4)**

Effective mongocfg settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4)**

User-defined mongocfg settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongoCfgConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4)**

Default mongocfg configuration for a StoreDoc 4.4 cluster. ||
|#

## MongoCfgConfig4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v4.4/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet4_4](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4)**

Configuration for mongos 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4}

#|
||Field | Description ||
|| effective_config | **[MongosConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4)**

Effective mongos settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4)**

User-defined mongos settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongosConfig4_4](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4)**

Default mongos configuration for a StoreDoc 4.4 cluster. ||
|#

## MongosConfig4_4 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet4_4](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4)**

Configuration for mongos of mongoinfra 4.4 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet4_4](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4)**

Configuration for mongocfg of mongoinfra 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb5_0 {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 5.0 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 5.0 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 5.0 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 5.0 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet5_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet5_0)**

Configuration for mongod 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet5_0}

#|
||Field | Description ||
|| effective_config | **[MongodConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0)**

Effective mongod settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0)**

User-defined mongod settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongodConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0)**

Default mongod configuration for a StoreDoc 5.0 cluster. ||
|#

## MongodConfig5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v5.0/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Network)**

`net` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.SetParameter)**

`SetParameter` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v5.0/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v5.0/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v5.0/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v5.0/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0.SetParameter}

#|
||Field | Description ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| min_snapshot_history_window_in_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The minimum time window in seconds for which the storage engine keeps the snapshot history.

The minimum value is 0. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet5_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0)**

Configuration for mongocfg 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0)**

Effective mongocfg settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0)**

User-defined mongocfg settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongoCfgConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0)**

Default mongocfg configuration for a StoreDoc 5.0 cluster. ||
|#

## MongoCfgConfig5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v5.0/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet5_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0)**

Configuration for mongos 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0}

#|
||Field | Description ||
|| effective_config | **[MongosConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0)**

Effective mongos settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0)**

User-defined mongos settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongosConfig5_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0)**

Default mongos configuration for a StoreDoc 5.0 cluster. ||
|#

## MongosConfig5_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet5_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0)**

Configuration for mongos of mongoinfra 5.0 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet5_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0)**

Configuration for mongocfg of mongoinfra 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb6_0 {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 6.0 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 6.0 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 6.0 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 6.0 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet6_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet6_0)**

Configuration for mongod 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet6_0}

#|
||Field | Description ||
|| effective_config | **[MongodConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0)**

Effective mongod settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0)**

User-defined mongod settings for a StoreDoc 6.0 cluster. ||
|| default_config | **[MongodConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0)**

Default mongod configuration for a StoreDoc 6.0 cluster. ||
|#

## MongodConfig6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v6.0/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Network)**

`net` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.SetParameter)**

`SetParameter` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v6.0/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v6.0/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v6.0/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v6.0/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0.SetParameter}

#|
||Field | Description ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| min_snapshot_history_window_in_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The minimum time window in seconds for which the storage engine keeps the snapshot history.

The minimum value is 0. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet6_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0)**

Configuration for mongocfg 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0)**

Effective mongocfg settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0)**

User-defined mongocfg settings for a StoreDoc 6.0 cluster. ||
|| default_config | **[MongoCfgConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0)**

Default mongocfg configuration for a StoreDoc 6.0 cluster. ||
|#

## MongoCfgConfig6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v6.0/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet6_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0)**

Configuration for mongos 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0}

#|
||Field | Description ||
|| effective_config | **[MongosConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0)**

Effective mongos settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0)**

User-defined mongos settings for a StoreDoc 6.0 cluster. ||
|| default_config | **[MongosConfig6_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0)**

Default mongos configuration for a StoreDoc 6.0 cluster. ||
|#

## MongosConfig6_0 {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet6_0](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0)**

Configuration for mongos of mongoinfra 6.0 hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet6_0](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0)**

Configuration for mongocfg of mongoinfra 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 4.4 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 4.4 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 4.4 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 4.4 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_4_enterprise)**

Configuration for mongod 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet4_4_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongodConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise)**

Effective mongod settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise)**

User-defined mongod settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongodConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise)**

Default mongod configuration for a StoreDoc 4.4 cluster. ||
|#

## MongodConfig4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v4.4/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Network)**

`net` section of mongod configuration. ||
|| security | **[Security](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Security)**

`security` section of mongod configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.AuditLog)**

`AuditLog` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.SetParameter)**

`SetParameter` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v4.4/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.4/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.4/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.4/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## Security {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Security}

#|
||Field | Description ||
|| enable_encryption | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

If encryption at rest should be enabled or not ||
|| kmip | **[KMIP](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Security.KMIP)**

`kmip` section of mongod security config ||
|#

## KMIP {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.Security.KMIP}

#|
||Field | Description ||
|| server_name | **string**

KMIP server name ||
|| port | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

KMIP server port ||
|| server_ca | **string**

KMIP Server CA ||
|| client_certificate | **string**

KMIP client certificate + private key (unencrypted) ||
|| key_identifier | **string**

KMIP Key identifier (if any) ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig4_4_enterprise.SetParameter}

#|
||Field | Description ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4_enterprise)**

Configuration for mongocfg 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise)**

Effective mongocfg settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise)**

User-defined mongocfg settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongoCfgConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise)**

Default mongocfg configuration for a StoreDoc 4.4 cluster. ||
|#

## MongoCfgConfig4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v4.4/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig4_4_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4_enterprise)**

Configuration for mongos 4.4 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongosConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise)**

Effective mongos settings for a StoreDoc 4.4 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise)**

User-defined mongos settings for a StoreDoc 4.4 cluster. ||
|| default_config | **[MongosConfig4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise)**

Default mongos configuration for a StoreDoc 4.4 cluster. ||
|#

## MongosConfig4_4_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig4_4_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb4_4_enterprise.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet4_4_enterprise)**

Configuration for mongos of mongoinfra 4.4 enterprise hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet4_4_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet4_4_enterprise)**

Configuration for mongocfg of mongoinfra 4.4 enterprise hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 5.0 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 5.0 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 5.0 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 5.0 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet5_0_enterprise)**

Configuration for mongod 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet5_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongodConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise)**

Effective mongod settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise)**

User-defined mongod settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongodConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise)**

Default mongod configuration for a StoreDoc 5.0 cluster. ||
|#

## MongodConfig5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v5.0/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Network)**

`net` section of mongod configuration. ||
|| security | **[Security](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Security)**

`security` section of mongod configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.AuditLog)**

`AuditLog` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.SetParameter)**

`SetParameter` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v5.0/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v5.0/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v5.0/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v5.0/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## Security {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Security}

#|
||Field | Description ||
|| enable_encryption | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

If encryption at rest should be enabled or not ||
|| kmip | **[KMIP](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Security.KMIP)**

`kmip` section of mongod security config ||
|#

## KMIP {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.Security.KMIP}

#|
||Field | Description ||
|| server_name | **string**

KMIP server name ||
|| port | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

KMIP server port ||
|| server_ca | **string**

KMIP Server CA ||
|| client_certificate | **string**

KMIP client certificate + private key (unencrypted) ||
|| key_identifier | **string**

KMIP Key identifier (if any) ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter ||
|| runtime_configuration | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows runtime configuration of audit filter and auditAuthorizationSuccess ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig5_0_enterprise.SetParameter}

#|
||Field | Description ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| min_snapshot_history_window_in_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The minimum time window in seconds for which the storage engine keeps the snapshot history.

The minimum value is 0. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0_enterprise)**

Configuration for mongocfg 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise)**

Effective mongocfg settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise)**

User-defined mongocfg settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongoCfgConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise)**

Default mongocfg configuration for a StoreDoc 5.0 cluster. ||
|#

## MongoCfgConfig5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v5.0/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig5_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0_enterprise)**

Configuration for mongos 5.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongosConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise)**

Effective mongos settings for a StoreDoc 5.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise)**

User-defined mongos settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongosConfig5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise)**

Default mongos configuration for a StoreDoc 5.0 cluster. ||
|#

## MongosConfig5_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig5_0_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb5_0_enterprise.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet5_0_enterprise)**

Configuration for mongos of mongoinfra 5.0 enterprise hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet5_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet5_0_enterprise)**

Configuration for mongocfg of mongoinfra 5.0 enterprise hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## Mongodb6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc 6.0 cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc 6.0 cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc 6.0 cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc 6.0 cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet6_0_enterprise)**

Configuration for mongod 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet6_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongodConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise)**

Effective mongod settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise)**

User-defined mongod settings for a StoreDoc 6.0 cluster. ||
|| default_config | **[MongodConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise)**

Default mongod configuration for a StoreDoc 6.0 cluster. ||
|#

## MongodConfig6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://docs.mongodb.com/v6.0/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Network)**

`net` section of mongod configuration. ||
|| security | **[Security](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Security)**

`security` section of mongod configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.AuditLog)**

`AuditLog` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.SetParameter)**

`SetParameter` section of mongod configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.Journal)**

Configuration of the StoreDoc [journal](https://docs.mongodb.com/v6.0/reference/glossary/#term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v6.0/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v6.0/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v6.0/reference/glossary/#term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## Security {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Security}

#|
||Field | Description ||
|| enable_encryption | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

If encryption at rest should be enabled or not ||
|| kmip | **[KMIP](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Security.KMIP)**

`kmip` section of mongod security config ||
|#

## KMIP {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.Security.KMIP}

#|
||Field | Description ||
|| server_name | **string**

KMIP server name ||
|| port | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

KMIP server port ||
|| server_ca | **string**

KMIP Server CA ||
|| client_certificate | **string**

KMIP client certificate + private key (unencrypted) ||
|| key_identifier | **string**

KMIP Key identifier (if any) ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter ||
|| runtime_configuration | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows runtime configuration of audit filter and auditAuthorizationSuccess ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig6_0_enterprise.SetParameter}

#|
||Field | Description ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/v4.2/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| min_snapshot_history_window_in_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The minimum time window in seconds for which the storage engine keeps the snapshot history.

The minimum value is 0. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0_enterprise)**

Configuration for mongocfg 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise)**

Effective mongocfg settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise)**

User-defined mongocfg settings for a StoreDoc 6.0 cluster. ||
|| default_config | **[MongoCfgConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise)**

Default mongocfg configuration for a StoreDoc 6.0 cluster. ||
|#

## MongoCfgConfig6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Network)**

`net` section of mongocfg configuration. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://docs.mongodb.com/v6.0/reference/configuration-options/#operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig6_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0_enterprise)**

Configuration for mongos 6.0 hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0_enterprise}

#|
||Field | Description ||
|| effective_config | **[MongosConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise)**

Effective mongos settings for a StoreDoc 6.0 cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise)**

User-defined mongos settings for a StoreDoc 5.0 cluster. ||
|| default_config | **[MongosConfig6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise)**

Default mongos configuration for a StoreDoc 5.0 cluster. ||
|#

## MongosConfig6_0_enterprise {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise.Network)**

Network settings for mongos. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig6_0_enterprise.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://docs.mongodb.com/v4.2/reference/glossary/#term-snappy) compression.
- `ZLIB`: The [zlib](https://docs.mongodb.com/v4.2/reference/glossary/#term-zlib) compression.
- `ZSTD`: The [zstd](https://docs.mongodb.com/v4.2/reference/glossary/#term-zstd) compression.
- `DISABLED`: No compression ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb6_0_enterprise.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet6_0_enterprise)**

Configuration for mongos of mongoinfra 6.0 enterprise hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet6_0_enterprise](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet6_0_enterprise)**

Configuration for mongocfg of mongoinfra 6.0 enterprise hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## PerformanceDiagnosticsConfig {#yandex.cloud.mdb.mongodb.v1.PerformanceDiagnosticsConfig}

#|
||Field | Description ||
|| profiling_enabled | **bool**

Whether profiling is enabled for the cluster. ||
|#

## Access {#yandex.cloud.mdb.mongodb.v1.Access}

#|
||Field | Description ||
|| data_lens | **bool**

Allow access for DataLens. ||
|| web_sql | **bool**

Allow access for Web SQL. ||
|| data_transfer | **bool**

Allow access for DataTransfer. ||
|#

## Mongodb {#yandex.cloud.mdb.mongodb.v1.Mongodb}

#|
||Field | Description ||
|| mongod | **[Mongod](#yandex.cloud.mdb.mongodb.v1.Mongodb.Mongod)**

Configuration and resource allocation for mongod in a StoreDoc cluster. ||
|| mongocfg | **[MongoCfg](#yandex.cloud.mdb.mongodb.v1.Mongodb.MongoCfg)**

Configuration and resource allocation for mongocfg in a StoreDoc cluster. ||
|| mongos | **[Mongos](#yandex.cloud.mdb.mongodb.v1.Mongodb.Mongos)**

Configuration and resource allocation for mongos in a StoreDoc cluster. ||
|| mongoinfra | **[MongoInfra](#yandex.cloud.mdb.mongodb.v1.Mongodb.MongoInfra)**

Configuration and resource allocation for mongoinfra (mongos+mongocfg) in a StoreDoc cluster. ||
|#

## Mongod {#yandex.cloud.mdb.mongodb.v1.Mongodb.Mongod}

#|
||Field | Description ||
|| config | **[MongodConfigSet](#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet)**

Configuration for mongod hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongod hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongodConfigSet {#yandex.cloud.mdb.mongodb.v1.config.MongodConfigSet}

#|
||Field | Description ||
|| effective_config | **[MongodConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig)**

Effective mongod settings for a StoreDoc cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongodConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig)**

User-defined mongod settings for a StoreDoc cluster. ||
|| default_config | **[MongodConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig)**

Default mongod configuration for a StoreDoc cluster. ||
|#

## MongodConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig}

Configuration of a mongod daemon. Supported options are a limited subset of all
options described in the [MongoDB documentation](https://www.mongodb.com/docs/manual/reference/configuration-options/).

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage)**

`storage` section of mongod configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.OperationProfiling)**

`operationProfiling` section of mongod configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Network)**

`net` section of mongod configuration. ||
|| security | **[Security](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Security)**

`security` section of mongod configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.AuditLog)**

`AuditLog` section of mongod configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.SetParameter)**

`SetParameter` section of mongod configuration. ||
|| oplog | **[Oplog](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Oplog)**

`Oplog` section of mongod configuration. ||
|| chaining_allowed | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Chained replication setting ||
|| change_stream_options | **[ChangeStreamOptions](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.ChangeStreamOptions)**

Change stream settings. ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|| journal | **[Journal](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.Journal)**

Configuration of the StoreDoc [journal](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-journal). ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|| collection_config | **[CollectionConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.CollectionConfig)**

Collection configuration for WiredTiger. ||
|| index_config | **[IndexConfig](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.IndexConfig)**

Index configuration for WiredTiger ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|| cache_size | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data in percents.

Acceptable values are 0 to 90, inclusive. ||
|#

## CollectionConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.CollectionConfig}

#|
||Field | Description ||
|| block_compressor | enum **Compressor**

Default type of compression to use for collection data.

- `NONE`: No compression.
- `SNAPPY`: The [Snappy](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-snappy) compression.
- `ZLIB`: The [zlib](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zlib) compression.
- `ZSTD`: The [zstd](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zstd) compression. ||
|#

## IndexConfig {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.WiredTiger.IndexConfig}

#|
||Field | Description ||
|| prefix_compression | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables [prefix compression](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-prefix-compression) ||
|#

## Journal {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Storage.Journal}

#|
||Field | Description ||
|| commit_interval | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Commit interval between journal operations, in milliseconds.
Default: 100.

Acceptable values are 1 to 500, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be profiled or logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|| filter | **string**

Filter for operations to profile or log, specified as a JSON object string. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongod will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-snappy) compression.
- `ZLIB`: The [zlib](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zlib) compression.
- `ZSTD`: The [zstd](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zstd) compression.
- `DISABLED`: No compression ||
|#

## Security {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Security}

#|
||Field | Description ||
|| enable_encryption | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

If encryption at rest should be enabled or not ||
|| kmip | **[KMIP](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Security.KMIP)**

`kmip` section of mongod security config ||
|#

## KMIP {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Security.KMIP}

#|
||Field | Description ||
|| server_name | **string**

KMIP server name ||
|| port | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

KMIP server port ||
|| server_ca | **string**

KMIP Server CA ||
|| client_certificate | **string**

KMIP client certificate + private key (unencrypted) ||
|| key_identifier | **string**

KMIP Key identifier (if any) ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter, should be valid JSON object string ||
|| runtime_configuration | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Allows runtime configuration of audit filter and auditAuthorizationSuccess.
Available for StoreDoc Enterprise only. ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.SetParameter}

#|
||Field | Description ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes.
See the [MongoDB documentation](https://www.mongodb.com/docs/manual/reference/parameters/#mongodb-parameter-param.auditAuthorizationSuccess). ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/manual/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| min_snapshot_history_window_in_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The minimum time window in seconds for which the storage engine keeps the snapshot history.

Acceptable values are 0 to 2147483647, inclusive. ||
|| flow_control_target_lag_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The target maximum majority committed lag when running with flow control

Acceptable values are 1 to 2147483647, inclusive. ||
|| flow_control_warn_threshold_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The amount of time to wait to log a warning once the flow control mechanism detects the majority commit point has not moved.

Acceptable values are 0 to 2147483647, inclusive. ||
|| migrate_clone_insertion_batch_delay_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Time in milliseconds to wait between batches of insertions during cloning step of the migration process.

Acceptable values are 0 to 2147483647, inclusive. ||
|| migrate_clone_insertion_batch_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of documents to insert in a single batch during the cloning step of the migration process.

Acceptable values are 0 to 2147483647, inclusive. ||
|| orphan_cleanup_delay_secs | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Minimum delay before a migrated chunk is deleted from the source shard.
Default: 900 for MongoDB 8.0 and earlier, 3600 for MongoDB 9.0 and later.

Acceptable values are 0 to 2147483647, inclusive. ||
|| persisted_chunk_cache_update_max_batch_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Specifies the maximum batch size used for updating the persisted chunk cache.

Acceptable values are 1 to 2147483647, inclusive. ||
|| range_deleter_batch_delay_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The amount of time in milliseconds to wait before the next batch of deletion during the cleanup stage of chunk migration (or the cleanupOrphaned command).

Acceptable values are 0 to 2147483647, inclusive. ||
|| range_deleter_batch_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of documents in each batch to delete during the cleanup stage of chunk migration (or the cleanupOrphaned command).

Acceptable values are 0 to 2147483647, inclusive. ||
|| mirror_reads | **[MirrorReads](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.SetParameter.MirrorReads)**

Specifies the settings for mirrored reads for the mongod instance ||
|| redact_client_log_data | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables redacting any message accompanying a given log event before logging.
This prevents the mongod or mongos from writing potentially sensitive data
stored on the database to the diagnostic log.
https://mongo-db.ru/reference/configuration-options/index.html#mongodb-setting-security.redactClientLogData ||
|| allow_disk_use_by_default | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Controls whether aggregation stages that exceed 100 MB can write temporary files to disk by default. ||
|#

## MirrorReads {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.SetParameter.MirrorReads}

#|
||Field | Description ||
|| sampling_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The sampling rate used to mirror a subset of operations that support mirroring.

Acceptable values are 0 to 1, inclusive. ||
|| max_time_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum time in milliseconds for the mirrored reads.

Acceptable values are 1 to 2147483647, inclusive. ||
|#

## Oplog {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.Oplog}

#|
||Field | Description ||
|| max_size_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Oplog maxsize in percents.

Acceptable values are 0 to 100, inclusive. ||
|| min_retention_hours | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The minimum number of hours to preserve an oplog entry, where decimal values represent the fractions of an hour.

The minimum value is 0. ||
|#

## ChangeStreamOptions {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.ChangeStreamOptions}

#|
||Field | Description ||
|| pre_and_post_images | **[PreAndPostImages](#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.ChangeStreamOptions.PreAndPostImages)**

Retention settings for pre- and post-images. ||
|#

## PreAndPostImages {#yandex.cloud.mdb.mongodb.v1.config.MongodConfig.ChangeStreamOptions.PreAndPostImages}

#|
||Field | Description ||
|| expire_after_seconds | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The number of seconds after which pre- and post-images expire.

The minimum value is 0. ||
|#

## MongoCfg {#yandex.cloud.mdb.mongodb.v1.Mongodb.MongoCfg}

#|
||Field | Description ||
|| config | **[MongoCfgConfigSet](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet)**

Configuration for mongocfg hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongocfg hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongoCfgConfigSet {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet}

#|
||Field | Description ||
|| effective_config | **[MongoCfgConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig)**

Effective mongocfg settings for a StoreDoc cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongoCfgConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig)**

User-defined mongocfg settings for a StoreDoc cluster. ||
|| default_config | **[MongoCfgConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig)**

Default mongocfg configuration for a StoreDoc cluster. ||
|#

## MongoCfgConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig}

#|
||Field | Description ||
|| storage | **[Storage](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage)**

`storage` section of mongocfg configuration. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.OperationProfiling)**

`operationProfiling` section of mongocfg configuration. ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Network)**

`net` section of mongocfg configuration. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.SetParameter)**

`setParameter` section of mongocfg configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.AuditLog)**

`AuditLog` section of mongocfg configuration. ||
|| oplog | **[Oplog](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Oplog)**

`Oplog` section of mongod configuration. ||
|| chaining_allowed | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Chained replication setting ||
|#

## Storage {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage}

#|
||Field | Description ||
|| wired_tiger | **[WiredTiger](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage.WiredTiger)**

Configuration of the WiredTiger storage engine. ||
|#

## WiredTiger {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage.WiredTiger}

Configuration of WiredTiger storage engine.

#|
||Field | Description ||
|| engine_config | **[EngineConfig](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage.WiredTiger.EngineConfig)**

Engine configuration for WiredTiger. ||
|#

## EngineConfig {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Storage.WiredTiger.EngineConfig}

#|
||Field | Description ||
|| cache_size_gb | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data. ||
|| cache_size | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The maximum size of the internal cache that WiredTiger will use for all data in percents.

Acceptable values are 0 to 90, inclusive. ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.OperationProfiling}

#|
||Field | Description ||
|| mode | enum **Mode**

Mode which specifies operations that should be profiled.

- `OFF`: The profiler is off and does not collect any data.
- `SLOW_OP`: The profiler collects data for operations that take longer than the value of `slow_op_threshold`.
- `ALL`: The profiler collects data for all operations. ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are processed by the profiler
running in the SLOW_OP mode. For details see [MongoDB documentation](https://www.mongodb.com/docs/manual/reference/configuration-options/#mongodb-setting-operationProfiling.slowOpThresholdMs).

Value must be greater than 0. ||
|| filter | **string**

Filter for operations to profile or log, specified as a JSON object string. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongocfg will accept.

Acceptable values are 10 to 32768, inclusive. ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.SetParameter}

#|
||Field | Description ||
|| enable_flow_control | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables or disables the mechanism that controls the rate at which the primary applies its writes with the
goal of keeping the secondary members [majority committed](https://www.mongodb.com/docs/manual/reference/command/replSetGetStatus/#replSetGetStatus.optimes.lastCommittedOpTime)
lag under a configurable maximum value. ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes
https://www.mongodb.com/docs/manual/reference/parameters/#mongodb-parameter-param.auditAuthorizationSuccess ||
|| redact_client_log_data | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables redacting any message accompanying a given log event before logging.
This prevents the mongod or mongos from writing potentially sensitive data
stored on the database to the diagnostic log.
https://mongo-db.ru/reference/configuration-options/index.html#mongodb-setting-security.redactClientLogData ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter, should be valid JSON object string ||
|#

## Oplog {#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfig.Oplog}

#|
||Field | Description ||
|| max_size_percent | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Oplog maxsize in percents.

Acceptable values are 0 to 100, inclusive. ||
|| min_retention_hours | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The minimum number of hours to preserve an oplog entry, where decimal values represent the fractions of an hour.

The minimum value is 0. ||
|#

## Mongos {#yandex.cloud.mdb.mongodb.v1.Mongodb.Mongos}

#|
||Field | Description ||
|| config | **[MongosConfigSet](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet)**

Configuration for mongos hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongos hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## MongosConfigSet {#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet}

#|
||Field | Description ||
|| effective_config | **[MongosConfig](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig)**

Effective mongos settings for a StoreDoc cluster (a combination of settings defined
in `user_config` and `default_config`). ||
|| user_config | **[MongosConfig](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig)**

User-defined mongos settings for a StoreDoc cluster. ||
|| default_config | **[MongosConfig](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig)**

Default mongos configuration for a StoreDoc cluster. ||
|#

## MongosConfig {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig}

#|
||Field | Description ||
|| net | **[Network](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Network)**

Network settings for mongos. ||
|| set_parameter | **[SetParameter](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.SetParameter)**

`setParameter` section of mongos configuration. ||
|| audit_log | **[AuditLog](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.AuditLog)**

`AuditLog` section of mongos configuration. ||
|| chunk_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

`ChunkSize` parameter of mongos configuration.

Acceptable values are 1 to 1024, inclusive. ||
|| operation_profiling | **[OperationProfiling](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.OperationProfiling)**

`OperationProfiling` section of mongos configuration. ||
|| balancer_config | **[BalancerConfig](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig)**

Cluster-wide balancer settings applied through mongos.
The service manages the balancing window; change enabled status through SetBalancerStatus. ||
|| replication | **[Replication](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Replication)**

Replication settings. ||
|#

## Network {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Network}

#|
||Field | Description ||
|| max_incoming_connections | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The maximum number of simultaneous connections that mongos will accept.

Acceptable values are 10 to 32768, inclusive. ||
|| compression | **[Compression](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Network.Compression)**

Compression settings ||
|#

## Compression {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Network.Compression}

#|
||Field | Description ||
|| compressors[] | enum **Compressor**

Specifies the default compressor(s) to use for communication between this mongod or mongos instance and:
- other members of the deployment if the instance is part of a replica set or a sharded cluster
- mongosh
- drivers that support the OP_COMPRESSED message format.
StoreDoc supports the following compressors:

The number of elements must be in the range 1-3.

- `SNAPPY`: The [Snappy](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-snappy) compression.
- `ZLIB`: The [zlib](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zlib) compression.
- `ZSTD`: The [zstd](https://www.mongodb.com/docs/manual/reference/glossary/#std-term-zstd) compression.
- `DISABLED`: No compression ||
|#

## SetParameter {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.SetParameter}

#|
||Field | Description ||
|| audit_authorization_success | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables the auditing of authorization successes
https://www.mongodb.com/docs/manual/reference/parameters/#mongodb-parameter-param.auditAuthorizationSuccess ||
|| read_hedging_mode | **[google.protobuf.StringValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/string-value)**

Specifies whether mongos supports hedged reads for those read operations whose read preference have enabled the hedged read option.
Deprecated: hedged reads are deprecated in MongoDB 8.0 and removed in later versions.
The parameter has no effect in MongoDB 9.0 and later. ||
|| sharding_task_executor_pool_max_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum number of outbound connections each TaskExecutor connection pool can open to any given mongod instance.

Acceptable values are 1 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_max_connecting | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum number of simultaneous initiating connections (including pending connections in setup/refresh state) each TaskExecutor connection pool can have to a mongod instance.

Acceptable values are 1 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_min_size | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Minimum number of outbound connections each TaskExecutor connection pool can open to any given mongod instance.

Acceptable values are 0 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_replica_set_matching | **[google.protobuf.StringValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/string-value)**

On a mongos instance, this parameter sets the policy that determines the minimum size limit of its connection pools to nodes within replica sets.

Value must match the regular expression ``` ^(automatic|matchPrimaryNode|matchBusiestNode|disabled)$ ```. ||
|| sharding_task_executor_pool_host_timeout_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum time that mongos goes without communication to a host before mongos drops all connections to the host.

Acceptable values are 1 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_refresh_requirement_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum time the mongos waits before attempting to heartbeat an idle connection in the pool.

Acceptable values are 1 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_refresh_timeout_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Maximum time the mongos waits for a heartbeat before timing out the heartbeat.

Acceptable values are 1 to 2147483647, inclusive. ||
|| warm_min_connections_in_sharding_task_executor_pool_on_startup | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Configures a mongos instance to prewarm its connection pool on startup. ||
|| warm_min_connections_in_sharding_task_executor_pool_on_startup_wait_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Sets the timeout threshold in milliseconds for a mongos to wait for ShardingTaskExecutorPoolMinSize connections to be established per shard host when using the warmMinConnectionsInShardingTaskExecutorPoolOnStartup parameter.

Acceptable values are 0 to 2147483647, inclusive. ||
|| sharding_task_executor_pool_max_size_for_config_servers | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Optional override for ShardingTaskExecutorPoolMaxSize to set the maximum number of outbound connections each TaskExecutor connection pool can open to a configuration server. ||
|| sharding_task_executor_pool_min_size_for_config_servers | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Optional override for ShardingTaskExecutorPoolMinSize to set the minimum number of outbound connections each TaskExecutor connection pool can open to a configuration server. ||
|| redact_client_log_data | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Enables redacting any message accompanying a given log event before logging.
This prevents the mongod or mongos from writing potentially sensitive data
stored on the database to the diagnostic log.
https://mongo-db.ru/reference/configuration-options/index.html#mongodb-setting-security.redactClientLogData ||
|| heartbeat_frequency_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The interval in milliseconds at which mongos monitors replica set members.
The default is 10000. Changing this setting requires a restart.

Acceptable values are 500 to 10000, inclusive. ||
|#

## AuditLog {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.AuditLog}

#|
||Field | Description ||
|| filter | **string**

Audit filter, should be valid JSON object string ||
|#

## OperationProfiling {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.OperationProfiling}

#|
||Field | Description ||
|| slow_op_threshold | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The slow operation time threshold, in milliseconds. Operations that run
for longer than this threshold are considered slow, and are written to the
diagnostic (slow query) log. mongos has no profiler, so only the diagnostic
log is affected.

Value must be greater than 0. ||
|| slow_op_sample_rate | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

The fraction of slow operations that should be logged.
operationProfiling.slowOpSampleRate accepts values between 0 and 1, inclusive.

Acceptable values are 0 to 1, inclusive. ||
|| filter | **string**

Filter for operations to log, specified as a JSON object string. ||
|#

## BalancerConfig {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig}

#|
||Field | Description ||
|| secondary_throttle | **[SecondaryThrottle](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig.SecondaryThrottle)**

Replication acknowledgement policy during chunk migration. ||
|| wait_for_delete | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Wait for orphan cleanup before starting the next migration. This can affect reads on secondaries. ||
|| attempt_to_balance_jumbo_chunks | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Attempt to migrate oversized chunks that are not marked as jumbo. ||
|#

## SecondaryThrottle {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig.SecondaryThrottle}

#|
||Field | Description ||
|| enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Whether to wait for replication during migration. Cannot be false with write_concern. ||
|| write_concern | **[WriteConcern](#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig.SecondaryThrottle.WriteConcern)**

Explicit write concern for migration; implies secondary throttling when enabled is omitted. ||
|#

## WriteConcern {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.BalancerConfig.SecondaryThrottle.WriteConcern}

#|
||Field | Description ||
|| nodes | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Number of replica set members that must acknowledge each document migration.
Set either nodes or majority.

Acceptable values are 1 to 7, inclusive. ||
|| majority | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Set to true to require majority acknowledgement instead of a numeric node count. ||
|| journal | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Require acknowledgement after writing to the on-disk journal. ||
|| timeout_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Write concern timeout in milliseconds. Zero means no timeout.

The minimum value is 0. ||
|#

## Replication {#yandex.cloud.mdb.mongodb.v1.config.MongosConfig.Replication}

#|
||Field | Description ||
|| local_ping_threshold_ms | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

The latency window in milliseconds within which mongos selects replica set members for secondary reads.

Value must be greater than 0. ||
|#

## MongoInfra {#yandex.cloud.mdb.mongodb.v1.Mongodb.MongoInfra}

#|
||Field | Description ||
|| config_mongos | **[MongosConfigSet](#yandex.cloud.mdb.mongodb.v1.config.MongosConfigSet)**

Configuration for mongos of mongoinfra hosts. ||
|| config_mongocfg | **[MongoCfgConfigSet](#yandex.cloud.mdb.mongodb.v1.config.MongoCfgConfigSet)**

Configuration for mongocfg of mongoinfra hosts. ||
|| resources | **[Resources](#yandex.cloud.mdb.mongodb.v1.Resources)**

Resources allocated to mongoinfra (mongos+mongocfg) hosts. ||
|| disk_size_autoscaling | **[DiskSizeAutoscaling](#yandex.cloud.mdb.mongodb.v1.DiskSizeAutoscaling)**

Disk size autoscaling settings ||
|#

## AutoCompactConfig {#yandex.cloud.mdb.mongodb.v1.AutoCompactConfig}

#|
||Field | Description ||
|| enabled | **bool**

Enable autocompact. ||
|| target_free_space | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Minimum estimated amount of space to be freed by compact operation to run. ||
|| bloat_percent | **[google.protobuf.DoubleValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/double-value)**

Minimum percentage of bloat of collection to be compacted. ||
|| compaction_type | enum **CompactionType**

Type of compaction. Either switch primary to run compaction on all hosts or ignore primary host.

- `COMPACTION_TYPE_IGNORE_PRIMARY`: Run compaction on all hosts except primary.
- `COMPACTION_TYPE_SWITCH_PRIMARY`: Switch primary to run compaction on all hosts. ||
|#

## MoniumLogs {#yandex.cloud.mdb.mongodb.v1.MoniumLogs}

#|
||Field | Description ||
|| enabled | **[google.protobuf.BoolValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/bool-value)**

Whether cluster logs are shipped to Monium. If not set, the installation default is used. ||
|| project | **string**

Monium project to ship cluster logs to. If empty, the default project is used.

The maximum string length in characters is 64. Value must match the regular expression ` [a-zA-Z0-9_.-]* `. ||
|#

## MaintenanceWindow {#yandex.cloud.mdb.mongodb.v1.MaintenanceWindow}

A maintenance window settings.

#|
||Field | Description ||
|| anytime | **[AnytimeMaintenanceWindow](#yandex.cloud.mdb.mongodb.v1.AnytimeMaintenanceWindow)**

Maintenance operation can be scheduled anytime.

Includes only one of the fields `anytime`, `weekly_maintenance_window`.

The maintenance policy in effect. ||
|| weekly_maintenance_window | **[WeeklyMaintenanceWindow](#yandex.cloud.mdb.mongodb.v1.WeeklyMaintenanceWindow)**

Maintenance operation can be scheduled on a weekly basis.

Includes only one of the fields `anytime`, `weekly_maintenance_window`.

The maintenance policy in effect. ||
|#

## AnytimeMaintenanceWindow {#yandex.cloud.mdb.mongodb.v1.AnytimeMaintenanceWindow}

#|
||Field | Description ||
|| Empty | > ||
|#

## WeeklyMaintenanceWindow {#yandex.cloud.mdb.mongodb.v1.WeeklyMaintenanceWindow}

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

## MaintenanceOperation {#yandex.cloud.mdb.mongodb.v1.MaintenanceOperation}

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