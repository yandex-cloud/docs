---
title: Триггер для {{ forms-full-name }}, который вызывает контейнер {{ serverless-containers-full-name }}
description: Узнайте, как работает триггер для {{ forms-full-name }}, который вызывает контейнер {{ serverless-containers-name }}.
alternate:
  - href: ru/serverless-containers/concepts/trigger/yandex-forms-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для {{ forms-full-name }}, который вызывает контейнер {{ serverless-containers-name }}

Триггер вызывает контейнер {{ serverless-containers-name }} при получении ответа из {{ forms-full-name }}.

Триггеру для {{ forms-full-name }} необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова контейнера.

О том, как создать триггер для {{ forms-full-name }}, читайте в инструкции [{#T}](../../operations/yandex-forms-trigger-create.md).

## Роли, необходимые для корректной работы триггера {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого будет вызываться контейнер. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [{{ roles-editor }}](../../../iam/roles-reference.md#editor) и выше.
* Сервисному аккаунту необходима роль `{{ roles-serverless-containers-invoker }}` на контейнер, который вызывает триггер.

## Формат сообщения от триггера для {{ forms-full-name }} {#format}

Если шаблон преобразования не задан, триггер отправляет в контейнер следующее сообщение:

{% include [yandex-forms-trigger-format](../../../_includes/triggers/yandex-forms/format.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../functions/concepts/trigger/yandex-forms-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/yandex-forms-trigger.md)
