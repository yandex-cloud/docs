---
title: Как создать подключение к {{ CH }} в {{ datalens-full-name }}
description: Следуя данной инструкции, вы сможете создать подключение к {{ CH }} в {{ datalens-full-name }}.
alternate:
  - href: ru/datalens/operations/connection/create-clickhouse.md
    type: text/markdown
    title: Markdown version
---

# Создание подключения к {{ CH }} в {{ datalens-full-name }}

{% note info %}

Все запросы к данным выполняются с включенным флагом [join_use_nulls]({{ ch.docs }}{{ lang }}/operations/settings/settings#join_use_nulls). Ознакомьтесь с разделом [Особенности работы с подключением к {{ CH }}](#ch-connection-specify), если вы используете представления (VIEW) или подзапросы с секцией JOIN в {{ datalens-short-name }}.

{% endnote %}


{% include [connection-note](../../../_includes/datalens/datalens-connection-note-ip.md) %}

Чтобы создать подключение к {{ CH }}:

1. Перейдите на [страницу создания нового подключения]({{ link-datalens-main }}/connections/new).
1. В разделе **Базы данных** выберите подключение **{{ CH }}**.


1. Выберите тип подключения:

   {% list tabs group=connection %}

   - Выбрать в организации {#organization}

     
     <iframe width="560" height="315" src="https://runtime.strm.yandex.ru/player/video/vplviutdxsp4r27gayxc?autoplay=0&mute=0" allow="autoplay; fullscreen; accelerometer; gyroscope; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


     {% include [datalens-db-select](../../../_includes/datalens/datalens-db-select.md) %}

     * **Облако и каталог**. Выберите каталог, в котором находится кластер.
     * **Кластер**. Укажите кластер из списка доступных кластеров {{ CH }}. В настройках кластера должна быть активирована опция **Доступ из {{ datalens-short-name }}**. Если у вас нет доступного кластера, нажмите кнопку **Создать новый**.

       {% include [datalens-cluster-list](../../../_includes/datalens/datalens-cluster-list.md) %}

     * **Тип хоста**. Выберите тип хоста:

       * **Обычный** (по умолчанию) — позволяет выбрать обычные хосты для подключения.
       * **Особые FQDN** — позволяет выбрать [особый FQDN]({{ link-docs }}/managed-clickhouse/operations/connect/fqdn#auto) для подключения к доступному хосту кластера {{ CH }}.

     * **Имя хоста**. Выберите имя хоста из списка доступных в кластере {{ CH }}. Вы можете выбрать несколько хостов. Если к первому хосту подключиться не получится, {{ datalens-short-name }} выберет следующий из списка.
     * **Порт HTTP-интерфейса**. Укажите порт подключения к {{ CH }}. Порт по умолчанию — 8443.
     * **Имя пользователя**. Укажите имя пользователя для подключения к {{ CH }}.

       {% include [datalens-db-note](../../../_includes/datalens/datalens-db-note.md) %}

     * **Пароль**. Укажите пароль для пользователя.
     * **Время жизни кеша в секундах**. Укажите время жизни кеша или оставьте значение по умолчанию. Рекомендованное значение — 300 секунд (5 минут).

     {% include [datalens-db-sql-level](../../../_includes/datalens/datalens-db-connection-sql-level.md) %}

     ![image](../../../_assets/datalens/operations/connection/connection-clickhouse-org.png)

     Чтобы проверить корректность введенных параметров, нажмите кнопку **Проверить подключение**.

   - Указать вручную {#manual}

     {% include [datalens-db-specify-mannualy](../../../_includes/datalens/datalens-db-specify-mannualy.md) %}

     {% include [datalens-db-connection-parameters](../../../_includes/datalens/datalens-db-connection-parameters.md) %}
     
     ![image](../../../_assets/datalens/operations/connection/connection-clickhouse.png)

     Чтобы проверить корректность введенных параметров, нажмите кнопку **Проверить подключение**.

   - {{ connection-manager-name }} {#conn-man}

     {% include [datalens-conn-man-role](../../../_includes/datalens/datalens-conn-man-role.md) %}

     Выберите [подключение]({{ link-docs }}/metadata-hub/concepts/connection-manager) к кластеру с управляемой БД {{ CH }}, созданное в сервисе {{ connection-manager-full-name }}:

     * **Облако и каталог**. Выберите каталог, в котором создано подключение к кластеру.
     * **Идентификатор подключения**. Выберите одно из доступных подключений в {{ connection-manager-name }} или [создайте новое]({{ link-docs }}/metadata-hub/operations/create-connection).
     * **Хост**. Выберите хост из списка доступных в кластере {{ CH }}.
     * **Порт**. Заполняется автоматически в зависимости от выбранного хоста.
     * **Имя пользователя**. Заполняется автоматически из данных выбранного подключения.

       {% include [datalens-db-note](../../../_includes/datalens/datalens-db-note.md) %}

     * **Время жизни кеша в секундах**. Укажите время жизни кеша или оставьте значение по умолчанию. Рекомендованное значение — 300 секунд (5 минут).

     {% include [datalens-db-sql-level](../../../_includes/datalens/datalens-db-connection-sql-level-3.md) %}
     
     ![image](../../../_assets/datalens/operations/connection/connection-clickhouse-manager.png)

   {% endlist %}


1. Нажмите кнопку **Создать подключение**.
1. Выберите [воркбук](../../workbooks-collections/index.md), в котором сохранится подключение, или создайте новый. Если вы пользуетесь старой навигацией по папкам, выберите папку для сохранения подключения. Нажмите кнопку **Создать**.
1. Укажите название подключения и нажмите кнопку **Создать**.




## Лимиты запросов к источнику {#request-limit-settings}

{% include [datalens-db-connection-request-limit](../../../_includes/datalens/operations/datalens-db-connection-request-limit.md) %}


## Дополнительные настройки {#clickhouse-additional-settings}

Вы можете указать дополнительные параметры подключения в разделе **Продвинутые настройки подключения**:

* **TLS** — когда опция включена, при взаимодействии с БД используется протокол `HTTPS`, когда выключена — `HTTP`.

* **CA Certificate** — чтобы загрузить сертификат, нажмите кнопку **Прикрепить файл** и укажите файл сертификата. Когда сертификат загружен, поле отображает название файла.

* {% include [datalens-db-connection-export-settings-item](../../../_includes/datalens/operations/datalens-db-connection-export-settings-item.md) %}

* **Readonly** — выберите разрешение для запросов на чтение данных, запись данных и изменение параметров. Значение этой настройки не должно превышать значение соответствующей настройки для пользователя в {{ CH }}:

  * `0` — разрешены все запросы.
  * `1` — разрешены только запросы на чтение данных.
  * `2` — разрешены запросы на чтение данных и изменение настроек.


## Особенности работы с подключением к {{ CH }} {#ch-connection-specify}

Вы можете создавать датасеты поверх представлений (`VIEW`) в {{ CH }}, содержащих секцию `JOIN`. Для этого представление должно быть создано с включенной опцией `join_use_nulls`. Рекомендуется выставлять настройку `join_use_nulls = 1` в секции `SETTINGS`:

```sql
CREATE VIEW ... (
    ...
) AS
    SELECT
        ...
    FROM
        ...
    SETTINGS join_use_nulls = 1
```

Также следует включать эту опцию для подзапросов raw-sql, которые используются как источник данных в датасете.

Чтобы избежать ошибок при работе с представлениями в {{ datalens-short-name }}, содержащими секцию JOIN, создайте заново все представления с настройкой `join_use_nulls = 1`. Пустые ячейки при этом заполнятся значениями `NULL`, а тип соответствующих полей преобразуется в [Nullable]({{ ch.docs }}{{ lang }}/sql-reference/data-types/nullable#data_type-nullable).


## Примеры использования {#examples}

* [{#T}](../../tutorials/bigquery-to-clickhouse.md)
* [{#T}](../../tutorials/data-from-ch-visualization.md)
* [{#T}](../../tutorials/data-from-ch-geocoder.md)
* [{#T}](../../tutorials/data-from-ch-to-sql-chart.md)


{% include [clickhouse-disclaimer](../../../_includes/clickhouse-disclaimer.md) %}