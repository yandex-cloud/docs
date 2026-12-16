---
title: Правила тарификации для {{ baremetal-full-name }}
description: В статье содержатся правила тарификации сервиса {{ baremetal-name }}.
editable: false
alternate:
  - href: ru/baremetal/pricing.md
    type: text/markdown
    title: Markdown version
---

# Правила тарификации для {{ baremetal-full-name }}

::: page-constructor
blocks:
  - type: card-layout-block
    animated: false
    colSizes:
      all: 12
      sm: 4
    indent:
      top: '0'
      bottom: '0'
    children:
      - type: basic-card
        title: Калькулятор цен
        text: Рассчитайте стоимость использования сервиса, исходя из ваших потребностей
        gravityIcon:
          name: Calculator
          color: text-color
        urlTitle: Калькулятор цен
        url: https://yandex.cloud/ru/prices?state=19a1a419e01b#calculator
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
      - type: basic-card
        title: Прайс-лист
        text: Актуальные тарифы на все наши услуги
        gravityIcon:
          name: CircleRuble
          color: text-color
        urlTitle: Прайс-лист
        url: https://yandex.cloud/ru/price-list?services=dn2jfbheag6vvls7oplt
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
      - type: basic-card
        title: Акции и free tier
        text: Гранты, специальные условия и программы поддержки
        gravityIcon:
          name: Flame
          color: text-color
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

В сервисе {{ baremetal-name }} оплачивается срок аренды сервера [определенной конфигурации](concepts/server-configurations.md). Арендованный сервер тарифицируется в течение всего периода аренды, независимо от того, включен он или выключен.

{% note warning %}

Прервать аренду сервера в течение выбранного периода аренды нельзя. Сервер тарифицируется за весь оплаченный период независимо от способа оплаты и порядка списания средств. Вы можете [отказаться](../baremetal/operations/servers/server-lease-cancel.md) от автоматического продления аренды — в этом случае сервер проработает до конца оплаченного периода, а затем будет удален.

{% endnote %}

Доступное количество серверов определенной конфигурации указано в [калькуляторе](https://yandex.cloud/ru/prices) на сайте {{ yandex-cloud }} и в [консоли управления]({{ link-console-main }}) при выборе сервера.

## Цены для региона Россия {#prices}

Все цены указаны за 1 месяц.

{% include [product-groups](../_includes/baremetal/product-groups.md) %}

### Стоимость готовых конфигураций серверов {#standard}

{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

Стоимость может зависеть от [периода аренды](../baremetal/concepts/servers.md#server-lease).

Порядок списания средств зависит от способа оплаты:

* Если к платежному аккаунту привязана банковская карта, списания происходят **ежедневно** независимо от периода аренды. Общая сумма за месяц равна стоимости выбранного периода аренды.
* Для юридических лиц, работающих с оплатой по счету, счет формируется **раз в месяц** независимо от периода аренды.

<MDX>
  <Calculator
    services={['baremetal']} collapsible
  />
</MDX>


<MDX>
  <PriceList
    serviceIds={['{{ pcs|baremetal }}', '{{ pcs|baremetal_lite }}']}
    excludeSkuIds={[
      '{{ pc|baremetal.server.bms-publicannounce-pi-prefix-any.1-month }}',
      '{{ pc|baremetal.data.data-100tb.1sec }}',
      '{{ pc|baremetal.public-network.ip-address }}',
      '{{ pc|baremetal.server.ha-i502-n-25g-gxl4-p1.1-day }}',
      '{{ pc|baremetal.server.ha-i502-n-25g-gxl4-p1.1-month }}',
      '{{ pc|baremetal.server.ha-i502-n-25g-gxl4-p1.3-month }}',
      '{{ pc|baremetal.server.ha-i502-n-25g-gxl4-p1.6-month }}',
      '{{ pc|baremetal.server.ha-i502-n-25g-gxl4-p1.12-month }}',
      '{{ pc|baremetal.public-network.subnet-31 }}',
      '{{ pc|baremetal.public-network.subnet-29 }}',
      '{{ pc|baremetal.public-network.subnet-28 }}',
      '{{ pc|baremetal.public-network.subnet-27 }}',
      '{{ pc|baremetal.public-network.subnet-26 }}',
      '{{ pc|baremetal.public-network.subnet-25 }}',
      '{{ pc|baremetal.public-network.subnet-24 }}'
    ]}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



### Стоимость своих конфигураций серверов {#custom}

Итоговая стоимость своей конфигурации зависит от выбранных компонентов сервера.

{% cut "Цены на компоненты" %}


<MDX>
  <PriceList
    serviceIds={['{{ pcs|baremetal_custom }}']}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



{% endcut %}

### Выделенные публичные подсети {#public-subnets}


<MDX>
  <PriceList
    serviceIds={['{{ pcs|baremetal }}']}
    skuIds={[
      '{{ pc|baremetal.public-network.subnet-31 }}',
      '{{ pc|baremetal.public-network.subnet-29 }}',
      '{{ pc|baremetal.public-network.subnet-28 }}',
      '{{ pc|baremetal.public-network.subnet-27 }}',
      '{{ pc|baremetal.public-network.subnet-26 }}',
      '{{ pc|baremetal.public-network.subnet-25 }}',
      '{{ pc|baremetal.public-network.subnet-24 }}'
    ]}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



### Подключение пакета трафика для публичной сети {#bandwidth-package}

_Объем данных_ — это единица тарификации услуги, которая равна объему трафика, передаваемого в течение суток. Цены за сутки использования формируются из расчета 24 часов.

{% include [public-net-bandwidth-restrictions](../_includes/baremetal/public-net-bandwidth-restrictions.md) %}


<MDX>
  <PriceList
    serviceIds={['{{ pcs|baremetal }}']}
    skuIds={[
      '{{ pc|baremetal.data.data-100tb.1sec }}'
    ]}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



### Анонсирование префикса PI (BYOIP) {#byoip}


<MDX>
  <PriceList
    serviceIds={['{{ pcs|baremetal }}']}
    skuIds={[
      '{{ pc|baremetal.server.bms-publicannounce-pi-prefix-any.1-month }}'
    ]}
    installationCode="ru"
    currency="RUB"
  />
</MDX>



### Особенности тарификации сетевого трафика в {{ baremetal-full-name }} при взаимодействии с другими сервисами {{ yandex-cloud }} {#traffic-pricing-pecs}

#### {{ vpc-full-name }} {#vpc-traffic}

{% include [bms-vpc-traffic](../_includes/baremetal/bms-vpc-traffic.md) %}

#### {{ objstorage-full-name }} {#storage-traffic}

{% include [bms-s3-free-traffic](../_includes/baremetal/bms-s3-free-traffic.md) %}

#### {{ backup-full-name }} {#backup-traffic}

{% include [bms-backup-free-traffic](../_includes/baremetal/bms-backup-free-traffic.md) %}
