---
title: Инструкции по работе с {{ org-full-name }}
description: Из статьи вы узнаете, как работать с {{ org-full-name }} в {{ yandex-cloud }}.
alternate:
  - href: ru/organization/operations/index.md
    type: text/markdown
    title: Markdown version
---

# Инструкции по работе с {{ org-full-name }}

## Настройка уведомлений {#setup-notifications}

* [{#T}](./subscribe-user-for-notifications.md)

## Управление организациями {#manage-orgs}

* [{#T}](./enable-org.md)
* [{#T}](./organization-get-id.md)
* [{#T}](./org-profile.md)
* [{#T}](./manage-organizations.md)
* [{#T}](./manage-access-policies.md)
* [{#T}](./hide-user-info.md)
* [{#T}](./delete-org.md)
* [{#T}](./add-region.md)
* [{#T}](./manage-branding.md)

## Управление пользователями {#manage-users}

* [{#T}](./add-account.md)
* [{#T}](./users-get.md)
* [{#T}](./user-pools/edit-user.md)
* [{#T}](./user-pools/reset-user-password.md)
* [{#T}](./add-role.md)
* [{#T}](./get-users-groups.md)
* [{#T}](./user-pools/deactivate-user.md)
* [{#T}](./user-pools/activate-user.md)
* [{#T}](./user-pools/user-get-logs.md)
* [{#T}](./manage-sessions.md)
* [{#T}](./edit-account.md)
* [{#T}](./leave-organization.md)

## Управление аккаунтом пользователя {#manage-user-account}

* [{#T}](./user-account/first-login.md)
* [{#T}](./manage-account.md)
* [{#T}](./user-account/reset-password.md)
* [{#T}](./user-account/troubleshooting.md)

## Управление группами пользователей {#manage-groups}

* [{#T}](./create-group.md)
* [{#T}](./group-get-id.md)
* [{#T}](./add-member-group.md)
* [{#T}](./edit-group.md)
* [{#T}](./access-manage-group.md)
* [{#T}](./access-group.md)
* [{#T}](./get-users-groups.md)
* [{#T}](./delete-member-group.md)
* [{#T}](./delete-group.md)

## Управление федерациями удостоверений {#manage-feds}

* [{#T}](./setup-federation.md)
* [{#T}](./federation-group-mapping.md)
* [{#T}](./renew-yc-certificate.md)
* [{#T}](./manage-domain-in-federation.md)
* [{#T}](./delete-federation.md)

## Управление пулами пользователей {#manage-userpools}

* [{#T}](./user-pools/create-userpool.md)
* [{#T}](./user-pools/edit-userpool.md)
* [{#T}](./user-pools/manage-domain.md)
* [{#T}](./user-pools/set-access-bindings-userpool.md)
* [{#T}](./user-pools/set-password-policy.md)
* [{#T}](./user-pools/get-list-userpools.md)
* [{#T}](./user-pools/get-userpool.md)
* [{#T}](./user-pools/delete-userpool.md)
* [{#T}](./user-pools/get-list-users.md)

## Управление доменами {#manage-domains}

* [{#T}](./user-pools/add-domain.md)
* [{#T}](./user-pools/validate-domain.md)
* [{#T}](./user-pools/list-domain.md)
* [{#T}](./user-pools/get-domain.md)
* [{#T}](./user-pools/delete-domain.md)

## Управление SAML-приложениями {#manage-saml-applications}

* [{#T}](./applications/saml-create.md)
* [{#T}](./applications/saml-update.md)
* [{#T}](./applications/saml-set-access-bindings.md)
* [{#T}](./applications/saml-get.md)
* [{#T}](./applications/saml-deactivate-remove.md)

## Управление OIDC-приложениями {#manage-oidc-applications}

* [{#T}](./applications/oidc-create.md)
* [{#T}](./applications/oidc-update.md)
* [{#T}](./applications/oidc-set-access-bindings.md)
* [{#T}](./applications/oidc-list.md)
* [{#T}](./applications/oidc-get.md)
* [{#T}](./applications/oidc-deactivate-remove.md)

## Управление приложениями-ссылками {#manage-linked-applications}

* [{#T}](./applications/linked-create.md)
* [{#T}](./applications/linked-update.md)
* [{#T}](./applications/linked-set-access-bindings.md)
* [{#T}](./applications/linked-get.md)
* [{#T}](./applications/linked-deactivate-remove.md)

## Управление SCIM-подключением и синхронизацией {#manage-scim}

* [{#T}](./applications/scim-create.md)
* [{#T}](./applications/scim-configure.md)
* [{#T}](./applications/scim-activate-deactivate.md)
* [{#T}](./applications/scim-delete.md)

## Авторизация и аутентификация {#auths}

* [{#T}](./add-ssh.md)
* [{#T}](./delete-ssh.md)
* [{#T}](./enable-refresh-tokens.md)
* [{#T}](./enable-2fa-access.md)
* [{#T}](./manage-sspr.md)

### Управление MFA {#manage-mfa-policies}

* [{#T}](./mfa/create-policy.md)
* [{#T}](./mfa/add-users.md)
* [{#T}](./mfa/excluded-audience.md)
* [{#T}](./mfa/update-policy.md)
* [{#T}](./mfa/deactivate-reactivate-policy.md)
* [{#T}](./mfa/delete-policy.md)
* [{#T}](./mfa/manage-verification.md)

### Управление политиками аутентификации {#manage-authentication-policies}

* [{#T}](./authentication-policies/create.md)
* [{#T}](./authentication-policies/activate-deactivate.md)
* [{#T}](./authentication-policies/update.md)
* [{#T}](./authentication-policies/delete.md)

### Управление политиками использования аутентификаторов {#manage-authenticator-usage-policies}

* [{#T}](./authenticator-usage-policies/create-policy.md)
* [{#T}](./authenticator-usage-policies/add-users.md)
* [{#T}](./authenticator-usage-policies/excluded-audience.md)
* [{#T}](./authenticator-usage-policies/update-policy.md)
* [{#T}](./authenticator-usage-policies/activate-deactivate.md)
* [{#T}](./authenticator-usage-policies/delete-policy.md)

### Управление беспарольным входом {#manage-passwordless}

* [{#T}](./sign-in-policies/create.md)
* [{#T}](./sign-in-policies/add-users.md)
* [{#T}](./sign-in-policies/excluded-audience.md)
* [{#T}](./sign-in-policies/update.md)
* [{#T}](./sign-in-policies/activate-deactivate.md)
* [{#T}](./sign-in-policies/delete.md)

### Работа с {{ oslogin }} {#os-login}

* [{#T}](./os-login-access.md)
* [{#T}](./os-login-profile-create.md)

## Управление доступом {#access-control}

* [{#T}](./add-org-admin.md)
* [{#T}](./add-role.md)
* [{#T}](./groups-access-binding.md)
* [{#T}](./org-list-bindings.md)
* [{#T}](./revoke-role.md)
* [{#T}](./view-subject-access-bindings.md)

## Синхронизация пользователей и групп с внешними службами каталогов {#sync-external}

* [{#T}](./sync-external/sync-ad.md)
* [{#T}](./sync-external/sync-ldap.md)

## Управление тарификацией {{ org-full-name }} {#manage-billing}

* [{#T}](./manage-billing.md)
