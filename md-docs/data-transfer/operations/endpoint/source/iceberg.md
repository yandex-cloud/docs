[Документация Yandex Cloud](../../../../index.md) > [Yandex Data Transfer](../../../index.md) > [Пошаговые инструкции](../../index.md) > [Настройка эндпоинтов](../index.md) > Apache Iceberg™ > Источник

# Передача данных из эндпоинта-источника Apache Iceberg™

С помощью сервиса Yandex Data Transfer можно передавать данные из таблиц Apache Iceberg™, зарегистрированных в кластере Apache Hive™ Metastore. Для этого:

1. [Ознакомьтесь с возможными сценариями передачи данных](#scenarios).
1. [Настройте эндпоинт-источник Apache Iceberg™](#endpoint-settings) в Yandex Data Transfer.
1. Настройте [один из поддерживаемых эндпоинтов-приемников](#supported-targets).
1. [Создайте](../../transfer.md#create) и [запустите](../../transfer.md#activate) трансфер.
1. Контролируйте выполнение трансфера и при необходимости изучите [рекомендации по мониторингу](../../monitoring.md).

## Сценарии передачи данных в Apache Iceberg™ {#scenarios}

Подробное описание возможных сценариев передачи данных в Yandex Data Transfer читайте в разделе [Практические руководства](../../../tutorials/index.md).

## Настройка эндпоинта-источника Apache Iceberg™ {#endpoint-settings}

При [создании](../index.md#create) или [изменении](../index.md#update) эндпоинта вы можете задать:

* [Настройки подключения к кластеру Apache Hive™ Metastore](#managed-service).
* [Настройки конфигурации](#bucket-config) для бакета Yandex Object Storage или пользовательского S3-совместимого хранилища.

### Кластер Apache Hive™ Metastore {#managed-service}


{% note warning %}

Для создания или редактирования эндпоинта управляемой базы данных вам потребуется [роль `managed-metastore.viewer`](../../../../metadata-hub/security/metastore-roles.md#managed-metastore-viewer) или примитивная [роль `viewer`](../../../../iam/roles-reference.md#viewer), выданная на каталог кластера этой управляемой базы данных.

{% endnote %}


{% note info %}

Чтобы настроить эндпоинт-приемник Apache Iceberg™, используйте кластер Apache Hive™ Metastore версии 4.2.0 или выше. Версии ниже 4.2.0 не поддерживают REST-протокол для работы с таблицами Apache Iceberg™. Подробнее о протоколах подключения читайте в разделе [Кластеры Apache Hive™ Metastore](../../../../metadata-hub/concepts/metastore.md#connection-protocols).

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Кластер Apache Hive™ Metastore** — выберите кластер, в котором зарегистрированы таблицы Apache Iceberg™.
    * **Группы безопасности** — выберите сеть и группы безопасности для сетевого трафика эндпоинта. Проверьте, что правила групп безопасности разрешают подключение эндпоинта к кластеру Apache Hive™ Metastore. Подробнее читайте в разделе [Сеть в Yandex Data Transfer](../../../concepts/network.md).

{% endlist %}

### Файловое хранилище {#bucket-config}

Выберите файловое хранилище, в котором находятся данные таблиц Apache Iceberg™.

{% list tabs group=instructions %}

- Бакет Yandex Object Storage {#obj-storage}

    * **Бакет** — выберите бакет с файлами таблиц Apache Iceberg™.
    * **Сервисный аккаунт** — выберите аккаунт, у которого есть доступ на чтение из бакета.
    * (Опционально) **Префикс пути** — задайте префикс, чтобы ограничить поиск объектов частью бакета.

- Внешнее S3-совместимое хранилище {#s3-storage}

    * (Опционально) **Эндпоинт** — укажите адрес S3-совместимого сервиса. Для Amazon S3 оставьте поле пустым.
    * **Регион** — укажите регион для отправки запросов.
    * **Бакет** — укажите имя бакета с файлами таблиц Apache Iceberg™.
    * **Идентификатор статического ключа** и **Содержимое статического ключа** — укажите учетные данные для доступа к бакету. Для закрытого бакета используйте идентификатор и секретный ключ, выданные его владельцем.
    * **Сервисный аккаунт** — при необходимости выберите аккаунт для доступа к ресурсам Yandex Cloud.
    * (Опционально) **Префикс пути** — задайте префикс, чтобы ограничить поиск объектов частью бакета.

{% endlist %}

## Настройка приемника данных {#supported-targets}

Настройте один из поддерживаемых приемников данных:

* [PostgreSQL](../target/postgresql.md)
* [MySQL®](../target/mysql.md)
* [ClickHouse®](../target/clickhouse.md)
* [Yandex Managed Service for YDB](../target/yandex-database.md)
* [Greenplum®](../target/greenplum.md)
* [Object Storage](../target/object-storage.md)

Полный список поддерживаемых источников и приемников в Yandex Data Transfer читайте в разделе [Доступные трансферы](../../../transfer-matrix.md).

После настройки источника и приемника данных [создайте и запустите трансфер](../../transfer.md#create).

## Соответствие типов поддерживаемых данных в Apache Iceberg™ и эндпоинте {#type-mapping}

#|
|| **Тип Apache Iceberg™** | **Тип эндпоинта** ||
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