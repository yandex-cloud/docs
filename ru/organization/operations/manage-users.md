---
alternate:
  - href: ru/organization/operations/manage-users.md
    type: text/markdown
    title: Markdown version
---
# Управление аккаунтами пользователей

С помощью {{ org-full-name }} вы можете централизованно управлять учетными записями пользователей и доступом к корпоративным приложениям по протоколам SAML и OpenID Connect (Identity Provider).

Вы можете подключить сотрудников с помощью [аккаунтов на Яндексе](../../iam/concepts/users/accounts.md#passport) — в этом случае они получат доступ к сервисам [организации](../concepts/organization.md).

Если в компании уже используется другая система управления учетными данными, вы можете [настроить федерацию удостоверений](./manage-federations.md). Кроме этого, вы можете создавать [локальных пользователей](../../iam/concepts/users/accounts.md#local) в [пуле пользователей](../concepts/user-pools.md), с помощью которого вы сможете в том числе управлять аутентификацией этих пользователей в сторонних сервисах через [IdP](https://ru.wikipedia.org/wiki/Identity_Provider) {{ yandex-cloud }}.

* [Добавьте пользователя](add-account.md).
* [Получите информацию о пользователе](users-get.md).
* [Измените данные пользователя](user-pools/edit-user.md).
* [Сбросьте пароль локального пользователя](user-pools/reset-user-password.md).
* [Посмотрите группы, в которые входит пользователь](get-users-groups.md).
* [Деактивируйте пользователя](user-pools/deactivate-user.md).
* [Активируйте пользователя](user-pools/activate-user.md).
* [Назначьте пользователю права доступа](add-role.md).
* [Удалите аккаунт пользователя](edit-account.md).
* [Покиньте организацию](leave-organization.md).