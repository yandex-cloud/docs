---
title: Правила тарификации для {{ mkf-full-name }}
description: В статье содержатся правила тарификации сервиса {{ mkf-name }}.
editable: false
alternate:
  - href: ru/managed-kafka/pricing.md
    type: text/markdown
    title: Markdown version
---

# Правила тарификации для {{ mkf-name }}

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
        url: https://yandex.cloud/ru/prices?state=9fc366513554#calculator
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
        url: https://yandex.cloud/ru/price-list?services=dn2mse6mu1meu7orkmre
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::


В этом разделе описаны [правила](#rules), по которым тарифицируется использование сервиса {{ mkf-name }}, и представлены [актуальные цены](#prices) на предоставляемые им ресурсы.


{% include [vat](../_includes/vat.md) %}

## Статус кластера {#running-stopped}

В зависимости от статуса кластера тарифы применяются различным образом:

* Для запущенного кластера (`Running`) тарифицируются как вычислительные ресурсы, так и объем хранилища.
* Для остановленного кластера (`Stopped`) тарифицируется только объем хранилища.

{% include [pricing-status-warning.md](../_includes/mdb/pricing-status-warning.md) %}

## Из чего складывается стоимость использования {{ mkf-short-name }} {#rules}

Расчет стоимости использования {{ mkf-name }} учитывает:

* тип диска и размер хранилища;

* вычислительные ресурсы, выделенные хостам кластера (в том числе хостам {{ ZK }}), и тип хостов;


* вычислительные ресурсы выделенного хоста для коннекторов Iceberg Sink;


* объем исходящего трафика из {{ yandex-cloud }} в интернет.

{% include [pricing-gb-size](../_includes/pricing-gb-size.md) %}

### Использование хостов кластера {#rules-hosts-uptime}

Стоимость начисляется за каждый час работы хоста в соответствии с выделенными для него вычислительными ресурсами. Поддерживаемые конфигурации ресурсов приведены в разделе [Классы хостов](concepts/instance-types.md), цены за использование vCPU и RAM — в разделе [Цены](#prices).

Вы можете выбрать класс хостов для хостов-брокеров {{ KF }}, хостов {{ ZK }} и {{ kraft-short-name }} в соответствии с ожидаемой нагрузкой реплицирования. Наличие хостов {{ ZK }} или {{ kraft-short-name }} зависит от конфигурации кластера:

* Хосты {{ ZK }} добавляются в кластер, если он содержит больше одного хоста {{ KF }} и в качестве сервиса координации выбран {{ ZK }}.
* Хосты {{ ZK }} не добавляются в кластер, если он содержит один хост-брокер.
* Хосты {{ kraft-short-name }} добавляются в кластер, если в кластере используется версия {{ KF }} 3.6 и выше, он содержит больше одного хоста {{ KF }} и в качестве сервиса координации выбран {{ kraft-short-name }} (на отдельных хостах).
* Хосты {{ kraft-short-name }} не добавляются в кластер, если в кластере используется версия {{ KF }} 3.6 и выше, и в качестве сервиса координации выбран {{ kraft-short-name }} (комбинированный режим). 

Минимальная единица тарификации — минута (например, стоимость 1,5 минут работы хоста равна стоимости 2 минут). Время, когда хост-брокер, {{ ZK }} или {{ kraft-short-name }} не может выполнять свои основные функции, не тарифицируется.


### Использование выделенного хоста для коннекторов Iceberg Sink {#rules-connector-hosts}

Для коннекторов [Iceberg Sink](concepts/connectors.md#iceberg-sink) в кластере доступен один выделенный хост фиксированной конфигурации — 2 vCPU и 8 ГБ RAM.

Ресурсы выделенного хоста оплачиваются отдельно. Плата за хост зависит от времени его использования и не зависит от количества размещенных на нем коннекторов.


### Использование дискового пространства {#rules-storage}

Оплачивается объем хранилища, выделенный для кластеров.

* Хранилище на локальных SSD-дисках (`local-ssd`) можно заказывать только для кластеров с тремя хостами-брокерами и более:
    * для платформы Intel Cascade Lake — с шагом 100 ГБ;
    * для платформ Intel Ice Lake и AMD Zen 4 — с шагом {{ local-ssd-v3-step }}.
* Хранилище на нереплицируемых SSD-дисках (`network-ssd-nonreplicated`) можно заказывать только для кластеров с тремя хостами-брокерами и более, с шагом 93 ГБ.

Минимальная единица тарификации — 1 ГБ в минуту (например, стоимость хранения 1 ГБ в течение 1,5 минут равна стоимости хранения в течение 2 минут).

### Пример расчета стоимости кластера {#example}

В приведенном примере цена за месяц использования указывается для справки из расчета 720 часов в месяц.

Стоимость использования кластера со следующими параметрами в течение 30 дней:

* **Хосты-брокеры {{ KF }}**: 3 хоста класса `s3-c2-m8`: Intel Ice Lake, 2 × 100% vCPU, 8 ГБ RAM.
* **Хранилище для хостов-брокеров {{ KF }}**: по 100 ГБ на сетевых HDD-дисках на каждый хост-брокер.
* **Хосты {{ ZK }}** (создаются автоматически): 3 хоста класса `b3-c1-m4`: Intel Ice Lake, 2 × 50% vCPU, 4 ГБ RAM. 
* **Хранилище для хостов {{ ZK }}**: по 10 ГБ на сетевых SSD-дисках на каждый хост.


{% list tabs group=pricing %}

- Расчет в рублях {#prices-rub}

  {% include [rub-hour](../_pricing_examples/managed-kafka/rub-hour.md) %}

- Расчет в тенге {#prices-kzt}

  {% include [kzt-hour](../_pricing_examples/managed-kafka/kzt-hour.md) %}

{% endlist %}





## Скидка за резервируемый объем ресурсов (CVoS) {#cvos}

{% include [cvos](../_includes/mdb/cvos.md) %}

Сервис {{ mkf-name }} предоставляет CVoS двух видов: на vCPU и RAM для хостов, которые вы планируете использовать в кластерах. В консоли управления вы можете увидеть потенциальную экономию для текущего потребления ресурсов при переводе их на схему CVoS, а также предварительно рассчитать месячные платежи для нужного количества ядер процессора и оперативной памяти.

{% note info %}

По схеме CVoS можно заказать только ресурсы определенного вида: для недоступных видов ресурсов в колонках CVoS в разделе [Цены для региона Россия](#prices) стоят прочерки. Объем хранилища и интернет-трафика заказать таким образом пока невозможно.

{% endnote %}



## Цены для региона Россия {#prices}



{% include [pricing-diff-regions](../_includes/pricing-diff-regions.md) %}

{% include [pricing-month-term](../_includes/mdb/pricing-month-term.md) %}


{% include [Доступ к Compute Optimized по запросу](../_includes/mdb/note-compute-optimized-request.md) %}


Заказать ресурсы хостов {{ ZK }} с помощью механизма CVoS невозможно.

{% include [local-ssd for Intel Ice Lake only by request](../_includes/ice-lake-local-ssd-note.md) %}

<MDX>
  <Calculator
    services={['managed-kafka']} collapsible
  />
</MDX>


<MDX>
  <PriceList
    serviceIds={['{{ pcs|mdb.kafka }}']}
    excludeSkuIds={['{{ pc|mdb.software_accelerated_network.zk.kafka.highfreq-v4a.cores }}', '{{ pc|mdb.software_accelerated_network.kafka.highfreq-v4a.cores }}', '{{ pc|mdb.software_accelerated_network.kafka.highfreq-v3.cores }}', '{{ pc|mdb.software_accelerated_network.zk.kafka.highfreq-v3.cores }}', '{{ pc|mdb.cluster.kafka.backup }}' ]}
    installationCode="ru"
    currency="RUB"
  />
</MDX>





{% include [egress-traffic-pricing](../_includes/egress-traffic-pricing.md) %}
