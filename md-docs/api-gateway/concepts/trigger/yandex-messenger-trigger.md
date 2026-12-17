[Документация Yandex Cloud](../../../index.md) > [Yandex API Gateway](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для Телемоста

# Триггер для Телемоста, который отправляет сообщения в WebSocket-соединения

[Триггер](index.md) для Телемоста отправляет сообщения в [WebSocket-соединения](../extensions/websocket.md), когда бот мессенджера получает новое обновление: сообщение, реакцию, вход пользователя в чат и другие события.

Для создания триггера необходим OAuth-токен бота. Триггеру для Телемоста необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для отправки сообщений в WebSocket-соединения.

О том, как создать триггер для Телемоста, читайте в инструкции [Создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения](../../operations/trigger/yandex-messenger-trigger-create.md).

## Роли, необходимые для корректной работы триггера для Телемоста {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [editor](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `api-gateway.websocketBroadcaster` на каталог, в котором находится API-шлюз.

## Формат сообщения от триггера для Телемоста {#format}

Если шаблон преобразования не задан, триггер отправляет в WebSocket-соединения объект в [формате Телемоста](https://yandex.ru/dev/messenger/doc/ru/api-requests/update-polling#responses).


#### Полезные ссылки {#see-also}

* [Триггер для Телемоста, который вызывает контейнер Serverless Containers](../../../serverless-containers/concepts/trigger/yandex-messenger-trigger.md)
* [Триггер для Телемоста, который вызывает функцию](../../../functions/concepts/trigger/yandex-messenger-trigger.md)