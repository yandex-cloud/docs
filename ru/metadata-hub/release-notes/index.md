---
title: История изменений в {{ metadata-hub-full-name }}
description: В разделе представлена история изменений сервиса {{ metadata-hub-name }}.
alternate:
  - href: ru/metadata-hub/release-notes/index.md
    type: text/markdown
    title: Markdown version
---

<!-- Changelog begin -->

{% changelog %}
```
date: 2026-07
index: 4
```

### Метаданные {{ TR }} и {{ AF }}



Теперь вы можете загружать метаданные в {{ data-catalog-name }} из источников {{ TR }} и {{ AF }}. Из {{ TR }} собираются метаданные о структуре данных: каталоги, схемы, таблицы, колонки с типами, партиции, статистика таблиц, а также история запросов. Из {{ AF }} собираются метаданные об оркестрации: структура DAG-файлов и задач, их зависимости, расписание, статусы выполнения, а также lineage-события (через `OpenLineage`).

{% endchangelog %}

{% changelog %}
```
date: 2026-01
index: 3
```

### Разметка метаданных

![image](../../_assets/metadata-hub/changelogs/metadata-markup.jpg)

Теперь пользователям {{ data-catalog-name }} доступно удобное пространство для управления разметкой данных с режимом массового редактирования и отображением статистики по разметке.

{% endchangelog %}

{% changelog %}
```
date: 2025-12
index: 2
```

### Хранилище данных

![image](../../_assets/metadata-hub/changelogs/data-store.jpg)

В разделе **Хранилище данных** вы можете просматривать наборы данных, загруженные из нескольких источников, просматривать информацию об этих источниках и связях между данными.

{% endchangelog %}

{% changelog %}
```
date: 2025-11
index: 1
```

### MCP-сервер метаданных

![image](../../_assets/metadata-hub/changelogs/data-catalog-mcp.png)

Настраивайте MCP-сервер для {{ data-catalog-name }} и подключайте AI-агентов для новых возможностей:
* поиска по метаданным;
* просмотра каталогов метаданных;
* получения метаданных по их идентификаторам;
* получения связей между метаданными.

{% endchangelog %}

<!-- Changelog end -->

# История изменений {{ metadata-hub-full-name }}

## 2026 год {#2026}



### Декабрь {#dec26}

