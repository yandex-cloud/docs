
The `cloud-registry.viewer` role enables pulling artifacts, as well as viewing info on artifacts and registries, on the access permissions granted for registries, and on the {{ cloud-registry-name }} quotas.

Users with this role can:
* View info on [artifacts](../../cloud-registry/concepts/artifacts/index.md) and pull them.
* View info on [registries](../../cloud-registry/concepts/registry.md).
* View registry access policies.
* View info on the [access permissions](../../iam/concepts/access-control/index.md) granted for registries, folders within registries, and artifacts.
* View info on registry [lifecycle policies](../../cloud-registry/concepts/lifecycle-policy.md).
* View vulnerability scan settings and results.
* View info on the status of [migration](../../container-registry/tutorials/container-registry-migration.md) jobs from {{ container-registry-name }} to {{ cloud-registry-name }}.
* View info on the {{ cloud-registry-name }} quotas.
* View info on the relevant [cloud](../../resource-manager/concepts/resources-hierarchy.md#cloud) and [folder](../../resource-manager/concepts/resources-hierarchy.md#folder).

This role includes the `cloud-registry.auditor` and `cloud-registry.registries.migrationViewer` permissions.