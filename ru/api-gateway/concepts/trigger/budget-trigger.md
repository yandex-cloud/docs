---
alternate:
  - href: ru/api-gateway/concepts/trigger/budget-trigger.md
    type: text/markdown
    title: Markdown version
---
# Триггер для уведомлений о потреблении, который отправляет сообщения в WebSocket-соединения

[Триггер](../trigger/) для [уведомлений о потреблении](../../../billing/concepts/budget.md) отправляет сообщения в [WebSocket-соединения](../extensions/websocket.md) при превышении пороговых значений.

Триггеру для уведомлений о потреблении необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для отправки сообщений в WebSocket-соединения.

О том, как создать триггер для уведомлений о потреблении, читайте в инструкции [{#T}](../../operations/trigger/budget-trigger-create.md).

## Роли, необходимые для корректной работы триггера для уведомлений о потреблении {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [{{ roles-editor }}](../../../iam/roles-reference.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `api-gateway.websocketBroadcaster` на каталог, в котором находится API-шлюз.

## Формат сообщения от триггера для уведомлений о потреблении {#format}

После того как триггер сработает, он отправит в WebSocket-соединения следующее сообщение:

{% include [budget-format](../../../_includes/functions/budget-format.md) %}

## Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/budget-trigger.md)
* [{#T}](../../../functions/concepts/trigger/budget-trigger.md)