Кластеры [{{ metastore-name }}](../concepts/metastore.md#high-availability) поддерживают режим высокой доступности: при указании подсетей из двух и более зон доступности кластер разворачивается в этих зонах с несколькими репликами.



### Октябрь {#oct26}


* Ограничена работа сервиса [{{ schema-registry-name }}](../concepts/schema-registry-sunset.md): доступ для новых пользователей в консоли управления закрыт. Клиенты, подключившие сервис ранее, смогут пользоваться им до 10 ноября 2026 года. О сроках и порядке закрытия сервиса читайте на странице [Закрытие сервиса {{ schema-registry-name }}](../concepts/schema-registry-sunset.md).
* Добавлена возможность [изменять подсети кластера {{ metastore-name }}](../operations/metastore/cluster-update.md) в текущей облачной сети.



### Июль {#july26}

Поддержаны новые типы источников данных: {{ TR }}, {{ AF }} и {{ IBRG }}. Из {{ TR }} собираются метаданные о структуре данных: каталоги, схемы, таблицы, колонки с типами, партиции, статистика таблиц, а также история запросов. Из {{ AF }} собираются метаданные об оркестрации: структура DAG-файлов и задач, их зависимости, расписание, статусы выполнения, а также lineage-события (через `OpenLineage`).

### Май {#may26}

* Выпущена новая версия [{{ metastore-name }} 4.2.0](../concepts/metastore.md#versions).
* Добавлены параметры для хранения метаданных {{ metastore-name }}. Теперь при [создании](../operations/metastore/cluster-create.md) или [изменении кластера](../operations/metastore/cluster-update.md) можно задать имя бакета и путь к данным внутри него.

### Апрель {#apr26}

* Добавлена возможность [строить связи](../operations/data-catalog/analysis-metadata.md) (lineage) от базы данных до дашборда.

* Теперь в каталоге метаданных есть возможность сравнить разные версии схем и описаний.

* Добавлена возможность просматривать текущий статус источника данных на связях. Например, можно увидеть ошибки в {{ data-transfer-name }} и быстрее обнаружить проблемы с поставкой данных.

### Март {#mar26}

Добавлен новый тип источника данных — [{{ datalens-name }}](../../datalens/index.yaml) — сервис бизнес-аналитики для визуализации данных. Теперь вы можете [настраивать загрузку](../operations/data-catalog/create-ingestion.md) данных из {{ datalens-name }} и [анализировать связи](../quickstart/data-analyst-quickstart.md) между датасетами.


### Январь {#jan26}

Параметры подключения к {{ schema-registry-name }} теперь можно указывать в настройках источников данных [{{ KF }}](../../data-transfer/operations/endpoint/source/kafka.md) и [{{ yds-name }}](../../data-transfer/operations/endpoint/source/data-streams.md) в сервисе {{ data-transfer-name }}.

## 2025 год {#2025}

### Декабрь {#dec25}


#### Новые возможности {#new-features-dec25}

Пользователи [{{ data-catalog-name }}](../concepts/data-catalog.md) получили дополнительные возможности для анализа и управления метаданными:

* пространство для управления разметкой данных с режимом массового редактирования и отображением статистики;

* хранилище данных для просмотра наборов данных, загруженных из нескольких источников.


#### Решенные проблемы {#problems-solved-dec5}

Исправлена ошибка при использовании подключений к пользовательской инсталляции {{ SD }}.


### Ноябрь {#nov25}

#### Новые возможности {#new-features-nov25}

* Добавлен MCP-сервер для {{ data-catalog-name }}, который позволяет подключать AI-агентов для поиска по метаданным, просмотра каталогов, получения метаданных по их идентификаторам и получения связей между метаданными.

* Появилась возможность добавлять запросы в {{ websql-name }}.

#### Решенные проблемы {#problems-solved-nov25}

Улучшено профилирование метаданных и контекстный поиск.


### Октябрь {#oct25}

#### Новые возможности {#new-features-oct25}

* Подключения [{{ connection-manager-name }}](../concepts/connection-manager.md) для кластеров управляемых баз данных {{ MG }} переименованы в подключения {{ SD }}.


* В [{{ data-catalog-name }}](../concepts/data-catalog.md) добавлены новые источники данных: [{{ websql-name }}](../../websql/index.yaml), [{{ SD }}/{{ MG }}](../../storedoc/index.yaml), [{{ OS }}](../../managed-opensearch) и [{{ GP }}](../../managed-greenplum). Также пользователи могут [исполнять SQL-запросы](../operations/data-catalog/web-sql-query.md) с помощью сервиса {{ websql-name }}.

* Добавлена возможность профилирования метаданных в {{ data-catalog-name }}.


#### Решенные проблемы {#problems-solved-oct25}

* В {{ connection-manager-name }} добавлена валидация имени подключения и генерации паролей.

### Сентябрь {#sep25}

#### Новые возможности {#new-features-sep25}

* [{{ connection-manager-name }}](../concepts/connection-manager.md) перешел в стадию [стадию General Availability](../../overview/concepts/launch-stages.md); поддержана работа с YC CLI и Terraform.


* [{{ metastore-full-name }}](../concepts/metastore.md) перешел в стадию [стадию General Availability](../../overview/concepts/launch-stages.md); использование кластеров стало [платным](../pricing.md).

* [{{ data-catalog-name }}](../concepts/data-catalog.md) перешел в стадию [стадию Public Preview](../../overview/concepts/launch-stages.md); реализована [AI-разметка](../operations/data-catalog/markup-metadata.md) метаданных и [AI-поиск](../operations/data-catalog/search-metadata.md).


### Август {#august25}

#### Новые возможности {#new-features-august25}

* В [{{ connection-manager-name }}](../concepts/connection-manager.md) добавлена возможность управлять подключениями с пользовательскими инсталляциями [{{ KF }}](../operations/create-connection.md#kafka-on-premise) и [кластерами {{ mkf-name }}](../operations/create-connection.md#mdb-kafka), а также поддержаны [шардированные кластеры](../../managed-clickhouse/concepts/sharding.md) в {{ CH }}.

#### Решенные проблемы {#problems-solved-august25}

* Повышена стабильность работы с подключениями в [{{ connection-manager-name }}](../concepts/connection-manager.md).


### Июль {#july25}

#### Новые возможности {#new-features-july25}


* Улучшен пользовательский интерфейс [{{ data-catalog-name }}](../concepts/data-catalog.md); повышена стабильность работы инструмента.


* Добавлена возможность управлять параметрами подключения к базе данных в {{ connection-manager-name }} с помощью [API](../api-ref/authentication-connman.md).

### Июнь {#june25}

#### Новые возможности {#new-features-june25}


* В сервисе {{ metadata-hub-name }} появился инструмент [{{ data-catalog-name }}](../concepts/data-catalog.md) для сбора, анализа и разметки метаданных от различных источников. {{ data-catalog-name }} находится на стадии [Technical Preview](../../overview/concepts/launch-stages.md) и предоставляется по запросу в [техническую поддержку]({{ link-console-support }}).

* При создании новых кластеров [{{ mmy-name }}](../../managed-mysql/operations/cluster-create.md) и [{{ mch-name }}](../../managed-clickhouse/operations/cluster-create.md) теперь автоматически создаются подключения в [{{ connection-manager-name }}](../concepts/connection-manager.md). Для старых кластеров доступна миграция.


* Расширен список эндпоинтов в {{ data-transfer-full-name }}, для которых поддержана интеграция с {{ connection-manager-name }}.

### Апрель {#april25}

#### Новые возможности {#new-features-april25}


* При создании нового кластера [{{ mpg-name }}](../../managed-postgresql/operations/cluster-create.md) теперь автоматически создаются подключения в [{{ connection-manager-name }}](../concepts/connection-manager.md). Для старых кластеров доступна миграция.


#### Решенные проблемы {#problems-solved-april25}

* Исправлена конфигурация {{ schema-registry-name }} для устранения ошибки `too many active clients for user`.
* Исправлено удаление субъекта и схемы в {{ schema-registry-name }}.


### Март {#march25}

#### Новые возможности {#new-features-march25}

* Добавлена кнопка загрузки схемы в существующий субъект {{ schema-registry-name }}.
* В документации сервиса появился раздел [{#T}](../public-talks.md).

### Февраль {#february25}

#### Новые возможности {#new-features-february25}

* В списке подключений реализовано разграничение доступа. Пользователи будут видеть только те подключения, к которым у них есть доступ (выдана [роль `connection-manager.auditor`](../security/connection-manager-roles.md#connection-manager-auditor) или [роль `connection-manager.viewer`](../security/connection-manager-roles.md#connection-manager-viewer)). Пользователь с доступом к каталогу будет видеть все подключения в этом каталоге.
* Повышена стабильность работы при передаче пароля сервисам {{ data-transfer-full-name }}, {{ websql-full-name }} и {{ datalens-name }}.

### Январь {#january25}

#### Новые возможности {#new-features-january25}

* Добавлена возможность управлять соединениями с пользовательскими инсталляциями [{{ MG }}](../operations/create-connection.md#mongodb-on-premise) и кластерами [{{ mmg-name }}](../operations/create-connection.md#mdb-mongodb).
* Обновлена настройка ввода пароля в форме [создания](../operations/create-connection.md) и [редактирования](../operations/update-connection.md) соединения. 
* Появилась возможность настраивать политику совместимости JSON-схем в реестре схем.

#### Решенные проблемы {#problems-solved-january25}

* Исправлена ошибка работы реестра схем, приводившая к избыточному количеству подключений к базам данных.

## 2024 год {#2024}

### Декабрь {#december}

#### Новые возможности {#new-features-december}

Добавлена возможность управлять соединениями со следующими СУБД:
* пользовательская инсталляция [{{ TR }}](../operations/create-connection.md#trino-on-premise);
* пользовательская инсталляция [{{ OS }}](../operations/create-connection.md#opensearch-on-premise);
* кластер [{{ mos-name }}](../operations/create-connection.md#mdb-opensearch).

### Ноябрь {#november}

#### Новые возможности {#new-features-november}

* В консоли управления появилась возможность подключаться к выбранному пространству имен {{ schema-registry-name }}.

### Октябрь {#october}

#### Новые возможности {#new-features-october}

* Добавлены новые возможности для интеграции {{ connection-manager-name }} с [{{ data-transfer-full-name }}](../../data-transfer/quickstart.md): выпадающий список доступных подключений при создании трансфера.
* В {{ schema-registry-name }} поддержан механизм аутентификации с помощью [API-ключей](../../iam/concepts/authorization/api-key.md), который избавляет от необходимости регулярно обновлять значение секрета для аутентификации.

#### Решенные проблемы {#problems-solved-october}

* Улучшена стабильность при массовом создании подключений в {{ connection-manager-name }}.

### Сентябрь {#september}

#### Новые возможности {#new-features-september}

* [Кластеры {{ metastore-full-name }}](../concepts/metastore.md) стали частью сервиса {{ metadata-hub-name }}.
* {{ schema-registry-name }} доступен в [Preview](../../overview/concepts/launch-stages.md).
* Пользователи сервиса {{ data-transfer-full-name }} могут указывать идентификатор подключения {{ connection-manager-name }} для [настройки эндпоинта {{ mpg-short-name }}](../../data-transfer/operations/endpoint/source/postgresql.md).
* Пользователи сервиса {{ datalens-full-name }} могут использовать {{ connection-manager-name }} для создания подключений к [{{ PG }}](../../datalens/operations/connection/create-postgresql.md#conn-man), [{{ CH }}](../../datalens/operations/connection/create-clickhouse.md#conn-man) и [{{ MY }}](../../datalens/operations/connection/create-mysql.md#conn-man).

### Август {#august}

#### Новые возможности {#new-features-august}

Поддержаны соединения для пользовательских инсталляций БД {{ RD }} и кластеров [{{ mrd-full-name }}](../../managed-valkey/concepts/index.md).

### Июль {#july}

#### Новые возможности {#new-features-july}

Добавлена интеграция [{{ connection-manager-name }}](../concepts/connection-manager.md) с [{{ mch-short-name }}](../../managed-clickhouse). Подключения для кластеров {{ mch-short-name }} [будут создаваться автоматически](../quickstart/connection-manager.md).

### Июнь {#june}

#### Новые возможности {#new-features-june}

1. Добавлен фильтр по имени в [списке подключений](../operations/view-connection.md).
1. Добавлена возможность просматривать [операции](../operations/view-connection.md#operations) выбранного подключения.

#### Решенные проблемы {#problems-solved-june}

1. Исправлена ошибка просмотра подключений к пользовательским инсталляциям баз данных.
1. Параметры подключения стали доступны для редактирования.

### Май {#may}

#### Новые возможности {#new-features-may}

1. Добавлена интеграция [{{ connection-manager-name }}](../concepts/connection-manager.md) с [{{ mmy-short-name }}](../../managed-mysql). Подключения для кластеров {{ mmy-short-name }} [будут создаваться автоматически](../quickstart/connection-manager.md).
1. Добавлена возможность указывать базы данных в подключениях к [{{ CH }}](../operations/create-connection.md#mdb-clickhouse).


{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}


{% include [metastore-trademark](../../_includes/metadata-hub/metastore-trademark.md) %}
