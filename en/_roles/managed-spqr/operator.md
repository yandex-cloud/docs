
The `managed-spqr.operator` role allows you to start and stop {{ SPQR }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ SPQR }} clusters](../../managed-spqr/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* Start and stop {{ SPQR }} clusters.
* View and modify cluster [maintenance](../../managed-spqr/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../managed-spqr/concepts/instance-types.md).
* View information about cluster [backups](../../managed-spqr/concepts/backup.md).
* View information about [databases](../../managed-spqr/operations/databases.md#list-db).
* View information about service [quotas](../../managed-spqr/concepts/limits.md) and [cluster operations](../../managed-spqr/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-spqr.maintenanceTask.editor` role.
