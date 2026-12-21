---
title: Руководства по безопасности
description: Различные сценарии использования по безопасности в {{ yandex-cloud }}.
alternate:
  - href: ru/tutorials/security/index.md
    type: text/markdown
    title: Markdown version
---

# Руководства по безопасности

* [{#T}](user-group-access-control.md)
* [Создание L7-балансировщика с защитой от DDoS](alb-with-ddos-protection/index.md)
* [{#T}](sws-basic-protection.md)
* [{#T}](solidwall-waf.md)
* [{#T}](alb-ingress-with-sws-profile.md)
* [{#T}](migration-from-nlb-to-alb/index.md)
* [Терминирование TLS-соединений](tls-termination/index.md)
* [Передача логов с виртуальной машины в {{ cloud-logging-full-name }}](vm-fluent-bit-logging.md)
* [Безопасное хранение паролей для {{ GL }} CI в виде секретов {{ lockbox-full-name }}](gitlab-lockbox-integration.md)
* [{#T}](static-key-in-lockbox/index.md)
* [{#T}](sa-oslogin-ansible.md)
* [{#T}](protected-access-to-content/index.md)
* [{#T}](audit-trails-events-to-kuma/index.md)
* [{#T}](search-events-audit-logs/index.md)
* [{#T}](wlif-github-integration.md)
* [{#T}](wlif-gitlab-integration.md)
* [{#T}](wlif-k8s-integration.md)
* [{#T}](wlif-managed-k8s-integration.md)
* [{#T}](coi-fluent-bit-logging.md)
* [{#T}](../container-infrastructure/k8s-fluent-bit-logging.md)
* [{#T}](balancer-with-sws-profile/index.md)
* [{#T}](distributed-secured-infrastructure.md)
* [{#T}](different-folders-services.md)
* [{#T}](alerts-monitoring.md)
* [{#T}](maxpatrol/index.md)
* [{#T}](export-logs-to-splunk.md)
* [{#T}](export-logs-to-arcsight.md)
* [{#T}](mgp-to-monium-logs.md)
* [{#T}](info-for-federal-ip-whitelist.md)
* [{#T}](ephemeral-key-storage.md)
* [{#T}](traces-for-litellm-proxy.md)
* [{#T}](kspm-external-kyverno-policies.md)

## Управление федерациями удостоверений {#federations}

* [{#T}](integration-adfs.md)
* [{#T}](integration-gworkspace.md)
* [{#T}](integration-azure.md)
* [{#T}](integration-keycloak.md)

### Сопоставление групп пользователей {#matching-user-groups}

* [{#T}](adfs.md)
* [{#T}](entra-id.md)
* [{#T}](keycloak.md)

## Сценарии использования {{ captcha-full-name }} {#smartcaptcha}

* [{#T}](mobile-app/website.md)
* [{#T}](mobile-app/android/quickstart-android.md)
* [{#T}](mobile-app/android/invisible-captcha-android.md)
* [{#T}](mobile-app/android/quickstart-android-flutter.md)
* [{#T}](mobile-app/ios/quickstart-ios.md)
* [{#T}](../container-infrastructure/kubernetes-lockbox-secrets.md)
* [{#T}](../container-infrastructure/kms-k8s.md)
* [{#T}](../container-infrastructure/sign-cr-with-cosign.md)
* [{#T}](terraform-key.md)
* [{#T}](terraform-secret.md)
* [{#T}](vault-secret.md)

## Шифрование данных {#encrypt}

* [{#T}](encrypt/index.md)
* [{#T}](encrypt/cli-api.md)
* [{#T}](encrypt/sdk.md)
* [{#T}](encrypt/aws-encryption-sdk.md)
* [{#T}](encrypt/google-tink.md)
* [{#T}](wlif-github-integration.md)
* [{#T}](server-side-encryption.md)

## Интеграции федераций удостоверений сервисных аккаунтов {#wlif-integration}

* [{#T}](wlif-github-integration.md)
* [{#T}](wlif-gitlab-integration.md)
* [{#T}](wlif-k8s-integration.md)
* [{#T}](wlif-managed-k8s-integration.md)

## Настройка единого входа в приложения (SSO) {#sso}

* [1С:Предприятие](./single-sign-on/oidc-1c-enterprise.md)
* Cloud.ru
    * [{#T}](./single-sign-on/cloud-ru/saml-cloud-ru.md)
    * [{#T}](./single-sign-on/cloud-ru/oidc-cloud-ru.md)
* Grafana Cloud
    * [{#T}](./single-sign-on/grafana/saml-grafana.md)
    * [{#T}](./single-sign-on/grafana/oidc-grafana.md)
* [Grafana OSS](./single-sign-on/oidc-grafana-oss.md)
* [Harbor](./single-sign-on/oidc-harbor.md)
* Jenkins
    * [{#T}](./single-sign-on/jenkins/saml-jenkins.md)
    * [{#T}](./single-sign-on/jenkins/oidc-jenkins.md)
* LibreChat
    * [SAML](./single-sign-on/librechat/saml-librechat.md)
    * [OpenID Connect](./single-sign-on/librechat/oidc-librechat.md)
* Loop
    * [{#T}](./single-sign-on/loop/saml-loop.md)
    * [{#T}](./single-sign-on/loop/oidc-loop.md)
* [{{ mgl-name }}](./single-sign-on/saml-managed-gitlab.md)
* [{{ mos-name }}](./single-sign-on/saml-opensearch.md)
* MWS
    * [OpenID Connect](./single-sign-on/oidc-mws.md)
    * [SAML](./single-sign-on/saml-mws.md)
* OpenCode Console
    * [SAML](./single-sign-on/opencode/saml-opencode.md)
    * [OpenID Connect](./single-sign-on/opencode/oidc-opencode.md)
* [{{ OS }}](./single-sign-on/saml-opensearch-self-managed.md)
* OpenVPN
    * [OpenVPN Access Server](./single-sign-on/saml-ovpn.md)
    * [OpenVPN Community Edition](./single-sign-on/oidc-ovpn.md)
* [Open WebUI](./single-sign-on/oidc-open-webui.md)
* Selectel
    * [SAML](./single-sign-on/saml-selectel.md)
    * [OpenID Connect](./single-sign-on/oidc-selectel.md)
* [Sentry](./single-sign-on/saml-sentry.md)
* [SonarQube](single-sign-on/saml-sonarqube.md)
* Time
    * [{#T}](./single-sign-on/time/saml-time.md)
    * [{#T}](./single-sign-on/time/oidc-time.md)
* [{#T}](./single-sign-on/saml-vk-cloud.md)
* [Zabbix](./single-sign-on/saml-zabbix.md)
* [МТС Линк](./single-sign-on/saml-mts-link.md)
* [Пассворк](./single-sign-on/saml-passwork.md)
* [{{ yandex-360 }}](./single-sign-on/saml-yandex-360.md)
* Яндекс Браузер для организаций
    * [SAML](./single-sign-on/saml-ya-browser-corporate.md)
    * [OpenID Connect](./single-sign-on/oidc-ya-browser-corporate.md)
* [Настройка единого входа в приложения, не поддерживающие SSO](./single-sign-on/oidc-nginx-oauth2-proxy.md)
