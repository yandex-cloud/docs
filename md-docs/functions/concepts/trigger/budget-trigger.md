[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Functions](../../index.md) > [Концепции](../index.md) > [Триггер](index.md) > Триггер для уведомлений о потреблении

# Триггер для уведомлений о потреблении, который вызывает функцию Cloud Functions

[Триггер](index.md) для [уведомлений о потреблении](../../../billing/concepts/budget.md) запускает [функцию](../function.md) Cloud Functions при превышении пороговых значений.

Триггеру для уведомлений о потреблении необходим [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) для вызова функции.

О том, как создать триггер для уведомлений о потреблении, читайте в инструкции [Создать триггер для уведомлений о потреблении, который вызывает функцию Cloud Functions](../../operations/trigger/budget-trigger-create.md).

## Роли, необходимые для корректной работы триггера для уведомлений о потреблении {#roles}

* Для создания триггера вам необходимо разрешение на сервисный аккаунт, от имени которого триггер выполняет операцию. Это разрешение входит в роли [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user), [editor](../../../iam/roles-reference.md#editor) и выше.
* Для работы триггера сервисному аккаунту необходима роль `functions.functionInvoker` на функцию, которую вызывает триггер.

## Формат сообщения от триггера для уведомлений о потреблении {#format}

После того как триггер сработает, он отправит в функцию следующее сообщение:

```json
{
   "messages":[
      {
         "billing_account_id":"a6q6***",
         "budget_id":"a626***",
         "budget_display_name":"name",
         "amount":90012.00,
         "currency":"RUB",
         "period":"2021",
         "budgeted_amount":100000.00,
         "threshold_amount":90000.00,
         "threshold_type":"amount"
      }
   ]
}
```

Где:

* `billing_account_id` — идентификатор платежного аккаунта.
* `budget_id` — идентификатор уведомления о потреблении.
* `budget_display_name` — имя уведомления о потреблении.
* `amount` — стоимость ресурсов или баланс лицевого счета в момент, когда были отправлены уведомления.
* `currency` — валюта расчетов.
* `period` — период контроля уведомления о потреблении.
* `budgeted_amount` — сумма уведомления о потреблении.
* `threshold_amount` — порог потребления, при котором были отправлены уведомления.
* `threshold_type` — тип порога:
  * `amount` — валюта;
  * `percent` — проценты.

## Примеры использования {#examples}

* [Создание триггера для уведомлений о потреблении, который вызывает функцию Cloud Functions для остановки ВМ](../../tutorials/serverless-trigger-budget-vm.md)

## Полезные ссылки {#see-also}

* [Триггер для уведомлений о потреблении, который вызывает контейнер Serverless Containers](../../../serverless-containers/concepts/trigger/budget-trigger.md)
* [Триггер для уведомлений о потреблении, который отправляет сообщения в WebSocket-соединения](../../../api-gateway/concepts/trigger/budget-trigger.md)