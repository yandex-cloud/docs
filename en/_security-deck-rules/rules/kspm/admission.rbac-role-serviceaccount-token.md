### Roles and ClusterRoles do not grant permissions to issue service account tokens {#rbac-role-serviceaccount-token}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-serviceaccount-token ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to issue tokens for service accounts through `serviceaccounts/token`, including permissions granted through wildcards.

[Issuing a token](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#token-request) for an existing service account allows using its permissions. Access to issuing tokens for more privileged service accounts provides a path to privilege escalation.

#### Instructions and solutions

Remove `create` from `verbs` in `Role` or `ClusterRole` rules covering `serviceaccounts/token` if issuing tokens is not required.

If the redundant permissions to issue service account tokens are granted through wildcards in `resources` or `verbs`, replace those wildcards with explicit lists that do not grant these permissions.

Review which service accounts can have tokens issued through [TokenRequest](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#token-request) with these permissions, and those accounts' permissions. Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If you still need to issue tokens, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
