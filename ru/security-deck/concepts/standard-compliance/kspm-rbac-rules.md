---
title: Правила ролевой модели управления доступом в {{ k8s }}
description: Набор содержит правила, позволяющие выявлять избыточные права, опасные назначения ролей и разрешений, которые создают риск повышения привилегий, доступа к секретам и управления кластером.
alternate:
  - href: ru/security-deck/concepts/standard-compliance/kspm-rbac-rules.md
    type: text/markdown
    title: Markdown version
---

# Правила ролевой модели управления доступом в {{ k8s }}

Набор содержит правила, позволяющие выявлять избыточные права, опасные назначения ролей и разрешений, которые создают риск повышения привилегий, доступа к секретам и управления кластером.

Правило | Идентификатор проверки
--- | ---
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено предоставлять права группе `system:authenticated` | [kspm.admission.rbac-binding-all-authenticated](../../rules-reference/kspm.md#rbac-binding-all-authenticated)
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено предоставлять права группе всех сервисных аккаунтов кластера | [kspm.admission.rbac-binding-all-serviceaccounts](../../rules-reference/kspm.md#rbac-binding-all-serviceaccounts)
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено назначать роль `cluster-admin` на весь кластер | [kspm.admission.rbac-binding-clusteradmin](../../rules-reference/kspm.md#rbac-binding-clusteradmin)
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено предоставлять права неаутентифицированным субъектам | [kspm.admission.rbac-binding-unauthenticated](../../rules-reference/kspm.md#rbac-binding-unauthenticated)
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено предоставлять права на изменение политик `admission` и вебхуков | [kspm.admission.rbac-role-admission-control](../../rules-reference/kspm.md#rbac-role-admission-control)
Ресурсам `RoleBindings` и `ClusterRoleBindings` запрещено предоставлять права на `bind` или `escalate` | [kspm.admission.rbac-role-escalation-verbs](../../rules-reference/kspm.md#rbac-role-escalation-verbs)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять права на `legacy unconstrained impersonation` | [kspm.admission.rbac-role-impersonation](../../rules-reference/kspm.md#rbac-role-impersonation)
Ресурсам `ClusterRoles` запрещено содержать правила для `nodes/proxy` | [kspm.admission.rbac-role-nodesproxy](../../rules-reference/kspm.md#rbac-role-nodesproxy)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять права на подключение к контейнерам через `pods/attach` | [kspm.admission.rbac-role-pod-attach](../../rules-reference/kspm.md#rbac-role-pod-attach)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять права на добавление эфемерных контейнеров | [kspm.admission.rbac-role-pod-ephemeralcontainers](../../rules-reference/kspm.md#rbac-role-pod-ephemeralcontainers)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять права на выполнение команд через `pods/exec` | [kspm.admission.rbac-role-pod-exec](../../rules-reference/kspm.md#rbac-role-pod-exec)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять доступ к содержимому `Secrets` | [kspm.admission.rbac-role-secret-verbs](../../rules-reference/kspm.md#rbac-role-secret-verbs)
Ресурсам `Roles` и `ClusterRoles` запрещено предоставлять права на выпуск токенов сервисных аккаунтов | [kspm.admission.rbac-role-serviceaccount-token](../../rules-reference/kspm.md#rbac-role-serviceaccount-token)
Ресурсам `Roles` и `ClusterRoles` запрещено использовать wildcard для выдачи прав | [kspm.admission.rbac-role-wildcard-resources](../../rules-reference/kspm.md#rbac-role-wildcard-resources)
Ресурсам `Roles` и `ClusterRoles` запрещено использовать wildcard в действиях | [kspm.admission.rbac-role-wildcard-verbs](../../rules-reference/kspm.md#rbac-role-wildcard-verbs)