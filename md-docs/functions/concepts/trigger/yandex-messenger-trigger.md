[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Functions](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для Яндекс Мессенджера

# Триггер для Яндекс Мессенджера, который вызывает функцию

[Триггер](index.md) для Яндекс Мессенджера вызывает функцию Cloud Functions, когда бот мессенджера получает новое обновление: сообщение, реакцию, вход пользователя в чат и другие события. 

Для создания триггера необходим OAuth-токен Telegram-бота. Триггеру для Яндекс Мессенджера необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md)  для вызова функции.

О том, как создать триггер для Яндекс Мессенджера, читайте в инструкции [Создать триггер для Яндекс Мессенджера, который вызывает функцию Cloud Functions](../../operations/trigger/yandex-messenger-trigger-create.md).

## Роли, необходимые для корректной работы триггера для Яндекс Мессенджера {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [editor](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `functions.functionInvoker` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для Яндекс Мессенджера {#format}

После того как триггер сработает, он отправит в функцию объект в [формате Телемоста](https://yandex.ru/dev/messenger/doc/ru/api-requests/update-polling#responses).

## См. также {#see-also}

* [Триггер для Яндекс Мессенджера, который вызывает контейнер Serverless Containers](../../../serverless-containers/concepts/trigger/yandex-messenger-trigger.md)
* [Триггер для Яндекс Мессенджера, который отправляет сообщения в WebSocket-соединения](../../../api-gateway/concepts/trigger/yandex-messenger-trigger.md)