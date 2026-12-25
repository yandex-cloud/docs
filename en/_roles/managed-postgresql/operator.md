
The `managed-postgresql.operator` role allows you to start and stop {{ PG }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ PG }} clusters](../../managed-postgresql/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ PG }} clusters](../../managed-postgresql/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../managed-postgresql/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../managed-postgresql/concepts/instance-types.md).
* View information about cluster [backups](../../managed-postgresql/concepts/backup.md).
* View information about [databases](../../managed-postgresql/operations/databases.md#list-db).
* View information about alerts.
* View [performance diagnostics](../../managed-postgresql/operations/performance-diagnostics.md) results.
* [Switch the master host](../../managed-postgresql/operations/update.md#start-manual-failover).
* View information about service [quotas](../../managed-postgresql/concepts/limits.md) and [cluster operations](../../managed-postgresql/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-postgresql.maintenanceTask.editor` role.
