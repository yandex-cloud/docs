[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Functions](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для Телемоста

# Триггер для Телемоста, который вызывает функцию

[Триггер](index.md) для Телемоста вызывает функцию Cloud Functions, когда бот мессенджера получает новое обновление: сообщение, реакцию, вход пользователя в чат и другие события.

Для создания триггера необходим OAuth-токен бота Телемоста. Триггеру для Телемоста необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

О том, как создать триггер для Телемоста, читайте в инструкции [Создать триггер для Телемоста, который вызывает функцию Cloud Functions](../../operations/trigger/yandex-messenger-trigger-create.md).

## Роли, необходимые для корректной работы триггера для Телемоста {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [editor](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `functions.functionInvoker` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для Телемоста {#format}

Если шаблон преобразования не задан, триггер отправляет в функцию объект в [формате Телемоста](https://yandex.ru/dev/messenger/doc/ru/api-requests/update-polling#responses).


#### Полезные ссылки {#see-also}

* [Триггер для Телемоста, который вызывает контейнер Serverless Containers](../../../serverless-containers/concepts/trigger/yandex-messenger-trigger.md)
* [Триггер для Телемоста, который отправляет сообщения в WebSocket-соединения](../../../api-gateway/concepts/trigger/yandex-messenger-trigger.md)