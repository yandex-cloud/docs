
The `managed-clickhouse.operator` role allows you to start and stop {{ CH }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ CH }} clusters](../../managed-clickhouse/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ CH }} clusters](../../managed-clickhouse/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../managed-clickhouse/concepts/maintenance.md) tasks.
* View [performance diagnostics](../../managed-clickhouse/operations/performance-diagnostics.md) results.
* View information about service [quotas](../../managed-clickhouse/concepts/limits.md) and [cluster operations](../../managed-clickhouse/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-clickhouse.maintenanceTask.editor` role.
