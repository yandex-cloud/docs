---
title: Правила {{ kspm-name }} {{ kspm-full-name }}
description: Правила для проверки конфигурации кластеров Kubernetes
editable: false
alternate:
  - href: ru/security-deck/rules-reference/kspm.md
    type: text/markdown
    title: Markdown version
---

## {{ kspm-name }} {{ kspm-full-name }}

Правила для проверки конфигурации кластеров Kubernetes.

{% include [host-security.kubelet-service-file-perm-600](../../_security-deck-rules/rules/kspm/host-security.kubelet-service-file-perm-600.md) %}

{% include [host-security.kubelet-service-file-owner-root](../../_security-deck-rules/rules/kspm/host-security.kubelet-service-file-owner-root.md) %}

{% include [host-security.kubelet-conf-600](../../_security-deck-rules/rules/kspm/host-security.kubelet-conf-600.md) %}

{% include [host-security.kubelet-conf-owner-root](../../_security-deck-rules/rules/kspm/host-security.kubelet-conf-owner-root.md) %}

{% include [host-security.kubelet-config-permissions-600](../../_security-deck-rules/rules/kspm/host-security.kubelet-config-permissions-600.md) %}

{% include [host-security.kubelet-config-owner-root](../../_security-deck-rules/rules/kspm/host-security.kubelet-config-owner-root.md) %}

{% include [host-security.anonymous-auth-false](../../_security-deck-rules/rules/kspm/host-security.anonymous-auth-false.md) %}

{% include [host-security.auth-mode-not-always-allow](../../_security-deck-rules/rules/kspm/host-security.auth-mode-not-always-allow.md) %}

{% include [host-security.client-ca-file-set](../../_security-deck-rules/rules/kspm/host-security.client-ca-file-set.md) %}

{% include [host-security.make-iptables-util-chains-true](../../_security-deck-rules/rules/kspm/host-security.make-iptables-util-chains-true.md) %}

{% include [host-security.rotate-certs-not-false](../../_security-deck-rules/rules/kspm/host-security.rotate-certs-not-false.md) %}

Правила для сбора данных об инвентаризации узлов Kubernetes.

{% include [inventory.sysctl](../../_security-deck-rules/rules/kspm/inventory.sysctl.md) %}

{% include [inventory.logins](../../_security-deck-rules/rules/kspm/inventory.logins.md) %}

{% include [inventory.network](../../_security-deck-rules/rules/kspm/inventory.network.md) %}

{% include [inventory.shared-memory](../../_security-deck-rules/rules/kspm/inventory.shared-memory.md) %}

{% include [inventory.general](../../_security-deck-rules/rules/kspm/inventory.general.md) %}

{% include [inventory.processes](../../_security-deck-rules/rules/kspm/inventory.processes.md) %}

{% include [inventory.apps](../../_security-deck-rules/rules/kspm/inventory.apps.md) %}

{% include [inventory.users](../../_security-deck-rules/rules/kspm/inventory.users.md) %}

{% include [inventory.apt-sources](../../_security-deck-rules/rules/kspm/inventory.apt-sources.md) %}

{% include [inventory.apparmor](../../_security-deck-rules/rules/kspm/inventory.apparmor.md) %}

{% include [inventory.selfmon](../../_security-deck-rules/rules/kspm/inventory.selfmon.md) %}

{% include [inventory.seccomp](../../_security-deck-rules/rules/kspm/inventory.seccomp.md) %}

{% include [inventory.kernel](../../_security-deck-rules/rules/kspm/inventory.kernel.md) %}

Правила ролевой модели управления доступом в Kubernetes.

{% include [admission.rbac-binding-all-authenticated](../../_security-deck-rules/rules/kspm/admission.rbac-binding-all-authenticated.md) %}

{% include [admission.rbac-binding-all-serviceaccounts](../../_security-deck-rules/rules/kspm/admission.rbac-binding-all-serviceaccounts.md) %}

{% include [admission.rbac-binding-clusteradmin](../../_security-deck-rules/rules/kspm/admission.rbac-binding-clusteradmin.md) %}

{% include [admission.rbac-binding-unauthenticated](../../_security-deck-rules/rules/kspm/admission.rbac-binding-unauthenticated.md) %}

{% include [admission.rbac-role-admission-control](../../_security-deck-rules/rules/kspm/admission.rbac-role-admission-control.md) %}

{% include [admission.rbac-role-escalation-verbs](../../_security-deck-rules/rules/kspm/admission.rbac-role-escalation-verbs.md) %}

{% include [admission.rbac-role-impersonation](../../_security-deck-rules/rules/kspm/admission.rbac-role-impersonation.md) %}

{% include [admission.rbac-role-nodesproxy](../../_security-deck-rules/rules/kspm/admission.rbac-role-nodesproxy.md) %}

{% include [admission.rbac-role-pod-attach](../../_security-deck-rules/rules/kspm/admission.rbac-role-pod-attach.md) %}

{% include [admission.rbac-role-pod-ephemeralcontainers](../../_security-deck-rules/rules/kspm/admission.rbac-role-pod-ephemeralcontainers.md) %}

{% include [admission.rbac-role-pod-exec](../../_security-deck-rules/rules/kspm/admission.rbac-role-pod-exec.md) %}

{% include [admission.rbac-role-secret-verbs](../../_security-deck-rules/rules/kspm/admission.rbac-role-secret-verbs.md) %}

{% include [admission.rbac-role-serviceaccount-token](../../_security-deck-rules/rules/kspm/admission.rbac-role-serviceaccount-token.md) %}

{% include [admission.rbac-role-wildcard-resources](../../_security-deck-rules/rules/kspm/admission.rbac-role-wildcard-resources.md) %}

{% include [admission.rbac-role-wildcard-verbs](../../_security-deck-rules/rules/kspm/admission.rbac-role-wildcard-verbs.md) %}