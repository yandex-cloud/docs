[Документация Yandex Cloud](../index.md) > Yandex Identity Hub > Identity Hub

# Yandex Identity Hub

## Начало работы

 - [Создать первую организацию](quickstart.md)

 - [Пригласить нового пользователя и назначить роли](add-account-and-assign-roles.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

 - [Подписать пользователя на уведомления](operations/subscribe-user-for-notifications.md)

### Управление организациями

 - [Обзор](operations/organizations-overview.md)

 - [Создать организацию](operations/enable-org.md)

 - [Получить идентификатор организации](operations/organization-get-id.md)

 - [Изменить данные организации](operations/org-profile.md)

 - [Управление несколькими организациями](operations/manage-organizations.md)

 - [Управлять политиками авторизации](operations/manage-access-policies.md)

 - [Запретить просматривать информацию о членах организации](operations/hide-user-info.md)

 - [Удалить организацию](operations/delete-org.md)

 - [Создать управляемую организацию](operations/add-region.md)

 - [Настроить брендирование](operations/manage-branding.md)

### Управление пользователями

 - [Обзор](operations/manage-users.md)

 - [Добавить пользователя](operations/add-account.md)

 - [Получить информацию о пользователе](operations/users-get.md)

 - [Изменить данные локального пользователя](operations/user-pools/edit-user.md)

 - [Изменить пароль локального пользователя](operations/user-pools/reset-user-password.md)

 - [Посмотреть группы пользователя](operations/get-users-groups.md)

 - [Активировать пользователя](operations/user-pools/activate-user.md)

 - [Деактивировать пользователя](operations/user-pools/deactivate-user.md)

 - [Посмотреть и снять блокировку входа](operations/user-pools/user-block.md)

 - [Посмотреть логи пользователя](operations/user-pools/user-get-logs.md)

 - [Управлять сессиями пользователя](operations/manage-sessions.md)

 - [Удалить аккаунт пользователя](operations/edit-account.md)

 - [Покинуть организацию](operations/leave-organization.md)

### Управление аккаунтом пользователя

 - [Обзор](operations/user-account/index.md)

 - [Первый вход в консоль](operations/user-account/first-login.md)

 - [Управление аккаунтом на портале «Мой аккаунт»](operations/manage-account.md)

 - [Сброс пароля пользователя](operations/user-account/reset-password.md)

 - [Решение проблем](operations/user-account/troubleshooting.md)

### Управление группами пользователей

 - [Обзор](operations/manage-groups.md)

 - [Создать группу](operations/create-group.md)

 - [Получить идентификатор группы](operations/group-get-id.md)

 - [Добавить участников](operations/add-member-group.md)

 - [Редактировать группу](operations/edit-group.md)

 - [Настроить доступ к управлению группой](operations/access-manage-group.md)

 - [Назначить права доступа группе](operations/access-group.md)

 - [Посмотреть группы пользователя](operations/get-users-groups.md)

 - [Удалить участников](operations/delete-member-group.md)

 - [Удалить группу](operations/delete-group.md)

### Управление федерациями удостоверений

 - [Обзор](operations/manage-federations.md)

 - [Настроить федерацию удостоверений](operations/setup-federation.md)

 - [Настроить сопоставление групп федеративных пользователей](operations/federation-group-mapping.md)

 - [Обновить SAML-сертификат Yandex Cloud](operations/renew-yc-certificate.md)

 - [Настроить домен в федерации удостоверений](operations/manage-domain-in-federation.md)

 - [Удалить федерацию удостоверений](operations/delete-federation.md)

### Управление пулами пользователей

 - [Создать пул пользователей](operations/user-pools/create-userpool.md)

 - [Изменить пул пользователей](operations/user-pools/edit-userpool.md)

 - [Настроить домен в пуле пользователей](operations/user-pools/manage-domain.md)

 - [Получить список пулов пользователей](operations/user-pools/get-list-userpools.md)

 - [Получить информацию о пуле пользователей](operations/user-pools/get-userpool.md)

 - [Получить список пользователей в пуле](operations/user-pools/get-list-users.md)

 - [Настроить доступ к пулу пользователей](operations/user-pools/set-access-bindings-userpool.md)

 - [Настроить парольную политику](operations/user-pools/set-password-policy.md)

 - [Удалить пул пользователей](operations/user-pools/delete-userpool.md)

### Управление доменами

 - [Привязать домен](operations/user-pools/add-domain.md)

 - [Подтвердить домен](operations/user-pools/validate-domain.md)

 - [Получить список доменов](operations/user-pools/list-domain.md)

 - [Получить информацию о домене](operations/user-pools/get-domain.md)

 - [Удалить домен](operations/user-pools/delete-domain.md)

### Управление приложениями

#### SAML-приложения

 - [Создать приложение](operations/applications/saml-create.md)

 - [Изменить приложение](operations/applications/saml-update.md)

 - [Настроить доступ к приложению](operations/applications/saml-set-access-bindings.md)

 - [Получить информацию о приложении](operations/applications/saml-get.md)

 - [Деактивировать и удалить приложение](operations/applications/saml-deactivate-remove.md)

#### OIDC-приложения

 - [Создать приложение](operations/applications/oidc-create.md)

 - [Изменить приложение](operations/applications/oidc-update.md)

 - [Настроить доступ к приложению](operations/applications/oidc-set-access-bindings.md)

 - [Получить список приложений](operations/applications/oidc-list.md)

 - [Получить информацию о приложении](operations/applications/oidc-get.md)

 - [Деактивировать и удалить приложение](operations/applications/oidc-deactivate-remove.md)

#### Приложения-ссылки

 - [Создать приложение](operations/applications/linked-create.md)

 - [Изменить приложение](operations/applications/linked-update.md)

 - [Настроить доступ к приложению](operations/applications/linked-set-access-bindings.md)

 - [Получить информацию о приложении](operations/applications/linked-get.md)

 - [Деактивировать и удалить приложение](operations/applications/linked-deactivate-remove.md)

#### Синхронизация по протоколу SCIM

 - [Настроить подключение](operations/applications/scim-create.md)

 - [Настроить синхронизацию](operations/applications/scim-configure.md)

 - [Активировать, приостановить и деактивировать синхронизацию](operations/applications/scim-activate-deactivate.md)

 - [Удалить подключение](operations/applications/scim-delete.md)

### Аутентификация

 - [Добавить SSH-ключ](operations/add-ssh.md)

 - [Удалить SSH-ключ](operations/delete-ssh.md)

 - [Включить refresh-токены](operations/enable-refresh-tokens.md)

 - [Включить требование двухфакторной аутентификации для аккаунтов на Яндексе](operations/enable-2fa-access.md)

 - [Настроить самостоятельный сброс пароля пользователями (SSPR)](operations/manage-sspr.md)

#### Управление MFA

 - [Создать политику](operations/mfa/create-policy.md)

 - [Применить политику к пользователям](operations/mfa/add-users.md)

 - [Управлять исключениями политики](operations/mfa/excluded-audience.md)

 - [Изменить политику](operations/mfa/update-policy.md)

 - [Активировать и деактивировать политику](operations/mfa/deactivate-reactivate-policy.md)

 - [Удалить политику](operations/mfa/delete-policy.md)

 - [Удалить аутентификатор и сбросить дату верификации](operations/mfa/manage-verification.md)

#### Управление политиками аутентификации

 - [Создать политику](operations/authentication-policies/create.md)

 - [Активировать и деактивировать политику](operations/authentication-policies/activate-deactivate.md)

 - [Изменить политику](operations/authentication-policies/update.md)

 - [Удалить политику](operations/authentication-policies/delete.md)

#### Управление политиками использования аутентификаторов

 - [Создать политику](operations/authenticator-usage-policies/create-policy.md)

 - [Применить политику к пользователям](operations/authenticator-usage-policies/add-users.md)

 - [Управлять исключениями политики](operations/authenticator-usage-policies/excluded-audience.md)

 - [Изменить политику](operations/authenticator-usage-policies/update-policy.md)

 - [Активировать и деактивировать политику](operations/authenticator-usage-policies/activate-deactivate.md)

 - [Удалить политику](operations/authenticator-usage-policies/delete-policy.md)

#### Управление беспарольным входом

 - [Создать политику входа](operations/sign-in-policies/create.md)

 - [Применить политику входа к пользователям](operations/sign-in-policies/add-users.md)

 - [Управлять исключениями политики входа](operations/sign-in-policies/excluded-audience.md)

 - [Изменить политику входа](operations/sign-in-policies/update.md)

 - [Активировать и деактивировать политику входа](operations/sign-in-policies/activate-deactivate.md)

 - [Удалить политику входа](operations/sign-in-policies/delete.md)

#### Работа с OS Login

 - [Включить доступ по OS Login](operations/os-login-access.md)

 - [Создать профиль OS Login](operations/os-login-profile-create.md)

### Управление доступом

 - [Обзор](operations/security.md)

 - [Назначить пользователя администратором организации](operations/add-org-admin.md)

 - [Назначить роль пользователю](operations/add-role.md)

 - [Назначить роль группе пользователей](operations/groups-access-binding.md)

 - [Посмотреть роли, назначенные в организации](operations/org-list-bindings.md)

 - [Просмотреть список доступов субъекта](operations/view-subject-access-bindings.md)

 - [Отозвать роль у пользователя](operations/revoke-role.md)

### Синхронизация с внешними службами каталогов

 - [Обзор](operations/sync-external/index.md)

 - [Active Directory](operations/sync-external/sync-ad.md)

 - [LDAP-совместимые службы каталогов](operations/sync-external/sync-ldap.md)

 - [Управлять тарификацией Yandex Identity Hub](operations/manage-billing.md)

## Практические руководства

 - [Все руководства](tutorials/index.md)

 - [Разграничение прав доступа для групп пользователей](tutorials/user-group-access-control.md)

### Управление федерациями удостоверений

 - [Обзор](tutorials/federations/index.md)

 - [Аутентификация с помощью Active Directory](tutorials/federations/integration-adfs.md)

 - [Аутентификация с помощью Google Workspace](tutorials/federations/integration-gworkspace.md)

 - [Аутентификация с помощью Microsoft Entra ID](tutorials/federations/integration-azure.md)

 - [Аутентификация с помощью Keycloak](tutorials/federations/integration-keycloak.md)

#### Сопоставление групп пользователей

 - [Сопоставление групп пользователей в Active Directory Federation Services](tutorials/federations/group-mapping/adfs.md)

 - [Сопоставление групп пользователей в Microsoft Entra ID](tutorials/federations/group-mapping/entra-id.md)

 - [Сопоставление групп пользователей в Keycloak](tutorials/federations/group-mapping/keycloak.md)

 - [Сервисный аккаунт с профилем OS Login для управления ВМ с помощью Ansible](tutorials/sa-oslogin-ansible.md)

### Настройка единого входа в приложения (SSO)

 - [Обзор](tutorials/single-sign-on/index.md)

 - [1С:Предприятие](tutorials/single-sign-on/oidc-1c-enterprise.md)

#### Cloud.ru

 - [SAML](tutorials/single-sign-on/cloud-ru/saml-cloud-ru.md)

 - [OpenID Connect](tutorials/single-sign-on/cloud-ru/oidc-cloud-ru.md)

#### Grafana Cloud

 - [SAML](tutorials/single-sign-on/grafana/saml-grafana.md)

 - [OpenID Connect](tutorials/single-sign-on/grafana/oidc-grafana.md)

 - [Grafana OSS](tutorials/single-sign-on/oidc-grafana-oss.md)

 - [Harbor](tutorials/single-sign-on/oidc-harbor.md)

#### Jenkins

 - [SAML](tutorials/single-sign-on/jenkins/saml-jenkins.md)

 - [OpenID Connect](tutorials/single-sign-on/jenkins/oidc-jenkins.md)

#### LibreChat

 - [SAML](tutorials/single-sign-on/librechat/saml-librechat.md)

 - [OpenID Connect](tutorials/single-sign-on/librechat/oidc-librechat.md)

#### Loop

 - [SAML](tutorials/single-sign-on/loop/saml-loop.md)

 - [OpenID Connect](tutorials/single-sign-on/loop/oidc-loop.md)

 - [Managed Service for GitLab](tutorials/single-sign-on/saml-managed-gitlab.md)

 - [Managed Service for OpenSearch](tutorials/single-sign-on/saml-opensearch.md)

#### MWS

 - [OpenID Connect](tutorials/single-sign-on/oidc-mws.md)

 - [SAML](tutorials/single-sign-on/saml-mws.md)

 - [NetBird](tutorials/single-sign-on/oidc-netbird.md)

#### OpenCode Console

 - [SAML](tutorials/single-sign-on/opencode/saml-opencode.md)

 - [OpenID Connect](tutorials/single-sign-on/opencode/oidc-opencode.md)

 - [OpenSearch](tutorials/single-sign-on/saml-opensearch-self-managed.md)

#### OpenVPN

 - [OpenVPN Access Server](tutorials/single-sign-on/saml-ovpn.md)

 - [OpenVPN Community Edition](tutorials/single-sign-on/oidc-ovpn.md)

 - [Open WebUI](tutorials/single-sign-on/oidc-open-webui.md)

#### Selectel

 - [SAML](tutorials/single-sign-on/saml-selectel.md)

 - [OpenID Connect](tutorials/single-sign-on/oidc-selectel.md)

 - [Sentry](tutorials/single-sign-on/saml-sentry.md)

 - [SonarQube](tutorials/single-sign-on/saml-sonarqube.md)

#### Time

 - [SAML](tutorials/single-sign-on/time/saml-time.md)

 - [OpenID Connect](tutorials/single-sign-on/time/oidc-time.md)

 - [VK Cloud](tutorials/single-sign-on/saml-vk-cloud.md)

 - [Warpgate](tutorials/single-sign-on/oidc-warpgate.md)

 - [Zabbix](tutorials/single-sign-on/saml-zabbix.md)

 - [МТС Линк](tutorials/single-sign-on/saml-mts-link.md)

 - [Пассворк](tutorials/single-sign-on/saml-passwork.md)

 - [Яндекс 360](tutorials/single-sign-on/saml-yandex-360.md)

#### Яндекс Браузер для организаций

 - [SAML](tutorials/single-sign-on/saml-ya-browser-corporate.md)

 - [OpenID Connect](tutorials/single-sign-on/oidc-ya-browser-corporate.md)

 - [Использование OAuth2 Proxy для приложений, не поддерживающих SSO](tutorials/single-sign-on/oidc-nginx-oauth2-proxy.md)

## Концепции

 - [Организация](concepts/organization.md)

 - [Членство в организации](concepts/membership.md)

 - [Группы пользователей](concepts/groups.md)

### Пулы пользователей

 - [Обзор](concepts/user-pools.md)

 - [Парольная политика](concepts/password-policy.md)

 - [Федерации удостоверений](concepts/add-federation.md)

 - [Домены](concepts/domains.md)

### Приложения

 - [Обзор](concepts/applications/index.md)

 - [SAML-приложения](concepts/applications/saml.md)

 - [OIDC-приложения](concepts/applications/oidc.md)

 - [Приложения-ссылки](concepts/applications/linked.md)

 - [Синхронизация пользователей и групп по протоколу SCIM](concepts/applications/scim.md)

### Безопасность учетных записей пользователей

 - [Обзор](concepts/auth-security/index.md)

 - [MFA](concepts/mfa.md)

 - [Политики MFA](concepts/auth-security/mfa-policy.md)

 - [Политики аутентификации](concepts/authentication-policy.md)

 - [Политики использования аутентификаторов](concepts/auth-security/authenticator-usage-policy.md)

 - [Беспарольный вход](concepts/auth-security/passwordless.md)

 - [Самостоятельный сброс пароля пользователем (SSPR)](concepts/sspr.md)

 - [OS Login](concepts/os-login.md)

 - [Управляемые организации](concepts/controlled-org.md)

 - [Брендирование](concepts/branding.md)

 - [Портал Мой аккаунт](concepts/my-account.md)

 - [Аудитные логи и логи входа](concepts/logs.md)

 - [Сессии](concepts/sessions.md)

### Синхронизация с внешними службами каталогов

 - [Обзор](concepts/sync-external/index.md)

 - [Microsoft Active Directory](concepts/sync-external/ad-sync.md)

 - [LDAP-совместимые службы каталогов](concepts/sync-external/ldap-sync.md)

 - [Квоты и лимиты](concepts/limits.md)

## Диагностика ошибок

 - [Общие ошибки](diagnostics.md)

 - [Ошибки в федерациях, работающих по протоколу SAML 2.0](saml-diagnostics.md)

 - [Ошибки при работе с пулами пользователей](userpool-diagnostics.md)

 - [Ошибки аутентификации с аккаунтом на Яндексе](yandex-id-diagnostics.md)

 - [Управление доступом](security/index.md)

 - [Правила тарификации](pricing.md)

## Справочник CLI (англ.)

 - [Overview](cli-ref/index.md)

### v0

 - [Overview](cli-ref/v0/index.md)

#### authentication-policy-rule

 - [Overview](cli-ref/v0/authentication-policy-rule/index.md)

 - [activate](cli-ref/v0/authentication-policy-rule/activate.md)

 - [create](cli-ref/v0/authentication-policy-rule/create.md)

 - [deactivate](cli-ref/v0/authentication-policy-rule/deactivate.md)

 - [delete](cli-ref/v0/authentication-policy-rule/delete.md)

 - [get](cli-ref/v0/authentication-policy-rule/get.md)

 - [list](cli-ref/v0/authentication-policy-rule/list.md)

 - [update](cli-ref/v0/authentication-policy-rule/update.md)

#### federation

 - [Overview](cli-ref/v0/federation/index.md)

##### group-mapping

 - [Overview](cli-ref/v0/federation/group-mapping/index.md)

 - [add-mapping-items](cli-ref/v0/federation/group-mapping/add-mapping-items.md)

 - [create](cli-ref/v0/federation/group-mapping/create.md)

 - [delete](cli-ref/v0/federation/group-mapping/delete.md)

 - [get](cli-ref/v0/federation/group-mapping/get.md)

 - [list-mapping-items](cli-ref/v0/federation/group-mapping/list-mapping-items.md)

 - [remove-mapping-items](cli-ref/v0/federation/group-mapping/remove-mapping-items.md)

 - [update](cli-ref/v0/federation/group-mapping/update.md)

##### saml

 - [Overview](cli-ref/v0/federation/saml/index.md)

 - [add-domain](cli-ref/v0/federation/saml/add-domain.md)

 - [add-labels](cli-ref/v0/federation/saml/add-labels.md)

 - [add-user-accounts](cli-ref/v0/federation/saml/add-user-accounts.md)

###### certificate

 - [Overview](cli-ref/v0/federation/saml/certificate/index.md)

 - [create](cli-ref/v0/federation/saml/certificate/create.md)

 - [delete](cli-ref/v0/federation/saml/certificate/delete.md)

 - [get](cli-ref/v0/federation/saml/certificate/get.md)

 - [list](cli-ref/v0/federation/saml/certificate/list.md)

 - [list-operations](cli-ref/v0/federation/saml/certificate/list-operations.md)

 - [update](cli-ref/v0/federation/saml/certificate/update.md)

 - [create](cli-ref/v0/federation/saml/create.md)

 - [delete](cli-ref/v0/federation/saml/delete.md)

 - [delete-domain](cli-ref/v0/federation/saml/delete-domain.md)

 - [delete-user-accounts](cli-ref/v0/federation/saml/delete-user-accounts.md)

 - [get](cli-ref/v0/federation/saml/get.md)

 - [get-domain](cli-ref/v0/federation/saml/get-domain.md)

 - [list](cli-ref/v0/federation/saml/list.md)

 - [list-domains](cli-ref/v0/federation/saml/list-domains.md)

 - [list-operations](cli-ref/v0/federation/saml/list-operations.md)

 - [list-user-accounts](cli-ref/v0/federation/saml/list-user-accounts.md)

 - [reactivate-user-accounts](cli-ref/v0/federation/saml/reactivate-user-accounts.md)

 - [remove-labels](cli-ref/v0/federation/saml/remove-labels.md)

 - [suspend-user-accounts](cli-ref/v0/federation/saml/suspend-user-accounts.md)

 - [update](cli-ref/v0/federation/saml/update.md)

 - [validate-domain](cli-ref/v0/federation/saml/validate-domain.md)

#### group

 - [Overview](cli-ref/v0/group/index.md)

 - [add-access-binding](cli-ref/v0/group/add-access-binding.md)

 - [add-labels](cli-ref/v0/group/add-labels.md)

 - [add-members](cli-ref/v0/group/add-members.md)

 - [create](cli-ref/v0/group/create.md)

 - [delete](cli-ref/v0/group/delete.md)

 - [get](cli-ref/v0/group/get.md)

 - [list](cli-ref/v0/group/list.md)

 - [list-access-bindings](cli-ref/v0/group/list-access-bindings.md)

 - [list-effective](cli-ref/v0/group/list-effective.md)

 - [list-members](cli-ref/v0/group/list-members.md)

 - [list-operations](cli-ref/v0/group/list-operations.md)

 - [remove-access-binding](cli-ref/v0/group/remove-access-binding.md)

 - [remove-labels](cli-ref/v0/group/remove-labels.md)

 - [remove-members](cli-ref/v0/group/remove-members.md)

 - [set-access-bindings](cli-ref/v0/group/set-access-bindings.md)

 - [update](cli-ref/v0/group/update.md)

#### idp

 - [Overview](cli-ref/v0/idp/index.md)

##### application

 - [Overview](cli-ref/v0/idp/application/index.md)

###### linked

 - [Overview](cli-ref/v0/idp/application/linked/index.md)

####### application

 - [Overview](cli-ref/v0/idp/application/linked/application/index.md)

 - [add-access-bindings](cli-ref/v0/idp/application/linked/application/add-access-bindings.md)

 - [add-assignments](cli-ref/v0/idp/application/linked/application/add-assignments.md)

 - [create](cli-ref/v0/idp/application/linked/application/create.md)

 - [delete](cli-ref/v0/idp/application/linked/application/delete.md)

 - [get](cli-ref/v0/idp/application/linked/application/get.md)

 - [list](cli-ref/v0/idp/application/linked/application/list.md)

 - [list-access-bindings](cli-ref/v0/idp/application/linked/application/list-access-bindings.md)

 - [list-assignments](cli-ref/v0/idp/application/linked/application/list-assignments.md)

 - [reactivate](cli-ref/v0/idp/application/linked/application/reactivate.md)

 - [remove-access-bindings](cli-ref/v0/idp/application/linked/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/v0/idp/application/linked/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/v0/idp/application/linked/application/set-access-bindings.md)

 - [suspend](cli-ref/v0/idp/application/linked/application/suspend.md)

 - [update](cli-ref/v0/idp/application/linked/application/update.md)

###### oauth

 - [Overview](cli-ref/v0/idp/application/oauth/index.md)

####### application

 - [Overview](cli-ref/v0/idp/application/oauth/application/index.md)

 - [add-access-bindings](cli-ref/v0/idp/application/oauth/application/add-access-bindings.md)

 - [add-assignments](cli-ref/v0/idp/application/oauth/application/add-assignments.md)

 - [create](cli-ref/v0/idp/application/oauth/application/create.md)

 - [delete](cli-ref/v0/idp/application/oauth/application/delete.md)

 - [get](cli-ref/v0/idp/application/oauth/application/get.md)

 - [list](cli-ref/v0/idp/application/oauth/application/list.md)

 - [list-access-bindings](cli-ref/v0/idp/application/oauth/application/list-access-bindings.md)

 - [list-assignments](cli-ref/v0/idp/application/oauth/application/list-assignments.md)

 - [list-operations](cli-ref/v0/idp/application/oauth/application/list-operations.md)

 - [reactivate](cli-ref/v0/idp/application/oauth/application/reactivate.md)

 - [remove-access-bindings](cli-ref/v0/idp/application/oauth/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/v0/idp/application/oauth/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/v0/idp/application/oauth/application/set-access-bindings.md)

 - [suspend](cli-ref/v0/idp/application/oauth/application/suspend.md)

 - [update](cli-ref/v0/idp/application/oauth/application/update.md)

###### saml

 - [Overview](cli-ref/v0/idp/application/saml/index.md)

####### application

 - [Overview](cli-ref/v0/idp/application/saml/application/index.md)

 - [add-access-bindings](cli-ref/v0/idp/application/saml/application/add-access-bindings.md)

 - [add-assignments](cli-ref/v0/idp/application/saml/application/add-assignments.md)

 - [create](cli-ref/v0/idp/application/saml/application/create.md)

 - [delete](cli-ref/v0/idp/application/saml/application/delete.md)

 - [get](cli-ref/v0/idp/application/saml/application/get.md)

 - [list](cli-ref/v0/idp/application/saml/application/list.md)

 - [list-access-bindings](cli-ref/v0/idp/application/saml/application/list-access-bindings.md)

 - [list-assignments](cli-ref/v0/idp/application/saml/application/list-assignments.md)

 - [list-operations](cli-ref/v0/idp/application/saml/application/list-operations.md)

 - [list-supported-attribute-values](cli-ref/v0/idp/application/saml/application/list-supported-attribute-values.md)

 - [reactivate](cli-ref/v0/idp/application/saml/application/reactivate.md)

 - [remove-access-bindings](cli-ref/v0/idp/application/saml/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/v0/idp/application/saml/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/v0/idp/application/saml/application/set-access-bindings.md)

 - [suspend](cli-ref/v0/idp/application/saml/application/suspend.md)

 - [update](cli-ref/v0/idp/application/saml/application/update.md)

 - [update-assignments](cli-ref/v0/idp/application/saml/application/update-assignments.md)

####### signature-certificate

 - [Overview](cli-ref/v0/idp/application/saml/signature-certificate/index.md)

 - [create](cli-ref/v0/idp/application/saml/signature-certificate/create.md)

 - [delete](cli-ref/v0/idp/application/saml/signature-certificate/delete.md)

 - [get](cli-ref/v0/idp/application/saml/signature-certificate/get.md)

 - [list](cli-ref/v0/idp/application/saml/signature-certificate/list.md)

 - [update](cli-ref/v0/idp/application/saml/signature-certificate/update.md)

##### synchronization-session

 - [Overview](cli-ref/v0/idp/synchronization-session/index.md)

 - [get](cli-ref/v0/idp/synchronization-session/get.md)

 - [list](cli-ref/v0/idp/synchronization-session/list.md)

##### synchronization-settings

 - [Overview](cli-ref/v0/idp/synchronization-settings/index.md)

 - [create](cli-ref/v0/idp/synchronization-settings/create.md)

 - [delete](cli-ref/v0/idp/synchronization-settings/delete.md)

 - [get](cli-ref/v0/idp/synchronization-settings/get.md)

 - [list-supported-attributes](cli-ref/v0/idp/synchronization-settings/list-supported-attributes.md)

 - [reset-replication-token](cli-ref/v0/idp/synchronization-settings/reset-replication-token.md)

 - [update](cli-ref/v0/idp/synchronization-settings/update.md)

##### user

 - [Overview](cli-ref/v0/idp/user/index.md)

 - [convert-to-external](cli-ref/v0/idp/user/convert-to-external.md)

 - [create](cli-ref/v0/idp/user/create.md)

 - [delete](cli-ref/v0/idp/user/delete.md)

 - [generate-password](cli-ref/v0/idp/user/generate-password.md)

 - [get](cli-ref/v0/idp/user/get.md)

 - [get-block](cli-ref/v0/idp/user/get-block.md)

 - [get-password-metadata](cli-ref/v0/idp/user/get-password-metadata.md)

 - [list](cli-ref/v0/idp/user/list.md)

 - [reactivate](cli-ref/v0/idp/user/reactivate.md)

 - [remove-block](cli-ref/v0/idp/user/remove-block.md)

 - [reset-password](cli-ref/v0/idp/user/reset-password.md)

 - [resolve-external-ids](cli-ref/v0/idp/user/resolve-external-ids.md)

 - [set-own-password](cli-ref/v0/idp/user/set-own-password.md)

 - [set-password](cli-ref/v0/idp/user/set-password.md)

 - [set-password-hash](cli-ref/v0/idp/user/set-password-hash.md)

 - [suspend](cli-ref/v0/idp/user/suspend.md)

 - [update](cli-ref/v0/idp/user/update.md)

##### userpool

 - [Overview](cli-ref/v0/idp/userpool/index.md)

 - [create](cli-ref/v0/idp/userpool/create.md)

 - [delete](cli-ref/v0/idp/userpool/delete.md)

###### domain

 - [Overview](cli-ref/v0/idp/userpool/domain/index.md)

 - [add](cli-ref/v0/idp/userpool/domain/add.md)

 - [delete](cli-ref/v0/idp/userpool/domain/delete.md)

 - [get](cli-ref/v0/idp/userpool/domain/get.md)

 - [list](cli-ref/v0/idp/userpool/domain/list.md)

 - [validate](cli-ref/v0/idp/userpool/domain/validate.md)

 - [get](cli-ref/v0/idp/userpool/get.md)

 - [list](cli-ref/v0/idp/userpool/list.md)

 - [list-access-bindings](cli-ref/v0/idp/userpool/list-access-bindings.md)

 - [list-operations](cli-ref/v0/idp/userpool/list-operations.md)

 - [set-access-bindings](cli-ref/v0/idp/userpool/set-access-bindings.md)

 - [update](cli-ref/v0/idp/userpool/update.md)

 - [update-access-bindings](cli-ref/v0/idp/userpool/update-access-bindings.md)

#### mfa-enforcement

 - [Overview](cli-ref/v0/mfa-enforcement/index.md)

 - [activate](cli-ref/v0/mfa-enforcement/activate.md)

 - [create](cli-ref/v0/mfa-enforcement/create.md)

 - [deactivate](cli-ref/v0/mfa-enforcement/deactivate.md)

 - [delete](cli-ref/v0/mfa-enforcement/delete.md)

 - [get](cli-ref/v0/mfa-enforcement/get.md)

 - [list](cli-ref/v0/mfa-enforcement/list.md)

 - [list-audience](cli-ref/v0/mfa-enforcement/list-audience.md)

 - [list-excluded-audience](cli-ref/v0/mfa-enforcement/list-excluded-audience.md)

 - [update](cli-ref/v0/mfa-enforcement/update.md)

 - [update-audience](cli-ref/v0/mfa-enforcement/update-audience.md)

 - [update-excluded-audience](cli-ref/v0/mfa-enforcement/update-excluded-audience.md)

#### organization

 - [Overview](cli-ref/v0/organization/index.md)

 - [add-access-binding](cli-ref/v0/organization/add-access-binding.md)

 - [add-labels](cli-ref/v0/organization/add-labels.md)

 - [bind-access-policy](cli-ref/v0/organization/bind-access-policy.md)

 - [get](cli-ref/v0/organization/get.md)

 - [leave](cli-ref/v0/organization/leave.md)

 - [list](cli-ref/v0/organization/list.md)

 - [list-access-bindings](cli-ref/v0/organization/list-access-bindings.md)

 - [list-access-policy-bindings](cli-ref/v0/organization/list-access-policy-bindings.md)

 - [list-operations](cli-ref/v0/organization/list-operations.md)

 - [remove-access-binding](cli-ref/v0/organization/remove-access-binding.md)

 - [remove-labels](cli-ref/v0/organization/remove-labels.md)

 - [set-access-bindings](cli-ref/v0/organization/set-access-bindings.md)

 - [unbind-access-policy](cli-ref/v0/organization/unbind-access-policy.md)

 - [update](cli-ref/v0/organization/update.md)

#### oslogin

 - [Overview](cli-ref/v0/oslogin/index.md)

 - [get-settings](cli-ref/v0/oslogin/get-settings.md)

##### profile

 - [Overview](cli-ref/v0/oslogin/profile/index.md)

 - [create](cli-ref/v0/oslogin/profile/create.md)

 - [delete](cli-ref/v0/oslogin/profile/delete.md)

 - [get](cli-ref/v0/oslogin/profile/get.md)

 - [list](cli-ref/v0/oslogin/profile/list.md)

 - [set-default](cli-ref/v0/oslogin/profile/set-default.md)

 - [update](cli-ref/v0/oslogin/profile/update.md)

 - [update-settings](cli-ref/v0/oslogin/update-settings.md)

##### user-ssh-key

 - [Overview](cli-ref/v0/oslogin/user-ssh-key/index.md)

 - [create](cli-ref/v0/oslogin/user-ssh-key/create.md)

 - [delete](cli-ref/v0/oslogin/user-ssh-key/delete.md)

 - [get](cli-ref/v0/oslogin/user-ssh-key/get.md)

 - [list](cli-ref/v0/oslogin/user-ssh-key/list.md)

 - [update](cli-ref/v0/oslogin/user-ssh-key/update.md)

#### user

 - [Overview](cli-ref/v0/user/index.md)

 - [list](cli-ref/v0/user/list.md)

 - [remove](cli-ref/v0/user/remove.md)

### authentication-policy-rule

 - [Overview](cli-ref/authentication-policy-rule/index.md)

 - [activate](cli-ref/authentication-policy-rule/activate.md)

 - [create](cli-ref/authentication-policy-rule/create.md)

 - [deactivate](cli-ref/authentication-policy-rule/deactivate.md)

 - [delete](cli-ref/authentication-policy-rule/delete.md)

 - [get](cli-ref/authentication-policy-rule/get.md)

 - [list](cli-ref/authentication-policy-rule/list.md)

 - [update](cli-ref/authentication-policy-rule/update.md)

### federation

 - [Overview](cli-ref/federation/index.md)

#### group-mapping

 - [Overview](cli-ref/federation/group-mapping/index.md)

 - [add-mapping-items](cli-ref/federation/group-mapping/add-mapping-items.md)

 - [create](cli-ref/federation/group-mapping/create.md)

 - [delete](cli-ref/federation/group-mapping/delete.md)

 - [get](cli-ref/federation/group-mapping/get.md)

 - [list-mapping-items](cli-ref/federation/group-mapping/list-mapping-items.md)

 - [remove-mapping-items](cli-ref/federation/group-mapping/remove-mapping-items.md)

 - [update](cli-ref/federation/group-mapping/update.md)

#### saml

 - [Overview](cli-ref/federation/saml/index.md)

 - [add-domain](cli-ref/federation/saml/add-domain.md)

 - [add-labels](cli-ref/federation/saml/add-labels.md)

 - [add-user-accounts](cli-ref/federation/saml/add-user-accounts.md)

##### certificate

 - [Overview](cli-ref/federation/saml/certificate/index.md)

 - [create](cli-ref/federation/saml/certificate/create.md)

 - [delete](cli-ref/federation/saml/certificate/delete.md)

 - [get](cli-ref/federation/saml/certificate/get.md)

 - [list](cli-ref/federation/saml/certificate/list.md)

 - [list-operations](cli-ref/federation/saml/certificate/list-operations.md)

 - [update](cli-ref/federation/saml/certificate/update.md)

 - [create](cli-ref/federation/saml/create.md)

 - [delete](cli-ref/federation/saml/delete.md)

 - [delete-domain](cli-ref/federation/saml/delete-domain.md)

 - [delete-user-accounts](cli-ref/federation/saml/delete-user-accounts.md)

 - [get](cli-ref/federation/saml/get.md)

 - [get-domain](cli-ref/federation/saml/get-domain.md)

 - [list](cli-ref/federation/saml/list.md)

 - [list-domains](cli-ref/federation/saml/list-domains.md)

 - [list-operations](cli-ref/federation/saml/list-operations.md)

 - [list-user-accounts](cli-ref/federation/saml/list-user-accounts.md)

 - [reactivate-user-accounts](cli-ref/federation/saml/reactivate-user-accounts.md)

 - [remove-labels](cli-ref/federation/saml/remove-labels.md)

 - [suspend-user-accounts](cli-ref/federation/saml/suspend-user-accounts.md)

 - [update](cli-ref/federation/saml/update.md)

 - [validate-domain](cli-ref/federation/saml/validate-domain.md)

### group

 - [Overview](cli-ref/group/index.md)

 - [add-access-binding](cli-ref/group/add-access-binding.md)

 - [add-labels](cli-ref/group/add-labels.md)

 - [add-members](cli-ref/group/add-members.md)

 - [create](cli-ref/group/create.md)

 - [delete](cli-ref/group/delete.md)

 - [get](cli-ref/group/get.md)

 - [list](cli-ref/group/list.md)

 - [list-access-bindings](cli-ref/group/list-access-bindings.md)

 - [list-effective](cli-ref/group/list-effective.md)

 - [list-members](cli-ref/group/list-members.md)

 - [list-operations](cli-ref/group/list-operations.md)

 - [remove-access-binding](cli-ref/group/remove-access-binding.md)

 - [remove-labels](cli-ref/group/remove-labels.md)

 - [remove-members](cli-ref/group/remove-members.md)

 - [set-access-bindings](cli-ref/group/set-access-bindings.md)

 - [update](cli-ref/group/update.md)

### idp

 - [Overview](cli-ref/idp/index.md)

#### application

 - [Overview](cli-ref/idp/application/index.md)

##### linked

 - [Overview](cli-ref/idp/application/linked/index.md)

###### application

 - [Overview](cli-ref/idp/application/linked/application/index.md)

 - [add-access-bindings](cli-ref/idp/application/linked/application/add-access-bindings.md)

 - [add-assignments](cli-ref/idp/application/linked/application/add-assignments.md)

 - [create](cli-ref/idp/application/linked/application/create.md)

 - [delete](cli-ref/idp/application/linked/application/delete.md)

 - [get](cli-ref/idp/application/linked/application/get.md)

 - [list](cli-ref/idp/application/linked/application/list.md)

 - [list-access-bindings](cli-ref/idp/application/linked/application/list-access-bindings.md)

 - [list-assignments](cli-ref/idp/application/linked/application/list-assignments.md)

 - [reactivate](cli-ref/idp/application/linked/application/reactivate.md)

 - [remove-access-bindings](cli-ref/idp/application/linked/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/idp/application/linked/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/idp/application/linked/application/set-access-bindings.md)

 - [suspend](cli-ref/idp/application/linked/application/suspend.md)

 - [update](cli-ref/idp/application/linked/application/update.md)

##### oauth

 - [Overview](cli-ref/idp/application/oauth/index.md)

###### application

 - [Overview](cli-ref/idp/application/oauth/application/index.md)

 - [add-access-bindings](cli-ref/idp/application/oauth/application/add-access-bindings.md)

 - [add-assignments](cli-ref/idp/application/oauth/application/add-assignments.md)

 - [create](cli-ref/idp/application/oauth/application/create.md)

 - [delete](cli-ref/idp/application/oauth/application/delete.md)

 - [get](cli-ref/idp/application/oauth/application/get.md)

 - [list](cli-ref/idp/application/oauth/application/list.md)

 - [list-access-bindings](cli-ref/idp/application/oauth/application/list-access-bindings.md)

 - [list-assignments](cli-ref/idp/application/oauth/application/list-assignments.md)

 - [list-operations](cli-ref/idp/application/oauth/application/list-operations.md)

 - [reactivate](cli-ref/idp/application/oauth/application/reactivate.md)

 - [remove-access-bindings](cli-ref/idp/application/oauth/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/idp/application/oauth/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/idp/application/oauth/application/set-access-bindings.md)

 - [suspend](cli-ref/idp/application/oauth/application/suspend.md)

 - [update](cli-ref/idp/application/oauth/application/update.md)

##### saml

 - [Overview](cli-ref/idp/application/saml/index.md)

###### application

 - [Overview](cli-ref/idp/application/saml/application/index.md)

 - [add-access-bindings](cli-ref/idp/application/saml/application/add-access-bindings.md)

 - [add-assignments](cli-ref/idp/application/saml/application/add-assignments.md)

 - [create](cli-ref/idp/application/saml/application/create.md)

 - [delete](cli-ref/idp/application/saml/application/delete.md)

 - [get](cli-ref/idp/application/saml/application/get.md)

 - [list](cli-ref/idp/application/saml/application/list.md)

 - [list-access-bindings](cli-ref/idp/application/saml/application/list-access-bindings.md)

 - [list-assignments](cli-ref/idp/application/saml/application/list-assignments.md)

 - [list-operations](cli-ref/idp/application/saml/application/list-operations.md)

 - [list-supported-attribute-values](cli-ref/idp/application/saml/application/list-supported-attribute-values.md)

 - [reactivate](cli-ref/idp/application/saml/application/reactivate.md)

 - [remove-access-bindings](cli-ref/idp/application/saml/application/remove-access-bindings.md)

 - [remove-assignments](cli-ref/idp/application/saml/application/remove-assignments.md)

 - [set-access-bindings](cli-ref/idp/application/saml/application/set-access-bindings.md)

 - [suspend](cli-ref/idp/application/saml/application/suspend.md)

 - [update](cli-ref/idp/application/saml/application/update.md)

 - [update-assignments](cli-ref/idp/application/saml/application/update-assignments.md)

###### signature-certificate

 - [Overview](cli-ref/idp/application/saml/signature-certificate/index.md)

 - [create](cli-ref/idp/application/saml/signature-certificate/create.md)

 - [delete](cli-ref/idp/application/saml/signature-certificate/delete.md)

 - [get](cli-ref/idp/application/saml/signature-certificate/get.md)

 - [list](cli-ref/idp/application/saml/signature-certificate/list.md)

 - [update](cli-ref/idp/application/saml/signature-certificate/update.md)

#### synchronization-session

 - [Overview](cli-ref/idp/synchronization-session/index.md)

 - [get](cli-ref/idp/synchronization-session/get.md)

 - [list](cli-ref/idp/synchronization-session/list.md)

#### synchronization-settings

 - [Overview](cli-ref/idp/synchronization-settings/index.md)

 - [create](cli-ref/idp/synchronization-settings/create.md)

 - [delete](cli-ref/idp/synchronization-settings/delete.md)

 - [get](cli-ref/idp/synchronization-settings/get.md)

 - [list-supported-attributes](cli-ref/idp/synchronization-settings/list-supported-attributes.md)

 - [reset-replication-token](cli-ref/idp/synchronization-settings/reset-replication-token.md)

 - [update](cli-ref/idp/synchronization-settings/update.md)

#### user

 - [Overview](cli-ref/idp/user/index.md)

 - [convert-to-external](cli-ref/idp/user/convert-to-external.md)

 - [create](cli-ref/idp/user/create.md)

 - [delete](cli-ref/idp/user/delete.md)

 - [generate-password](cli-ref/idp/user/generate-password.md)

 - [get](cli-ref/idp/user/get.md)

 - [get-block](cli-ref/idp/user/get-block.md)

 - [get-password-metadata](cli-ref/idp/user/get-password-metadata.md)

 - [list](cli-ref/idp/user/list.md)

 - [reactivate](cli-ref/idp/user/reactivate.md)

 - [remove-block](cli-ref/idp/user/remove-block.md)

 - [reset-password](cli-ref/idp/user/reset-password.md)

 - [resolve-external-ids](cli-ref/idp/user/resolve-external-ids.md)

 - [set-own-password](cli-ref/idp/user/set-own-password.md)

 - [set-password](cli-ref/idp/user/set-password.md)

 - [set-password-hash](cli-ref/idp/user/set-password-hash.md)

 - [suspend](cli-ref/idp/user/suspend.md)

 - [update](cli-ref/idp/user/update.md)

#### userpool

 - [Overview](cli-ref/idp/userpool/index.md)

 - [create](cli-ref/idp/userpool/create.md)

 - [delete](cli-ref/idp/userpool/delete.md)

##### domain

 - [Overview](cli-ref/idp/userpool/domain/index.md)

 - [add](cli-ref/idp/userpool/domain/add.md)

 - [delete](cli-ref/idp/userpool/domain/delete.md)

 - [get](cli-ref/idp/userpool/domain/get.md)

 - [list](cli-ref/idp/userpool/domain/list.md)

 - [validate](cli-ref/idp/userpool/domain/validate.md)

 - [get](cli-ref/idp/userpool/get.md)

 - [list](cli-ref/idp/userpool/list.md)

 - [list-access-bindings](cli-ref/idp/userpool/list-access-bindings.md)

 - [list-operations](cli-ref/idp/userpool/list-operations.md)

 - [set-access-bindings](cli-ref/idp/userpool/set-access-bindings.md)

 - [update](cli-ref/idp/userpool/update.md)

 - [update-access-bindings](cli-ref/idp/userpool/update-access-bindings.md)

### mfa-enforcement

 - [Overview](cli-ref/mfa-enforcement/index.md)

 - [activate](cli-ref/mfa-enforcement/activate.md)

 - [create](cli-ref/mfa-enforcement/create.md)

 - [deactivate](cli-ref/mfa-enforcement/deactivate.md)

 - [delete](cli-ref/mfa-enforcement/delete.md)

 - [get](cli-ref/mfa-enforcement/get.md)

 - [list](cli-ref/mfa-enforcement/list.md)

 - [list-audience](cli-ref/mfa-enforcement/list-audience.md)

 - [list-excluded-audience](cli-ref/mfa-enforcement/list-excluded-audience.md)

 - [update](cli-ref/mfa-enforcement/update.md)

 - [update-audience](cli-ref/mfa-enforcement/update-audience.md)

 - [update-excluded-audience](cli-ref/mfa-enforcement/update-excluded-audience.md)

### organization

 - [Overview](cli-ref/organization/index.md)

 - [add-access-binding](cli-ref/organization/add-access-binding.md)

 - [add-labels](cli-ref/organization/add-labels.md)

 - [bind-access-policy](cli-ref/organization/bind-access-policy.md)

 - [get](cli-ref/organization/get.md)

 - [leave](cli-ref/organization/leave.md)

 - [list](cli-ref/organization/list.md)

 - [list-access-bindings](cli-ref/organization/list-access-bindings.md)

 - [list-access-policy-bindings](cli-ref/organization/list-access-policy-bindings.md)

 - [list-operations](cli-ref/organization/list-operations.md)

 - [remove-access-binding](cli-ref/organization/remove-access-binding.md)

 - [remove-labels](cli-ref/organization/remove-labels.md)

 - [set-access-bindings](cli-ref/organization/set-access-bindings.md)

 - [unbind-access-policy](cli-ref/organization/unbind-access-policy.md)

 - [update](cli-ref/organization/update.md)

### oslogin

 - [Overview](cli-ref/oslogin/index.md)

 - [get-settings](cli-ref/oslogin/get-settings.md)

#### profile

 - [Overview](cli-ref/oslogin/profile/index.md)

 - [create](cli-ref/oslogin/profile/create.md)

 - [delete](cli-ref/oslogin/profile/delete.md)

 - [get](cli-ref/oslogin/profile/get.md)

 - [list](cli-ref/oslogin/profile/list.md)

 - [set-default](cli-ref/oslogin/profile/set-default.md)

 - [update](cli-ref/oslogin/profile/update.md)

 - [update-settings](cli-ref/oslogin/update-settings.md)

#### user-ssh-key

 - [Overview](cli-ref/oslogin/user-ssh-key/index.md)

 - [create](cli-ref/oslogin/user-ssh-key/create.md)

 - [delete](cli-ref/oslogin/user-ssh-key/delete.md)

 - [get](cli-ref/oslogin/user-ssh-key/get.md)

 - [list](cli-ref/oslogin/user-ssh-key/list.md)

 - [update](cli-ref/oslogin/user-ssh-key/update.md)

### user

 - [Overview](cli-ref/user/index.md)

 - [list](cli-ref/user/list.md)

 - [remove](cli-ref/user/remove.md)

 - [Справочник Terraform](tf-ref.md)

## Справочник API

 - [Аутентификация](api-ref/authentication.md)

### gRPC (англ.)

 - [Overview](api-ref/grpc/index.md)

#### GroupMapping

 - [Overview](api-ref/grpc/GroupMapping/index.md)

 - [Get](api-ref/grpc/GroupMapping/get.md)

 - [Create](api-ref/grpc/GroupMapping/create.md)

 - [Update](api-ref/grpc/GroupMapping/update.md)

 - [Delete](api-ref/grpc/GroupMapping/delete.md)

 - [ListItems](api-ref/grpc/GroupMapping/listItems.md)

 - [UpdateItems](api-ref/grpc/GroupMapping/updateItems.md)

#### Group

 - [Overview](api-ref/grpc/Group/index.md)

 - [Get](api-ref/grpc/Group/get.md)

 - [ResolveExternal](api-ref/grpc/Group/resolveExternal.md)

 - [List](api-ref/grpc/Group/list.md)

 - [ListExternal](api-ref/grpc/Group/listExternal.md)

 - [Create](api-ref/grpc/Group/create.md)

 - [CreateExternal](api-ref/grpc/Group/createExternal.md)

 - [Update](api-ref/grpc/Group/update.md)

 - [ConvertToExternal](api-ref/grpc/Group/convertToExternal.md)

 - [ConvertAllToBasic](api-ref/grpc/Group/convertAllToBasic.md)

 - [Delete](api-ref/grpc/Group/delete.md)

 - [ListOperations](api-ref/grpc/Group/listOperations.md)

 - [ListMembers](api-ref/grpc/Group/listMembers.md)

 - [UpdateMembers](api-ref/grpc/Group/updateMembers.md)

 - [ListAccessBindings](api-ref/grpc/Group/listAccessBindings.md)

 - [SetAccessBindings](api-ref/grpc/Group/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/grpc/Group/updateAccessBindings.md)

 - [ListEffective](api-ref/grpc/Group/listEffective.md)

#### MfaEnforcement

 - [Overview](api-ref/grpc/MfaEnforcement/index.md)

 - [Create](api-ref/grpc/MfaEnforcement/create.md)

 - [Update](api-ref/grpc/MfaEnforcement/update.md)

 - [Activate](api-ref/grpc/MfaEnforcement/activate.md)

 - [Deactivate](api-ref/grpc/MfaEnforcement/deactivate.md)

 - [Delete](api-ref/grpc/MfaEnforcement/delete.md)

 - [Get](api-ref/grpc/MfaEnforcement/get.md)

 - [List](api-ref/grpc/MfaEnforcement/list.md)

 - [UpdateAudience](api-ref/grpc/MfaEnforcement/updateAudience.md)

 - [ListAudience](api-ref/grpc/MfaEnforcement/listAudience.md)

 - [UpdateExcludedAudience](api-ref/grpc/MfaEnforcement/updateExcludedAudience.md)

 - [ListExcludedAudience](api-ref/grpc/MfaEnforcement/listExcludedAudience.md)

#### Operation

 - [Overview](api-ref/grpc/Operation/index.md)

 - [Get](api-ref/grpc/Operation/get.md)

 - [Cancel](api-ref/grpc/Operation/cancel.md)

#### Organization

 - [Overview](api-ref/grpc/Organization/index.md)

 - [Get](api-ref/grpc/Organization/get.md)

 - [List](api-ref/grpc/Organization/list.md)

 - [Update](api-ref/grpc/Organization/update.md)

 - [ListOperations](api-ref/grpc/Organization/listOperations.md)

 - [ListAccessBindings](api-ref/grpc/Organization/listAccessBindings.md)

 - [SetAccessBindings](api-ref/grpc/Organization/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/grpc/Organization/updateAccessBindings.md)

 - [ListAccessPolicyBindings](api-ref/grpc/Organization/listAccessPolicyBindings.md)

 - [BindAccessPolicy](api-ref/grpc/Organization/bindAccessPolicy.md)

 - [UnbindAccessPolicy](api-ref/grpc/Organization/unbindAccessPolicy.md)

 - [UpdateAccessPolicyBindingParameters](api-ref/grpc/Organization/updateAccessPolicyBindingParameters.md)

#### OsLogin

 - [Overview](api-ref/grpc/OsLogin/index.md)

 - [GetSettings](api-ref/grpc/OsLogin/getSettings.md)

 - [UpdateSettings](api-ref/grpc/OsLogin/updateSettings.md)

 - [GetProfile](api-ref/grpc/OsLogin/getProfile.md)

 - [ListProfiles](api-ref/grpc/OsLogin/listProfiles.md)

 - [CreateProfile](api-ref/grpc/OsLogin/createProfile.md)

 - [UpdateProfile](api-ref/grpc/OsLogin/updateProfile.md)

 - [SetDefaultProfile](api-ref/grpc/OsLogin/setDefaultProfile.md)

 - [DeleteProfile](api-ref/grpc/OsLogin/deleteProfile.md)

#### SshCertificate

 - [Overview](api-ref/grpc/SshCertificate/index.md)

 - [Generate](api-ref/grpc/SshCertificate/generate.md)

#### User

 - [Overview](api-ref/grpc/User/index.md)

 - [ListMembers](api-ref/grpc/User/listMembers.md)

 - [DeleteMembership](api-ref/grpc/User/deleteMembership.md)

#### UserSshKey

 - [Overview](api-ref/grpc/UserSshKey/index.md)

 - [Get](api-ref/grpc/UserSshKey/get.md)

 - [List](api-ref/grpc/UserSshKey/list.md)

 - [Create](api-ref/grpc/UserSshKey/create.md)

 - [Update](api-ref/grpc/UserSshKey/update.md)

 - [Delete](api-ref/grpc/UserSshKey/delete.md)

#### Identity Provider API

 - [Overview](idp/api-ref/grpc/index.md)

##### Operation

 - [Overview](idp/api-ref/grpc/Operation/index.md)

 - [Get](idp/api-ref/grpc/Operation/get.md)

 - [Cancel](idp/api-ref/grpc/Operation/cancel.md)

##### PasswordAuth

 - [Overview](idp/api-ref/grpc/PasswordAuth/index.md)

 - [BeginAuthentication](idp/api-ref/grpc/PasswordAuth/beginAuthentication.md)

##### Synchronization

 - [Overview](idp/api-ref/grpc/Synchronization/index.md)

 - [SetReplicationToken](idp/api-ref/grpc/Synchronization/setReplicationToken.md)

 - [ResetReplicationToken](idp/api-ref/grpc/Synchronization/resetReplicationToken.md)

 - [GetReplicationToken](idp/api-ref/grpc/Synchronization/getReplicationToken.md)

 - [CreateSynchronizationSettings](idp/api-ref/grpc/Synchronization/createSynchronizationSettings.md)

 - [UpdateSynchronizationSettings](idp/api-ref/grpc/Synchronization/updateSynchronizationSettings.md)

 - [DeleteSynchronizationSettings](idp/api-ref/grpc/Synchronization/deleteSynchronizationSettings.md)

 - [GetSynchronizationSettings](idp/api-ref/grpc/Synchronization/getSynchronizationSettings.md)

 - [ListSupportedAttributes](idp/api-ref/grpc/Synchronization/listSupportedAttributes.md)

##### SynchronizationSession

 - [Overview](idp/api-ref/grpc/SynchronizationSession/index.md)

 - [OpenSession](idp/api-ref/grpc/SynchronizationSession/openSession.md)

 - [CloseSession](idp/api-ref/grpc/SynchronizationSession/closeSession.md)

 - [ReportSessionProgress](idp/api-ref/grpc/SynchronizationSession/reportSessionProgress.md)

 - [Heartbeat](idp/api-ref/grpc/SynchronizationSession/heartbeat.md)

 - [GetSession](idp/api-ref/grpc/SynchronizationSession/getSession.md)

 - [ListSessions](idp/api-ref/grpc/SynchronizationSession/listSessions.md)

##### Userpool

 - [Overview](idp/api-ref/grpc/Userpool/index.md)

 - [Get](idp/api-ref/grpc/Userpool/get.md)

 - [List](idp/api-ref/grpc/Userpool/list.md)

 - [Create](idp/api-ref/grpc/Userpool/create.md)

 - [Update](idp/api-ref/grpc/Userpool/update.md)

 - [Delete](idp/api-ref/grpc/Userpool/delete.md)

 - [GetDomain](idp/api-ref/grpc/Userpool/getDomain.md)

 - [ListDomains](idp/api-ref/grpc/Userpool/listDomains.md)

 - [AddDomain](idp/api-ref/grpc/Userpool/addDomain.md)

 - [ValidateDomain](idp/api-ref/grpc/Userpool/validateDomain.md)

 - [DeleteDomain](idp/api-ref/grpc/Userpool/deleteDomain.md)

 - [ListOperations](idp/api-ref/grpc/Userpool/listOperations.md)

 - [ListAccessBindings](idp/api-ref/grpc/Userpool/listAccessBindings.md)

 - [SetAccessBindings](idp/api-ref/grpc/Userpool/setAccessBindings.md)

 - [UpdateAccessBindings](idp/api-ref/grpc/Userpool/updateAccessBindings.md)

##### User

 - [Overview](idp/api-ref/grpc/User/index.md)

 - [Get](idp/api-ref/grpc/User/get.md)

 - [List](idp/api-ref/grpc/User/list.md)

 - [Create](idp/api-ref/grpc/User/create.md)

 - [Update](idp/api-ref/grpc/User/update.md)

 - [Delete](idp/api-ref/grpc/User/delete.md)

 - [SetOwnPassword](idp/api-ref/grpc/User/setOwnPassword.md)

 - [SetOthersPassword](idp/api-ref/grpc/User/setOthersPassword.md)

 - [Suspend](idp/api-ref/grpc/User/suspend.md)

 - [Reactivate](idp/api-ref/grpc/User/reactivate.md)

 - [GeneratePassword](idp/api-ref/grpc/User/generatePassword.md)

 - [GetSelfPasswordMetadata](idp/api-ref/grpc/User/getSelfPasswordMetadata.md)

 - [ConvertToExternal](idp/api-ref/grpc/User/convertToExternal.md)

 - [SetPasswordHash](idp/api-ref/grpc/User/setPasswordHash.md)

 - [ResolveExternalIds](idp/api-ref/grpc/User/resolveExternalIds.md)

 - [GetUserBlock](idp/api-ref/grpc/User/getUserBlock.md)

 - [RemoveUserBlock](idp/api-ref/grpc/User/removeUserBlock.md)

 - [GetPasswordChanges](idp/api-ref/grpc/User/getPasswordChanges.md)

 - [CommitPassword](idp/api-ref/grpc/User/commitPassword.md)

##### Linked Application API

 - [Overview](idp/application/linked/api-ref/grpc/index.md)

###### Application

 - [Overview](idp/application/linked/api-ref/grpc/Application/index.md)

 - [Get](idp/application/linked/api-ref/grpc/Application/get.md)

 - [List](idp/application/linked/api-ref/grpc/Application/list.md)

 - [Create](idp/application/linked/api-ref/grpc/Application/create.md)

 - [Update](idp/application/linked/api-ref/grpc/Application/update.md)

 - [Suspend](idp/application/linked/api-ref/grpc/Application/suspend.md)

 - [Reactivate](idp/application/linked/api-ref/grpc/Application/reactivate.md)

 - [Delete](idp/application/linked/api-ref/grpc/Application/delete.md)

 - [ListAccessBindings](idp/application/linked/api-ref/grpc/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/linked/api-ref/grpc/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/linked/api-ref/grpc/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/linked/api-ref/grpc/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/linked/api-ref/grpc/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/linked/api-ref/grpc/Operation/index.md)

 - [Get](idp/application/linked/api-ref/grpc/Operation/get.md)

 - [Cancel](idp/application/linked/api-ref/grpc/Operation/cancel.md)

##### OAUTH Application API

 - [Overview](idp/application/oauth/api-ref/grpc/index.md)

###### Application

 - [Overview](idp/application/oauth/api-ref/grpc/Application/index.md)

 - [Get](idp/application/oauth/api-ref/grpc/Application/get.md)

 - [List](idp/application/oauth/api-ref/grpc/Application/list.md)

 - [Create](idp/application/oauth/api-ref/grpc/Application/create.md)

 - [Update](idp/application/oauth/api-ref/grpc/Application/update.md)

 - [Suspend](idp/application/oauth/api-ref/grpc/Application/suspend.md)

 - [Reactivate](idp/application/oauth/api-ref/grpc/Application/reactivate.md)

 - [Delete](idp/application/oauth/api-ref/grpc/Application/delete.md)

 - [ListOperations](idp/application/oauth/api-ref/grpc/Application/listOperations.md)

 - [ListAccessBindings](idp/application/oauth/api-ref/grpc/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/oauth/api-ref/grpc/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/oauth/api-ref/grpc/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/oauth/api-ref/grpc/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/oauth/api-ref/grpc/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/oauth/api-ref/grpc/Operation/index.md)

 - [Get](idp/application/oauth/api-ref/grpc/Operation/get.md)

 - [Cancel](idp/application/oauth/api-ref/grpc/Operation/cancel.md)

##### RADIUS Application API

 - [Overview](idp/application/radius/api-ref/grpc/index.md)

###### Application

 - [Overview](idp/application/radius/api-ref/grpc/Application/index.md)

 - [Get](idp/application/radius/api-ref/grpc/Application/get.md)

 - [List](idp/application/radius/api-ref/grpc/Application/list.md)

 - [Create](idp/application/radius/api-ref/grpc/Application/create.md)

 - [Update](idp/application/radius/api-ref/grpc/Application/update.md)

 - [Delete](idp/application/radius/api-ref/grpc/Application/delete.md)

 - [Suspend](idp/application/radius/api-ref/grpc/Application/suspend.md)

 - [Reactivate](idp/application/radius/api-ref/grpc/Application/reactivate.md)

 - [ListOperations](idp/application/radius/api-ref/grpc/Application/listOperations.md)

 - [ListAccessBindings](idp/application/radius/api-ref/grpc/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/radius/api-ref/grpc/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/radius/api-ref/grpc/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/radius/api-ref/grpc/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/radius/api-ref/grpc/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/radius/api-ref/grpc/Operation/index.md)

 - [Get](idp/application/radius/api-ref/grpc/Operation/get.md)

 - [Cancel](idp/application/radius/api-ref/grpc/Operation/cancel.md)

##### SAML Application API

 - [Overview](idp/application/saml/api-ref/grpc/index.md)

###### Application

 - [Overview](idp/application/saml/api-ref/grpc/Application/index.md)

 - [Get](idp/application/saml/api-ref/grpc/Application/get.md)

 - [List](idp/application/saml/api-ref/grpc/Application/list.md)

 - [Create](idp/application/saml/api-ref/grpc/Application/create.md)

 - [Update](idp/application/saml/api-ref/grpc/Application/update.md)

 - [Delete](idp/application/saml/api-ref/grpc/Application/delete.md)

 - [Suspend](idp/application/saml/api-ref/grpc/Application/suspend.md)

 - [Reactivate](idp/application/saml/api-ref/grpc/Application/reactivate.md)

 - [ListSupportedAttributeValues](idp/application/saml/api-ref/grpc/Application/listSupportedAttributeValues.md)

 - [ListOperations](idp/application/saml/api-ref/grpc/Application/listOperations.md)

 - [ListAccessBindings](idp/application/saml/api-ref/grpc/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/saml/api-ref/grpc/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/saml/api-ref/grpc/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/saml/api-ref/grpc/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/saml/api-ref/grpc/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/saml/api-ref/grpc/Operation/index.md)

 - [Get](idp/application/saml/api-ref/grpc/Operation/get.md)

 - [Cancel](idp/application/saml/api-ref/grpc/Operation/cancel.md)

###### SignatureCertificate

 - [Overview](idp/application/saml/api-ref/grpc/SignatureCertificate/index.md)

 - [Get](idp/application/saml/api-ref/grpc/SignatureCertificate/get.md)

 - [List](idp/application/saml/api-ref/grpc/SignatureCertificate/list.md)

 - [Create](idp/application/saml/api-ref/grpc/SignatureCertificate/create.md)

 - [Update](idp/application/saml/api-ref/grpc/SignatureCertificate/update.md)

 - [Delete](idp/application/saml/api-ref/grpc/SignatureCertificate/delete.md)

 - [Upload](idp/application/saml/api-ref/grpc/SignatureCertificate/upload.md)

#### Organization Policy API

 - [Overview](policy/api-ref/grpc/index.md)

##### AuthenticationPolicyRule

 - [Overview](policy/api-ref/grpc/AuthenticationPolicyRule/index.md)

 - [Get](policy/api-ref/grpc/AuthenticationPolicyRule/get.md)

 - [List](policy/api-ref/grpc/AuthenticationPolicyRule/list.md)

 - [Create](policy/api-ref/grpc/AuthenticationPolicyRule/create.md)

 - [Update](policy/api-ref/grpc/AuthenticationPolicyRule/update.md)

 - [Delete](policy/api-ref/grpc/AuthenticationPolicyRule/delete.md)

 - [Activate](policy/api-ref/grpc/AuthenticationPolicyRule/activate.md)

 - [Deactivate](policy/api-ref/grpc/AuthenticationPolicyRule/deactivate.md)

##### Operation

 - [Overview](policy/api-ref/grpc/Operation/index.md)

 - [Get](policy/api-ref/grpc/Operation/get.md)

 - [Cancel](policy/api-ref/grpc/Operation/cancel.md)

#### SAML Federation API

 - [Overview](saml/api-ref/grpc/index.md)

##### Certificate

 - [Overview](saml/api-ref/grpc/Certificate/index.md)

 - [Get](saml/api-ref/grpc/Certificate/get.md)

 - [List](saml/api-ref/grpc/Certificate/list.md)

 - [Create](saml/api-ref/grpc/Certificate/create.md)

 - [Update](saml/api-ref/grpc/Certificate/update.md)

 - [Delete](saml/api-ref/grpc/Certificate/delete.md)

 - [ListOperations](saml/api-ref/grpc/Certificate/listOperations.md)

##### Federation

 - [Overview](saml/api-ref/grpc/Federation/index.md)

 - [Get](saml/api-ref/grpc/Federation/get.md)

 - [List](saml/api-ref/grpc/Federation/list.md)

 - [Create](saml/api-ref/grpc/Federation/create.md)

 - [Update](saml/api-ref/grpc/Federation/update.md)

 - [Delete](saml/api-ref/grpc/Federation/delete.md)

 - [AddUserAccounts](saml/api-ref/grpc/Federation/addUserAccounts.md)

 - [DeleteUserAccounts](saml/api-ref/grpc/Federation/deleteUserAccounts.md)

 - [ListUserAccounts](saml/api-ref/grpc/Federation/listUserAccounts.md)

 - [ListOperations](saml/api-ref/grpc/Federation/listOperations.md)

 - [GetDomain](saml/api-ref/grpc/Federation/getDomain.md)

 - [ListDomains](saml/api-ref/grpc/Federation/listDomains.md)

 - [AddDomain](saml/api-ref/grpc/Federation/addDomain.md)

 - [ValidateDomain](saml/api-ref/grpc/Federation/validateDomain.md)

 - [DeleteDomain](saml/api-ref/grpc/Federation/deleteDomain.md)

 - [SuspendUserAccounts](saml/api-ref/grpc/Federation/suspendUserAccounts.md)

 - [ReactivateUserAccounts](saml/api-ref/grpc/Federation/reactivateUserAccounts.md)

##### Operation

 - [Overview](saml/api-ref/grpc/Operation/index.md)

 - [Get](saml/api-ref/grpc/Operation/get.md)

 - [Cancel](saml/api-ref/grpc/Operation/cancel.md)

### REST (англ.)

 - [Overview](api-ref/index.md)

#### GroupMapping

 - [Overview](api-ref/GroupMapping/index.md)

 - [Get](api-ref/GroupMapping/get.md)

 - [Create](api-ref/GroupMapping/create.md)

 - [Update](api-ref/GroupMapping/update.md)

 - [Delete](api-ref/GroupMapping/delete.md)

 - [ListItems](api-ref/GroupMapping/listItems.md)

 - [UpdateItems](api-ref/GroupMapping/updateItems.md)

#### Group

 - [Overview](api-ref/Group/index.md)

 - [Get](api-ref/Group/get.md)

 - [ResolveExternal](api-ref/Group/resolveExternal.md)

 - [List](api-ref/Group/list.md)

 - [ListExternal](api-ref/Group/listExternal.md)

 - [Create](api-ref/Group/create.md)

 - [CreateExternal](api-ref/Group/createExternal.md)

 - [Update](api-ref/Group/update.md)

 - [ConvertToExternal](api-ref/Group/convertToExternal.md)

 - [ConvertAllToBasic](api-ref/Group/convertAllToBasic.md)

 - [Delete](api-ref/Group/delete.md)

 - [ListOperations](api-ref/Group/listOperations.md)

 - [ListMembers](api-ref/Group/listMembers.md)

 - [UpdateMembers](api-ref/Group/updateMembers.md)

 - [ListAccessBindings](api-ref/Group/listAccessBindings.md)

 - [SetAccessBindings](api-ref/Group/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/Group/updateAccessBindings.md)

 - [ListEffective](api-ref/Group/listEffective.md)

#### MfaEnforcement

 - [Overview](api-ref/MfaEnforcement/index.md)

 - [Create](api-ref/MfaEnforcement/create.md)

 - [Update](api-ref/MfaEnforcement/update.md)

 - [Activate](api-ref/MfaEnforcement/activate.md)

 - [Deactivate](api-ref/MfaEnforcement/deactivate.md)

 - [Delete](api-ref/MfaEnforcement/delete.md)

 - [Get](api-ref/MfaEnforcement/get.md)

 - [List](api-ref/MfaEnforcement/list.md)

 - [UpdateAudience](api-ref/MfaEnforcement/updateAudience.md)

 - [ListAudience](api-ref/MfaEnforcement/listAudience.md)

 - [UpdateExcludedAudience](api-ref/MfaEnforcement/updateExcludedAudience.md)

 - [ListExcludedAudience](api-ref/MfaEnforcement/listExcludedAudience.md)

#### Operation

 - [Overview](api-ref/Operation/index.md)

 - [Get](api-ref/Operation/get.md)

 - [Cancel](api-ref/Operation/cancel.md)

#### Organization

 - [Overview](api-ref/Organization/index.md)

 - [Get](api-ref/Organization/get.md)

 - [List](api-ref/Organization/list.md)

 - [Update](api-ref/Organization/update.md)

 - [ListOperations](api-ref/Organization/listOperations.md)

 - [ListAccessBindings](api-ref/Organization/listAccessBindings.md)

 - [SetAccessBindings](api-ref/Organization/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/Organization/updateAccessBindings.md)

 - [ListAccessPolicyBindings](api-ref/Organization/listAccessPolicyBindings.md)

 - [BindAccessPolicy](api-ref/Organization/bindAccessPolicy.md)

 - [UnbindAccessPolicy](api-ref/Organization/unbindAccessPolicy.md)

 - [UpdateAccessPolicyBindingParameters](api-ref/Organization/updateAccessPolicyBindingParameters.md)

#### OsLogin

 - [Overview](api-ref/OsLogin/index.md)

 - [GetSettings](api-ref/OsLogin/getSettings.md)

 - [UpdateSettings](api-ref/OsLogin/updateSettings.md)

 - [GetProfile](api-ref/OsLogin/getProfile.md)

 - [ListProfiles](api-ref/OsLogin/listProfiles.md)

 - [CreateProfile](api-ref/OsLogin/createProfile.md)

 - [UpdateProfile](api-ref/OsLogin/updateProfile.md)

 - [SetDefaultProfile](api-ref/OsLogin/setDefaultProfile.md)

 - [DeleteProfile](api-ref/OsLogin/deleteProfile.md)

#### SshCertificate

 - [Overview](api-ref/SshCertificate/index.md)

 - [Generate](api-ref/SshCertificate/generate.md)

#### User

 - [Overview](api-ref/User/index.md)

 - [ListMembers](api-ref/User/listMembers.md)

 - [DeleteMembership](api-ref/User/deleteMembership.md)

#### UserSshKey

 - [Overview](api-ref/UserSshKey/index.md)

 - [Get](api-ref/UserSshKey/get.md)

 - [List](api-ref/UserSshKey/list.md)

 - [Create](api-ref/UserSshKey/create.md)

 - [Update](api-ref/UserSshKey/update.md)

 - [Delete](api-ref/UserSshKey/delete.md)

#### Identity Provider API

 - [Overview](idp/api-ref/index.md)

##### Operation

 - [Overview](idp/api-ref/Operation/index.md)

 - [Get](idp/api-ref/Operation/get.md)

 - [Cancel](idp/api-ref/Operation/cancel.md)

##### PasswordAuth

 - [Overview](idp/api-ref/PasswordAuth/index.md)

 - [BeginAuthentication](idp/api-ref/PasswordAuth/beginAuthentication.md)

##### Synchronization

 - [Overview](idp/api-ref/Synchronization/index.md)

 - [SetReplicationToken](idp/api-ref/Synchronization/setReplicationToken.md)

 - [ResetReplicationToken](idp/api-ref/Synchronization/resetReplicationToken.md)

 - [GetReplicationToken](idp/api-ref/Synchronization/getReplicationToken.md)

 - [CreateSynchronizationSettings](idp/api-ref/Synchronization/createSynchronizationSettings.md)

 - [UpdateSynchronizationSettings](idp/api-ref/Synchronization/updateSynchronizationSettings.md)

 - [DeleteSynchronizationSettings](idp/api-ref/Synchronization/deleteSynchronizationSettings.md)

 - [GetSynchronizationSettings](idp/api-ref/Synchronization/getSynchronizationSettings.md)

 - [ListSupportedAttributes](idp/api-ref/Synchronization/listSupportedAttributes.md)

##### SynchronizationSession

 - [Overview](idp/api-ref/SynchronizationSession/index.md)

 - [OpenSession](idp/api-ref/SynchronizationSession/openSession.md)

 - [CloseSession](idp/api-ref/SynchronizationSession/closeSession.md)

 - [ReportSessionProgress](idp/api-ref/SynchronizationSession/reportSessionProgress.md)

 - [Heartbeat](idp/api-ref/SynchronizationSession/heartbeat.md)

 - [GetSession](idp/api-ref/SynchronizationSession/getSession.md)

 - [ListSessions](idp/api-ref/SynchronizationSession/listSessions.md)

##### Userpool

 - [Overview](idp/api-ref/Userpool/index.md)

 - [Get](idp/api-ref/Userpool/get.md)

 - [List](idp/api-ref/Userpool/list.md)

 - [Create](idp/api-ref/Userpool/create.md)

 - [Update](idp/api-ref/Userpool/update.md)

 - [Delete](idp/api-ref/Userpool/delete.md)

 - [GetDomain](idp/api-ref/Userpool/getDomain.md)

 - [ListDomains](idp/api-ref/Userpool/listDomains.md)

 - [AddDomain](idp/api-ref/Userpool/addDomain.md)

 - [ValidateDomain](idp/api-ref/Userpool/validateDomain.md)

 - [DeleteDomain](idp/api-ref/Userpool/deleteDomain.md)

 - [ListOperations](idp/api-ref/Userpool/listOperations.md)

 - [ListAccessBindings](idp/api-ref/Userpool/listAccessBindings.md)

 - [SetAccessBindings](idp/api-ref/Userpool/setAccessBindings.md)

 - [UpdateAccessBindings](idp/api-ref/Userpool/updateAccessBindings.md)

##### User

 - [Overview](idp/api-ref/User/index.md)

 - [Get](idp/api-ref/User/get.md)

 - [List](idp/api-ref/User/list.md)

 - [Create](idp/api-ref/User/create.md)

 - [Update](idp/api-ref/User/update.md)

 - [Delete](idp/api-ref/User/delete.md)

 - [SetOwnPassword](idp/api-ref/User/setOwnPassword.md)

 - [SetOthersPassword](idp/api-ref/User/setOthersPassword.md)

 - [Suspend](idp/api-ref/User/suspend.md)

 - [Reactivate](idp/api-ref/User/reactivate.md)

 - [GeneratePassword](idp/api-ref/User/generatePassword.md)

 - [GetSelfPasswordMetadata](idp/api-ref/User/getSelfPasswordMetadata.md)

 - [ConvertToExternal](idp/api-ref/User/convertToExternal.md)

 - [SetPasswordHash](idp/api-ref/User/setPasswordHash.md)

 - [ResolveExternalIds](idp/api-ref/User/resolveExternalIds.md)

 - [GetUserBlock](idp/api-ref/User/getUserBlock.md)

 - [RemoveUserBlock](idp/api-ref/User/removeUserBlock.md)

 - [CommitPassword](idp/api-ref/User/commitPassword.md)

##### Linked Application API

 - [Overview](idp/application/linked/api-ref/index.md)

###### Application

 - [Overview](idp/application/linked/api-ref/Application/index.md)

 - [Get](idp/application/linked/api-ref/Application/get.md)

 - [List](idp/application/linked/api-ref/Application/list.md)

 - [Create](idp/application/linked/api-ref/Application/create.md)

 - [Update](idp/application/linked/api-ref/Application/update.md)

 - [Suspend](idp/application/linked/api-ref/Application/suspend.md)

 - [Reactivate](idp/application/linked/api-ref/Application/reactivate.md)

 - [Delete](idp/application/linked/api-ref/Application/delete.md)

 - [ListAccessBindings](idp/application/linked/api-ref/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/linked/api-ref/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/linked/api-ref/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/linked/api-ref/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/linked/api-ref/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/linked/api-ref/Operation/index.md)

 - [Get](idp/application/linked/api-ref/Operation/get.md)

 - [Cancel](idp/application/linked/api-ref/Operation/cancel.md)

##### OAUTH Application API

 - [Overview](idp/application/oauth/api-ref/index.md)

###### Application

 - [Overview](idp/application/oauth/api-ref/Application/index.md)

 - [Get](idp/application/oauth/api-ref/Application/get.md)

 - [List](idp/application/oauth/api-ref/Application/list.md)

 - [Create](idp/application/oauth/api-ref/Application/create.md)

 - [Update](idp/application/oauth/api-ref/Application/update.md)

 - [Suspend](idp/application/oauth/api-ref/Application/suspend.md)

 - [Reactivate](idp/application/oauth/api-ref/Application/reactivate.md)

 - [Delete](idp/application/oauth/api-ref/Application/delete.md)

 - [ListOperations](idp/application/oauth/api-ref/Application/listOperations.md)

 - [ListAccessBindings](idp/application/oauth/api-ref/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/oauth/api-ref/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/oauth/api-ref/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/oauth/api-ref/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/oauth/api-ref/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/oauth/api-ref/Operation/index.md)

 - [Get](idp/application/oauth/api-ref/Operation/get.md)

 - [Cancel](idp/application/oauth/api-ref/Operation/cancel.md)

##### RADIUS Application API

 - [Overview](idp/application/radius/api-ref/index.md)

###### Application

 - [Overview](idp/application/radius/api-ref/Application/index.md)

 - [Get](idp/application/radius/api-ref/Application/get.md)

 - [List](idp/application/radius/api-ref/Application/list.md)

 - [Create](idp/application/radius/api-ref/Application/create.md)

 - [Update](idp/application/radius/api-ref/Application/update.md)

 - [Delete](idp/application/radius/api-ref/Application/delete.md)

 - [Suspend](idp/application/radius/api-ref/Application/suspend.md)

 - [Reactivate](idp/application/radius/api-ref/Application/reactivate.md)

 - [ListOperations](idp/application/radius/api-ref/Application/listOperations.md)

 - [ListAccessBindings](idp/application/radius/api-ref/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/radius/api-ref/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/radius/api-ref/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/radius/api-ref/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/radius/api-ref/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/radius/api-ref/Operation/index.md)

 - [Get](idp/application/radius/api-ref/Operation/get.md)

 - [Cancel](idp/application/radius/api-ref/Operation/cancel.md)

##### SAML Application API

 - [Overview](idp/application/saml/api-ref/index.md)

###### Application

 - [Overview](idp/application/saml/api-ref/Application/index.md)

 - [Get](idp/application/saml/api-ref/Application/get.md)

 - [List](idp/application/saml/api-ref/Application/list.md)

 - [Create](idp/application/saml/api-ref/Application/create.md)

 - [Update](idp/application/saml/api-ref/Application/update.md)

 - [Delete](idp/application/saml/api-ref/Application/delete.md)

 - [Suspend](idp/application/saml/api-ref/Application/suspend.md)

 - [Reactivate](idp/application/saml/api-ref/Application/reactivate.md)

 - [ListSupportedAttributeValues](idp/application/saml/api-ref/Application/listSupportedAttributeValues.md)

 - [ListOperations](idp/application/saml/api-ref/Application/listOperations.md)

 - [ListAccessBindings](idp/application/saml/api-ref/Application/listAccessBindings.md)

 - [SetAccessBindings](idp/application/saml/api-ref/Application/setAccessBindings.md)

 - [UpdateAccessBindings](idp/application/saml/api-ref/Application/updateAccessBindings.md)

 - [ListAssignments](idp/application/saml/api-ref/Application/listAssignments.md)

 - [UpdateAssignments](idp/application/saml/api-ref/Application/updateAssignments.md)

###### Operation

 - [Overview](idp/application/saml/api-ref/Operation/index.md)

 - [Get](idp/application/saml/api-ref/Operation/get.md)

 - [Cancel](idp/application/saml/api-ref/Operation/cancel.md)

###### SignatureCertificate

 - [Overview](idp/application/saml/api-ref/SignatureCertificate/index.md)

 - [Get](idp/application/saml/api-ref/SignatureCertificate/get.md)

 - [List](idp/application/saml/api-ref/SignatureCertificate/list.md)

 - [Create](idp/application/saml/api-ref/SignatureCertificate/create.md)

 - [Update](idp/application/saml/api-ref/SignatureCertificate/update.md)

 - [Delete](idp/application/saml/api-ref/SignatureCertificate/delete.md)

 - [Upload](idp/application/saml/api-ref/SignatureCertificate/upload.md)

#### Organization Policy API

 - [Overview](policy/api-ref/index.md)

##### AuthenticationPolicyRule

 - [Overview](policy/api-ref/AuthenticationPolicyRule/index.md)

 - [Get](policy/api-ref/AuthenticationPolicyRule/get.md)

 - [List](policy/api-ref/AuthenticationPolicyRule/list.md)

 - [Create](policy/api-ref/AuthenticationPolicyRule/create.md)

 - [Update](policy/api-ref/AuthenticationPolicyRule/update.md)

 - [Delete](policy/api-ref/AuthenticationPolicyRule/delete.md)

 - [Activate](policy/api-ref/AuthenticationPolicyRule/activate.md)

 - [Deactivate](policy/api-ref/AuthenticationPolicyRule/deactivate.md)

##### Operation

 - [Overview](policy/api-ref/Operation/index.md)

 - [Get](policy/api-ref/Operation/get.md)

 - [Cancel](policy/api-ref/Operation/cancel.md)

#### SAML Federation API

 - [Overview](saml/api-ref/index.md)

##### Certificate

 - [Overview](saml/api-ref/Certificate/index.md)

 - [Get](saml/api-ref/Certificate/get.md)

 - [List](saml/api-ref/Certificate/list.md)

 - [Create](saml/api-ref/Certificate/create.md)

 - [Update](saml/api-ref/Certificate/update.md)

 - [Delete](saml/api-ref/Certificate/delete.md)

 - [ListOperations](saml/api-ref/Certificate/listOperations.md)

##### Federation

 - [Overview](saml/api-ref/Federation/index.md)

 - [Get](saml/api-ref/Federation/get.md)

 - [List](saml/api-ref/Federation/list.md)

 - [Create](saml/api-ref/Federation/create.md)

 - [Update](saml/api-ref/Federation/update.md)

 - [Delete](saml/api-ref/Federation/delete.md)

 - [AddUserAccounts](saml/api-ref/Federation/addUserAccounts.md)

 - [DeleteUserAccounts](saml/api-ref/Federation/deleteUserAccounts.md)

 - [ListUserAccounts](saml/api-ref/Federation/listUserAccounts.md)

 - [ListOperations](saml/api-ref/Federation/listOperations.md)

 - [GetDomain](saml/api-ref/Federation/getDomain.md)

 - [ListDomains](saml/api-ref/Federation/listDomains.md)

 - [AddDomain](saml/api-ref/Federation/addDomain.md)

 - [ValidateDomain](saml/api-ref/Federation/validateDomain.md)

 - [DeleteDomain](saml/api-ref/Federation/deleteDomain.md)

 - [SuspendUserAccounts](saml/api-ref/Federation/suspendUserAccounts.md)

 - [ReactivateUserAccounts](saml/api-ref/Federation/reactivateUserAccounts.md)

##### Operation

 - [Overview](saml/api-ref/Operation/index.md)

 - [Get](saml/api-ref/Operation/get.md)

 - [Cancel](saml/api-ref/Operation/cancel.md)

 - [Аудитные логи Audit Trails](at-ref.md)

 - [История изменений](release-notes.md)

 - [История изменений Yandex Identity Hub Sync Agent](sync-agent-release-notes.md)

 - [Обучающие курсы](training.md)