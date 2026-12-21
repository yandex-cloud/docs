---
title: Триггеры в {{ serverless-containers-name }}. Обзор
description: Триггер — условие, при выполнении которого автоматически запускается контейнер. Триггеры позволяют автоматизировать работу с другими сервисами {{ yandex-cloud }}, например {{ objstorage-full-name }} и {{ message-queue-full-name }}.
alternate:
  - href: ru/serverless-containers/concepts/trigger/index.md
    type: text/markdown
    title: Markdown version
---

# Триггеры в {{ serverless-containers-name }}. Обзор

_Триггер_ — условие, при выполнении которого автоматически вызывается [контейнер](../container.md) {{ serverless-containers-name }}. Один триггер может одновременно вызывать несколько контейнеров {{ serverless-containers-name }} и функций {{ sf-name }}, а также отправлять сообщения в WebSocket-соединения одного или нескольких API-шлюзов {{ api-gw-full-name }} — типы получателей можно комбинировать.

Триггеры позволяют автоматизировать работу с другими сервисами {{ yandex-cloud }}, например: {{ objstorage-full-name }}, {{ message-queue-full-name }} и {{ container-registry-full-name }}.

{% include [trigger-time](../../../_includes/functions/trigger-time.md) %}

В {{ serverless-containers-name }} доступны следующие типы триггеров: 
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

## Особенности вызова контейнера триггером {#invoke}

Триггеры вызывают контейнер с учетом установленных [квот и лимитов](../limits.md).

При вызове контейнера триггером существуют следующие особенности:

* Контейнер необходимо настроить таким образом, чтобы при успешном вызове он возвращал код состояния `2xx`. Другие коды состояния будут интерпретированы как ошибка вызова, что приведет к повторному вызову контейнера.
* Перед передачей сообщений в контейнер триггер изменяет их формат. У каждого типа триггера свой формат сообщений. Подробнее читайте в описании соответствующего триггера.
* Сервисному аккаунту, от имени которого будет вызываться контейнер, необходима роль `{{ roles-serverless-containers-invoker }}`. Другие роли, необходимые для корректной работы триггера, зависят от его типа. Подробнее читайте в описании соответствующего триггера.
* Если работа триггера была приостановлена пользователем, а затем снова запущена, то все события, произошедшие за время простоя, не будут обработаны.

{% include [trigger-filter-messages](../../../_includes/functions/trigger-filter-messages.md) %}

{% include [trigger-transform-messages](../../../_includes/functions/trigger-transform-messages.md) %}

{% include [batching-events](../../../_includes/functions/batching-events.md) %}

## Повторные вызовы контейнера {#invoke-retry}

Вы можете настроить повторный вызов контейнера, если текущий завершился неуспешно. Для этого в параметрах триггера задайте:

* **{{ ui-key.yacloud.serverless-functions.triggers.form.field_retry-interval }}** — время, через которое будет сделан повторный вызов контейнера.
* **{{ ui-key.yacloud.serverless-functions.triggers.form.field_retry-attempts }}** — количество повторных вызовов контейнера, которые будут сделаны, прежде чем триггер отправит сообщение в [Dead Letter Queue](../dlq.md).

Настройка доступна для всех типов триггеров, кроме триггера для {{ message-queue-name }}.

Подробнее о повторных запросах читайте в инструкции по созданию соответствующего триггера.

## Полезные ссылки {#see-also_}

* [Триггеры для запуска функции {{ sf-name }}](../../../functions/concepts/trigger/index.md)
* [Триггеры для отправки сообщений в WebSocket-соединения](../../../api-gateway/concepts/trigger/index.md)
