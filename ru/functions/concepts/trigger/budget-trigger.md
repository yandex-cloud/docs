---
alternate:
  - href: ru/functions/concepts/trigger/budget-trigger.md
    type: text/markdown
    title: Markdown version
---
# Триггер для уведомлений о потреблении, который вызывает функцию {{ sf-name }}

[Триггер](../trigger/) для [уведомлений о потреблении](../../../billing/concepts/budget.md) запускает [функцию](../function.md) {{ sf-name }} при превышении пороговых значений.

Триггеру для уведомлений о потреблении необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

О том, как создать триггер для уведомлений о потреблении, читайте в инструкции [{#T}](../../operations/trigger/budget-trigger-create.md).

## Роли, необходимые для корректной работы триггера для уведомлений о потреблении {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [{{ roles-editor }}](../../../iam/roles-reference.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `{{ roles-functions-invoker }}` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для уведомлений о потреблении {#format}

После того как триггер сработает, он отправит в функцию следующее сообщение:

{% include [budget-format](../../../_includes/functions/budget-format.md) %}

## Примеры использования {#examples}

* [{#T}](../../tutorials/serverless-trigger-budget-vm.md)

## Полезные ссылки {#see-also}

* [{#T}](../../../serverless-containers/concepts/trigger/budget-trigger.md)
* [{#T}](../../../api-gateway/concepts/trigger/budget-trigger.md)
