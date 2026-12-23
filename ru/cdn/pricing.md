---
title: Правила тарификации для {{ cdn-full-name }}
description: В статье содержатся правила тарификации сервиса {{ cdn-full-name }}.
editable: false
alternate:
  - href: ru/cdn/pricing.md
    type: text/markdown
    title: Markdown version
---

# Правила тарификации для {{ cdn-full-name }}

::: page-constructor
blocks:
  - type: card-layout-block
    animated: false
    colSizes:
      all: 12
      md: 4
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
        url: https://yandex.cloud/ru/prices?state=e95a12e787e7#calculator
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
        url: https://yandex.cloud/ru/price-list?services=dn2rse5n40m8h0bu8jqa
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
      - type: basic-card
        title: Акции и free tier
        text: Гранты, специальные условия и программы поддержки
        gravityIcon: Flame
        iconPosition: left
        urlTitle: Акции и free tier
        url: https://yandex.cloud/ru/all-offers
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::




{% include [vat](../_includes/vat.md) %}

При расчете стоимости использования {{ cdn-name }} учитываются:

* Ежемесячная предоплата за пакет потребления для каждого [CDN-ресурса](./concepts/resource.md):
    * исходящий трафик объемом 150 ГБ;
    * 100 000 000 запросов к CDN-ресурсу.

* Объем исходящего трафика сверх включенных в предоплаченный пакет 150 ГБ в месяц для каждого CDN-ресурса. Оплачивается каждый 1 ГБ сверх включенного в пакет объема.

    При удалении ресурса остаток предоплаченного трафика обнуляется. Перенести его на другой CDN-ресурс нельзя.

    Учитывается исходящий трафик с CDN-серверов, в том числе запрошенный с пользовательских ресурсов сервисов {{ yandex-cloud }}, например с [виртуальных машин](../compute/concepts/vm.md) {{ compute-full-name }}. Входящий трафик, поступающий на CDN-серверы от сервисов и ресурсов {{ yandex-cloud }} и из интернета, не тарифицируется.

* Количество запросов к CDN-ресурсам сверх включенных в предоплаченный пакет 100 000 000 запросов в месяц для каждого CDN-ресурса. Оплачиваются каждые 100 000 запросов сверх включенного в пакет количества.

    При удалении ресурса остаток предоплаченных запросов обнуляется. Перенести его на другой CDN-ресурс нельзя.

* Платные функции, включенные для ресурсов: [экранирование источников](concepts/origins-shielding.md), [оптимизация изображений](#image-optimization), [выгрузка логов](./concepts/logs.md) и [выделенная IP-адресация](./concepts/dedicated-ip-addressing.md).

## Трафик между источником и CDN-серверами {#origin-cdn-traffic}

{% include [origin-cdn-traffic](../_includes/cdn/origin-cdn-traffic.md) %}



## Оптимизация изображений {#image-optimization}

С 00:00 1 января 2027 года по московскому времени за [обработку изображений](./concepts/image-optimization.md) начинает взиматься плата. Стоимость обработки рассчитывается отдельно для каждого CDN-ресурса и зависит от суммарного количества запросов за месяц по всем форматам изображений.

В расчет входят только запросы, которые поступили в сервис обработки изображений (`MISS`). Если обработать изображение не удалось и CDN [вернул оригинал](./concepts/image-optimization.md#how-it-works) (fallback), такой запрос тоже оплачивается.

Если CDN возвращает ранее обработанное изображение из [кеша](./concepts/caching.md) (`HIT`), повторная плата за обработку не взимается.

Запросы к ресайзеру и конвертеру оплачиваются отдельно от запросов к CDN-ресурсу. За пакет потребления, трафик и запросы сверх пакета, а также за [экранирование источников](./concepts/origins-shielding.md) плата взимается и в период бесплатной обработки изображений.

Тарифы применяются последовательно. После первого миллиона запросов цена за следующие 9 млн снижается. Для запросов сверх 10 млн действует самая низкая цена. Стоимость ранее учтенных запросов не пересчитывается.

#### Пример расчета стоимости обработки изображений {#image-optimization-example}

Предположим, что за месяц сервис обработки изображений получил 12 млн запросов (`MISS`) от одного CDN-ресурса в регионе Россия. Рассчитаем стоимость обработки:

{% list tabs group=pricing %}

- Расчет в рублях {#prices-rub}

  {% include [rub-image-optimization](../_pricing_examples/cdn/rub-image-optimization.md) %}

- Расчет в тенге {#prices-kzt}

  {% include [kzt-image-optimization](../_pricing_examples/cdn/kzt-image-optimization.md) %}

- Расчет в долларах {#prices-usd}

  {% include [usd-image-optimization](../_pricing_examples/cdn/usd-image-optimization.md) %}

{% endlist %}

## Цены для региона Россия {#prices}



{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

В день включения [экранирования источников](concepts/origins-shielding.md), [выделенной IP-адресации](concepts/dedicated-ip-addressing.md), [выгрузки логов](concepts/logs.md) списывается плата за полный месяц. Также в день создания CDN-ресурса списывается плата за включенный пакет исходящего трафика. Далее плата взимается первого числа каждого следующего месяца.

При [подключении выделенной IP-адресации](operations/resources/dedicated-ip-addressing.md) вы можете выбрать схему оплаты:

* За каждый [CDN-ресурс](concepts/resource.md) отдельно. Выгодно, если CDN-ресурсов немного или выделенная IP-адресация нужна только для некоторых из них.
* За все CDN-ресурсы [платежного аккаунта](../billing/concepts/billing-account.md). Выгодно, если выделенная IP-адресация нужна для множества CDN-ресурсов.

{% include [pricing-for-dedicated-ip.md](../_includes/cdn/pricing-for-dedicated-ip.md) %}

<MDX>
  <Calculator
    services={['cdn']} collapsible
  />
</MDX>


<MDX>
  <PriceList
    serviceIds={['{{ pcs|cdn }}']}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



