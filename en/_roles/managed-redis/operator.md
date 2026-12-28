
This role is deprecated. Use the `managed-valkey.operator` role instead.

The `managed-redis.operator` role allows you to start and stop {{ VLK }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ VLK }} clusters](../../managed-valkey/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ VLK }} clusters](../../managed-valkey/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../managed-valkey/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../managed-valkey/concepts/instance-types.md).
* View information about cluster [backups](../../managed-valkey/concepts/backup.md).
* View information about [shards](../../managed-valkey/concepts/sharding.md).
* View information about alerts.
* [Switch the master host](../../managed-valkey/operations/failover.md).
* View information about service [quotas](../../managed-valkey/concepts/limits.md) and [cluster operations](../../managed-valkey/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-redis.maintenanceTask.editor` role.
