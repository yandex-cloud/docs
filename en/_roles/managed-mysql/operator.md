
The `managed-mysql.operator` role allows you to start and stop {{ MY }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ MY }} clusters](../../managed-mysql/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ MY }} clusters](../../managed-mysql/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../managed-mysql/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../managed-mysql/concepts/instance-types.md).
* View information about cluster [backups](../../managed-mysql/concepts/backup.md).
* View information about [databases](../../managed-mysql/operations/databases.md#list-db).
* View information about alerts.
* View [performance diagnostics](../../managed-mysql/operations/performance-diagnostics.md) results.
* [Switch the master host](../../managed-mysql/operations/update.md#start-manual-failover).
* View information about service [quotas](../../managed-mysql/concepts/limits.md) and [cluster operations](../../managed-mysql/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-mysql.maintenanceTask.editor` role.
