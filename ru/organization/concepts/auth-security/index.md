---
title: Безопасность учетных записей пользователей в {{ org-full-name }}
description: Дополнительная защита учетных записей пользователей обеспечивается за счет многофакторной аутентификации (MFA) и дополняющих ее политик.
alternate:
  - href: ru/organization/concepts/auth-security/index.md
    type: text/markdown
    title: Markdown version
---

# Безопасность учетных записей пользователей в {{ org-full-name }}

Способы защиты учетной записи в {{ org-full-name }} зависят от типа аккаунта.

Для [локальных пользователей](../../../iam/concepts/users/accounts.md#local) администратор пула может разрешить вход по паролю, [беспарольный вход](./passwordless.md) или оба способа. Доступные способы определяет [политика входа](./passwordless.md#sign-in-policies). Беспарольный вход находится на стадии _Preview_ и доступен по запросу.

При использовании учетных записей с [аккаунтом на Яндексе](../../../iam/concepts/users/accounts.md#passport) дополнительная защита обеспечивается средствами [Яндекс ID](https://yandex.ru/id/about), которые каждый пользователь с таким аккаунтом настраивает в своем профиле самостоятельно.

Дополнительную безопасность учетных записей [локальных](../../../iam/concepts/users/accounts.md#local) и [федеративных](../../../iam/concepts/users/accounts.md#saml-federation) пользователей обеспечивает многофакторная аутентификация (MFA), а также инструменты:

* [{#T}](./mfa-policy.md);
* [{#T}](./authenticator-usage-policy.md);
* [{#T}](../authentication-policy.md);
* [{#T}](../sspr.md).

Подробнее об MFA читайте в разделе [{#T}](../mfa.md).
