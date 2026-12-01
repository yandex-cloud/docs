### RoleBindings and ClusterRoleBindings do not grant permissions to the system:authenticated group {#rbac-binding-all-authenticated}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-binding-all-authenticated ||
|#

#### Description

Finds `RoleBindings` and `ClusterRoleBindings` that grant permissions to all authenticated subjects through `system:authenticated`. This group includes [all authenticated clients](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-subjects), including service accounts and upcoming accounts.

Granting permissions to this group provides subjects with access regardless of their needs and increases the impact of any compromised account.

#### Instructions and solutions

Replace `system:authenticated` in `subjects` with the users, groups, or service accounts that need access.

Follow the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege) by granting access only to the subjects that really require it.

If all authenticated subjects need access, retain only the required permissions and [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `RoleBinding` or `ClusterRoleBinding`.
