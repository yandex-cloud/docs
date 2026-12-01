### RoleBindings and ClusterRoleBindings do not grant the cluster-admin role to the entire cluster {#rbac-binding-clusteradmin}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-binding-clusteradmin ||
|#

#### Description

Checks `RoleBindings` and `ClusterRoleBindings` that grant the `cluster-admin` role to subjects.

The [`cluster-admin`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles) role grants full administrative access, either through `RoleBinding` within a namespace or through`ClusterRoleBinding` in the entire cluster.

A mistake or compromised account may affect every resource in the relevant scope.

#### Instructions and solutions

Replace `cluster-admin` to `Role` or `ClusterRole` that grants the permissions required for the specific needs, following the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

Use `RoleBinding` in the relevant namespace unless cluster-wide access is required. Consider [using](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#user-facing-roles) `admin` for namespace administration or `edit` for workload management. Both roles grant broad permissions, such as accessing secrets and running pods on behalf of a service account in that namespace, which may enable privilege escalation.

For applications with limited needs, you may want to use custom roles.

If you still need the `cluster-admin` role, ensure only subjects who need its full permissions have it, and [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `RoleBinding` or `ClusterRoleBinding`.
