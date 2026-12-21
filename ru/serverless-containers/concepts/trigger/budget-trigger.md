---
alternate:
  - href: ru/serverless-containers/concepts/trigger/budget-trigger.md
    type: text/markdown
    title: Markdown version
---
# Триггер для уведомлений о потреблении, который вызывает контейнер {{ serverless-containers-name }}

[Триггер](../trigger/) для [уведомлений о потреблении](../../../billing/concepts/budget.md) запускает [контейнер](../container.md) {{ serverless-containers-name }} при превышении пороговых значений.

Триггеру для уведомлений о потреблении необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова контейнера.

О том, как создать триггер для уведомлений о потреблении, читайте в инструкции [{#T}](../../operations/budget-trigger-create.md).

## Роли, необходимые для корректной работы триггера для уведомлений о потреблении {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [editor](../../../iam/roles-reference.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `serverless.containers.invoker` на контейнер, который вызывает триггер.

## Формат сообщения от триггера для уведомлений о потреблении {#format}

После того, как триггер сработает, он отправит в контейнер следующее сообщение:

{% include [budget-format](../../../_includes/functions/budget-format.md) %}

## Полезные ссылки {#see-also}

* [{#T}](../../../functions/concepts/trigger/budget-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/budget-trigger.md)
