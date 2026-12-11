---
alternate:
  - href: ru/billing/operations/budgets.md
    type: text/markdown
    title: Markdown version
---
# Настроить уведомления о потреблении

Чтобы контролировать расходы в {{ yandex-cloud }}, вы можете настроить [уведомления о потреблении](../concepts/budget.md).

{% include [usage-notification-trigger-notice](../_includes/usage-notification-trigger-notice.md) %}

## Создать уведомление о потреблении {#create-notification}

Для создания уведомления о потреблении необходима роль `editor`. Для получения таких уведомлений указанным получателям достаточно роли `viewer`. Подробнее об управлении доступом можно узнать в разделе [{#T}](../../iam/concepts/access-control/roles.md).

Чтобы создать уведомление о потреблении:

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  {% include [usage-notification-create-ui](../_includes/usage-notification-create-ui.md) %}

- API {#api}

  Воспользуйтесь методом REST API [create](../api-ref/Budget/create.md) для ресурса [Budget](../api-ref/Budget/index.md) или вызовом gRPC API [BudgetService/Create](../api-ref/grpc/Budget/create.md).
  
{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](../tutorials/serverless-trigger-budget-vm.md)
* [{#T}](../tutorials/serverless-trigger-budget-queue-vm-tg.md)
