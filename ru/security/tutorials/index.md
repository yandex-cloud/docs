---
title: Практические руководства по безопасности в {{ yandex-cloud }}
description: Различные практические руководства по безопасности в {{ yandex-cloud }}.
alternate:
  - href: ru/security/tutorials/index.md
    type: text/markdown
    title: Markdown version
---

# Практические руководства по безопасности в {{ yandex-cloud }}

* [{#T}](./info-for-federal-ip-whitelist.md)

## Аутентификация и управление доступом {#authentication}

* [{#T}](authentication/user-group-access-control.md)
* [{#T}](authentication/sa-oslogin-ansible.md)
* Управление федерациями удостоверений
    * [{#T}](authentication/integration-adfs.md)
    * [{#T}](authentication/integration-gworkspace.md)
    * [{#T}](authentication/integration-azure.md)
    * [{#T}](authentication/integration-keycloak.md)
    * Сопоставление групп пользователей
        * [{#T}](authentication/adfs.md)
        * [{#T}](authentication/entra-id.md)
        * [{#T}](authentication/keycloak.md)

## Настройка SSO {#single-sign-on}

* [{#T}](single-sign-on/oidc-1c-enterprise.md)
* Cloud.ru
    * [{#T}](single-sign-on/saml-cloud-ru.md)
    * [{#T}](single-sign-on/oidc-cloud-ru.md)
* Grafana
    * [{#T}](single-sign-on/saml-grafana.md)
    * [{#T}](single-sign-on/oidc-grafana.md)
    * [{#T}](single-sign-on/oidc-grafana-oss.md)
* [{#T}](single-sign-on/oidc-harbor.md)
* Jenkins
    * [{#T}](single-sign-on/saml-jenkins.md)
    * [{#T}](single-sign-on/oidc-jenkins.md)
* LibreChat
    * [SAML](single-sign-on/saml-librechat.md)
    * [OpenID Connect](single-sign-on/oidc-librechat.md)
* Loop
    * [{#T}](single-sign-on/saml-loop.md)
    * [{#T}](single-sign-on/oidc-loop.md)
* [{#T}](single-sign-on/saml-managed-gitlab.md)
* [{#T}](single-sign-on/saml-opensearch.md)
* [{#T}](single-sign-on/oidc-mws.md)
* [{#T}](single-sign-on/saml-mws.md)
* [{#T}](single-sign-on/saml-opensearch-self-managed.md)
* OpenCode Console
    * [{#T}](single-sign-on/saml-opencode.md)
    * [{#T}](single-sign-on/oidc-opencode.md)
* OpenVPN
    * [{#T}](single-sign-on/saml-ovpn.md)
    * [{#T}](single-sign-on/oidc-ovpn.md)
* [{#T}](single-sign-on/oidc-open-webui.md)
* [{#T}](single-sign-on/saml-selectel.md)
* [{#T}](single-sign-on/oidc-selectel.md)
* [{#T}](single-sign-on/saml-sentry.md)
* [{#T}](single-sign-on/saml-sonarqube.md)
* Time
    * [{#T}](single-sign-on/saml-time.md)
    * [{#T}](single-sign-on/oidc-time.md)
* [{#T}](single-sign-on/saml-vk-cloud.md)
* [{#T}](single-sign-on/saml-zabbix.md)
* [{#T}](single-sign-on/saml-passwork.md)
* [{#T}](single-sign-on/saml-yandex-360.md)
* Яндекс Браузер для организаций
    * [SAML](single-sign-on/saml-ya-browser-corporate.md)
    * [OpenID Connect](single-sign-on/oidc-ya-browser-corporate.md)
* [{#T}](single-sign-on/oidc-nginx-oauth2-proxy.md)

## Сетевая безопасность {#network-security}

* [{#T}](network-security/virtual-hosting.md)
* [{#T}](network-security/bucket-to-bucket-copying.md)
* [{#T}](network-security/data-transfer-direct-to-mch.md)
* [{#T}](network-security/alb-with-ddos-protection/index.md)
* [{#T}](network-security/remote-wireguard-vpn.md)
* [{#T}](network-security/protected-access-to-content/index.md)

## Безопасная конфигурация виртуальной среды {#virtualenv-safe-config}

* [{#T}](virtualenv-safe-config/gatsby-static-website.md)
* [{#T}](virtualenv-safe-config/lockbox-and-airflow.md)
* [{#T}](virtualenv-safe-config/nodejs-cron-restart-vm.md)
* Миграция сервисов с балансировщика NLB на L7-балансировщик ALB для защиты от DDoS-атак с помощью {{ sws-full-name }}
    * [{#T}](virtualenv-safe-config/nlb-with-target-resource-vm.md)
    * [{#T}](virtualenv-safe-config/nlb-with-target-resource-group-vm.md)
    * [{#T}](virtualenv-safe-config/nlb-as-target-resource-alb.md)

## Шифрование данных и управление ключами {#data-encryption-and-key-management}

* Шифрование данных
    * [{#T}](data-encryption-and-key-management/choose-encryption-method.md)
    * [{#T}](data-encryption-and-key-management/cli-api.md)
    * [{#T}](data-encryption-and-key-management/sdk.md)
    * [{#T}](data-encryption-and-key-management/aws-encryption-sdk.md)
    * [{#T}](data-encryption-and-key-management/google-tink.md)
* [{#T}](data-encryption-and-key-management/terraform-key.md)
* [{#T}](data-encryption-and-key-management/terraform-secret.md)
* [{#T}](data-encryption-and-key-management/vault-secret.md)
* [{#T}](data-encryption-and-key-management/secure-password-script/index.md)
* [{#T}](data-encryption-and-key-management/tls-termination/index.md)
* [{#T}](data-encryption-and-key-management/gitlab-lockbox-integration.md)
* [{#T}](data-encryption-and-key-management/static-key-in-lockbox/index.md)
* [{#T}](data-encryption-and-key-management/wlif-github-integration.md)
* [{#T}](data-encryption-and-key-management/wlif-gitlab-integration.md)
* [{#T}](data-encryption-and-key-management/ephemeral-key-storage.md)

## Сбор, мониторинг и анализ аудитных логов {#audit-logs}

* [{#T}](audit-logs/search-bucket.md)
* [{#T}](audit-logs/search-cloud-logging.md)
* [{#T}](audit-logs/alerts-monitoring.md)
* Экспорт аудитных логов в SIEM
    * [{#T}](audit-logs/maxpatrol/index.md)
    * [{#T}](audit-logs/export-logs-to-splunk.md)
    * [{#T}](audit-logs/export-logs-to-arcsight.md)
    * [{#T}](audit-logs/audit-trails-events-to-kuma/index.md)
* [{#T}](audit-logs/vm-fluent-bit-logging.md)
* [{#T}](audit-logs/coi-fluent-bit-logging.md)

## Защита приложений {#app-security}

* [{#T}](app-security/ci-cd-serverless.md)
* [{#T}](app-security/websocket-app.md)
* [{#T}](app-security/balancer-with-sws-profile/index.md)
* [{#T}](app-security/api-gw-sws-integration.md)
* [{#T}](app-security/traffic-sources-management.md)
* [{#T}](app-security/website.md)
* [{#T}](app-security/quickstart-android.md)
* [{#T}](app-security/invisible-captcha-android.md)
* [{#T}](app-security/quickstart-android-flutter.md)
* [{#T}](app-security/quickstart-ios.md)

## Безопасность {{ k8s }} {#kubernetes-security}

* [{#T}](kubernetes-security/kms-k8s.md)
* [{#T}](kubernetes-security/sign-cr-with-cosign.md)
* [{#T}](kubernetes-security/kubernetes-lockbox-secrets.md)
* [{#T}](kubernetes-security/wlif-k8s-integration.md)
* [{#T}](kubernetes-security/wlif-managed-k8s-integration.md)
* [{#T}](kubernetes-security/alb-ingress-with-sws-profile.md)
* [{#T}](kubernetes-security/nlb-with-target-resource-k8s/index.md)
* [{#T}](kubernetes-security/k8s-fluent-bit-logging.md)
