---
title: Инструкции для физических лиц по контролю расходов
description: Из статьи вы узнаете, как пополнить счет и настроить оплату ресурсов вашей организации для физических лиц.
alternate:
  - href: ru/getting-started/individuals/payments.md
    type: text/markdown
    title: Markdown version
---

# Пополнение счета и контроль расходов

С помощью этой инструкции вы настроите оплату ресурсов для вашей организации.

После создания платёжного аккаунта [баланс лицевого счета](../../billing/concepts/personal-account.md#balance) по умолчанию равен нулю. Мы рекомендуем следить за балансом и [пополнять](../../billing/operations/pay-the-bill.md) его до положительного значения.

{% note warning %}

Если вы вовремя не пополните баланс и у вас появится задолженность, то использование сервисов {{ yandex-cloud }} может быть приостановлено. Подробнее в разделе [Цикл оплаты](../../billing/payment/billing-cycle-individual.md).

{% endnote %}

{% include [personal-account-balance](../../billing/_includes/personal-account-balance.md) %}

## Пополните лицевой счет {#pay-personal-account}

1. В [сервисе {{ billing-name }}]({{ link-console-billing }}) в разделе **{{ ui-key.yacloud_billing.billing.title_accounts }}** выберите платежный аккаунт.
1. Нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-overview.button_refill }}**.
1. Введите сумму платежа и нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-overview.popup-refill_button_individual-action }}**.
1. Введите данные карты и нажмите кнопку **Оплатить**.

{% include [payment-card-types](../../_includes/billing/payment-card-types.md) %}

Платеж происходит в режиме реального времени и зачисляется в течение 15 минут.

## Используйте уведомления о потреблении для контроля расходов {#use-budgets}

_Уведомления о потреблении_ — это способ контролировать расходы на потребление ресурсов в {{ yandex-cloud }}.

С их помощью вы настраиваете, при достижении какого порога и кому будут отправлены уведомления. В одном уведомлении вы можете задать одновременно несколько порогов. [Подробнее об уведомлениях о потреблении](../../billing/concepts/budget.md).

{% note info %}

Достижение установленного порога не влияет на дальнейшее потребление ресурсов.

{% endnote %}

Для контроля расходов в {{ yandex-cloud }} [создайте и настройте](#create-notification) уведомление о потреблении.

### Создайте уведомление о потреблении {#create-notification}

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  {% include [usage-notification-create-ui](../../billing/_includes/usage-notification-create-ui.md) %}

{% endlist %}

{% include [usage-notification-trigger-notice](../../billing/_includes/usage-notification-trigger-notice.md) %}

## Контролируйте историю платежей {#control-pay}

Всю историю зачислений на [лицевой счет](../../billing/concepts/personal-account.md#balance) вы можете отслеживать либо на странице **{{ ui-key.yacloud_billing.billing.account.switch_history }}**, либо в сервисе [Яндекс Баланс](https://yandex.ru/support/balance/operations/find-bill.html). Способ отслеживания зависит от вашего юридического статуса ([типа платежного аккаунта](../../billing/concepts/billing-account.md#ba-types)).
Информация о чеках формируется сервисом Яндекс Баланс (подробнее в документации [Яндекс Баланса](https://yandex.ru/support/balance/concepts/receipts.html)).

Физические лица могут посмотреть всю историю зачислений на странице **{{ ui-key.yacloud_billing.billing.account.switch_history }}**.
<br/>Все платежи расположены в хронологическом порядке (самый старый платеж находится в самом низу).
<br/>Чтобы отфильтровать платежи, задайте необходимый период. Результаты отобразятся в таблице со следующими колонками:

  Название  | Описание
  ----- | -----
  {{ ui-key.yacloud_billing.billing.account.history.column_description }} | Подробная информация о платеже.
  {{ ui-key.yacloud_billing.billing.account.history.column_date }} | Дата зачисления средств на баланс лицевого счета.
  {{ ui-key.yacloud_billing.billing.account.history.column_status }} | Статус платежа.
  {{ ui-key.yacloud_billing.billing.account.history.column_money }} | Фактически зачисленные средства на баланс лицевого счета, в рублях.

<br/>История платежей содержит агрегированные данные по всем сервисам. Подробная информация по оказанным услугам доступа на странице [Детализация](../../billing/operations/check-charges.md).
