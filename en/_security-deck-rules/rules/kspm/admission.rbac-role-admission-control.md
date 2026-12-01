### RoleBindings and ClusterRoleBindings do not grant permissions to modify admission policies and webhooks {#rbac-role-admission-control}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-admission-control ||
|#

#### Description

Checks `RoleBindings` and `ClusterRoleBindings` that have permissions to create, modify, or delete validating and mutating admission policies, admission policy bindings, and webhook configurations, including permissions granted through wildcards.

[Admission control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/#admission-control-phases) validates and modifies objects coming to the Kubernetes API.

Permissions to modify or delete existing configurations can allow a subject to remove webhook configurations or policy bindings, loosen validation rules, or change selectors so that its requests are no longer checked. Combined with permissions to create workloads, this allows running privileged pods or pods with access to node directories, which the validation rules would otherwise reject.

The risk depends on the granted permissions; `create` alone does not allow to modify the existing controls. Permissions to modify objects through mutating webhooks and mutating policies carry a double risk, as they enable subjects to not only disable verification gates but also alter incoming objects directly. An additional risk is that a misconfiguration can block legitimate API requests.

#### Instructions and solutions

Revoke permissions to create, modify, or delete admission policies, admission policy bindings, and webhook configurations from `RoleBindings` and `ClusterRoleBindings` where this access is not required.

Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If you still need to manage these resources, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
