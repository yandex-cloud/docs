---
title: Как посмотреть детализацию использования сервисов в {{ billing-name }}
description: Следуя данной инструкции, вы сможете посмотреть детализацию использования сервисов.
alternate:
  - href: ru/billing/operations/check-charges.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть детализацию использования сервисов

Вы можете посмотреть сведения об использовании сервисов {{ yandex-cloud }} в виде графиков и таблицы в сервисе {{ billing-name }} или потребление за 30 дней в консоли управления.

{% note info %}

{% include [view-required-roles](../_includes/view-required-roles.md) %}

{% include [console-access-note](../_includes/console-access-roles.md) %}

{% endnote %}

Чтобы просмотреть детализацию:

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}

  1. {% include [move-to-billing-step](../_includes/move-to-billing-step.md) %}
  1. Выберите аккаунт, для которого хотите получить детализацию.
  1. На панели слева выберите ![image](../../_assets/console-icons/square-chart-column.svg) **{{ ui-key.yacloud_billing.billing.account.switch_detail }}**.
  1. Выберите [глубину детализации](#granularity).

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) перейдите в каталог, для которого необходимо проверить потребление.
    1. В правом верхнем углу нажмите ![credit-card](../../_assets/console-icons/credit-card.svg).
    1. В открывшемся виджете отобразится потребление за последние 30 дней для облака и выбранного каталога.

        {% include [hide-private-data](../_includes/billing-widget-hide-private-data.md) %}
    1. Чтобы перейти к детализации в виде графиков и таблицы в сервисе {{ billing-name }}, нажмите **{{ ui-key.yacloud_billing_account.billing-widget.details }}**.
    1. Выберите [глубину детализации](#granularity).

{% endlist %}

## Глубина детализации {#granularity}

В зависимости от выбранной глубины детализации вы сможете просматривать разные данные:

{% note info %}

По умолчанию в детализации отображается стоимость потребленных ресурсов. Детализация в единицах потребления доступна на вкладке **{{ ui-key.yacloud_billing.billing.account.detail.tab_product }}**.

{% endnote %}

{% list tabs group=details %}

- Обзор {#periods}
  
  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

  Для получения детализации в указанный период по определенным рабочим пространствам в списке **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** отметьте необходимые значения.

  Чтобы получить детализацию по определенным продуктам и [меткам](../../resource-manager/concepts/labels.md), нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-products-all }}** или **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}** и укажите необходимые значения.

- Рабочие пространства {#instances}

  Детализацию можно посмотреть по одному или нескольким облакам, [рабочим пространствам](../../organization/concepts/organization.md#service-management) и дополнительным соглашениям (например, по корректировкам).
  
  По умолчанию отображается информация по всем облакам, рабочим пространствам и дополнительным соглашениям, привязанным к платежному аккаунту. Для просмотра детализации только по некоторым из них в списке **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** выберите облака, сервисы и дополнительные соглашения, данные по которым нужно отобразить.
  
  Привязанные рабочие пространства отображаются в сервисе [**{{ billing-name }}**]({{ link-console-billing }}) на странице ![image](../../_assets/console-icons/flag.svg) **{{ ui-key.yacloud_org.billing.account.switch_overview }}** в блоке **{{ ui-key.yacloud_billing.billing.account.dashboard-resources.title_section-billable }}**.

  Чтобы получить детализацию по определенным продуктам или [меткам](../../resource-manager/concepts/labels.md), нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-products-all }}** или **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}** и укажите необходимые значения.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

  {% note info %}

  Если облако ранее было привязано к другому платежному аккаунту, при просмотре детализации учитывайте период использования сервисов: до момента переноса детализация доступна для предыдущего платежного аккаунта, после момента переноса — для того, к которому теперь привязано облако.

  {% endnote %}

