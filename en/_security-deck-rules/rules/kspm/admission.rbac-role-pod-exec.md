### Roles and ClusterRoles do not grant permissions to run commands through pods/exec {#rbac-role-pod-exec}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-pod-exec ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to run commands in running containers through `pods/exec`, including permissions granted through wildcards.

[Running commands](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) in a running container can provide access to application data and allow changes to application state without rebuilding the container image or restarting the pod.

#### Instructions and solutions

If running commands is not required, remove `pods/exec` from `resources` or remove `create` and `get` from `verbs` in the relevant rules.

If the redundant permissions to run commands in containers are granted through wildcards in `resources` or `verbs`, replace those wildcards with explicit lists that do not grant these permissions. Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If running commands in containers is required, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role`or `ClusterRole`.
