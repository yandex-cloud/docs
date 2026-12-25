
The `managed-greenplum.operator` role allows you to start and stop {{ mgp-name }} clusters, manage maintenance tasks, and manage queries and sessions in Command Center.

Users with this role can:

* View information about [{{ mgp-name }} clusters](../../managed-greenplum/concepts/index.md), and start and stop clusters.
* View information about [access permissions](../../iam/concepts/access-control/index.md) granted for clusters.
* View and modify cluster [maintenance](../../managed-greenplum/concepts/maintenance.md) tasks.
* View information about cluster [hosts](../../managed-greenplum/concepts/instance-types.md) and [backups](../../managed-greenplum/concepts/backup.md).
* View [Command Center](../../managed-greenplum/operations/command-center.md) data, cancel queries and sessions, including multiple sessions at once, and move queries between [resource groups](../../managed-greenplum/concepts/resource-groups.md).
* View information about [quotas](../../managed-greenplum/concepts/limits.md#quotas) and resource operations in {{ mgp-full-name }}.

This role includes the permissions of the `managed-greenplum.maintenanceTask.editor` role.
