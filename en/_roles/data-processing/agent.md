The `dataproc.agent` role allows the [service account](../../iam/concepts/users/service-accounts.md) linked to the {{ dataproc-name }} cluster to notify Data Proc of the cluster host state. You can assign this role to a service account linked to the {{ dataproc-name }} cluster.

Service accounts with this role can:
* Notify {{ dataproc-name }} of the [cluster](../../data-proc/concepts/index.md#resources) host state.
* Get info on [jobs](../../data-proc/concepts/jobs.md) and their progress statuses.
* Get info on [log groups](../../logging/migration-to-monium.md) and add entries to them.

Currently, you can only assign this role for a folder or cloud.
