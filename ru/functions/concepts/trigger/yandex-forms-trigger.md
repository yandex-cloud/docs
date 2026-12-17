---
title: Триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-full-name }}
description: Узнайте, как работает триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-name }}.
alternate:
  - href: ru/functions/concepts/trigger/yandex-forms-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-name }}

Триггер вызывает функцию {{ sf-name }} при получении ответа из {{ forms-full-name }}.

Триггеру для {{ forms-full-name }} необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

О том, как создать триггер для {{ forms-full-name }}, читайте в инструкции [{#T}](../../operations/trigger/yandex-forms-trigger-create.md).

## Роли, необходимые для корректной работы триггера {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого будет вызываться функция. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [{{ roles-editor }}](../../../iam/roles-reference.md#editor) и выше.
* Сервисному аккаунту необходима роль `{{ roles-functions-invoker }}` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для {{ forms-full-name }} {#format}

Если шаблон преобразования не задан, триггер отправляет в функцию следующее сообщение:

{% include [yandex-forms-trigger-format](../../../_includes/triggers/yandex-forms/format.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/yandex-forms-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/yandex-forms-trigger.md)
