---
title: '{{ k8s }} role-based access control rules'
description: This set of rules is designed for monitoring excessive privileges, hazardous role assignments, and permissions that create risks of privilege escalation, secret access, or unauthorized cluster management.
alternate:
  - href: en/security-deck/concepts/standard-compliance/kspm-rbac-rules.md
    type: text/markdown
    title: Markdown version
---

# {{ k8s }} role-based access control rules

This set of rules is designed for monitoring excessive privileges, hazardous role assignments, and permissions that create risks of privilege escalation, secret access, or unauthorized cluster management.

Rule | Check ID
--- | ---
`RoleBindings` and `ClusterRoleBindings` do not grant permissions to the `system:authenticated` group | [kspm.admission.rbac-binding-all-authenticated](../../rules-reference/kspm.md#rbac-binding-all-authenticated)
`RoleBindings` and `ClusterRoleBindings` do not grant permissions to the group of all service accounts in the cluster | [kspm.admission.rbac-binding-all-serviceaccounts](../../rules-reference/kspm.md#rbac-binding-all-serviceaccounts)
`RoleBindings` and `ClusterRoleBindings` do not grant the `cluster-admin` role to the entire cluster | [kspm.admission.rbac-binding-clusteradmin](../../rules-reference/kspm.md#rbac-binding-clusteradmin)
`RoleBindings` and `ClusterRoleBindings` do not grant permissions to unauthenticated subjects | [kspm.admission.rbac-binding-unauthenticated](../../rules-reference/kspm.md#rbac-binding-unauthenticated)
`RoleBindings` and `ClusterRoleBindings` do not grant permissions to modify `admission` policies and webhooks | [kspm.admission.rbac-role-admission-control](../../rules-reference/kspm.md#rbac-role-admission-control)
`RoleBindings` and `ClusterRoleBindings` do not grant `bind` or `escalate` permissions | [kspm.admission.rbac-role-escalation-verbs](../../rules-reference/kspm.md#rbac-role-escalation-verbs)
`Roles` and `ClusterRoles` do not grant permissions for `legacy unconstrained impersonation` | [kspm.admission.rbac-role-impersonation](../../rules-reference/kspm.md#rbac-role-impersonation)
`ClusterRoles` do not include rules covering `nodes/proxy` | [kspm.admission.rbac-role-nodesproxy](../../rules-reference/kspm.md#rbac-role-nodesproxy)
`Roles` and `ClusterRoles` do not grant permissions to attach to containers through `pods/attach` | [kspm.admission.rbac-role-pod-attach](../../rules-reference/kspm.md#rbac-role-pod-attach)
`Roles` and `ClusterRoles` do not grant permissions to add ephemeral containers | [kspm.admission.rbac-role-pod-ephemeralcontainers](../../rules-reference/kspm.md#rbac-role-pod-ephemeralcontainers)
`Roles` and `ClusterRoles` do not grant permissions to run commands through `pods/exec` | [kspm.admission.rbac-role-pod-exec](../../rules-reference/kspm.md#rbac-role-pod-exec)
`Roles` and `ClusterRoles` do not grant access to `Secrets` contents | [kspm.admission.rbac-role-secret-verbs](../../rules-reference/kspm.md#rbac-role-secret-verbs)
`Roles` and `ClusterRoles` do not grant permissions to issue service account tokens | [kspm.admission.rbac-role-serviceaccount-token](../../rules-reference/kspm.md#rbac-role-serviceaccount-token)
`Roles` and `ClusterRoles` do not use wildcards to grant permissions | [kspm.admission.rbac-role-wildcard-resources](../../rules-reference/kspm.md#rbac-role-wildcard-resources)
`Roles` and `ClusterRoles` do not use wildcards in verbs | [kspm.admission.rbac-role-wildcard-verbs](../../rules-reference/kspm.md#rbac-role-wildcard-verbs)