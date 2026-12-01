### Roles and ClusterRoles do not use wildcards to grant permissions {#rbac-role-wildcard-resources}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-wildcard-resources ||
|#

#### Description

Checks `Roles` and `ClusterRoles` using wildcards (`*`) to grant permissions for all resources or subresources with the same name across resource types (`*/…`).

Wildcard permissions can [cover](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources) new API resources and subresources without changing the `Role`. A subject may gain access to the data and features that were not required when permissions were granted.

#### Instructions and solutions

Replace wildcards with an explicit list of required resources and subresources, following the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege). If you still need to use wildcards for `resources`, restrict permissions to the required verbs.

[Add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
