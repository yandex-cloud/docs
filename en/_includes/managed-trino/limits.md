#### Quotas {#quotas}

#|
|| Type of limit | Value ||
|| Number of clusters per cloud
`managed-trino.clusters.count` | 10 ||
|| Total number of processor cores for all cluster components per cloud
`managed-trino.cpu.count` | 120 ||
|| Total virtual memory for all cluster components per cloud
`managed-trino.memory.size` | 480 GB ||
|#

#### Limits {#limits}

#|
|| Type of limit | Minimum value | Maximum value ||
|| Host class | `c4-m16`: 4 vCPUs, 16 GB RAM | `v4a-c64-m512`: 64 vCPUs, 512 GB RAM ||
|| Worker count for fixed scaling | 1 | 64 ||
|| Worker count for autoscaling | 0 | 64 ||
|#

For available host classes and their specs, see [Host classes](../../managed-trino/concepts/instance-types.md).
