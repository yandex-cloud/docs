Роль `organization-manager.auditor` позволяет просматривать информацию об организации и ее настройках, о входящих в организацию федерациях удостоверений, пулах пользователей, SAML-приложениях и OIDC-приложениях, а также о пользователях и группах пользователей организации.

{% cut "Пользователи с этой ролью могут:" %}

* просматривать информацию об [организации](../../organization/concepts/organization.md) {{ org-full-name }} и ее настройках;
* просматривать информацию о назначенных [правах доступа](../../iam/concepts/access-control/index.md) к организации;
* просматривать [политики авторизации](../../iam/concepts/access-control/access-policies.md), назначенные на организацию;
* просматривать настройки [брендирования](../../organization/concepts/branding.md) организации;
* просматривать список [пользователей](../../overview/roles-and-resources.md#users) организации и сведения в профилях пользователей (кроме номера телефона), дату последней аутентификации, а также дату последней верификации федеративных и локальных аккаунтов с помощью [двухфакторной аутентификации](../../organization/concepts/mfa.md);
* просматривать информацию о правах доступа, назначенных [субъектам](../../iam/concepts/access-control/index.md#subject) в организации {{ org-full-name }};
* просматривать информацию о [федерациях удостоверений](../../organization/concepts/add-federation.md) в организации;
* просматривать информацию о [сертификатах](../../organization/concepts/add-federation.md#build-trust) федераций удостоверений;
* просматривать списки [сопоставлений](../../organization/concepts/add-federation.md#group-mapping) групп [федеративных пользователей](../../iam/concepts/users/accounts.md#saml-federation) и информацию о таких сопоставлениях;
* просматривать информацию об атрибутах [федеративных](../../iam/concepts/users/accounts.md#saml-federation) пользователей;
* просматривать информацию о [пулах пользователей](../../organization/concepts/user-pools.md) и назначенных правах доступа к ним;
* просматривать информацию об атрибутах [локальных](../../iam/concepts/users/accounts.md#local) пользователей, входящих в пулы пользователей;
* просматривать информацию о [доменах](../../organization/concepts/domains.md), привязанных к пулам пользователей;
* просматривать информацию о SAML-приложениях и OIDC-приложениях, а также о назначенных правах доступа к ним;
* просматривать список пользователей, добавленных в SAML-приложения и OIDC-приложения;
* получать сертификаты SAML-приложений;
* просматривать список пользователей организации, [подписанных](../../organization/operations/subscribe-user-for-notifications.md) на получение технических уведомлений о событиях в организации;
* просматривать информацию о [политиках MFA](../../organization/concepts/auth-security/mfa-policy.md);
* просматривать информацию о [политиках аутентификации](../../organization/concepts/authentication-policy.md);
* просматривать информацию о [политиках использования аутентификаторов](../../organization/concepts/auth-security/authenticator-usage-policy.md);
* просматривать информацию о настройках [{{ oslogin }}](../../organization/concepts/os-login.md) организации;
* просматривать список [профилей](../../organization/concepts/os-login.md#os-login-profiles) {{ oslogin }} пользователей и сервисных аккаунтов;
* просматривать список SSH-ключей пользователей организации, а также информацию об SSH-ключах;
* просматривать информацию о [группах пользователей](../../organization/concepts/groups.md) и о назначенных правах доступа к таким группам;
* просматривать список групп, в которые входит тот или иной пользователь, а также список пользователей, которые входят в ту или иную группу;
* просматривать информацию о [refresh-токенах](../../iam/concepts/authorization/refresh-token.md) пользователей организации, а также о настройках refresh-токенов в организации;
* просматривать информацию о квотах сервиса {{ org-full-name }};
* просматривать информацию о действующем [тарифном плане](../../support/pricing.md#effective-plans) технической поддержки;
* просматривать список [обращений](../../support/overview.md) в техническую поддержку и информацию о них, а также создавать такие обращения, оставлять в них комментарии и вложения и закрывать их.

{% endcut %}

Включает разрешения, предоставляемые ролями `iam.userAccounts.refreshTokenViewer`, `organization-manager.federations.auditor`, `organization-manager.osLogins.viewer`, `organization-manager.userpools.auditor`, `organization-manager.samlApplications.auditor`, `organization-manager.oauthApplications.auditor` и `organization-manager.groups.viewer`.