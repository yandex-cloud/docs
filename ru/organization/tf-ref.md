---
title: Справочник {{ TF }} для {{ org-full-name }}
description: На этой странице приведен справочник ресурсов и источников данных провайдера {{ TF }}, которые поддерживаются для сервиса {{ org-full-name }}.
alternate:
  - href: ru/organization/tf-ref.md
    type: text/markdown
    title: Markdown version
---

# Справочник {{ TF }} для {{ org-full-name }}

{% include [terraform-ref-intro](../_includes/terraform-ref-intro.md) %}

## Ресурсы {#resources}

Для {{ org-full-name }} поддерживаются следующие ресурсы провайдера {{ TF }}:

| **Ресурс {{ TF }}** | **Ресурс {{ yandex-cloud }}** |
| --- | --- |
| [yandex_organization_manager_organization_iam_policy_binding]({{ tf-provider-resources-link }}/organization_manager_organization_iam_policy_binding) | Назначение [политики авторизации](./operations/manage-access-policies.md) на организацию |
| [yandex_organizationmanager_group]({{ tf-provider-resources-link }}/organizationmanager_group) | [Группа пользователей](./concepts/groups.md) |
| [yandex_organizationmanager_group_iam_member]({{ tf-provider-resources-link }}/organizationmanager_group_iam_member) | [Назначение](../iam/concepts/access-control/index.md#access-bindings) прав доступа к группе пользователей |
| [yandex_organizationmanager_group_mapping]({{ tf-provider-resources-link }}/organizationmanager_group_mapping) | Настройка [сопоставления групп пользователей](./concepts/add-federation.md#group-mapping) |
| [yandex_organizationmanager_group_mapping_item]({{ tf-provider-resources-link }}/organizationmanager_group_mapping_item) | Элемент [сопоставления групп пользователей](./concepts/add-federation.md#group-mapping) |
| [yandex_organizationmanager_group_membership]({{ tf-provider-resources-link }}/organizationmanager_group_membership) | Участник [группы пользователей](./concepts/groups.md) |
| [yandex_organizationmanager_idp_application_linked_application]({{ tf-provider-resources-link }}/organizationmanager_idp_application_linked_application) | [Приложение-ссылка](./concepts/applications/linked.md) |
| [yandex_organizationmanager_idp_application_oauth_application]({{ tf-provider-resources-link }}/organizationmanager_idp_application_oauth_application) | [OIDC-приложение](./concepts/applications/oidc.md) |
| [yandex_organizationmanager_idp_application_oauth_application_assignment]({{ tf-provider-resources-link }}/organizationmanager_idp_application_oauth_application_assignment) | Назначение пользователя или группы пользователей [OIDC-приложению](./concepts/applications/oidc.md) |
| [yandex_organizationmanager_idp_application_saml_application]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application) | [SAML-приложение](./concepts/applications/saml.md) |
| [yandex_organizationmanager_idp_application_saml_application_assignment]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_application_assignment) | Назначение пользователя или группы пользователей [SAML-приложению](./concepts/applications/saml.md) |
| [yandex_organizationmanager_idp_application_saml_signature_certificate]({{ tf-provider-resources-link }}/organizationmanager_idp_application_saml_signature_certificate) | [Сертификат ключа проверки электронной подписи](./concepts/applications/saml.md#saml-certificate) SAML-приложения |
| [yandex_organizationmanager_idp_user]({{ tf-provider-resources-link }}/organizationmanager_idp_user) | [Локальный пользователь](../iam/concepts/users/accounts.md#local) |
| [yandex_organizationmanager_idp_userpool]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool) | [Пул пользователей](./concepts/user-pools.md) |
| [yandex_organizationmanager_idp_userpool_domain]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool_domain) | [Домен](./operations/user-pools/add-domain.md) пула пользователей |
| [yandex_organizationmanager_idp_userpool_iam_binding]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool_iam_binding) | Управление списком субъектов с одной [ролью](../iam/concepts/access-control/index.md#access-bindings) на пул пользователей. При изменении или удалении ресурса можно отозвать роль и у тех субъектов, которым ее назначили вне {{ TF }}. Не используйте `iam_binding` и `iam_member` для одной роли на одном пуле |
| [yandex_organizationmanager_idp_userpool_iam_member]({{ tf-provider-resources-link }}/organizationmanager_idp_userpool_iam_member) | [Назначение](../iam/concepts/access-control/index.md#access-bindings) прав доступа к пулу пользователей |
| [yandex_organizationmanager_mfa_enforcement]({{ tf-provider-resources-link }}/organizationmanager_mfa_enforcement) | [Политика MFA](./concepts/auth-security/mfa-policy.md) |
| [yandex_organizationmanager_mfa_enforcement_audience]({{ tf-provider-resources-link }}/organizationmanager_mfa_enforcement_audience) | Целевая группа [политики MFA](./concepts/auth-security/mfa-policy.md) |
| [yandex_organizationmanager_mfa_enforcement_excluded_audience]({{ tf-provider-resources-link }}/organizationmanager_mfa_enforcement_excluded_audience) | Пользователь или группа пользователей, [исключенные из политики MFA](./operations/mfa/excluded-audience.md) |
| [yandex_organizationmanager_organization_iam_binding]({{ tf-provider-resources-link }}/organizationmanager_organization_iam_binding) | [Назначение](../iam/concepts/access-control/index.md#access-bindings) прав доступа к организации. Имеет ограничение в 1000 привязок на ресурс. <br>Вместо `yandex_organizationmanager_organization_iam_binding` рекомендуется использовать `yandex_organizationmanager_organization_iam_member` |
| [yandex_organizationmanager_organization_iam_member]({{ tf-provider-resources-link }}/organizationmanager_organization_iam_member) | [Назначение](../iam/concepts/access-control/index.md#access-bindings) прав доступа к организации |
| [yandex_organizationmanager_os_login_settings]({{ tf-provider-resources-link }}/organizationmanager_os_login_settings) | Настройки доступа по [{{ oslogin }}](./concepts/os-login.md) |
| [yandex_organizationmanager_policy_authentication_policy_rule]({{ tf-provider-resources-link }}/organizationmanager_policy_authentication_policy_rule) | [Политика аутентификации](./concepts/authentication-policy.md) |
| [yandex_organizationmanager_saml_federation]({{ tf-provider-resources-link }}/organizationmanager_saml_federation) | [SAML-совместимая федерация удостоверений](./concepts/add-federation.md) |
| [yandex_organizationmanager_saml_federation_user_account]({{ tf-provider-resources-link }}/organizationmanager_saml_federation_user_account) | [Федеративный пользователь](./concepts/add-federation.md#saml-authentication) |
| [yandex_organizationmanager_user_ssh_key]({{ tf-provider-resources-link }}/organizationmanager_user_ssh_key) | [SSH-ключ](./concepts/os-login.md#ssh-keys) для доступа по {{ oslogin }} |


## Источники данных {#data-sources}

Для {{ org-full-name }} поддерживаются следующие источники данных провайдера {{ TF }}:

| **Источник данных {{ TF }}** | **Описание** |
| --- | --- |
| [yandex_organizationmanager_group]({{ tf-provider-datasources-link }}/organizationmanager_group) | Информация о [группе пользователей](./concepts/groups.md) |
| [yandex_organizationmanager_idp_application_linked_application]({{ tf-provider-datasources-link }}/organizationmanager_idp_application_linked_application) | Информация о [приложении-ссылке](./concepts/applications/linked.md) |
| [yandex_organizationmanager_idp_application_oauth_application]({{ tf-provider-datasources-link }}/organizationmanager_idp_application_oauth_application) | Информация о [OIDC-приложении](./concepts/applications/oidc.md) |
| [yandex_organizationmanager_idp_application_saml_application]({{ tf-provider-datasources-link }}/organizationmanager_idp_application_saml_application) | Информация о [SAML-приложении](./concepts/applications/saml.md) |
| [yandex_organizationmanager_idp_application_saml_signature_certificate]({{ tf-provider-datasources-link }}/organizationmanager_idp_application_saml_signature_certificate) | Информация о [сертификате ключа проверки электронной подписи](./concepts/applications/saml.md#saml-certificate) SAML-приложения |
| [yandex_organizationmanager_idp_user]({{ tf-provider-datasources-link }}/organizationmanager_idp_user) | Информация о [локальном пользователе](../iam/concepts/users/accounts.md#local) |
| [yandex_organizationmanager_idp_userpool]({{ tf-provider-datasources-link }}/organizationmanager_idp_userpool) | Информация о [пуле пользователей](./concepts/user-pools.md) |
| [yandex_organizationmanager_mfa_enforcement]({{ tf-provider-datasources-link }}/organizationmanager_mfa_enforcement) | Информация о [политике MFA](./concepts/auth-security/mfa-policy.md) |
| [yandex_organizationmanager_os_login_settings]({{ tf-provider-datasources-link }}/organizationmanager_os_login_settings) | Информация о настройках доступа по [{{ oslogin }}](./concepts/os-login.md) |
| [yandex_organizationmanager_policy_authentication_policy_rule]({{ tf-provider-datasources-link }}/organizationmanager_policy_authentication_policy_rule) | Информация о [политике аутентификации](./concepts/authentication-policy.md) |
| [yandex_organizationmanager_saml_federation]({{ tf-provider-datasources-link }}/organizationmanager_saml_federation) | Информация о [SAML-совместимой федерации удостоверений](./concepts/add-federation.md) |
| [yandex_organizationmanager_saml_federation_user_account]({{ tf-provider-datasources-link }}/organizationmanager_saml_federation_user_account) | Информация о [федеративном пользователе](./concepts/add-federation.md#saml-authentication) |
| [yandex_organizationmanager_user_ssh_key]({{ tf-provider-datasources-link }}/organizationmanager_user_ssh_key) | Информация о [SSH-ключе](./concepts/os-login.md#ssh-keys) пользователя |
