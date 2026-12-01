### RoleBindings and ClusterRoleBindings do not grant bind or escalate permissions {#rbac-role-escalation-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-escalation-verbs ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to bypass RBAC privilege escalation protection through `bind` or `escalate`, including permissions granted through wildcards.

The [`bind` and `escalate`](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#privilege-escalation-prevention-and-bootstrapping) actions bypass the built-in privilege escalation protection. With permissions to create or modify RBAC resources, `bind` allows subjects to grant themselves or other subjects permissions from a role, even if they do not have those, while `escalate` enables adding such permissions to a role being created or modified.

#### Instructions and solutions

Remove `bind` and `escalate` from the available actions in the `Role` or `ClusterRole` rules, unless such permissions are required. If `bind` and `escalate` permissions are granted through `*` in `verbs`, replace it with a list of required actions excluding `bind` and `escalate`.

To ensure precise delegation, [restrict](https://kubernetes.io/docs/reference/access-authn-authz/rbac/#restrictions-on-role-binding-creation-or-update) the target `Roles` and `ClusterRoles` through `resourceNames`. Adding `resourceNames` alone does not prevent the rule from triggering.

Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege). If you still need these permissions, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
