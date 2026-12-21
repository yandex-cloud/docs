[Документация Yandex Cloud](../index.md) > [Yandex Managed Service for Trino](index.md) > Начало работы

# Как начать работать с Yandex Managed Service for Trino

В этом примере вы загрузите миллион строк из каталога TPC-H в PostgreSQL через Trino и проверите результат.

1. [Создайте кластер Managed Service for Trino](#cluster-create).
1. [Подключитесь к кластеру Managed Service for Trino](#connect-to-trino).
1. [Отправьте запросы к кластеру Yandex Managed Service for PostgreSQL через Trino](#query-mpg-via-trino).
1. [Проверьте количество строк в Managed Service for PostgreSQL](#check-queries-in-psql).


## Перед началом работы {#before-you-begin}

1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь, если вы еще не зарегистрированы.

1. Если у вас еще нет каталога, создайте его:

   1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../_assets/console-icons/layout-side-content-left.svg) или ![image](../_assets/console-icons/chevron-down.svg) и выберите нужное [облако](../resource-manager/concepts/resources-hierarchy.md#cloud).
   1. Справа от названия облака нажмите ![image](../_assets/console-icons/ellipsis.svg).
   1. Выберите ![image](../_assets/console-icons/plus.svg) **Создать каталог**.
   
      ![create-folder1](../_assets/resource-manager/create-folder-1.png)
   
   1. Введите имя [каталога](../resource-manager/concepts/resources-hierarchy.md#folder). Требования к имени:
   
       * длина — от 3 до 63 символов;
       * может содержать строчные буквы латинского алфавита, цифры и дефисы;
       * первый символ — буква, последний — не дефис.
   
   1. (Опционально) Введите описание каталога.
   1. Выберите опцию **Создать сеть по умолчанию**. Будет создана [сеть](../vpc/concepts/network.md#network) с подсетями в каждой [зоне доступности](../overview/concepts/geo-scope.md). Также в этой сети будет создана [группа безопасности по умолчанию](../vpc/concepts/security-groups.md#default-security-group), которая разрешает подключение к ресурсам по `SSH` и `RDP`, входящий трафик по `ICMP`, а также любой исходящий трафик.
   1. Нажмите **Создать**.
   
      ![create-folder2](../_assets/resource-manager/create-folder-2.png)

1. [Назначьте](../iam/operations/roles/grant.md) вашему аккаунту в Yandex Cloud роли:

    * [managed-trino.editor](security.md#managed-trino-editor) на каталог, в котором вы создадите кластер Trino;
    * [managed-postgresql.editor](../managed-postgresql/security/index.md#managed-postgresql-editor) на каталог, в котором вы создадите кластер Managed Service for PostgreSQL;
    * [vpc.user](../vpc/security/index.md#vpc-user) — чтобы работать с [сетью](../vpc/concepts/network.md#network) кластера;
    * [iam.serviceAccounts.user](../iam/security/index.md#iam-serviceAccounts-user) — чтобы привязать сервисный аккаунт к кластеру.

    {% note info %}
    
    Если вы не можете управлять ролями, обратитесь к администратору вашего облака или организации.
    
    {% endnote %}

1. Выберите существующий сервисный аккаунт или [создайте новый](../iam/operations/sa/create.md#create-sa). Чтобы создать сервисный аккаунт, нужна роль [iam.serviceAccounts.admin](../iam/security/index.md#iam-serviceAccounts-admin) на каталог.

1. [Назначьте](../iam/operations/roles/grant.md) сервисному аккаунту роль [managed-trino.integrationProvider](security.md#managed-trino-integrationProvider) на каталог Yandex Cloud, в котором создадите кластер Managed Service for Trino. Если у вас нет прав на назначение ролей, обратитесь к администратору.

1. [Создайте кластер](../managed-postgresql/operations/cluster-create.md#create-cluster) Yandex Managed Service for PostgreSQL, с которым будет работать Trino. Запишите имя БД и учетные данные пользователя PostgreSQL. У пользователя должны быть права на создание схемы и таблицы, запись и чтение данных.

## Создайте кластер Managed Service for Trino {#cluster-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором нужно создать кластер Managed Service for Trino.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Нажмите кнопку **Создать кластер**.
    1. Задайте имя кластера.
    1. В поле **Сервисный аккаунт** выберите подготовленный сервисный аккаунт.
    1. В блоке **Сетевые настройки** выберите [сеть](../vpc/operations/network-create.md), [подсеть](../vpc/operations/subnet-create.md) и [группу безопасности](../vpc/concepts/security-groups.md) для кластера.

       Убедитесь, что [группа безопасности Managed Service for Trino](operations/connect.md#configuring-security-groups) разрешает исходящий трафик к Managed Service for PostgreSQL, а [группа безопасности Managed Service for PostgreSQL](../managed-postgresql/operations/connect/index.md#configuring-security-groups) — входящий трафик из выбранной подсети.

    1. Задайте конфигурацию [координатора](concepts/index.md#coordinator) и [воркеров](concepts/index.md#workers).
    1. В блоке **Каталоги** добавьте два [каталога Trino](operations/catalog-create.md):

        1. Для [созданного ранее](#before-you-begin) кластера Managed Service for PostgreSQL:

           * **Имя каталога** — `test`.
           * **Тип коннектора** — `PostgreSQL`.
           * **Тип подключения** — выберите [ручную настройку](operations/catalog-create.md#pg-on-premise).
           * **URL** — `jdbc:postgresql://<fqdn_хоста>:6432/<имя_бд>`.

             О том, как получить FQDN хоста, читайте в [инструкции](../managed-postgresql/operations/connect/fqdn.md).

           * **Имя пользователя** — имя пользователя в кластере Managed Service for PostgreSQL.
           * **Пароль** — пароль пользователя.

        1. Для генерации тестовых данных:

            * **Имя каталога** — `data`.
            * **Тип коннектора** — `TPC-H`.

    1. Нажмите кнопку **Создать**.
    1. Дождитесь, когда кластер будет готов к работе: его статус на панели Managed Service for Trino сменится на **Running**, а состояние — на **Alive**. Это может занять некоторое время.

{% endlist %}

## Подключитесь к кластеру Managed Service for Trino через Trino CLI {#connect-to-trino}

Если у вас еще нет интерфейса командной строки Trino, установите его по [инструкции на официальном сайте Trino](https://trino.io/docs/current/client/cli.html#installation).

Чтобы подключиться к кластеру Managed Service for Trino:

1. Если у вас еще нет CLI Yandex Cloud, [установите и инициализируйте его](../cli/quickstart.md#install).

1. Создайте [IAM-токен](../iam/concepts/authorization/iam-token.md) и поместите его в переменную окружения `TRINO_PASSWORD`:

   ```bash
   export TRINO_PASSWORD=$(yc iam create-token)
   ```

   IAM-токен, хранящийся в переменной `TRINO_PASSWORD`, служит паролем для подключения к кластеру Managed Service for Trino. Чтобы использовать его, укажите при подключении параметр `--password`.

1. Подключитесь к кластеру Managed Service for Trino.

   Если вы подключаетесь к кластеру Managed Service for Trino через [сервисное подключение](concepts/network.md#private-endpoint), то в качестве адреса хоста укажите `c-<идентификатор_кластера>.trino.pe.yandexcloud.net`.

   ```bash
   ./trino https://c-<идентификатор_кластера>.trino.yandexcloud.net --user iam --password
   ```

   Идентификатор кластера можно запросить со [списком кластеров в каталоге](operations/cluster-list.md#list-clusters).

## Отправьте запросы к кластеру Managed Service for PostgreSQL через Trino {#query-mpg-via-trino}

Выполните запросы в [открытом сеансе Trino CLI](#connect-to-trino). В запросах `test` — каталог для подключения к PostgreSQL, а `data` — каталог с тестовыми данными TPC-H.

1. Создайте в кластере Managed Service for PostgreSQL новую схему:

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

## Проверьте количество строк в Managed Service for PostgreSQL {#check-queries-in-psql}

[Подключитесь к PostgreSQL](../managed-postgresql/operations/connect/index.md) напрямую. Выберите базу данных, которую указали в URL каталога `test`. Выполните запрос без имени каталога Trino и сравните результат с ответом в Trino CLI.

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
* Ознакомьтесь с другими [способами подключения к кластеру Managed Service for Trino](operations/connect.md).