---
alternate:
  - href: ru/billing/operations/change-data.md
    type: text/markdown
    title: Markdown version
---
# Изменить данные платежного аккаунта

Данные платежного аккаунта может менять только владелец — пользователь с ролью `billing.accounts.owner`. Подробная информация в разделе [Управление доступом](../security/index.md).

Порядок действий пользователя зависит от вида изменений.

## Переименование платежного аккаунта {#change-name}

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  1. {% include [move-to-billing-step](../_includes/move-to-billing-step.md) %}
  1. Выберите платежный аккаунт.
  1. Перейдите на страницу ![image](../../_assets/console-icons/flag.svg) **{{ ui-key.yacloud_org.billing.account.switch_overview }}**.
  1. Нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите пункт ![image](../../_assets/console-icons/pencil-to-line.svg) **{{ ui-key.yacloud_billing.billing.account.dashboard.label_rename }}** в верхнем блоке напротив названия аккаунта.
  1. Введите новое имя.
  1. Нажмите кнопку **{{ ui-key.yacloud_billing.billing.account.dashboard-resources.button_action-rename-account }}**.

{% endlist %}

## Изменение данных плательщика {#change-address}

Пользователь, создавший платежный аккаунт, может изменить в карточке плательщика в [Яндекс Балансе](https://balance.yandex.ru/) почтовый и юридический адреса, КПП, контактное лицо, телефон и адрес электронной почты для закрывающих документов. Дополнительный адрес электронной почты можно указать через точку с запятой. Там же можно добавить платежные реквизиты, например, расчетный счет:

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}
  
  1. {% include [move-to-billing-step](../_includes/move-to-billing-step.md) %}
  1. Выберите платежный аккаунт.
  1. Перейдите на страницу ![image](../../_assets/console-icons/flag.svg) **{{ ui-key.yacloud_org.billing.account.switch_overview }}**.
  1. Нажмите ссылку **{{ ui-key.yacloud_billing.billing.account.dashboard-info.company_label_edit_ru }}**. <br/>Вы будете перенаправлены в сервис [Яндекс Баланс](https://balance.yandex.ru/).
  1. Воспользуйтесь [инструкцией](https://yandex.ru/support/balance/operations/change-data.html) Яндекс Баланса.

{% endlist %}

## Изменение любых реквизитов, кроме ИНН {#change-details}

Если нужные реквизиты нельзя изменить в Яндекс Балансе, [напишите запрос]({{ link-console-support }}) в службу поддержки {{ yandex-cloud }}. Укажите идентификатор платежного аккаунта, номер [договора](../concepts/contract.md) и данные, которые требуется изменить. Приложите официальное письмо об изменениях с печатью и подписью уполномоченного лица.

## Изменение юридического лица или ИНН {#change-legal-entity}

Изменить юридическое лицо или ИНН в настройках платежного аккаунта невозможно. Поэтому если у вас изменились эти реквизиты:
1. [Создайте](create-new-account.md) платежный аккаунт с новыми реквизитами, выбрав в качестве типа плательщика **Юридическое лицо или ИП**.
1. Дождитесь активации платежного аккаунта, чтобы избежать простоя ресурсов.
1. Перенесите все облака со старого платежного аккаунта на новый. Для этого достаточно [привязать](pin-cloud.md) их к новому платежному аккаунту.

#### Полезные ссылки {#see-also}

* [Привязать другую карту](pin-card.md)
* [Изменить способ оплаты](change-payment-method.md)
* [Настроить уведомления](budgets.md)
