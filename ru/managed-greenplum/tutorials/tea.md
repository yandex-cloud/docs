---
title: Чтение таблиц Apache Iceberg из {{ objstorage-full-name }} с помощью расширения TEA
description: Создайте таблицу Apache Iceberg в {{ mtr-name }} и прочитайте ее из {{ GP }} с помощью расширения TEA.
alternate:
  - href: ru/managed-greenplum/tutorials/tea.md
    type: text/markdown
    title: Markdown version
---

# Чтение таблиц Apache Iceberg из {{ objstorage-full-name }} с помощью расширения TEA

В этом руководстве вы создадите таблицу Apache Iceberg в {{ mtr-name }}, запишете в нее три строки и прочитаете их из {{ GP }} с помощью [расширения TEA](../operations/extensions/tea.md). Файлы таблицы будут храниться в {{ objstorage-full-name }}. Оба кластера будут использовать один каталог {{ metastore-name }} версии 4.2 или выше в {{ metadata-hub-name }}.

1. [Подготовьте инфраструктуру](#prepare-infrastructure).
1. [Создайте и заполните таблицу Iceberg в {{ mtr-name }}](#create-iceberg-table).
1. [Настройте расширение TEA в {{ GP }}](#configure-tea).
1. [Создайте внешнюю таблицу](#create-foreign-table).
1. [Проверьте результат](#check).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

Выберите или [создайте каталог](../../resource-manager/operations/folder/create.md), в котором разместите ресурсы.

### Необходимые платные ресурсы {#paid-resources}

* Кластер {{ GP }} — [тарифы {{ mgp-full-name }}](../pricing/index.md).
* Кластер {{ mtr-name }} — [тарифы {{ mtr-full-name }}](../../managed-trino/pricing.md).
* Кластер {{ metastore-name }} — [тарифы {{ metadata-hub-name }}](../../metadata-hub/pricing.md).
* Хранение файлов и операции с ними — [тарифы {{ objstorage-full-name }}](../../storage/pricing.md).
* Сетевые ресурсы, включая публичные IP-адреса, если вы их используете, — [тарифы {{ vpc-full-name }}](../../vpc/pricing.md).

## Подготовьте инфраструктуру {#prepare-infrastructure}

1. Выберите облачную сеть и подсети для размещения кластеров. Выполните требования к сетевой инфраструктуре, описанные в [инструкции по созданию кластера {{ metastore-name }}](../../metadata-hub/operations/metastore/cluster-create.md).
1. [Создайте бакет](../../storage/operations/buckets/create.md) для тестовых данных. Оставьте публичный доступ закрытым.
1. [Создайте сервисные аккаунты](../../iam/operations/sa/create.md) для Metastore, {{ mtr-name }} и чтения данных через TEA. Назначьте им роли в каталоге и [настройте права на бакет](../../storage/operations/buckets/iam-access.md).

    | Назначение аккаунта | Роль в каталоге | Роль на бакет |
    |---|---|---|
    | Кластер Metastore | `managed-metastore.integrationProvider` | `storage.editor` |
    | Кластер {{ mtr-name }} | `managed-trino.integrationProvider` | `storage.editor` |
    | Чтение через TEA | — | `storage.viewer` |

1. [Создайте статический ключ доступа](../../iam/operations/authentication/manage-access-keys.md) для аккаунта с ролью `storage.viewer`. Сохраните идентификатор ключа `key_id` и секретный ключ `secret`.
1. [Настройте группу безопасности Metastore](../../metadata-hub/operations/metastore/configure-security-group.md). Настройте входящий трафик на стороне Metastore и исходящий — на стороне {{ GP }} и {{ mtr-name }}.

    Разрешите подключения по [Iceberg REST API](../../metadata-hub/concepts/metastore.md) на TCP-порт `9001` с координатора и сегментов {{ GP }}, а также с координатора и воркеров {{ mtr-name }}.

    Разрешите хостам кластеров доступ к {{ objstorage-name }} по HTTPS на TCP-порт `443`.

1. [Создайте кластер {{ metastore-name }}](../../metadata-hub/operations/metastore/cluster-create.md) версии **4.2** или выше. Выберите сервисный аккаунт Metastore, подготовленную группу безопасности и бакет. В поле **Путь внутри бакета** укажите `iceberg/warehouse`.
1. В разделе **{{ metadata-hub-name }} → Metastore-сервер** [скопируйте внутренний IP-адрес](../../metadata-hub/quickstart/metastore.md#connect-metastore-to-dataproc) кластера из столбца **IP-адрес**. Далее подставьте его вместо `<metastore-host>`.
1. [Создайте кластер {{ GP }}](../operations/cluster-create.md) версии 6.30 или выше.
1. [Создайте кластер {{ mtr-name }}](../../managed-trino/operations/cluster-create.md). Укажите сервисный аккаунт {{ mtr-name }}. Если включаете приватный доступ, [настройте сервисное подключение](../../managed-trino/concepts/network.md#private-endpoint) в сети кластера.
1. [Создайте каталог {{ mtr-name }}](../../managed-trino/operations/catalog-create.md#iceberg-rest-metastore) со следующими параметрами:

    * **Имя** — `iceberg`.
    * **Коннектор** — **Iceberg**.
    * **Тип Metastore** — **REST Metastore**.
    * **URI** — `http://<metastore-host>:9001/iceberg`.
    * **Файловое хранилище** — **Yandex Object Storage**.

1. Дождитесь, пока после добавления каталога кластер {{ mtr-name }} вернется в статус `RUNNING`.

## Создайте и заполните таблицу Iceberg в {{ mtr-name }} {#create-iceberg-table}

[Подключитесь к {{ mtr-name }}](../../managed-trino/operations/connect.md). Создайте таблицу в существующей схеме `default`. Metastore определит путь к файлам таблицы в бакете, который вы указали при создании кластера. Выполните запросы один раз. Повторный `INSERT` добавит еще три строки.

```sql
CREATE TABLE iceberg.default.tea_sample (
    id BIGINT,
    label VARCHAR
)
WITH (
    format = 'PARQUET',
    format_version = 2
);

INSERT INTO iceberg.default.tea_sample (id, label)
VALUES (1, 'one'), (2, 'two'), (3, NULL);

SELECT id, label
FROM iceberg.default.tea_sample
ORDER BY id;
```

Сохраните результат `SELECT` для сравнения с данными в {{ GP }}.

## Настройте расширение TEA в {{ GP }} {#configure-tea}

Если вы создали новый кластер, [подключитесь к базе данных](../operations/connect/index.md) `postgres` от имени пользователя, указанного при создании кластера. Создайте базу для примера.

```sql
CREATE DATABASE tea_test;
```

Подключитесь к базе `tea_test` от имени того же пользователя. Можно также использовать существующую базу, в которой у вас есть право `CREATE`. Все следующие SQL-запросы выполните в выбранной базе.

Установите расширение и проверьте его версию.

```sql
CREATE EXTENSION IF NOT EXISTS tea;

SELECT extname, extversion
FROM pg_extension
WHERE extname = 'tea';
```

Запрос вернет имя расширения `tea` и его версию. Для создания сервера пользователю нужно право `USAGE` на обертку `tea_fdw`.

Создайте сервер `tea_iceberg`. Замените `<metastore-host>` IP-адресом Metastore, `<S3_ACCESS_KEY_ID>` — значением `key_id`, а `<S3_SECRET_ACCESS_KEY>` — значением `secret`. В этом примере TEA подключается к REST API Metastore по пути `/iceberg`.

```sql
CREATE SERVER tea_iceberg
    FOREIGN DATA WRAPPER tea_fdw
    OPTIONS (
        catalog_type 'rest',
        catalog_rest_url 'http://<metastore-host>:9001/iceberg',
        catalog_rest_warehouse_id '.',
        s3_endpoint_override 'storage.yandexcloud.net',
        s3_scheme 'https',
        s3_access_key '<S3_ACCESS_KEY_ID>',
        s3_secret_key '<S3_SECRET_ACCESS_KEY>'
    );
```

## Создайте внешнюю таблицу {#create-foreign-table}

Убедитесь, что у пользователя есть право `CREATE` в схеме `public` и `USAGE` на сервер `tea_iceberg`. Создайте внешнюю таблицу с теми же столбцами, что и в {{ mtr-name }}. В `location` укажите имя схемы `default` и имя таблицы `tea_sample`.

```sql
CREATE FOREIGN TABLE public.tea_sample (
    id bigint,
    label text
)
SERVER tea_iceberg
OPTIONS (location 'tea://iceberg://default.tea_sample');
```

## Проверьте результат {#check}

Прочитайте данные из {{ GP }} и сравните их с результатом запроса в {{ mtr-name }}.

```sql
SELECT id, label
FROM public.tea_sample
ORDER BY id
LIMIT 10;
```

Оба запроса должны вернуть три строки.

```text
 id | label
----+-------
  1 | one
  2 | two
  3 | NULL
```

Проверьте выборку с условием.

```sql
SELECT id, label
FROM public.tea_sample
WHERE id >= 2
ORDER BY id
LIMIT 10;
```

В результате останутся две строки. В последней строке SQL-клиент может отобразить `NULL` как пустое поле.

```text
 id | label
----+-------
  2 | two
  3 | NULL
```

## Удалите созданные ресурсы {#clear-out}

Если ресурсы больше не нужны, удалите только те, которые вы создали для этого примера.

1. Удалите кластеры [{{ GP }}](../operations/cluster-delete.md) и [{{ mtr-name }}](../../managed-trino/operations/cluster-delete.md), затем [кластер Metastore](../../metadata-hub/operations/metastore/cluster-delete.md).
1. [Удалите статический ключ доступа](../../iam/operations/authentication/manage-access-keys.md) аккаунта для чтения через TEA.
1. Очистите тестовый бакет и [удалите его](../../storage/operations/buckets/delete.md).
1. Удалите созданные для примера сервисные аккаунты, группы безопасности и сетевые ресурсы.

{% include [greenplum-trademark](../../_includes/mdb/mgp/trademark.md) %}
