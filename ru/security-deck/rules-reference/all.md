---
title: Все правила {{ sd-full-name }}
description: Полный список правил безопасности {{ sd-name }} на одной странице
editable: false
alternate:
  - href: ru/security-deck/rules-reference/all.md
    type: text/markdown
    title: Markdown version
---

# Все правила {{ sd-full-name }}

На этой странице представлен полный список правил безопасности, используемых в {{ sd-name }}.

## {{ cspm-name }} — {{ cspm-full-name }} {#cspm}

Правила для проверки конфигурации облачных ресурсов.

{% include [ai.api-key-rotation](../../_security-deck-rules/rules/cspm/ai.api-key-rotation.md) %}

{% include [ai.api-key-scopes](../../_security-deck-rules/rules/cspm/ai.api-key-scopes.md) %}

{% include [ai.datasphere-sa-privileges](../../_security-deck-rules/rules/cspm/ai.datasphere-sa-privileges.md) %}

{% include [ai.mcp-sa-duplicate](../../_security-deck-rules/rules/cspm/ai.mcp-sa-duplicate.md) %}

{% include [ai.mcp-sa-privileges](../../_security-deck-rules/rules/cspm/ai.mcp-sa-privileges.md) %}

{% include [ai.public-mcp-tools](../../_security-deck-rules/rules/cspm/ai.public-mcp-tools.md) %}

{% include [ai.public-mcp](../../_security-deck-rules/rules/cspm/ai.public-mcp.md) %}

{% include [ai.system-groups](../../_security-deck-rules/rules/cspm/ai.system-groups.md) %}

{% include [ai.tool-secrets](../../_security-deck-rules/rules/cspm/ai.tool-secrets.md) %}

{% include [access.password-policy.pci-dss](../../_security-deck-rules/rules/cspm/access.password-policy.pci-dss.md) %}

{% include [crypto.leaked-secrets-detection](../../_security-deck-rules/rules/cspm/crypto.leaked-secrets-detection.md) %}

{% include [k8s.cis](../../_security-deck-rules/rules/cspm/k8s.cis.md) %}

{% include [k8s.disallow-k8s-not-regional](../../_security-deck-rules/rules/cspm/k8s.disallow-k8s-not-regional.md) %}

{% include [network.check-outgoing-internet-connection](../../_security-deck-rules/rules/cspm/network.check-outgoing-internet-connection.md) %}

{% include [o11y.audit-trails-reactions](../../_security-deck-rules/rules/cspm/o11y.audit-trails-reactions.md) %}

{% include [access.userpool-mfa](../../_security-deck-rules/rules/cspm/access.userpool-mfa.md) %}

{% include [iam.sa-key-rotation](../../_security-deck-rules/rules/cspm/iam.sa-key-rotation.md) %}

{% include [iam.unused-service-account](../../_security-deck-rules/rules/cspm/iam.unused-service-account.md) %}

{% include [iam.unused-key](../../_security-deck-rules/rules/cspm/iam.unused-key.md) %}

{% include [yid-organization](../../_security-deck-rules/rules/cspm/yid-organization.md) %}

{% include [access.user-groups-access](../../_security-deck-rules/rules/cspm/access.user-groups-access.md) %}

{% include [access.sa-privileges-org-roles](../../_security-deck-rules/rules/cspm/access.sa-privileges-org-roles.md) %}

{% include [access.sa-privileges-service-roles](../../_security-deck-rules/rules/cspm/access.sa-privileges-service-roles.md) %}

{% include [access.check-privileged-roles](../../_security-deck-rules/rules/cspm/access.check-privileged-roles.md) %}

{% include [o11y.labeled-resources](../../_security-deck-rules/rules/cspm/o11y.labeled-resources.md) %}

{% include [access.bucket-access-policy](../../_security-deck-rules/rules/cspm/access.bucket-access-policy.md) %}

{% include [access.kms-keys-access](../../_security-deck-rules/rules/cspm/access.kms-keys-access.md) %}

{% include [appsec.registry-recently-scan](../../_security-deck-rules/rules/cspm/appsec.registry-recently-scan.md) %}

{% include [k8s.api-security](../../_security-deck-rules/rules/cspm/k8s.api-security.md) %}

{% include [k8s.secure-configuration](../../_security-deck-rules/rules/cspm/k8s.secure-configuration.md) %}

{% include [k8s.access](../../_security-deck-rules/rules/cspm/k8s.access.md) %}

{% include [o11y.gitlab-audited](../../_security-deck-rules/rules/cspm/o11y.gitlab-audited.md) %}

{% include [o11y.audit-trails-no-errors.ru](../../_security-deck-rules/rules/cspm/o11y.audit-trails-no-errors.ru.md) %}

{% include [k8s.kspm.ru](../../_security-deck-rules/rules/cspm/k8s.kspm.ru.md) %}

{% include [access.user-groups-mapping.ru](../../_security-deck-rules/rules/cspm/access.user-groups-mapping.ru.md) %}

{% include [access.privileged-sa-access.ru](../../_security-deck-rules/rules/cspm/access.privileged-sa-access.ru.md) %}

{% include [access.acl-container-registry](../../_security-deck-rules/rules/cspm/access.acl-container-registry.md) %}

{% include [access.bucket-public-access](../../_security-deck-rules/rules/cspm/access.bucket-public-access.md) %}

{% include [access.db-console-access](../../_security-deck-rules/rules/cspm/access.db-console-access.md) %}

