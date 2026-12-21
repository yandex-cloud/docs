---
title: Начало работы с {{ mtr-full-name }}
description: Как создать кластер {{ mtr-name }}, подключиться к нему и выполнить запросы к PostgreSQL через {{ TR }}.
alternate:
  - href: ru/managed-trino/quickstart.md
    type: text/markdown
    title: Markdown version
---

# Как начать работать с {{ mtr-full-name }}

В этом примере вы загрузите миллион строк из каталога TPC-H в {{ PG }} через {{ TR }} и проверите результат.

1. [Создайте кластер {{ mtr-name }}](#cluster-create).
1. [Подключитесь к кластеру {{ mtr-name }}](#connect-to-trino).
1. [Отправьте запросы к кластеру {{ mpg-full-name }} через {{ TR }}](#query-mpg-via-trino).
1. [Проверьте количество строк в {{ mpg-name }}](#check-queries-in-psql).


## Перед началом работы {#before-you-begin}

1. Перейдите в [консоль управления]({{ link-console-main }}), затем войдите в {{ yandex-cloud }} или зарегистрируйтесь, если вы еще не зарегистрированы.

1. Если у вас еще нет каталога, создайте его:

   {% include [create-folder](../_includes/create-folder.md) %}

1. [Назначьте](../iam/operations/roles/grant.md) вашему аккаунту в {{ yandex-cloud }} роли:

    * [managed-trino.editor](security.md#managed-trino-editor) на каталог, в котором вы создадите кластер {{ TR }};
    * [{{ roles.mpg.editor }}](../managed-postgresql/security/index.md#managed-postgresql-editor) на каталог, в котором вы создадите кластер {{ mpg-name }};
    * [{{ roles-vpc-user }}](../vpc/security/index.md#vpc-user) — чтобы работать с [сетью](../vpc/concepts/network.md#network) кластера;
    * [iam.serviceAccounts.user](../iam/security/index.md#iam-serviceAccounts-user) — чтобы привязать сервисный аккаунт к кластеру.

    {% include [note-managing-roles](../_includes/mdb/note-managing-roles.md) %}

1. Выберите существующий сервисный аккаунт или [создайте новый](../iam/operations/sa/create.md#create-sa). Чтобы создать сервисный аккаунт, нужна роль [iam.serviceAccounts.admin](../iam/security/index.md#iam-serviceAccounts-admin) на каталог.

1. [Назначьте](../iam/operations/roles/grant.md) сервисному аккаунту роль [managed-trino.integrationProvider](security.md#managed-trino-integrationProvider) на каталог {{ yandex-cloud }}, в котором создадите кластер {{ mtr-name }}. Если у вас нет прав на назначение ролей, обратитесь к администратору.

1. [Создайте кластер](../managed-postgresql/operations/cluster-create.md#create-cluster) {{ mpg-full-name }}, с которым будет работать {{ TR }}. Запишите имя БД и учетные данные пользователя {{ PG }}. У пользователя должны быть права на создание схемы и таблицы, запись и чтение данных.

## Создайте кластер {{ mtr-name }} {#cluster-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер {{ mtr-name }}.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Задайте имя кластера.
    1. В поле **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** выберите подготовленный сервисный аккаунт.
    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network-settings }}** выберите [сеть](../vpc/operations/network-create.md), [подсеть](../vpc/operations/subnet-create.md) и [группу безопасности](../vpc/concepts/security-groups.md) для кластера.

       Убедитесь, что [группа безопасности {{ mtr-name }}](operations/connect.md#configuring-security-groups) разрешает исходящий трафик к {{ mpg-name }}, а [группа безопасности {{ mpg-name }}](../managed-postgresql/operations/connect/index.md#configuring-security-groups) — входящий трафик из выбранной подсети.

    1. Задайте конфигурацию [координатора](concepts/index.md#coordinator) и [воркеров](concepts/index.md#workers).
    1. В блоке **{{ ui-key.yacloud.trino.title_catalogs }}** добавьте два [каталога {{ TR }}](operations/catalog-create.md):

        1. Для [созданного ранее](#before-you-begin) кластера {{ mpg-name }}:

           * **{{ ui-key.yacloud.trino.catalogs.field_catalog-name }}** — `test`.
           * **{{ ui-key.yacloud.trino.catalogs.field_catalog-type }}** — `PostgreSQL`.
           * **{{ ui-key.yacloud.trino.TrinoDynamicField.ConnectionSelect.label_connection-type_hfCWo }}** — выберите [ручную настройку](operations/catalog-create.md#pg-on-premise).
           * **URL** — `jdbc:postgresql://<fqdn_хоста>:{{ port-mpg }}/<имя_бд>`.

             {% include [host address](../_includes/mdb/mpg/fqdn-host.md) %}

           * **Имя пользователя** — имя пользователя в кластере {{ mpg-name }}.
           * **Пароль** — пароль пользователя.

        1. Для генерации тестовых данных:

            * **{{ ui-key.yacloud.trino.catalogs.field_catalog-name }}** — `data`.
            * **{{ ui-key.yacloud.trino.catalogs.field_catalog-type }}** — `TPC-H`.

    1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.
    1. Дождитесь, когда кластер будет готов к работе: его статус на панели {{ mtr-name }} сменится на **Running**, а состояние — на **Alive**. Это может занять некоторое время.

{% endlist %}

## Подключитесь к кластеру {{ mtr-name }} через {{ TR }} CLI {#connect-to-trino}

{% include [trino-cli-connect](../_includes/managed-trino/trino-cli-connect.md) %}

## Отправьте запросы к кластеру {{ mpg-name }} через {{ TR }} {#query-mpg-via-trino}

Выполните запросы в [открытом сеансе {{ TR }} CLI](#connect-to-trino). В запросах `test` — каталог для подключения к {{ PG }}, а `data` — каталог с тестовыми данными TPC-H.

1. Создайте в кластере {{ mpg-name }} новую схему:

   ```sql
   CREATE SCHEMA IF NOT EXISTS test.tpch_postgresql;
   ```

1. Создайте таблицу. Если таблица с таким именем уже есть, выберите новое имя и используйте его в остальных запросах.

   ```sql
   CREATE TABLE test.tpch_postgresql.customers (
      name VARCHAR,
      phone VARCHAR,
      acctbal DOUBLE
   );
   ```

1. Скопируйте в таблицу `customers` миллион строк из таблицы `data.sf100000.customer`:

   ```sql
   INSERT INTO test.tpch_postgresql.customers
   SELECT
     name,
     phone,
     acctbal
   FROM data.sf100000.customer
   LIMIT 1000000;
   ```

1. Запросите количество строк в таблице:

   ```sql
   SELECT COUNT(*) as count FROM test.tpch_postgresql.customers;
   ```

   Ожидаемый ответ:

   ```text
     count
   ---------
    1000000
   (1 row)
   ```

## Проверьте количество строк в {{ mpg-name }} {#check-queries-in-psql}

[Подключитесь к {{ PG }}](../managed-postgresql/operations/connect/index.md) напрямую. Выберите базу данных, которую указали в URL каталога `test`. Выполните запрос без имени каталога {{ TR }} и сравните результат с ответом в {{ TR }} CLI.

```sql
SELECT COUNT(*) FROM tpch_postgresql.customers;
```

Ожидаемый ответ:

```text
  count
---------
 1000000
(1 row)
```


## Что дальше {#whats-next}

* Изучите [взаимосвязь ресурсов сервиса](concepts/index.md).
* [Посмотрите логи кластера](operations/cluster-logs.md).
* Ознакомьтесь с другими [способами подключения к кластеру {{ mtr-name }}](operations/connect.md).
