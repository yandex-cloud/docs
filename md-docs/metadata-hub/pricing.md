[Документация Yandex Cloud](../index.md) > [Yandex MetaData Hub](index.md) > Правила тарификации

# Правила тарификации для Yandex MetaData Hub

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
        url: https://yandex.cloud/ru/prices?state=e093287099a9#calculator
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
        url: https://yandex.cloud/ru/price-list?services=dn2rnt6lkfbauucwnfby
        size: s
        border: shadow
        centered: true
        indent:
          top: '0'
          bottom: '0'
:::


Использование Connection Manager и Data Catalog не тарифицируется. За потребление других ресурсов Yandex Cloud, которые вы используете в процессе работы с этими сервисами (например, сервисов управляемых баз данных или [Yandex Lockbox](../lockbox/pricing.md)), взимается плата в соответствии с их [тарифами](https://yandex.cloud/ru/prices#calculator).


Все цены в рублях и тенге указаны с НДС, все цены в долларах — без НДС.

При расчете стоимости использования сервиса применяется модель [Pay as you go](../billing/concepts/payg.md) (PAYG) — оплата за фактическое потребление ресурсов.

## Тарификация кластеров Apache Hive™ Metastore {#metastore}

{% note info %}

Приведенные правила тарификации действуют с 22 сентября 2025 года.

{% endnote %}

При работе с Apache Hive™ Metastore вы оплачиваете вычислительные ресурсы кластера. Стоимость начисляется за каждую минуту работы кластера. Минимальная единица тарификации — минута (например, стоимость 1,5 минуты работы кластера равна стоимости 2 минут).

Остановленный кластер (статус `Stopped`) не тарифицируется.


При работе кластера Apache Hive™ Metastore в режиме [высокой доступности](concepts/metastore.md#high-availability) стоимость кластера равна стоимости одной реплики, умноженной на количество зон доступности, в которых развернут кластер. Например, для кластера в трех зонах стоимость будет в три раза больше стоимости одной реплики.


Во всех расчетах 1 ГБ = 2<sup>30</sup> байт, 1 МБ = 2<sup>20</sup> байт.


### Цены для региона Россия {#metastore-prices}



{% note info %}

Цены на ресурсы Yandex Cloud в разных регионах различаются. Подробнее о доступных регионах в разделе [Регионы](../overview/concepts/region.md).

Валюта, которой можно оплачивать ресурсы, зависит от юридического лица, с которым пользователь заключил договор. Подробнее о регистрации аккаунта в разделе [Регистрация аккаунта в Yandex Cloud](../billing/quickstart/index.md).

{% endnote %}

Цены за месяц использования формируются из расчета 720 часов в месяц.




| Услуга                                                                          | Цена     | Ед. тарификации | Действует с | Действует до |
| ------------------------------------------------------------------------------- | -------- | --------------- | ----------- | ------------ |
| MetaData Hub. Вычислительные ресурсы кластера Apache Hive™ Metastore, 100% vCPU | 2,3 ₽    | vCPU × час      | 1 мая 2026  | —            |
| MetaData Hub. Вычислительные ресурсы кластера Apache Hive™ Metastore, RAM       | 0,6148 ₽ | ГБ × час        | 1 мая 2026  | —            |




_Apache® и [Apache Hive™](https://hive.apache.org/) являются зарегистрированными товарными знаками или товарными знаками Apache Software Foundation в США и/или других странах._