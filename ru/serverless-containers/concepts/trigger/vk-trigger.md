---
title: Триггер для сообщества ВКонтакте, который вызывает контейнер {{ serverless-containers-full-name }}
description: Узнайте, как работает триггер для сообщества ВКонтакте, который вызывает контейнер {{ serverless-containers-name }}.
alternate:
  - href: ru/serverless-containers/concepts/trigger/vk-trigger.md
    type: text/markdown
    title: Markdown version
---

# Триггер для сообщества ВКонтакте, который вызывает контейнер {{ serverless-containers-name }}

[Триггер](../trigger/) для сообщества ВКонтакте вызывает [контейнер](../container.md) {{ serverless-containers-name }}, когда в сообществе происходит событие выбранного типа, например новое сообщение.

Для создания триггера необходим ключ доступа сообщества ВКонтакте с разрешением `manage`. Триггеру для сообщества ВКонтакте необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова контейнера.

Триггер автоматически настраивает Callback API. Указывать адрес сервера и код подтверждения вручную не нужно.

{% include [vk-update](../../../_includes/triggers/vk/update.md) %}

О том, как создать триггер для сообщества ВКонтакте, читайте в инструкции [{#T}](../../operations/vk-trigger-create.md).

## Роли, необходимые для корректной работы триггера для сообщества ВКонтакте {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/concepts/access-control/roles.md#sa-user), [{{ roles-editor }}](../../../iam/concepts/access-control/roles.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима [роль](../../security/index.md#serverless-containers-containerinvoker) `{{ roles-serverless-containers-invoker }}` на контейнер, который вызывает триггер.

## Формат сообщения от триггера для сообщества ВКонтакте {#format}

{% include [vk-format](../../../_includes/triggers/vk/format.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../functions/concepts/trigger/vk-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/vk-trigger.md)
