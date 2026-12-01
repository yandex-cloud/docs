### Roles and ClusterRoles do not grant access to `Secrets` contents {#rbac-role-secret-verbs}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-secret-verbs ||
|#

#### Description

Checks `Roles` and `ClusterRoles` granting access to `Secrets` contents through read or `patch` permissions.

Reading `Secrets` exposes passwords, tokens, and keys. The [`patch`](https://kubernetes.io/docs/reference/kubernetes-api/core/secret-v1/#patch-partially-update-the-specified-secret) permission also exposes `Secret` contents in the API response, even without `get`. If a secret contains a [long-lived token](https://kubernetes.io/docs/concepts/configuration/secret/#serviceaccount-token-secrets) of a service account, an attacker can use that account's permissions, potentially escalating privileges.

#### Instructions and solutions

Remove `get`, `list`, `watch`, and `patch` from `verbs` in `Role` or `ClusterRole` rules for `secrets`, if you do not need these permissions.

If a container requires a `Secret` as a file or environment variable, provide it through the pod spec without providing the service account with access to the [Secrets API](https://kubernetes.io/docs/concepts/security/security-checklist/#secrets). Restrict direct API access to the required `Secrets`. Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If direct access to `Secrets` is required, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
