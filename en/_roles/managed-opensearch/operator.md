
The `managed-opensearch.operator` role allows you to start and stop {{ OS }} clusters and view and modify their maintenance tasks.

Users with this role can:

* View information about [{{ OS }} clusters](../../managed-opensearch/concepts/index.md) and [access permissions](../../iam/concepts/access-control/index.md) granted for them.
* [Start and stop {{ OS }} clusters](../../managed-opensearch/operations/cluster-stop.md).
* View and modify cluster [maintenance](../../managed-opensearch/concepts/maintenance.md) tasks.
* View information about service [quotas](../../managed-opensearch/concepts/limits.md) and [cluster operations](../../managed-opensearch/operations/cluster-list.md#get-operations).

This role includes the permissions of the `managed-opensearch.maintenanceTask.editor` role.
