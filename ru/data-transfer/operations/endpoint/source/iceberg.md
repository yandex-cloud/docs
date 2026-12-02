---
title: Как настроить эндпоинт-источник {{ IBRG }}
description: Из статьи вы узнаете, как задать настройки при создании или изменении эндпоинта-источника {{ IBRG }} в {{ data-transfer-full-name }}.
alternate:
  - href: ru/data-transfer/operations/endpoint/source/iceberg.md
    type: text/markdown
    title: Markdown version
---
# Передача данных из эндпоинта-источника {{ IBRG }}

С помощью сервиса {{ data-transfer-full-name }} можно передавать данные из таблиц {{ IBRG }}, зарегистрированных в кластере {{ metastore-full-name }}. Для этого:

1. [Ознакомьтесь с возможными сценариями передачи данных](#scenarios).
1. [Настройте эндпоинт-источник {{ IBRG }}](#endpoint-settings) в {{ data-transfer-full-name }}.
1. Настройте [один из поддерживаемых эндпоинтов-приемников](#supported-targets).
1. [Создайте](../../transfer.md#create) и [запустите](../../transfer.md#activate) трансфер.
1. Контролируйте выполнение трансфера и при необходимости изучите [рекомендации по мониторингу](../../monitoring.md).

## Сценарии передачи данных в {{ IBRG }} {#scenarios}

Подробное описание возможных сценариев передачи данных в {{ data-transfer-full-name }} читайте в разделе [Практические руководства](../../../tutorials/index.md).

## Настройка эндпоинта-источника {{ IBRG }} {#endpoint-settings}

При [создании](../index.md#create) или [изменении](../index.md#update) эндпоинта вы можете задать:

* [Настройки подключения к кластеру {{ metastore-name }}](#managed-service).
* [Настройки конфигурации](#bucket-config) для бакета {{ objstorage-full-name }} или пользовательского S3-совместимого хранилища.

### Кластер {{ metastore-full-name }} {#managed-service}


{% note warning %}

Для создания или редактирования эндпоинта управляемой базы данных вам потребуется [роль `{{ roles.metastore.viewer }}`](../../../../metadata-hub/security/metastore-roles.md#managed-metastore-viewer) или примитивная [роль `viewer`](../../../../iam/roles-reference.md#viewer), выданная на каталог кластера этой управляемой базы данных.

{% endnote %}


{% note info %}

Чтобы настроить эндпоинт-приемник {{ IBRG }}, используйте кластер {{ metastore-name }} версии 4.2.0 или выше. Версии ниже 4.2.0 не поддерживают REST-протокол для работы с таблицами {{ IBRG }}. Подробнее о протоколах подключения читайте в разделе [Кластеры {{ metastore-full-name }}](../../../../metadata-hub/concepts/metastore.md#connection-protocols).

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergTarget.mdb_cluster_id.title }}** — выберите кластер, в котором зарегистрированы таблицы {{ IBRG }}.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergTarget.security_group_ids.title }}** — выберите сеть и группы безопасности для сетевого трафика эндпоинта. Проверьте, что правила групп безопасности разрешают подключение эндпоинта к кластеру {{ metastore-name }}. Подробнее читайте в разделе [Сеть в {{ data-transfer-full-name }}](../../../concepts/network.md).

{% endlist %}

### Файловое хранилище {#bucket-config}

Выберите файловое хранилище, в котором находятся данные таблиц {{ IBRG }}.

{% list tabs group=instructions %}

- Бакет {{ objstorage-full-name }} {#obj-storage}

    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergObjectStorageConnectionSettings.bucket.title }}** — выберите бакет с файлами таблиц {{ IBRG }}.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergObjectStorageConnectionSettings.service_account_id.title }}** — выберите аккаунт, у которого есть доступ на чтение из бакета.
    * (Опционально) **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergTarget.prefix.title }}** — задайте префикс, чтобы ограничить поиск объектов частью бакета.

- Внешнее S3-совместимое хранилище {#s3-storage}

    * (Опционально) **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.endpoint.title }}** — укажите адрес S3-совместимого сервиса. Для Amazon S3 оставьте поле пустым.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.region.title }}** — укажите регион для отправки запросов.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.bucket.title }}** — укажите имя бакета с файлами таблиц {{ IBRG }}.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.access_key_id.title }}** и **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.secret_access_key.title }}** — укажите учетные данные для доступа к бакету. Для закрытого бакета используйте идентификатор и секретный ключ, выданные его владельцем.
    * **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergManualConnectionSettings.service_account_id.title }}** — при необходимости выберите аккаунт для доступа к ресурсам {{ yandex-cloud }}.
    * (Опционально) **{{ ui-key.yc-data-transfer.data-transfer.console.form.iceberg.console.form.iceberg.IcebergTarget.prefix.title }}** — задайте префикс, чтобы ограничить поиск объектов частью бакета.

{% endlist %}

## Настройка приемника данных {#supported-targets}

Настройте один из поддерживаемых приемников данных:

* [{{ PG }}](../target/postgresql.md)
* [{{ MY }}](../target/mysql.md)
* [{{ CH }}](../target/clickhouse.md)
* [{{ ydb-full-name }}](../target/yandex-database.md)
* [{{ GP }}](../target/greenplum.md)
* [{{ objstorage-name }}](../target/object-storage.md)

Полный список поддерживаемых источников и приемников в {{ data-transfer-full-name }} читайте в разделе [Доступные трансферы](../../../transfer-matrix.md).

После настройки источника и приемника данных [создайте и запустите трансфер](../../transfer.md#create).

## Соответствие типов поддерживаемых данных в {{ IBRG }} и эндпоинте {#type-mapping}

#|
|| **Тип {{ IBRG }}** | **Тип эндпоинта** ||
|| long | int64 ||
|| int | int32 ||
|| — | int16 ||
|| — | int8 ||
|| decimal(20, 0) | uint64 ||
|| — | uint32 ||
|| — | uint16 ||
|| — | uint8 ||
|| float | float ||
|| double | double ||
|| binary | string ||
|| string<br/>time<br/>uuid | utf8 ||
|| boolean | boolean ||
|| date | date ||
|| — | datetime ||
|| timestamp<br/>timestamp_ns<br/>timestamptz<br/>timestamptz_ns | timestamp || 
|| REST... | any ||
|#