- Каталоги облака {#folders}

  Детализацию можно посмотреть по одному или нескольким каталогам, в том числе в разных облаках. Для этого в списке **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** выберите каталоги, данные по которым нужно отобразить.

  Чтобы получить детализацию для выбранных каталогов по определенным продуктам или меткам, нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-products-all }}** или **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}** и выберите необходимые значения.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

- Сервисы {#services}

  Детализацию можно посмотреть по одному или нескольким сервисам в разных рабочих пространствах. Для этого в списках **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-services-all }}** и **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** выберите элементы, данные по которым нужно отобразить.

  Также вы можете получить детализацию по [меткам ресурсов сервисов](../../resource-manager/concepts/labels.md). Для этого нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}** и укажите необходимые значения.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

- Продукты {#products}

  Детализацию можно посмотреть по одному или нескольким продуктам в разных рабочих пространствах. Для этого нажмите на **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-products-all }}** и выберите продукты и сервисы, данные по которым нужно отобразить.

  Для получения детализации по определенным [меткам](../../resource-manager/concepts/labels.md) нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}** и укажите необходимые значения.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

- Метки {#labels}

  Детализацию можно посмотреть по [меткам ресурсов сервисов](../../resource-manager/concepts/labels.md). Вы можете [добавить метку](../../resource-manager/operations/manage-labels.md) на ресурс, а потом выбрать эту метку в списке **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}**.

  Чтобы посмотреть детализацию по выбранным меткам для одного или нескольких продуктов в разных каталогах выбранного облака:

  1. Нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** и отметьте продукты и сервисы, данные по которым нужно отображать в детализации.
  1. Нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-labels-all }}**. В открывшемся списке:

     * Выберите ключ метки и ее значения.
     * Чтобы отменить выбор меток, нажмите кнопку **{{ ui-key.yacloud_billing_account.billing-account-detail.label_deselected-all }}**. Кнопка доступна, если выбрана хотя бы одна метка.
     * Чтобы выбрать все метки, нажмите кнопку **{{ ui-key.yacloud_billing_account.billing-account-detail.label_selected-all }}**. Кнопка доступна, если не выбрано ни одной метки.

     При наличии детализации по выбранным меткам на графике отобразится информация, начиная с даты создания метки. Под графиком в таблице будут указаны все значения, соответствующие выбранной метке. Если ресурсу добавлены несколько меток, стоимость может дублироваться, а итог будет выше фактического потребления, поэтому итоговая сумма не отображается.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

- Ресурсы {#resources}

  Детализацию можно посмотреть по одному или нескольким ресурсам. Для этого в списке **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_resources }}** выберите ресурсы, данные по которым нужно отобразить.

  Чтобы получить детализацию для выбранных ресурсов по определенным рабочим пространствам или продуктам, нажмите **{{ ui-key.yacloud_billing_account.billing-account-detail.value_empty_service_instances }}** или **{{ ui-key.yacloud_billing_account.billing-account-detail.filter_label-products-all }}** и выберите необходимые значения.

  {% include [usage-details-change-period](../../billing/_includes/usage-details-change-period.md) %}

{% endlist %}

{% include [currency](../_includes/currency.md) %}

{% include [final-payment-info](../../_includes/billing/final-payment-info.md) %}

## Посмотреть детализацию по скидкам {#discount}

{% list tabs group=instructions %}

