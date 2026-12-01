---
title: Просмотр журнала выполнения в {{ api-gw-full-name }}
description: Вы можете просмотреть журнал выполнения в {{ api-gw-full-name }} с помощью консоли управления. Для этого выберите сервис {{ api-gw-name }}, выберите API-шлюз, журнал выполнения которого вы хотите посмотреть. Перейдите в раздел Логи и укажите период. По умолчанию задан период за 1 час. Время в журнале выполнения указано по UTC.
alternate:
  - href: ru/api-gateway/operations/api-gw-logs.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть журнал выполнения в {{ api-gw-name }}

Время в журнале выполнения указано по [UTC](https://ru.wikipedia.org/wiki/Всемирное_координированное_время).

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) перейдите в [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится API-шлюз.
    1. [Перейдите]({{ link-console-main }}/link/api-gateway) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_api-gateway }}**.
    1. Выберите API-шлюз, журнал выполнения которого вы хотите посмотреть.
    1. Перейдите на вкладку **{{ ui-key.yacloud.common.logs }}** и укажите период. По умолчанию задан период за 1 час.

{% endlist %}

Каждое событие в журнале содержит параметр `release` со значением `canary`, если запрос был обработан канареечным релизом, и `stable` — текущим.

Подробнее о работе с логами в [документации {{ cloud-logging-full-name }}](../../logging/migration-to-monium.md).
