---
title: Триггер для мессенджера MAX, который отправляет сообщения в WebSocket-соединения {{ api-gw-full-name }}
description: Узнайте, как работает триггер для мессенджера MAX, который отправляет сообщения в WebSocket-соединения {{ api-gw-name }}.
alternate:
  - href: ru/api-gateway/concepts/trigger/max-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для мессенджера MAX, который отправляет сообщения в WebSocket-соединения

[Триггер](../trigger/) для мессенджера MAX отправляет сообщения в [WebSocket-соединения](../extensions/websocket.md), когда бот получает событие выбранного типа, например новое сообщение.

Для создания триггера необходим токен бота MAX. Триггеру для мессенджера MAX необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для отправки сообщений в WebSocket-соединения.

О том, как создать триггер для мессенджера MAX, читайте в инструкции [{#T}](../../operations/trigger/max-trigger-create.md).

## Роли, необходимые для корректной работы триггера для MAX {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [{{ roles-editor }}](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима [роль](../../../api-gateway/security/index.md#api-gateway-websocketBroadcaster) `api-gateway.websocketBroadcaster` на каталог, в котором находится API-шлюз.

## Формат сообщения от триггера для MAX {#format}

Если шаблон преобразования не задан, триггер отправляет в WebSocket-соединения объект [Update](https://dev.max.ru/docs-api/objects/Update) из API MAX.


#### Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/max-trigger.md)
* [{#T}](../../../functions/concepts/trigger/max-trigger.md)
