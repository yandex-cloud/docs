[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > Концепции > Безопасность учетных записей пользователей > Обзор

# Безопасность учетных записей пользователей в Yandex Identity Hub

Способы защиты учетной записи в Yandex Identity Hub зависят от типа аккаунта.

Для [локальных пользователей](../../../iam/concepts/users/accounts.md#local) администратор пула может разрешить вход по паролю, [беспарольный вход](passwordless.md) или оба способа. Доступные способы определяет [политика входа](passwordless.md#sign-in-policies). Беспарольный вход находится на стадии _Preview_ и доступен по запросу.

При использовании учетных записей с [аккаунтом на Яндексе](../../../iam/concepts/users/accounts.md#passport) дополнительная защита обеспечивается средствами [Яндекс ID](https://yandex.ru/id/about), которые каждый пользователь с таким аккаунтом настраивает в своем профиле самостоятельно.

Дополнительную безопасность учетных записей [локальных](../../../iam/concepts/users/accounts.md#local) и [федеративных](../../../iam/concepts/users/accounts.md#saml-federation) пользователей обеспечивает многофакторная аутентификация (MFA), а также инструменты:

* [Политики MFA в Yandex Identity Hub](mfa-policy.md);
* [Политики использования аутентификаторов в Yandex Identity Hub](authenticator-usage-policy.md);
* [Политики аутентификации в Yandex Identity Hub](../authentication-policy.md);
* [Самостоятельный сброс пароля пользователем в Yandex Identity Hub](../sspr.md).

Подробнее об MFA читайте в разделе [Многофакторная аутентификация в Yandex Identity Hub](../mfa.md).