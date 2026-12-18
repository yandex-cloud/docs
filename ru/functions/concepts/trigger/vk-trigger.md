---
title: Триггер для сообщества ВКонтакте, который вызывает функцию {{ sf-full-name }}
description: Узнайте, как работает триггер для сообщества ВКонтакте, который вызывает функцию {{ sf-name }}.
alternate:
  - href: ru/functions/concepts/trigger/vk-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для сообщества ВКонтакте, который вызывает функцию {{ sf-name }}

[Триггер](../trigger/) для сообщества ВКонтакте вызывает [функцию](../function.md) {{ sf-name }}, когда в сообществе происходит событие выбранного типа, например новое сообщение.

Для создания триггера необходим ключ доступа сообщества ВКонтакте с разрешением `manage`. Триггеру для сообщества ВКонтакте необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

Триггер автоматически настраивает Callback API. Указывать адрес сервера и код подтверждения вручную не нужно.

{% include [vk-update](../../../_includes/triggers/vk/update.md) %}

О том, как создать триггер для сообщества ВКонтакте, читайте в инструкции [{#T}](../../operations/trigger/vk-trigger-create.md).

## Роли, необходимые для корректной работы триггера для сообщества ВКонтакте {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [{{ roles-editor }}](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима [роль](../../security/index.md#functions-functionInvoker) `{{ roles-functions-invoker }}` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для сообщества ВКонтакте {#format}

{% include [vk-format](../../../_includes/triggers/vk/format.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/vk-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/vk-trigger.md)
