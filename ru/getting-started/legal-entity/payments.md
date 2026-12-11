---
title: Инструкции для юридических лиц по контролю расходов
description: Из статьи вы узнаете, как пополнить счет и настроить оплату ресурсов вашей организации для юридических лиц.
alternate:
  - href: ru/getting-started/legal-entity/payments.md
    type: text/markdown
    title: Markdown version
---

# Пополнение счета и контроль расходов

С помощью этой инструкции вы настроите оплату ресурсов для вашей организации.

## Активируйте платную версию {#pay-activate}

1. В [сервисе {{ billing-name }}]({{ link-console-billing }}) на странице **{{ ui-key.yacloud_billing.billing.title_accounts }}** выберите платежный аккаунт.
1. На странице ![image](../../_assets/console-icons/flag.svg) **{{ ui-key.yacloud_org.billing.account.switch_overview }}** нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.button_billing-payment-action }}**.
1. Подтвердите переход, для этого еще раз нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.button_billing-payment-action }}**.

После активации платной версии [баланс лицевого счета](../../billing/concepts/personal-account.md#balance) по умолчанию равен нулю. Мы рекомендуем следить за балансом и [пополнять](../../billing/operations/pay-the-bill.md) его до положительного значения.

{% note warning %}

Если вы вовремя не пополните баланс и у вас появится задолженность, то использование сервисов {{ yandex-cloud }} может быть приостановлено. Подробнее в разделе [Цикл оплаты](../../billing/payment/billing-cycle-business.md).

{% endnote %}

{% include [personal-account-balance](../../billing/_includes/personal-account-balance.md) %}

## Пополните лицевой счет {#pay-personal-account}


{% note info %}

Если ваша организация является представительством или филиалом иностранного юридического лица на территории РФ и вы впервые собираетесь пополнить лицевой счет, убедитесь, что вы отправили нам официальное [письмо](https://storage.yandexcloud.net/doc-files/offer-agreement.docx), подтверждающее ваше согласие с условиями [оферты]({{ billing-oferta-url }}). Если это не так, пожалуйста, отправьте письмо через обращение в [техническую поддержку]({{ link-console-support }}). Это необходимо для выполнения требований законодательства РФ в области валютного регулирования.

{% endnote %}


Чтобы пополнить лицевой счет:
1. В [сервисе {{ billing-name }}]({{ link-console-billing }}) на странице **{{ ui-key.yacloud_billing.billing.title_accounts }}** выберите платежный аккаунт.
1. Нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-overview.button_refill }}**.
1. Выберите способ оплаты:

  {% list tabs group=payments %}

  - Банковская карта {#card}

    Введите сумму платежа и нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-overview.popup-refill_button_individual-action }}**. Затем введите данные карты и нажмите кнопку **Оплатить**.

    {% include [payment-card-types](../../_includes/billing/payment-card-types-business.md) %}

    Платеж происходит в режиме реального времени и зачисляется в течение 15 минут.

  - Банковский перевод {#transfer}

    Введите сумму платежа и нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-overview.popup-refill_button_company-action }}**.

    Система сформирует счет для оплаты. Распечатайте счет и используйте его для оплаты в отделении банка или через систему клиент-банк.

    Перед проведением оплаты убедитесь, что в платежном поручении корректно указаны:
    * сумма платежа;
    * банковские реквизиты ООО «Яндекс.Облако» (для РФ), ТОО «Облачные Сервисы Казахстан» (для РК), Iron Hive doo Beograd (Serbia) или Direct Cursus Technology L.L.C. (Dubai) (для нерезидентов РФ и РК);

      {% include [legal-entity-nonresidents](../../_includes/billing/legal-entity-nonresidents.md) %}

    * ИНН вашей организации или ИП;
    * [номер лицевого счета](../../billing/concepts/personal-account.md#id) в назначении платежа;
    * [номер договора](../../billing/concepts/contract.md) в назначении платежа.

    Сроки зачисления средств зависят от банка, проводящего платеж.

    {% include [payment-bill-note](../../billing/_includes/payment-bill-note.md) %}

   {% endlist %}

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

Всю историю зачислений на [лицевой счет](../../billing/concepts/personal-account.md#balance) вы можете отслеживать либо на странице **{{ ui-key.yacloud_billing.billing.account.switch_history }}**, либо в сервисе Яндекс Баланс. Способ отслеживания зависит от вашего юридического статуса ([типа платежного аккаунта](../../billing/concepts/billing-account.md#ba-types)).

Организации и ИП могут отслеживать всю историю зачислений в сервисе Яндекс Баланс на странице [Счета](https://balance.yandex.ru/invoices.xml).
