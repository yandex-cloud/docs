---
title: Триггеры в {{ api-gw-full-name }}. Обзор
description: Триггер — условие, при выполнении которого автоматически рассылается сообщение в соединения по протоколу WebSocket. Триггеры позволяют автоматизировать работу с другими сервисами {{ yandex-cloud }}, например Yandex Object Storage, Yandex Message Queue и Yandex IoT Core.
alternate:
  - href: ru/api-gateway/concepts/trigger/index.md
    type: text/markdown
    title: Markdown version
---

# Триггеры в {{ api-gw-full-name }}. Обзор

_Триггер_ — условие, при выполнении которого сообщения автоматически отправляются в [WebSocket-соединения](../extensions/websocket.md), подключенные к API-шлюзу по пути, указанному пользователем. Сам API-шлюз при этом не вызывается.

Один триггер может одновременно отправлять сообщения в WebSocket-соединения нескольких API-шлюзов, а также вызывать функции {{ sf-name }} и контейнеры {{ serverless-containers-name }}.

Триггеры позволяют автоматизировать работу с другими сервисами {{ yandex-cloud }}, например: {{ objstorage-full-name }}, {{ message-queue-full-name }} и {{ container-registry-full-name }}.

{% include [trigger-time](../../../_includes/functions/trigger-time.md) %}

В {{ api-gw-full-name }} доступны следующие типы триггеров: 
* [таймер](timer.md);
* [триггер для {{ message-queue-name }}](ymq-trigger.md);
* [триггер для {{ objstorage-name }}](os-trigger.md);
* [триггер для {{ container-registry-name }}](cr-trigger.md);
* [триггер для уведомлений о потреблении](budget-trigger.md);
* [триггер для {{ yds-name }}](data-streams-trigger.md);
* [триггер для почты](mail-trigger.md);
* [триггер для Телемоста](yandex-messenger-trigger.md);
* [триггер для {{ forms-full-name }}](yandex-forms-trigger.md);
* [триггер для Telegram](telegram-trigger.md);
* [триггер для мессенджера MAX](max-trigger.md);
* [триггер для сообщества ВКонтакте](vk-trigger.md).

{% include [trigger-intro-note](../../../_includes/functions/trigger-intro-note.md) %}


## Особенности отправки сообщений триггером {#invoke}

Триггеры отправляют сообщения с учетом установленных [квот и лимитов](../limits.md).

При отправке сообщений триггером существуют следующие особенности:
* Триггер изменяет формат сообщений перед их отправкой в WebSocket-соединения. У каждого типа триггера свой формат сообщений, подробнее об этом читайте в разделе с описанием соответствующего триггера.
* Если сообщение не удалось отправить или никто не подключен по пути, который указан в настройках триггера, сообщение теряется без возможности повторить отправку.
* Сервисному аккаунту, от имени которого сообщения будут отправляться в WebSocket-соединения, необходима роль `api-gateway.websocketBroadcaster`. Другие роли, необходимые для корректной работы триггера, зависят от его типа. Подробнее читайте в описании соответствующего триггера.

{% include [trigger-filter-messages](../../../_includes/functions/trigger-filter-messages.md) %}

{% include [trigger-transform-messages](../../../_includes/functions/trigger-transform-messages.md) %}

{% include [batching-events](../../../_includes/functions/batching-events.md) %}

## Полезные ссылки {#see-also}

* [Триггеры для запуска контейнера {{ serverless-containers-name }}](../../../serverless-containers/concepts/trigger/index.md)
* [Триггеры для запуска функции {{ sf-name }}](../../../functions/concepts/trigger/index.md)
