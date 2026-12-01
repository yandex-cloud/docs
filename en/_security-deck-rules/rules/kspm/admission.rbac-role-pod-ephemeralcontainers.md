### Roles and ClusterRoles do not grant permissions to add ephemeral containers {#rbac-role-pod-ephemeralcontainers}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-pod-ephemeralcontainers ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to add ephemeral containers to the existing pods through `pods/ephemeralcontainers`, including permissions granted through wildcards.

An ephemeral container shares the pod's network and can [mount](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/#EphemeralContainer) its existing volumes. This can provide access to application data and allow changes to its state without rebuilding the container image or restarting the pod.

#### Instructions and solutions

If adding ephemeral containers is not required, remove `pods/ephemeralcontainers` from `resources` or remove `update` and `patch` from `verbs` in the relevant rules.

If the redundant permissions to add ephemeral containers are granted through wildcards in `resources` or `verbs`, replace those wildcards with explicit lists that do not grant these permissions.

Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If adding ephemeral containers is required, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
