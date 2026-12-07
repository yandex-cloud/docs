---
title: История изменений в {{ data-transfer-full-name }}
description: В разделе представлена история изменений сервиса {{ data-transfer-name }}.
alternate:
  - href: ru/data-transfer/release-notes/index.md
    type: text/markdown
    title: Markdown version
---


<!-- Changelog begin -->

{% changelog %}
```
date: 2026-08
index: 5
```

### Новые возможности эндпоинтов

* Наведите порядок в приёмнике {{ objstorage-name }} — подключайте политику очистки данных, чтобы автоматически удалять устаревшие, ненужные или избыточные данные из таблиц.
* Подключайте эндпоинты {{ ydb-name }} и {{ yds-name }} вручную.
* Сделайте {{ IBRG }} приёмником для CDC и отслеживайте, фиксируйте и передавайте изменения данных.

{% endchangelog %}

{% changelog %}
```
date: 2026-07
index: 4
```

### Больше возможностей поставки данных из очередей

Настраивайте репликацию из [{{ KF }}](../operations/endpoint/source/kafka.md) и [{{ DS }}](../operations/endpoint/source/data-streams.md) в [{{ IBRG }}](../operations/endpoint/target/iceberg.md) с помощью консоли управления или API.

{% endchangelog %}

{% changelog %}
```
date: 2026-06
index: 3
```

### Новые возможности поставки данных в хранилища

* Встречайте обновлённый приёмник данных {{ objstorage-name }}. Поставки данных в него стали доступны для всех пользователей. Вы можете записывать данные в бакет в формате JSON, CSV и Parquet.

* Новые возможности репликации данных из очередей {{ KF }} и {{ DS }} в приёмник данных {{ IBRG }}. Больше информации о поддерживаемых парах источников и приёмников данных в [матрице трансферов](../transfer-matrix.md).

{% endchangelog %}

{% changelog %}
```
date: 2025-12
index: 2
```

### Удобный фильтр трансферов

![image](../../_assets/data-transfer/changelogs/transfer-filter.png)

Длинный список трансферов? Отфильтруйте только нужные по доступным параметрам:
* имя эндпоинта или трансфера;
* тип базы данных источника и приёмника;
* тип трансфера;
* стадия, на которой находится трансфер.

{% endchangelog %}

{% changelog %}
```
date: 2025-11
index: 1
```

### Трансфер данных из {{ ydb-name }} в {{ PG }}

Воспользуйтесь новой комбинацией эндпоинтов для передачи данных из {{ ydb-name }} в {{ PG }}. Больше информации о поддерживаемых парах источников и приёмников данных в [матрице трансферов](../transfer-matrix.md).

{% endchangelog %}

<!-- Changelog end -->


# История изменений {{ data-transfer-name }}

## 2026 год {#2026}

### Ноябрь {#nov2026}


* Чтение данных из [{{ yds-name }}](../operations/endpoint/source/data-streams.md) и {{ metrika }} переведено на Topic API.


* Для источника [MySQL](../operations/endpoint/source/mysql.md) добавлены метрики чтения. Теперь при копировании можно просматривать графики чтения данных.



### Сентябрь {#sept2026}


* Поддержана репликация из [{{ PG }}](../operations/endpoint/source/postgresql.md) в [{{ IBRG }}](../operations/endpoint/target/iceberg.md).
* Парсер Confluent Schema Registry для источников [{{ KF }}](../operations/endpoint/source/kafka.md) и [{{ DS }}](../operations/endpoint/source/data-streams.md) теперь доступен через API (gRPC) и Terraform.


* Для приемника [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md) поддержаны:
  
  * временная раскладка своих данных или по полям {{ KF }} и {{ DS }};
  * ограничение количества записей в одном файле;
  * включение регулярной ротации при низком потоке и без необходимости гарантии `exactly once`.

### Август {#august2026}

* Поддержана политика очистки данных в приемнике [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md).
* Добавлены настройки для подключения вручную эндпоинтов {{ ydb-name }} и {{ yds-name }}.
* Теперь [{{ IBRG }}](../operations/endpoint/target/iceberg.md) можно настроить в качестве приемника для [захвата изменений данных](../concepts/cdc.md).
* Исправлены ошибки в поведении приемников данных {{ CH }}.
* Переработан раздел [Начало работы с {{ data-transfer-name }}](../quickstart.md).

### Июль {#july2026}


* Поддержана репликация из [{{ KF }}](../operations/endpoint/source/kafka.md) и [{{ DS }}](../operations/endpoint/source/data-streams.md) в [{{ IBRG }}](../operations/endpoint/target/iceberg.md) в консоли управления и API.


* Реализована политика очистки для приемника [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md): 

    * `Cleanup policy Drop` для копирования — после успешного копирования старые файлы в бакете автоматически удаляются.
    * `Cleanup policy Replace` — атомарная замена данных: старые файлы удаляются только после полной загрузки новых.

### Июнь {#june2026}


* Поддержаны репликации данных из очередей [{{ KF }}](../operations/endpoint/source/kafka.md) и [{{ DS }}](../operations/endpoint/source/data-streams.md) в приемник данных [{{ IBRG }}](../operations/endpoint/target/iceberg.md).


* Приемник данных [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md) обновлен и доступен для всех пользователей.

### Май {#may26}

#### Новые возможности и улучшения {#new-features-may26}

