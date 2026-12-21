---
title: Правила тарификации для {{ mtr-full-name }}
description: В статье содержатся правила тарификации сервиса {{ mtr-name }}.
editable: false
alternate:
  - href: ru/managed-trino/pricing.md
    type: text/markdown
    title: Markdown version
---

# Правила тарификации для {{ mtr-name }}

::: page-constructor
blocks:
  - type: card-layout-block
    animated: false
    colSizes:
      all: 12
      md: 6
    indent:
      top: '0'
      bottom: '0'
    children:
      - type: basic-card
        title: Калькулятор цен
        text: Рассчитайте стоимость использования сервиса, исходя из ваших потребностей
        gravityIcon: Calculator
        iconPosition: left
        urlTitle: Калькулятор цен
        url: https://yandex.cloud/ru/prices?state=347660c17006#calculator
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
      - type: basic-card
        title: Прайс-лист
        text: Актуальные тарифы на все наши услуги
        gravityIcon: CircleRuble
        iconPosition: left
        urlTitle: Прайс-лист
        url: https://yandex.cloud/ru/price-list?services=dn2nclqznmamrcxbqk7b
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::




В этом разделе описаны [правила](#rules), по которым тарифицируется использование сервиса {{ mtr-name }}, и представлены [актуальные цены](#prices) на предоставляемые им ресурсы. За потребление других ресурсов {{ yandex-cloud }}, которые вы используете в процессе работы с сервисом, взимается плата в соответствии с их тарифами.


{% include [vat](../_includes/vat.md) %}

{% include [payg-model](../_includes/payg-model.md) %}

## Статус кластера {#running-stopped}

Для работающего кластера (`Running`) тарифицируются вычислительные ресурсы координатора и воркеров (vCPU и RAM). После остановки кластера (`Stopped`) плата за эти ресурсы не начисляется.

Если вы выбрали для [Exchange Manager](concepts/retry-policy.md#exchange-manager-storage) собственный бакет {{ objstorage-name }}, плата за хранение данных в нем начисляется и после остановки кластера.

## Из чего складывается стоимость использования {{ mtr-name }} {#rules}

При работе с {{ mtr-name }} вы оплачиваете:

* вычислительные ресурсы компонентов кластера;
* объем исходящего трафика из {{ yandex-cloud }} в интернет.

Плата за вычислительные ресурсы начисляется за каждую минуту работы кластера. Минимальная единица тарификации — минута (например, стоимость 1,5 минуты работы кластера равна стоимости 2 минут).

По умолчанию [Exchange Manager](concepts/retry-policy.md#exchange-manager-storage) сохраняет промежуточные результаты запросов в служебном бакете без дополнительной платы. Если вы выбрали собственный бакет, хранение данных и операции с ними оплачиваются [по тарифам {{ objstorage-name }}](../storage/pricing.md).

{% include [pricing-gb-size](../_includes/pricing-gb-size.md) %}

### Пример расчета стоимости кластера {#example}

Стоимость использования кластера со следующими параметрами в течение 30 дней:

* **Координатор**: 1 экземпляр конфигурации `standard`: 4 × 100% vCPU, 16 ГБ RAM.
* **Воркеры**: 1 экземпляр конфигурации `standard`, фиксированное количество: 4 × 100% vCPU, 16 ГБ RAM.


{% list tabs group=pricing %}

- Расчет в рублях {#prices-rub}

  {% include [rub-trino](../_pricing_examples/managed-trino/rub.md) %}

- Расчет в тенге {#prices-kzt}

  {% include [kzt-trino](../_pricing_examples/managed-trino/kzt.md) %}

{% endlist %}



## Цены для региона Россия {#prices}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

<MDX>
  <Calculator
    services={['managed-trino']} collapsible
  />
</MDX>


<MDX>
  <PriceList
    serviceIds={['{{ pcs|trino }}']}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



{% include [egress-traffic-pricing](../_includes/egress-traffic-pricing.md) %}