- {{ billing-interface }} {#billing}
  
  1. Рядом с итоговой суммой скидки нажмите значок ![image](../../_assets/console-icons/circle-question.svg).
  1. Во всплывающем окне отобразится детализация:
  
     * `{{ ui-key.yacloud_billing_account.billing-account-detail.label_credit-monetaryGrantCredit }}` — скидка по [гранту](../concepts/bonus-account.md), в том числе по гранту на знакомство с платформой.
     * `{{ ui-key.yacloud_billing_account.billing-account-detail.label_credit-volumeIncentiveCredit }}` — прямая скидка на текущее потребление ресурсов без привязки к долгосрочному резервированию.
     * `{{ ui-key.yacloud_billing_account.billing-account-detail.label_credit-cudCredit }}` — [скидка](../concepts/cvos.md) на потребление ресурсов сервиса, запланированное на 6 месяцев или на 1 год и более.
     * `Остальные скидки` — остальные виды скидок, в том числе скидки за потребление ресурсов после окончания действия гранта на знакомство с платформой и до перехода на платную версию.

{% endlist %}


## Расшифровать диаграмму {#graph}

На диаграмме вы можете посмотреть изменение показателей в динамике.
Количество и значение показателей зависят от выбранной глубины детализации, вида диаграммы, а также от фильтров.

Можно выбрать отображение стоимости:

* **{{ ui-key.yacloud_billing.billing.account.detail.value_cost }}** — показывает стоимость потребленных услуг без учета скидки. Для ресурсов с резервируемым потреблением отображается базовая стоимость.
* **{{ ui-key.yacloud_billing.billing.account.detail.label_top-total }}** — показывает стоимость потребленных услуг с учетом скидки. Скидка за резервируемое потребление применяется сразу в момент потребления.

Доступно два вида диаграммы:

* ![image](../../_assets/billing/graph-icon.svg) — линейный график.
* ![image](../../_assets/billing/gistogram-icon.svg) — столбчатая диаграмма.

При наведении курсора на одну из линий диаграммы или столбец графика отображается всплывающая подсказка, которая содержит:

* дату, для которой действительно значение в текущей точке;
* стоимость потребленных услуг в рамках пространства/сервиса/продукта;
* названия пространств/сервисов/продуктов/меток;
* общую стоимость потребленных услуг.

Каждому пространству, сервису, продукту или метке соответствует свой цвет.

## Расшифровать таблицу {#tab}

В таблице все показатели представлены в виде общей суммы за заданный период (без разбивки по дате и облакам).

Количество столбцов в таблице зависит от выбранной глубины детализации. Описание столбцов представлено ниже.

Название | Описание
----- | -----
{{ ui-key.yacloud_billing.billing.account.detail.column_cloud-name }} | Название облака, в рамках которого потреблялись ресурсы. <br/>Отображается, только если выбрана детализация по облакам.
{{ ui-key.yacloud_billing.billing.account.detail.column_service }} | Название сервиса, в рамках которого потреблялись ресурсы. <br/>Отображается, только если выбрана детализация по сервисам или продуктам.
{{ ui-key.yacloud_billing.billing.account.detail.column_product }} | Название продукта. <br/>Отображается, только если выбрана детализация по продуктам.
{{ ui-key.yacloud_billing.billing.account.detail.column_unit }} | Единицы и объем потребленных ресурсов. <br/>Отображается, только если выбрана детализация по продуктам.
{{ ui-key.yacloud_billing.billing.account.detail.column_cost }} | Сумма, соответствующая объему потребленных ресурсов без учета скидки.
{{ ui-key.yacloud_billing.billing.account.detail.column_credit }} | Размер скидки в валюте договора (без учета НДС или иных налогов и сборов). Скидка за резервируемое потребление применяется и отображается сразу в момент потребления ресурсов.
{{ ui-key.yacloud_billing.billing.account.detail.column_expense }} | Итоговая сумма с учетом скидки, соответствующая объему потребленных ресурсов.


## Отображение резервируемого потребления {#cvos}

При использовании [резервируемого потребления](../concepts/cvos.md) (CVoS):

* Скидка за CVoS применяется и отображается сразу в момент потребления ресурсов.
* Стоимость CVoS распределяется на конкретные ресурсы. В детализации отображается базовая стоимость ресурсов и размер примененной скидки.
* Неутилизированный остаток резерва CVoS отображается отдельно в детализации.
* Окончательный расчет остатка CVoS производится в конце месяца, что гарантирует корректность финальных цифр в отчетности.