{% include [access.db-datalens-access](../../_security-deck-rules/rules/cspm/access.db-datalens-access.md) %}

{% include [access.defined-key-scopes](../../_security-deck-rules/rules/cspm/access.defined-key-scopes.md) %}

{% include [access.idp](../../_security-deck-rules/rules/cspm/access.idp.md) %}

{% include [access.min-privileges](../../_security-deck-rules/rules/cspm/access.min-privileges.md) %}

{% include [access.os-login-onto-hosts.vm](../../_security-deck-rules/rules/cspm/access.os-login-onto-hosts.vm.md) %}

{% include [access.public-access](../../_security-deck-rules/rules/cspm/access.public-access.md) %}

{% include [access.sa-privileges](../../_security-deck-rules/rules/cspm/access.sa-privileges.md) %}

{% include [access.serial-console](../../_security-deck-rules/rules/cspm/access.serial-console.md) %}

{% include [appsec.alb-https](../../_security-deck-rules/rules/cspm/appsec.alb-https.md) %}

{% include [appsec.api-gateway-https](../../_security-deck-rules/rules/cspm/appsec.api-gateway-https.md) %}

{% include [appsec.cdn-https](../../_security-deck-rules/rules/cspm/appsec.cdn-https.md) %}

{% include [appsec.ddos-protection.l7](../../_security-deck-rules/rules/cspm/appsec.ddos-protection.l7.md) %}

{% include [appsec.ddos-protection.l3](../../_security-deck-rules/rules/cspm/appsec.ddos-protection.l3.md) %}

{% include [appsec.periodic-scan](../../_security-deck-rules/rules/cspm/appsec.periodic-scan.md) %}

{% include [appsec.use-arl](../../_security-deck-rules/rules/cspm/appsec.use-arl.md) %}

{% include [appsec.use-smartcaptcha](../../_security-deck-rules/rules/cspm/appsec.use-smartcaptcha.md) %}

{% include [appsec.use-sws](../../_security-deck-rules/rules/cspm/appsec.use-sws.md) %}

{% include [appsec.use-waf](../../_security-deck-rules/rules/cspm/appsec.use-waf.md) %}

{% include [appsec.secure-registry](../../_security-deck-rules/rules/cspm/appsec.secure-registry.md) %}

{% include [aws-token](../../_security-deck-rules/rules/cspm/aws-token.md) %}

{% include [backup.compute-disks](../../_security-deck-rules/rules/cspm/backup.compute-disks.md) %}

{% include [crypto.certificate-validity](../../_security-deck-rules/rules/cspm/crypto.certificate-validity.md) %}

{% include [crypto.keys-deletion-protection](../../_security-deck-rules/rules/cspm/crypto.keys-deletion-protection.md) %}

{% include [crypto.keys-hsm](../../_security-deck-rules/rules/cspm/crypto.keys-hsm.md) %}

{% include [crypto.keys-rotation](../../_security-deck-rules/rules/cspm/crypto.keys-rotation.md) %}

{% include [crypto.managed-vm-kms](../../_security-deck-rules/rules/cspm/crypto.managed-vm-kms.md) %}

{% include [crypto.secrets-lockbox](../../_security-deck-rules/rules/cspm/crypto.secrets-lockbox.md) %}

{% include [crypto.secrets-serverless](../../_security-deck-rules/rules/cspm/crypto.secrets-serverless.md) %}

{% include [data.object-storage-encryption](../../_security-deck-rules/rules/cspm/data.object-storage-encryption.md) %}

{% include [data.storage-https](../../_security-deck-rules/rules/cspm/data.storage-https.md) %}

{% include [db.db-deletion-protection](../../_security-deck-rules/rules/cspm/db.db-deletion-protection.md) %}

{% include [cookie-timeout.organization](../../_security-deck-rules/rules/cspm/cookie-timeout.organization.md) %}

{% include [k8s.network-firewall-scope](../../_security-deck-rules/rules/cspm/k8s.network-firewall-scope.md) %}

{% include [k8s.network-policy](../../_security-deck-rules/rules/cspm/k8s.network-policy.md) %}

{% include [network.db-ip](../../_security-deck-rules/rules/cspm/network.db-ip.md) %}

{% include [network.db-security-group](../../_security-deck-rules/rules/cspm/network.db-security-group.md) %}

{% include [network.firewall](../../_security-deck-rules/rules/cspm/network.firewall.md) %}

{% include [network.network-firewall-scope](../../_security-deck-rules/rules/cspm/network.network-firewall-scope.md) %}

{% include [network.network-firewall](../../_security-deck-rules/rules/cspm/network.network-firewall.md) %}

{% include [network.serverless-uses-vpc](../../_security-deck-rules/rules/cspm/network.serverless-uses-vpc.md) %}

{% include [network.ydb-public](../../_security-deck-rules/rules/cspm/network.ydb-public.md) %}

{% include [o11y.audit-trails](../../_security-deck-rules/rules/cspm/o11y.audit-trails.md) %}

{% include [o11y.data-plane-events](../../_security-deck-rules/rules/cspm/o11y.data-plane-events.md) %}

{% include [s3.used-object-lock](../../_security-deck-rules/rules/cspm/s3.used-object-lock.md) %}

{% include [trusted-ip](../../_security-deck-rules/rules/cspm/trusted-ip.md) %}

{% include [trusted-ip-k8s](../../_security-deck-rules/rules/cspm/trusted-ip-k8s.md) %}

## {{ kspm-name }} — {{ kspm-full-name }} {#kspm}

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