* Поддержан новый [эндпоинт приемник {{ IBRG }}](../operations/endpoint/target/iceberg.md).

* В эндпоинтах ![greenplum](../../_assets/data-transfer/icons/greenplum-icon.svg) {{ GP }} поддержана работа с СУБД [{{ CB }}](https://cloudberry.apache.org/).

### Апрель {#apr26}

#### Новые возможности и улучшения {#new-features-apr26}

* Поддержан перенос нетабличных объектов [{{ GP }}](../operations/endpoint/source/greenplum.md) (функции, последовательности, индексы).

* Поддержано сжатие на уровне формата данных для Parquet при записи в приемник [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md).


* Поддержана запись из [{{ yds-short-name }}](../operations/endpoint/source/data-streams.md) в [{{ OS }}](../operations/endpoint/target/opensearch.md).


### Март {#mar26}

#### Новые возможности и улучшения {#new-features-mar26}

* Поддержан формат данных nginx для источника данных [{{ objstorage-name }}](../operations/endpoint/source/object-storage.md).

* Изменен формат имени создаваемого объекта в приемнике [{{ objstorage-name }}](../operations/endpoint/target/object-storage.md): part-<таймстамп>-<хеш(partID)>.<счетчик>.<тип_файла>.

  * таймстамп — `timestamp` по идентификатору операции;
  * хеш(partID) — `UUID`, сгенерированный на основе `partID`;
  * счетчик — инкрементируемый счетчик;
  * тип_файла — расширение файла (`csv`, `parquet`, `json`, `proto` и `nginx`).

* Для трансферов типа {{ dt-type-copy }} из источников [{{ PG }}](../operations/endpoint/source/postgresql.md) всегда поддержано чтение данных из родительской таблицы, если она присутствует в списке таблиц на эндпоинте или трансфере.

* Для источников {{ ydb-short-name }}, {{ KF }} и {{ DS }} поддержан новый тип конвертации данных `Raw-to-table`, позволяет поставлять сырые данные из очереди сообщений.


### Февраль {#feb26}

#### Новые возможности {#new-features-feb26}

* Ускорен в несколько раз перенос данных при копировании из [{{ PG }}](../operations/endpoint/source/postgresql.md) в [{{ PG }}](../operations/endpoint/target/postgresql.md).
* Улучшен перенос схемы БД для трансферов из [{{ PG }}](../operations/endpoint/source/postgresql.md) в [{{ PG }}](../operations/endpoint/target/postgresql.md). Сущности переносятся в порядке зависимости друг от друга.


* Для стадии копирования будет выделяться не более 64 виртуальных машин.


#### Решенные проблемы {#problems-solved-feb26}

* Улучшена стабильность трансферов из [{{ KF }}](../operations/endpoint/source/kafka.md).
* Исправлена отправка метрик в {{ monitoring-name }} для [источника Oracle](../operations/endpoint/source/oracle.md).
* Исправлена проблема передачи данных из [{{ PG }}](../operations/endpoint/source/postgresql.md) в [{{ PG }}](../operations/endpoint/target/postgresql.md), когда при указании списка таблиц на уровне трансфера (не в эндпоинте) переносилась вся схема целиком.
* Устранен множественный перезапуск трансфера при одновременном изменении настроек эндпоинтов и трансфера через API и {{ TF }}.
* Для [приемника {{ ydb-name }}](../operations/endpoint/target/yandex-database.md) исправлена проблема с очисткой таблиц.
* Исправлена проблема с зависанием или повторной поставкой большого количества данных в репликациях из [{{ ydb-name }}](../operations/endpoint/source/ydb.md).
* Исправлена проблема с переносом удалений в {{ CH }} при наличии некоторых специфичных типов в колонках (например, UUID).



### Январь {#jan26}

 В настройках источников данных [{{ KF }}](../operations/endpoint/source/kafka.md) и [{{ yds-name }}](../operations/endpoint/source/data-streams.md) теперь можно указывать параметры подключения к [{{ schema-registry-name }}](../../metadata-hub/concepts/schema-registry.md).

{% cut "2025 год" %}{#2025}

- [Декабрь 2025](2512.md)
- [Ноябрь 2025](2511.md)
- [Октябрь 2025](2510.md)
- [Сентябрь 2025](2509.md)
- [Август 2025](2508.md)
- [Июль 2025](2507.md)
- [Июнь 2025](2506.md)
- [Май 2025](2505.md)
- [Апрель 2025](2504.md)
- [Март 2025](2503.md)
- [Февраль 2025](2502.md)
- [Январь 2025](2501.md)

{% endcut %}

{% cut "2024 год" %}{#2024}

- [Декабрь 2024](2412.md)
- [Ноябрь 2024](2411.md)
- [Октябрь 2024](2410.md)
- [Сентябрь 2024](2409.md)
- [Август 2024](2408.md)
- [Июль 2024](2407.md)
- [Июнь 2024](2406.md)
- [Май 2024](2405.md)
- [Апрель 2024](2404.md)
- [Март 2024](2403.md)
- [Февраль 2024](2402.md)
- [Январь 2024](2401.md)

{% endcut %}

{% cut "2023 год" %}{#2023}

- [Декабрь 2023](2312.md)
- [Ноябрь 2023](2311.md)
- [Октябрь 2023](2310.md)
- [Сентябрь 2023](2309.md)
- [Август 2023](2308.md)

{% endcut %}

