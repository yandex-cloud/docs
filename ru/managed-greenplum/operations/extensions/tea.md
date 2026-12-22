---
title: Использование расширения TEA в {{ mgp-full-name }}
description: Настройте подключение к каталогу Iceberg по REST или Thrift и прочитайте данные из S3-совместимого хранилища.
alternate:
  - href: ru/managed-greenplum/operations/extensions/tea.md
    type: text/markdown
    title: Markdown version
---

# Использование расширения TEA в {{ mgp-name }}

{% note warning %}

Расширение tea предоставляется в режиме [Preview](../../../overview/concepts/launch-stages.md) и имеет ряд ограничений:

* Доступно только чтение таблиц Apache Iceberg, данные которых хранятся в формате Apache Parquet.
* Не поддерживаются {{ metastore-name }} с аутентификацией и пользовательские сертификаты шифрования.

{% endnote %}

С помощью расширения `tea` можно подключить существующую таблицу Apache Iceberg как внешнюю таблицу {{ GP }} и читать ее с помощью `SELECT`. Для получения сведений о таблице TEA обращается к Iceberg REST Catalog по HTTP или HTTPS либо к Hive Metastore по протоколу Thrift. Метаданные Iceberg, манифесты и файлы данных TEA читает напрямую из S3-совместимого хранилища.

В примерах используются {{ metastore-name }} из {{ metadata-hub-name }} и {{ objstorage-full-name }}. Вы можете подключить сторонний каталог и S3-совместимое хранилище с учетом ограничений стадии Preview.

