### Roles and ClusterRoles do not grant permissions for legacy unconstrained impersonation {#rbac-role-impersonation}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-impersonation ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to run requests on behalf of service accounts through legacy unconstrained impersonation. For `ClusterRoles`, it also checks impersonation of users, groups, UIDs, and user extras.

Checks include permissions granted through wildcards. Restricting target identities through `resourceNames` does not exempt a rule from this check. Constrained impersonation permissions are not checked.

[Impersonation](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#constrained-impersonation) allows running requests with all permissions of the selected identity. If that identity has broader permissions than the caller, the caller can access previously unavailable resources and escalate privileges.

#### Instructions and solutions

Remove `impersonate` from verbs in the `Role` or `ClusterRole` rules, unless impersonation required. If the redundant `impersonate` permissions are granted through `*`, replace it with a list of required verbs excluding `impersonate`.

If impersonation is required and the cluster supports [constrained impersonation](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#configuring-constrained-impersonation-with-rbac), use it to restrict identities, resources, and actions. This feature is available from Kubernetes 1.36 with enabled `ConstrainedImpersonation`.

Remove the rules granting the previous `impersonate` permissions, or remove these permissions from the existing rules; retaining them [enables](https://kubernetes.io/docs/reference/access-authn-authz/user-impersonation/#working-with-impersonate-verb) bypassing constrained impersonation.

If using constrained impersonation is not an option, restrict the identities with `resourceNames` and review their permissions according to the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

[Add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`. Adding `resourceNames` alone does not prevent the rule from triggering.
