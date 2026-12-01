### ClusterRoles do not include rules covering nodes/proxy {#rbac-role-nodesproxy}

#|
|| **kind** | **severity** | **ID** ||
|| admission | high | admission.rbac-role-nodesproxy ||
|#

#### Description

Checks `ClusterRoles` containing rules for `nodes/proxy`, the subresource used to access the Kubelet API, including rules that cover it through wildcards. The check does not determine whether the specified verbs actually allow this access.

[Access to `nodes/proxy`](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#access-to-proxy-subresource-of-nodes) allows running commands in any pod on accessible nodes through the Kubelet API, even without `pods/exec` permissions. These actions bypass admission control and API server auditing. An attacker can obtain application credentials and data, including that of system workloads, and use it to further compromise the cluster. Even `get` is enough to allow running commands.

#### Instructions and solutions

Remove `nodes/proxy` from `rules[].resources` if you do not need the Kubelet API. If `nodes/proxy` is covered by `*` or `*/proxy` in `resources`, replace the wildcard with a list of required resources excluding `nodes/proxy`. Use specific Kubernetes API resources, such as `pods/log`, for individual needs. Replacing `verbs` with `get` [does not remove](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#access-to-proxy-subresource-of-nodes) the risk of running commands.

Review the permissions the `ClusterRole` actually grants.

Restrict permissions to those that are required, following the [least privilege principle](https://kubernetes.io/docs/concepts/security/rbac-good-practices/#least-privilege).

If you need direct access to the Kubelet API, [add an exception](https://yandex.cloud/en/docs/security-deck/operations/kspm/manage-exceptions#create-exception) to this check for the relevant `ClusterRole`.
