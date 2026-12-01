### RoleBindings and ClusterRoleBindings do not grant permissions to unauthenticated subjects {#rbac-binding-unauthenticated}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-binding-unauthenticated ||
|#

#### Description

Checks `RoleBindings` and `ClusterRoleBindings` that grant permissions to unauthenticated subjects through the user `system:anonymous` or the group `system:unauthenticated`.

When [anonymous authentication](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#anonymous-requests) is enabled, these permissions can be used without credentials. Anyone who can reach the server API can perform the permitted actions, potentially exposing cluster data to unauthorized reading or modification.

#### Instructions and solutions

Remove `system:anonymous` and `system:unauthenticated` from `subjects` unless unauthenticated access is required.

For explicitly public access, retain only the required permissions in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege) and [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `RoleBinding` or `ClusterRoleBinding`.
