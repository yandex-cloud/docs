### Roles and ClusterRoles do not use wildcards in verbs {#rbac-role-wildcard-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-wildcard-verbs ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant all applicable permissions to access the specified resources through `*` in verbs.

A wildcard also [grants permissions](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#referring-to-resources) for future verbs. A subject may modify or delete data even when they only need read access.

#### Instructions and solutions

Replace wildcards with an explicit list of required verbs, following the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).
