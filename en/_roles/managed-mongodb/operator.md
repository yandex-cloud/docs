
This role is deprecated. Use the `storedoc.operator` role instead.

The `managed-mongodb.operator` role allows you to start and stop {{ SD }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ SD }} clusters](../../storedoc/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ SD }} clusters](../../storedoc/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../storedoc/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../storedoc/concepts/instance-types.md).
* View information about cluster [backups](../../storedoc/concepts/backup.md).
* View information about [databases](../../storedoc/operations/databases.md#list-db).
* View information about [shards](../../storedoc/concepts/sharding.md).
* View information about alerts.
* [Restart cluster hosts](../../storedoc/operations/hosts.md#restart).
* [Switch the master host](../../storedoc/operations/stepdown.md).
* View information about service [quotas](../../storedoc/concepts/limits.md) and [cluster operations](../../storedoc/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-mongodb.maintenanceTask.editor` role.