Чтобы подключить таблицу Iceberg, [установите расширение](#install-extension), [создайте сервер TEA](#create-server) и [создайте внешнюю таблицу](#create-foreign-table).

## Установить расширение TEA в кластер {{ mgp-name }} {#install-extension}

Расширение `tea` входит в состав {{ GP }} начиная с версии 6.30. Установите его в каждой базе данных, в которой планируете читать таблицы Iceberg.

1. [Подключитесь к базе данных](../connect/index.md), в которой будете создавать внешнюю таблицу. Пользователю нужно право `CREATE` в этой базе.
1. Установите расширение и проверьте его версию.

    ```sql
    CREATE EXTENSION IF NOT EXISTS tea;

    SELECT extname, extversion
    FROM pg_extension
    WHERE extname = 'tea';
    ```

Запрос к `pg_extension` вернет одну строку с именем `tea` и номером версии. Расширение создает обертку `tea_fdw` и сервер `tea_server`.

## Создать сервер TEA {#create-server}

Сервер TEA хранит параметры подключения к каталогу и хранилищу. Чтобы создать отдельный сервер, например `tea_iceberg`, пользователю нужно право `USAGE` на обертку `tea_fdw`.

Для создания сервера:

* Разрешите сетевой доступ к каталогу метаданных и S3-совместимому хранилищу из подсети, в которой расположен кластер {{ GP }}.
* Подготовьте идентификатор и секретный ключ S3.

Выберите протокол подключения к каталогу и выполните соответствующую команду `CREATE SERVER`. Замените `<metastore-host>` адресом вашего Metastore. Для доступа к хранилищу укажите следующие параметры:

* `s3_endpoint_override` — адрес S3-совместимого хранилища без схемы URL. В примере для {{ objstorage-full-name }} указан `storage.yandexcloud.net`.
* `s3_scheme` — протокол доступа к хранилищу, в примере — `https`.
* `s3_access_key` и `s3_secret_key` — идентификатор и секретный ключ S3 соответственно.

{% list tabs group=iceberg-protocol %}

- REST {selected}

  В `catalog_rest_url` укажите базовый URL Iceberg REST API, а в `catalog_rest_warehouse_id` — префикс (`prefix`), который каталог использует в пути `/v1/<prefix>/namespaces/...`. Уточните оба значения у администратора каталога.

  В примере для Hive Metastore 4.2 путь к API — `/iceberg`, префикс — `.`. Пространство имен и имя таблицы задаются при создании внешней таблицы.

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

- Thrift

  В `catalog_hms` укажите только имя или IP-адрес хоста Metastore. TEA 1.80.0 подставляет порт `9083`.

  ```sql
  CREATE SERVER tea_iceberg
      FOREIGN DATA WRAPPER tea_fdw
      OPTIONS (
          catalog_type 'hms',
          catalog_hms '<metastore-host>',
          s3_endpoint_override 'storage.yandexcloud.net',
          s3_scheme 'https',
          s3_access_key '<S3_ACCESS_KEY_ID>',
          s3_secret_key '<S3_SECRET_ACCESS_KEY>'
      );
  ```

{% endlist %}

## Получить список серверов TEA {#list-servers}

Выполните запрос в базе данных, в которой установлено расширение. Запрос вернет имена серверов TEA и их владельцев.

```sql
SELECT s.srvname AS server_name,
       pg_get_userbyid(s.srvowner) AS owner
FROM pg_foreign_server AS s
JOIN pg_foreign_data_wrapper AS w ON w.oid = s.srvfdw
WHERE w.fdwname = 'tea_fdw'
ORDER BY s.srvname;
```

## Создать внешнюю таблицу {#create-foreign-table}

Пользователю нужны права `CREATE` в схеме {{ GP }} и `USAGE` на сервер TEA.

Укажите имена и типы столбцов в соответствии со схемой Iceberg. В параметре `location` после `tea://iceberg://` укажите пространство имен и имя таблицы через точку. В примере таблица `default.tea_sample` в каталоге соответствует внешней таблице `public.tea_sample` в {{ GP }}.

```sql
CREATE FOREIGN TABLE public.tea_sample (
    id bigint,
    label text
)
SERVER tea_iceberg
OPTIONS (location 'tea://iceberg://default.tea_sample');
```

Функция `tea_fdw_get_create_query()` использует параметры штатного `tea_server`. Для отдельного сервера используйте явный `CREATE FOREIGN TABLE ... SERVER ...`, как в примере.

## Прочитать данные из внешней таблицы {#read-table}

Выполните запрос к непустой таблице, чтобы проверить доступ к каталогу и хранилищу.

```sql
SELECT id, label
FROM public.tea_sample
ORDER BY id
LIMIT 10;
```

## Удалить внешнюю таблицу, сервер TEA и расширение {#remove-tea}

Выполните команды в базе данных, в которой создавали объекты. Если требуется удалить только внешнюю таблицу, выполните первую команду. Таблица Iceberg в каталоге и ее файлы в хранилище сохранятся.

```sql
DROP FOREIGN TABLE IF EXISTS public.tea_sample;
```

Удалите созданный в примере сервер, если он больше не используется другими внешними таблицами.

```sql
DROP SERVER IF EXISTS tea_iceberg;
```

Если расширение больше не используется в этой базе, удалите его. Вместе с расширением будут удалены штатный сервер `tea_server` и обертка `tea_fdw`. Если остались зависимые объекты, команда завершится ошибкой.

```sql
DROP EXTENSION IF EXISTS tea;
```

## Устранение типовых ошибок {#troubleshooting}

| Симптом | Что проверить |
|---|---|
| `permission denied` при создании объекта | Для расширения проверьте `CREATE` в базе, для сервера — `USAGE` на `tea_fdw`, для внешней таблицы — `CREATE` в схеме и `USAGE` на сервер. |
| REST отвечает `404` | Сверьте базовый URL, префикс, пространство имен и имя таблицы. |
| TEA не подключается к Metastore по Thrift | Проверьте, что в `catalog_hms` указан хост и что с координатора и сегментов доступен TCP-порт `9083`. |
| `Error 0 when getting JSON for table` | Проверьте URL каталога и правила групп безопасности. Для HTTPS убедитесь, что сервер передает полную цепочку сертификатов и использует сертификат для указанного доменного имени. |
| S3 отвечает `ACCESS_DENIED` | Проверьте эндпоинт S3, действительность ключей и права чтения на метаданные, манифесты и файлы данных таблицы. |


## Пример использования {#usage-example}

[Чтение таблиц Apache Iceberg из {{ objstorage-full-name }} с помощью расширения TEA](../../tutorials/tea.md).


{% include [greenplum-trademark](../../../_includes/mdb/mgp/trademark.md) %}
