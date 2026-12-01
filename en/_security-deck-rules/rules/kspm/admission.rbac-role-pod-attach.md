### Roles and ClusterRoles do not grant permissions to attach to containers through pods/attach {#rbac-role-pod-attach}

#|
|| **kind** | **severity** | **ID** ||
|| admission | medium | admission.rbac-role-pod-attach ||
|#

#### Description

Checks `Roles` and `ClusterRoles` that grant permissions to attach to running containers through `pods/attach`, including permissions granted through wildcards.

[Attaching](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_attach/) to a running container exposes its output, which may contain credentials and other sensitive data. If the container accepts interactive input, this access also allows managing the running application.

#### Instructions and solutions

If attaching to containers is not required, remove `pods/attach` from `resources` or remove `create` and `get` from `verbs` in the relevant rules.

If the redundant permissions to attach to containers are granted through wildcards in resources or verbs, replace those wildcards with explicit lists that do not grant these permissions. If only viewing container output is required, grant access to `pods/log` instead of `pods/attach`.

Restrict permissions to the absolute required minimum, in accordance with the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If attaching to containers is required, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `Role` or `ClusterRole`.
