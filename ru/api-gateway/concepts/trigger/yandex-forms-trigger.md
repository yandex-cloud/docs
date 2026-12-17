---
title: Триггер для {{ forms-full-name }}, который отправляет сообщения в WebSocket-соединения {{ api-gw-full-name }}
description: Узнайте, как работает триггер для {{ forms-full-name }}, который отправляет сообщения в WebSocket-соединения {{ api-gw-name }}.
alternate:
  - href: ru/api-gateway/concepts/trigger/yandex-forms-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для {{ forms-full-name }}, который отправляет сообщения в WebSocket-соединения

Триггер отправляет сообщение в WebSocket-соединения {{ api-gw-full-name }} при получении ответа из {{ forms-full-name }}.

Триггеру для {{ forms-full-name }} необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для отправки сообщений в WebSocket-соединения.

О том, как создать триггер для формы, читайте в инструкции [{#T}](../../operations/trigger/yandex-forms-trigger-create.md).

## Роли, необходимые для корректной работы триггера {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого сообщения будут отправляться в WebSocket-соединения. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [{{ roles-editor }}](../../../iam/roles-reference.md#editor) и выше.
* Сервисному аккаунту необходима роль `api-gateway.websocketBroadcaster` на каталог, в котором находится API-шлюз.

## Формат сообщения от триггера для {{ forms-full-name }} {#format}

Если шаблон преобразования не задан, триггер отправляет в WebSocket-соединения следующее сообщение:

{% include [yandex-forms-trigger-format](../../../_includes/triggers/yandex-forms/format.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../functions/concepts/trigger/yandex-forms-trigger.md)
* [{#T}](../../../serverless-containers/concepts/trigger/yandex-forms-trigger.md)
