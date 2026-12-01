### RoleBindings and ClusterRoleBindings do not grant permissions to the group of all service accounts in the cluster {#rbac-binding-all-serviceaccounts}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-binding-all-serviceaccounts ||
|#

#### Description

Checks `RoleBindings` and `ClusterRoleBindings` that grant permissions to all service accounts in the cluster through `system:serviceaccounts`.

{% note warning %}

Permissions granted to all service accounts in a single namespace through `system:serviceaccounts:<namespace>` do not trigger this check.

{% endnote %}

Granting permissions to `system:serviceaccounts` [provides access](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-subjects) to every service account in the cluster.

Compromising one application may expose resources intended for another workload.

#### Instructions and solutions

Replace `system:serviceaccounts` in `subjects` with the specific service accounts that need access.

If all service accounts in a specific namespace need access, use `system:serviceaccounts:<namespace>`.

If all service accounts in the cluster need access, retain only the required permissions in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege) and [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `RoleBinding` or `ClusterRoleBinding`.
