# Создание Data Lakehouse на {{ objstorage-full-name }} и {{ mtr-full-name }} с маскированием ПДн

В этом руководстве вы настроите хранилище данных (Data Lakehouse) на базе [{{ objstorage-full-name }}](../../storage/concepts/index.md) и [{{ mtr-full-name }}](../../managed-trino/concepts/index.md). Горячие заказы хранятся в [{{ mpg-full-name }}](../../managed-postgresql/concepts/index.md). Архивные данные переносятся в таблицы {{ IBRG }} через [REST Metastore](../../managed-trino/operations/catalog-create.md#iceberg-rest-metastore) на бакет {{ objstorage-name }} с серверным шифрованием ключом {{ kms-name }} (SSE-KMS).

{{ objstorage-name }} выполняет две роли:

* Хранилище данных с поддержкой ACID-транзакций (`lakehouse-data`). Это приватный версионированный бакет с [шифрованием {{ kms-name }}](../../storage/concepts/encryption.md) для файлов Parquet, манифестов и метаданных {{ IBRG }}. Аналитики не получают прямых прав на этот бакет.
* Хранилище промежуточных данных Exchange Manager (`trino-exchange`). Это отдельный бакет для [отказоустойчивого выполнения запросов](../../managed-trino/concepts/retry-policy.md#exchange-manager-storage) (Fault-Tolerant Execution, FTE, `retry_policy = TASK`). [Правило жизненного цикла](../../storage/concepts/lifecycles.md) удаляет временные объекты через сутки.

```mermaid
flowchart LR
    subgraph Personas["Сервисные аккаунты"]
        ADM["sa-trino-admin<br/>Полный SQL и 152-ФЗ DELETE<br/>Нет прямого доступа к бакету"]
        ETL["sa-trino-etl<br/>Тиринг и обслуживание<br/>Нет прямого доступа к бакету"]
        MSK["sa-trino-analyst-msk<br/>RLS MSK и маски ПДн<br/>Нет прямого доступа к бакету"]
    end

    subgraph VPC["VPC (10.42.0.0/24)"]
        TRINO["Managed Service for Trino<br/>c4-m16: 1 coord + 1 worker<br/>retry_policy=TASK и Resource Groups"]
        REST["Compute VM (2 vCPU / 4 ГБ)<br/>Apache Iceberg REST Catalog 1.10.1"]
        PG["Managed PostgreSQL 16<br/>shop_db (orders_hot)"]
    end

    subgraph S3KMS["Object Storage + KMS"]
        KMS["KMS AES-256<br/>encrypterDecrypter"]
        LH["Бакет lakehouse-data<br/>SSE-KMS и версионирование<br/>NoncurrentVersionExpiration"]
        EX["Бакет trino-exchange<br/>Промежуточные данные (FTE)<br/>Очистка раз в сутки"]
    end

    ADM -->|"IAM-токен"| TRINO
    ETL -->|"IAM-токен"| TRINO
    MSK -->|"IAM-токен"| TRINO
    TRINO -->|"JDBC (pg)"| PG
    TRINO -->|"REST URI (lakehouse)"| REST
    TRINO -->|"Имперсонация (sa-trino-cluster)"| LH
    TRINO -->|"Exchange Manager"| EX
    REST -->|"Регистрация warehouse"| LH
    LH --- KMS
```

Чтобы развернуть и проверить инфраструктуру, выполните следующие шаги:

1. [Подготовьте рабочую среду и изучите состав платных ресурсов](#before-you-begin).
1. [Подготовьте инфраструктуру с помощью {{ TF }}](#prepare-infra).
1. [Загрузите данные и выполните перенос архивных заказов](#tiering-and-federation).
1. [Проверьте фильтрацию на уровне строк, маскирование персональных данных и удаление по 152-ФЗ](#rls-masking-152fz).
1. [Сравните режимы SECURITY DEFINER и SECURITY INVOKER](#security-definer-vs-invoker).
1. [Проверьте отказоустойчивое выполнение и ресурсные группы](#fte-and-resource-groups).
1. [Проверьте откат снапшота, чтение исторических версий и очистку бакета](#timetravel-and-maintenance).
1. [Изучите ограничения и рекомендации по эксплуатации](#pitfalls).

Если созданные ресурсы больше не нужны, [очистите бакеты и удалите инфраструктуру](#clear-out).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

1. Скачайте исходный код примера из [репозитория](https://github.com/Santaniel0/yc-trino-iceberg-lakehouse/tree/v1.0.0) (или [архив проверенной версии](https://github.com/Santaniel0/yc-trino-iceberg-lakehouse/archive/refs/tags/v1.0.0.zip)) и перейдите в каталог проекта.

1. Установите на рабочей станции (Linux, macOS или WSL):
   * [{{ yandex-cloud }} CLI](../../cli/quickstart.md) (`yc`) с настроенным профилем и правами на создание ресурсов в каталоге.
   * [{{ TF }}](../../tutorials/infrastructure-management/terraform-quickstart.md) версии `1.6.0` или выше с провайдером `yandex-cloud/yandex` версии `0.220.0` или выше.
   * Клиенты `git`, `ssh`, `scp`, `aws` CLI и `trino` CLI (версии `468` или выше).
   * Python `3.10` или выше с пакетами `boto3`, `psycopg2-binary` и `trino` (для скриптов генерации, проверки и очистки).

{% note tip %}

Схема с тремя [сервисными аккаунтами](../../iam/concepts/users/service-accounts.md) (`sa-trino-admin`, `sa-trino-etl`, `sa-trino-analyst-msk`) и аутентификацией через `yc iam create-token --impersonate-service-account-id` работает в любом личном аккаунте {{ yandex-cloud }}. Создавать Cloud Organization и группы пользователей не требуется.

{% endnote %}

### Необходимые платные ресурсы {#paid-resources}

В стоимость тестовой инфраструктуры входят:

* Кластер {{ mtr-name }} конфигурации `c4-m16` (1 координатор и 1 воркер) — поминутная оплата вычислительных ресурсов ([тарифы {{ mtr-name }}](../../managed-trino/pricing.md)). В остановленном состоянии вычислительные узлы не тарифицируются.
* Кластер {{ mpg-name }} конфигурации `s3-c2-m8` с диском 20 ГБ ([тарифы {{ mpg-name }}](../../managed-postgresql/pricing.md)).
* Виртуальная машина {{ compute-name }} (2 vCPU, 4 ГБ RAM, диск 20 ГБ) для контейнера Apache Iceberg REST Catalog ([тарифы {{ compute-name }}](../../compute/pricing.md)).
* Два бакета {{ objstorage-name }}: хранение данных, операции и исходящий трафик ([тарифы {{ objstorage-name }}](../../storage/pricing.md)).
* Симметричный ключ {{ kms-name }} и операции шифрования ([тарифы {{ kms-name }}](../../kms/pricing.md)).
* Публичный IP-адрес виртуальной машины и NAT-шлюз {{ vpc-short-name }} ([тарифы {{ vpc-name }}](../../vpc/pricing.md)).

{% note info %}

В перерывах между шагами [останавливайте кластер {{ mtr-name }}](../../managed-trino/operations/cluster-stop.md), чтобы не оплачивать простой вычислительных узлов:

```bash
{{ yc-mdb-tr }} cluster stop <идентификатор_кластера>
```

{% endnote %}

## Подготовьте инфраструктуру {#prepare-infra}

Конфигурация {{ TF }} создает все ресурсы стенда, правила доступа `yandex_trino_access_control` и ресурсные группы `resource_groups_json`. К именам бакетов и сервисных аккаунтов {{ TF }} добавляет префикс `lh-trino-` (переменная `prefix`), а к именам бакетов — случайный шестнадцатеричный суффикс.

### Архитектурные решения безопасности и хранения {#infra-design}

* Сеть {{ vpc-short-name }}. Подсеть `10.42.0.0/24` не пересекается со служебным диапазоном {{ mtr-name }} (`{{ trino-service-address }}`). Подробнее см. в разделе [Требования к подсетям кластера](../../managed-trino/concepts/network.md#subnet-requirements). На подсеть с ВМ, имеющей публичный IP (`nat = true`), таблица маршрутизации через NAT-шлюз не навешивается, чтобы исключить асимметричную маршрутизацию входящего SSH.
* Роли для SSE-KMS. Сервисные аккаунты `sa-trino-cluster` и `sa-iceberg-catalog` получают на бакет данных роли [storage.editor](../../storage/security/index.md#storage-editor) и [storage.configurer](../../storage/security/index.md#storage-configurer), а на ключ {{ kms-name }} — [kms.keys.encrypterDecrypter](../../kms/security/index.md#kms-keys-encrypterDecrypter). Одной роли `storage.editor` для бакета с шифрованием недостаточно.
* Безопасное правило жизненного цикла для {{ IBRG }}. В версионированном бакете данных старые версии объектов удаляются через 14 дней (`noncurrent_version_expiration`), а незавершенные составные загрузки прерываются через 1 день (`abort_incomplete_multipart_upload_days = 1`). Текущие версии файлов {{ IBRG }} по возрасту удалять нельзя — это повредит активные снапшоты.
* Выделенный бакет `trino-exchange`. Бакет подключен в блоке `retry_policy` кластера `yandex_trino_cluster` (`policy = "TASK"`, `exchange_manager.s3.bucket`). Роль `storage.editor` назначена только `sa-trino-cluster`, а правило жизненного цикла удаляет временные файлы через сутки.
* Каталог метаданных Iceberg REST Catalog. На виртуальной машине в подсети `10.42.0.0/24` запускается контейнер `apache/iceberg-rest-fixture:1.10.1` (`http://10.42.0.10:8181`) с локальным хранилищем метаданных SQLite (`/var/lib/iceberg-rest/iceberg_catalog.db`) и доступом к бакету {{ objstorage-name }}.

Разделение прав доступа в {{ mtr-name }} настроено через `yandex_trino_access_control` с фильтрацией на уровне строк (Row-Level Security, RLS) и динамическим маскированием персональных данных (ПДн) по Федеральному закону № 152-ФЗ «О персональных данных» (152-ФЗ):

| Сервисный аккаунт | Роль на кластер | Права в {{ objstorage-name }} | Ресурсная группа | Доступ к таблицам |
| --- | --- | --- | --- | --- |
| `sa-trino-admin` | [managed-trino.user](../../managed-trino/security.md#managed-trino-user) | Нет | `global.etl_tiering` | Полные права, `GRANT_SELECT`, 152-ФЗ `DELETE`, `rollback_to_snapshot` |
| `sa-trino-etl` | `managed-trino.user` | Нет | `global.etl_tiering` | `SELECT`/`INSERT`/`DELETE`/`OWNERSHIP` на `lakehouse` без `GRANT_SELECT`; `SELECT`/`DELETE` на `pg.public.orders_hot` |
| `sa-trino-analyst-msk` | `managed-trino.user` | Нет | `global.adhoc_analysts` | Только `SELECT`, RLS `region = 'MSK'`, маскирование `customer_email` и `phone` |

### Маршрутизация ресурсных групп {#resource-groups-routing}

В параметре `resource_groups_json` ресурса `yandex_trino_cluster` настроены корневая группа `global` и две листовые группы ([Ресурсные группы](../../managed-trino/concepts/resource-groups.md#rg-tree)):

| Группа | Память (`softMemoryLimit`) | Параллелизм (`hardConcurrencyLimit`) | Очередь (`maxQueued`) | Квота CPU | Вес | Сервисные аккаунты и теги ([правила маршрутизации](../../managed-trino/concepts/resource-groups.md#rules)) |
| --- | --- | --- | --- | --- | --- | --- |
| `global.etl_tiering` | `70%` | `6` | `20` | Без жесткого лимита | `4` | `sa-trino-etl`, `sa-trino-admin`, запросы с тегом `etl` |
| `global.adhoc_analysts` | `25%` | `2` | `10` | `soft: 30s`, `hard: 1m` | `1` | `sa-trino-analyst-msk` и остальные интерактивные запросы |

### Разверните инфраструктуру в {{ TF }} {#terraform-deploy}

Все команды в этом разделе выполняются на рабочей станции из корня репозитория.

1. Создайте файл переменных {{ TF }} из примера:

   ```bash
   cp infra/terraform.tfvars.example infra/terraform.tfvars
   ```

   Укажите в `infra/terraform.tfvars` ваши `cloud_id`, `folder_id` и ограничьте `ssh_allowed_cidrs` вашим публичным IP-адресом в формате `["<ваш_IP>/32"]`.

{% note warning %}

Не оставляйте правило `0.0.0.0/0` для порта SSH (`22`) в `ssh_allowed_cidrs` в рабочей среде. Используйте точный адрес `<ваш_IP>/32`, bastion-хост или VPN. Храните `terraform.tfstate` вне папок облачной синхронизации и удаляйте файл плана `tfplan` сразу после применения.

{% endnote %}

1. Инициализируйте {{ TF }}, проверьте план и разверните ресурсы:

   ```bash
   terraform -chdir=infra init
   terraform -chdir=infra validate
   terraform -chdir=infra plan -out tfplan
   terraform -chdir=infra apply tfplan
   rm -f infra/tfplan
   ```

   Операции над кластером {{ mtr-name }} (`yandex_trino_catalog.pg`, `yandex_trino_cluster_iam_binding.users`, `yandex_trino_catalog.lakehouse`) в конфигурации сериализованы через `depends_on`, чтобы API не возвращал ошибку конфликта параллельных операций (`FailedPrecondition: conflicting operation detected`).

1. Сохраните выходные переменные {{ TF }} в текущей оболочке:

   ```bash
   export TRINO_CLUSTER_ID=$(terraform -chdir=infra output -raw trino_cluster_id)
   export TRINO_URL=$(terraform -chdir=infra output -raw trino_coordinator_url)
   export LAKEHOUSE_BUCKET=$(terraform -chdir=infra output -raw lakehouse_bucket)
   export TRINO_EXCHANGE_BUCKET=$(terraform -chdir=infra output -raw trino_exchange_bucket)
   export PG_HOST=$(terraform -chdir=infra output -raw pg_host)
   export PG_PASS=$(terraform -chdir=infra output -raw pg_shop_password)
   export VM_IP=$(terraform -chdir=infra output -raw rest_catalog_vm_public_ip)
   export SA_TRINO_ADMIN_ID=$(terraform -chdir=infra output -raw sa_trino_admin_id)
   export SA_TRINO_ETL_ID=$(terraform -chdir=infra output -raw sa_trino_etl_id)
   export SA_TRINO_ANALYST_MSK_ID=$(terraform -chdir=infra output -raw sa_trino_analyst_msk_id)
   ```

1. Проверьте, что REST Catalog на виртуальной машине запущен и отвечает на `/v1/config`:

   ```bash
   ssh ubuntu@"$VM_IP" "curl -fsS http://127.0.0.1:8181/v1/config | jq ."
   ```

{% note warning %}

Кластер {{ mtr-name }} обращается к REST Catalog внутри приватной {{ vpc-short-name }} по адресу `http://10.42.0.10:8181`. JVM кластера {{ mtr-name }} не доверяет самоподписанным сертификатам. Чтобы включить TLS до REST Catalog, выпустите сертификат от публичного или корпоративного УЦ, передайте корневой сертификат в `rest_catalog_ca_pem` (`tls.trusted_certificates` кластера) и переключите `local.rest_catalog_scheme` на `https`. Не отключайте проверку TLS-сертификатов.

{% endnote %}

### Получите краткоживущие токены сервисных аккаунтов {#sa-tokens}

Чтобы [подключиться к кластеру {{ mtr-name }}](../../managed-trino/operations/connect.md), укажите имя пользователя `iam` и передайте [IAM-токен](../../iam/concepts/authorization/iam-token.md) вместо пароля (HTTP Basic Auth: `BasicAuthentication("iam", iam_token)` в Python-клиенте или `--user iam --password` в `trino` CLI). Получите токены трех ролей через [имперсонацию сервисных аккаунтов](../../iam/operations/iam-token/create-for-sa.md):

```bash
export TOKEN_ADMIN=$(yc iam create-token --impersonate-service-account-id "$SA_TRINO_ADMIN_ID")
export TOKEN_ETL=$(yc iam create-token --impersonate-service-account-id "$SA_TRINO_ETL_ID")
export TOKEN_ANALYST=$(yc iam create-token --impersonate-service-account-id "$SA_TRINO_ANALYST_MSK_ID")
```

## Загрузите данные и выполните тиринг {#tiering-and-federation}

На этом шаге вы загрузите тестовые заказы в {{ mpg-name }}, перенесете архивную часть в таблицу {{ IBRG }} (горяче-холодный тиринг) и проверите план объединенного запроса к обоим источникам.

1. Скопируйте SQL-скрипты и генератор данных на виртуальную машину внутри {{ vpc-short-name }}, так как кластер {{ mpg-name }} доступен только по приватной сети:

   ```bash
   scp -r sql scripts ubuntu@"$VM_IP":~/
   ```

1. Установите на виртуальной машине клиент `psql` и драйвер `python3-psycopg2`, создайте таблицу `public.orders_hot` и загрузите тестовые заказы (передавайте пароль через переменные окружения, а не в аргументах командной строки):

   ```bash
   ssh ubuntu@"$VM_IP" "
     sudo apt-get update -qq && sudo apt-get install -y -qq postgresql-client python3-psycopg2 && \
     PGPASSWORD='$PG_PASS' psql \
       'host=$PG_HOST port=6432 dbname=shop_db user=shop_user sslmode=verify-full sslrootcert=/etc/iceberg-rest/certs/yandex-root-ca.crt' \
       -f ~/sql/01_pg_seed.sql && \
     PGPASSWORD='$PG_PASS' \
     PG_DSN='postgresql://shop_user@${PG_HOST}:6432/shop_db?sslmode=verify-full&sslrootcert=/etc/iceberg-rest/certs/yandex-root-ca.crt' \
       python3 ~/scripts/generate_orders.py --rows 250000 --seed 42 --truncate
   "
   ```

   Генератор всегда создает 8 детерминированных заказов клиента `customer_id = 420001` (регион `MSK`, `ivan.petrov@example.ru`, `+79161234567`): 5 в архивном окне до `2026-11-01` и 3 в горячем окне. Для ускоренного тестового прогона можно указать `--rows 5000`.

1. На рабочей станции от имени `sa-trino-etl` создайте схемы, партиционированную таблицу `lakehouse.archive.orders_cold` и перенесите архивные заказы в {{ IBRG }}:

   ```bash
   TRINO_PASSWORD="$TOKEN_ETL" trino "$TRINO_URL" \
     --user iam --password --client-tags etl \
     -f sql/02_iceberg_tiering.sql
   ```

1. Создайте объединенное представление `lakehouse.analytics.orders_unified` в режиме `SECURITY INVOKER` и демонстрационное представление `orders_unified_definer_demo` в режиме `SECURITY DEFINER`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ETL" trino "$TRINO_URL" \
     --user iam --password --client-tags etl \
     -f sql/03_federated_views.sql
   ```

   {% cut "Ключевой фрагмент sql/03_federated_views.sql" %}

   ```sql
   CREATE OR REPLACE VIEW lakehouse.analytics.orders_unified
   SECURITY INVOKER AS
   SELECT
       order_id, customer_id, customer_email, phone, region, status,
       CAST(amount AS DECIMAL(12, 2))   AS amount,
       CAST(created_at AS TIMESTAMP(6)) AS created_at,
       'hot_pg'                         AS storage_layer
   FROM pg.public.orders_hot
   UNION ALL
   SELECT
       order_id, customer_id, customer_email, phone, region, status,
       amount, created_at, 'cold_iceberg' AS storage_layer
   FROM lakehouse.archive.orders_cold;
   ```

   {% endcut %}

1. Проверьте вывод `EXPLAIN (TYPE DISTRIBUTED)` в конце `sql/03_federated_views.sql`:
   * В ветке каталога `lakehouse` {{ TR }} читает только партиции с `month(created_at) >= 2026-09` и `region = 'MSK'` (отсечение партиций — partition pruning в {{ IBRG }}).
   * В ветке каталога `pg` фильтры `region = 'MSK'` и `created_at >= TIMESTAMP '2026-09-01 ...'` передаются напрямую в `TableScan` {{ PG }} (проталкивание предикатов — predicate pushdown).

## Проверьте RLS, маскирование ПДн и удаление по 152-ФЗ {#rls-masking-152fz}

На этом шаге вы проверите изоляцию доступа. Аналитик увидит только свой регион с замаскированными персональными данными, но не сможет удалять строки или читать бакет напрямую. Администратор сохранит полный доступ и сможет точечно удалить данные клиента по 152-ФЗ.

### Проверьте ограничения доступа аналитика {#analyst-checks}

1. Проверьте идентификатор сессии ([Проверка пользователя и групп](../../managed-trino/concepts/access-control.md#check-identity)) и прочитайте объединенное представление от имени `sa-trino-analyst-msk`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ANALYST" trino "$TRINO_URL" --user iam --password --execute "
     SELECT current_user;
     SELECT storage_layer, order_id, customer_email, phone, region
     FROM lakehouse.analytics.orders_unified
     WHERE customer_id = 420001
     ORDER BY order_id
     LIMIT 5;
   "
   ```

   Ожидаемый результат: `current_user` совпадает с `SA_TRINO_ANALYST_MSK_ID`. В выборке возвращаются строки обоих слоев, при этом `customer_email` отображается как `iv***@example.ru`, а `phone` — как `+7916*****67`.

   В правилах `yandex_trino_access_control` маска телефона задана через символьный класс `[+]` (`regexp_replace(phone, '([+]7[0-9]{3})[0-9]{5}([0-9]{2})', '$1*****$2')`), поскольку в ANSI SQL {{ TR }} обратный слеш внутри одиночных кавычек не экранируется.

1. Попробуйте обойти ограничения через SQL:

   ```bash
   # Чтение чужого региона возвращает 0 строк:
   TRINO_PASSWORD="$TOKEN_ANALYST" trino "$TRINO_URL" --user iam --password --execute \
     "SELECT count(*) FROM lakehouse.analytics.orders_unified WHERE region = 'SPB';"

   # Удаление завершается ошибкой PERMISSION_DENIED:
   TRINO_PASSWORD="$TOKEN_ANALYST" trino "$TRINO_URL" --user iam --password --execute \
     "DELETE FROM lakehouse.archive.orders_cold WHERE customer_id = 420001;"
   ```

   Ожидаемый результат: запрос по региону `SPB` возвращает `0`, а `DELETE` завершается ошибкой `PERMISSION_DENIED: Access Denied: Cannot delete from table lakehouse.archive.orders_cold`.

1. Попробуйте обойти маскирование прямым обращением к бакету {{ objstorage-name }} от имени `sa-trino-analyst-msk`:

   ```bash
   AWS_ACCESS_KEY_ID=$(terraform -chdir=infra output -raw analyst_probe_access_key) \
   AWS_SECRET_ACCESS_KEY=$(terraform -chdir=infra output -raw analyst_probe_secret_key) \
   aws --endpoint-url=https://storage.yandexcloud.net s3 ls "s3://${LAKEHOUSE_BUCKET}/"
   ```

   Ожидаемый результат: `An error occurred (AccessDenied) when calling the ListObjectsV2 operation` (HTTP `403`).

### Удалите данные клиента по 152-ФЗ от имени администратора {#admin-152fz}

1. От имени `sa-trino-admin` удалите записи клиента `customer_id = 420001` из обоих слоев и проверьте историю снапшотов:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute '
     DELETE FROM lakehouse.archive.orders_cold WHERE customer_id = 420001;
     DELETE FROM pg.public.orders_hot WHERE customer_id = 420001;
     SELECT count(*) AS remaining_rows
     FROM lakehouse.analytics.orders_unified
     WHERE customer_id = 420001;
     SELECT
       snapshot_id,
       committed_at,
       operation,
       element_at(summary, '\''added-records'\'')          AS added_records,
       element_at(summary, '\''deleted-records'\'')        AS deleted_records,
       element_at(summary, '\''added-position-deletes'\'') AS added_position_deletes
     FROM lakehouse.archive."orders_cold$snapshots"
     ORDER BY committed_at DESC
     LIMIT 3;
   '
   ```

   Ожидаемый результат: `remaining_rows = 0`. В метаданных `orders_cold$snapshots` появляется новый снапшот с файлом точечных удалений (position-delete) в бакете данных — полная перезапись Parquet-файлов таблицы не требуется.

## Сравните режимы SECURITY DEFINER и SECURITY INVOKER {#security-definer-vs-invoker}

Сравните два режима проверки прав представлений ([Доступ к представлениям](../../managed-trino/concepts/access-control.md#views)).

1. Выполните запрос от имени `sa-trino-analyst-msk` к представлению `orders_unified_definer_demo`, созданному `sa-trino-etl` в режиме `SECURITY DEFINER`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ANALYST" trino "$TRINO_URL" --user iam --password --execute \
     "SELECT count(*) FROM lakehouse.analytics.orders_unified_definer_demo;"
   ```

   Запрос завершится ошибкой `PERMISSION_DENIED: View owner does not have sufficient privileges`. В режиме `SECURITY DEFINER` {{ TR }} проверяет, есть ли у владельца представления привилегия `GRANT_SELECT` на исходные таблицы и доступ `ALL` к их каталогам. У `sa-trino-etl` права `GRANT_SELECT` нет.

1. Сравните с представлением `lakehouse.analytics.orders_unified`, которое работает в режиме `SECURITY INVOKER`. В этом режиме запрос аналитика выполняется успешно: {{ TR }} применяет фильтр `region = 'MSK'` и маски ПДн из правил обеих исходных таблиц.

{% note warning %}

У режима `SECURITY DEFINER` в {{ mtr-name }} есть две особенности:

* Риск утечки ПДн. Если представление `SECURITY DEFINER` создал администратор с правом `GRANT_SELECT`, {{ TR }} проверит доступ от его имени. Когда правила `filter` и `columns.mask` заданы только на исходных таблицах, аналитик получит немаскированные данные по всем регионам.
* Ограничение с IAM-группами. При использовании Cloud Organization в режиме `SECURITY DEFINER` группы владельца представления не учитываются при проверке доступа к таблицам-источникам. Если доступ выдан владельцу только через параметр `groups`, чтение завершится ошибкой `Access Denied` даже у самого владельца.

Для объединенных витрин с RLS и маскированием всегда указывайте `SECURITY INVOKER`.

{% endnote %}

## Проверьте отказоустойчивое выполнение и ресурсные группы {#fte-and-resource-groups}

На этом шаге вы подтвердите работу режима `retry_policy = TASK` с бакетом `trino-exchange`, воспроизведете диагностику потери прав Exchange Manager и проверите распределение запросов по ресурсным группам.

### Проверьте бакет для промежуточных данных и отзыв прав {#fte-exchange-check}

1. Запустите ресурсоемкий аналитический запрос с двойным `JOIN` и агрегацией из `sql/06_fte_exchange_test.sql` от имени `sa-trino-etl` (с ограниченной памятью сессии `query_max_memory = '512MB'`):

   ```bash
   TRINO_PASSWORD="$TOKEN_ETL" trino "$TRINO_URL" \
     --user iam --password --client-tags etl \
     -f sql/06_fte_exchange_test.sql
   ```

1. Во время выполнения запроса в параллельном терминале (со статическим ключом оператора, имеющим роль `storage.viewer` на `trino-exchange`) проверьте появление временных объектов Exchange Manager:

   ```bash
   aws --endpoint-url=https://storage.yandexcloud.net s3 ls "s3://${TRINO_EXCHANGE_BUCKET}/" --recursive
   ```

1. Смоделируйте ошибку конфигурации прав — отзовите роль `storage.editor` у `sa-trino-cluster` на бакет `trino-exchange`:

   ```bash
   yc storage bucket remove-access-binding "$TRINO_EXCHANGE_BUCKET" \
     --role storage.editor \
     --subject "serviceAccount:$(terraform -chdir=infra output -raw sa_trino_cluster_id)"
   ```

1. Повторите запуск `sql/06_fte_exchange_test.sql` и убедитесь, что запрос завершается ошибкой записи в Exchange Manager (детали доступны в [логах кластера {{ mtr-name }}](../../managed-trino/operations/cluster-logs.md)).

1. Верните роль командой `terraform -chdir=infra apply` и снова выполните `sql/06_fte_exchange_test.sql` — запрос снова завершится успешно.

### Проверьте изоляцию ресурсных групп {#rg-isolation-check}

1. Запустите одновременно интерактивный (ad-hoc) запрос от `sa-trino-analyst-msk` и ETL-запрос от `sa-trino-etl`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ANALYST" trino "$TRINO_URL" --user iam --password --execute "
     SELECT date_trunc('day', created_at) AS d, status, count(*), sum(amount)
     FROM lakehouse.analytics.orders_unified
     GROUP BY 1, 2
     ORDER BY 1 DESC;
   " &

   TRINO_PASSWORD="$TOKEN_ETL" trino "$TRINO_URL" \
     --user iam --password --client-tags etl \
     -f sql/06_fte_exchange_test.sql

   wait
   ```

1. Проверьте распределение запросов по группам в системной таблице `system.runtime.queries`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute '
     SELECT query_id, "user", state, resource_group_id
     FROM system.runtime.queries
     ORDER BY created DESC
     LIMIT 10;
   '
   ```

   Ожидаемый результат: запросы `sa-trino-etl` попадают в группу `global.etl_tiering`, а запросы `sa-trino-analyst-msk` — в `global.adhoc_analysts`. Квоты `25%` памяти и `hardCpuLimit = 1m` ограничивают аналитические запросы и не дают им замедлять ETL.

## Проверьте откат снапшота, Time Travel и очистку бакета {#timetravel-and-maintenance}

На этом шаге вы восстановите таблицу после ошибочного массового `DELETE` без перезаписи файлов данных, прочитаете исторический снапшот (Time Travel) и выполните безопасное обслуживание таблицы {{ IBRG }}.

1. Выведите полную историю снапшотов `lakehouse.archive.orders_cold` по возрастанию времени:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute '
     SELECT
       snapshot_id,
       committed_at,
       operation,
       element_at(summary, '\''added-records'\'')          AS added_records,
       element_at(summary, '\''deleted-records'\'')        AS deleted_records,
       element_at(summary, '\''added-position-deletes'\'') AS added_position_deletes
     FROM lakehouse.archive."orders_cold$snapshots"
     ORDER BY committed_at ASC;
   '
   ```

   Сохраните два идентификатора:
   * `<идентификатор_снапшота_до_удаления>` — первый снапшот с `operation = 'append'`, созданный до удаления клиента `420001`.
   * `<идентификатор_снапшота>` — последний актуальный снапшот перед моделированием ошибочного массового удаления.

1. Смоделируйте ошибочное удаление всех архивных заказов региона `SPB` и откатите таблицу переключением указателя метаданных на `<идентификатор_снапшота>`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute "
     DELETE FROM lakehouse.archive.orders_cold WHERE region = 'SPB';
     SELECT count(*) AS after_mistake FROM lakehouse.archive.orders_cold;
   "

   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute "
     CALL lakehouse.system.rollback_to_snapshot('archive', 'orders_cold', <идентификатор_снапшота>);
     SELECT count(*) AS after_rollback FROM lakehouse.archive.orders_cold;
   "
   ```

   Ожидаемый результат: количество строк возвращается к значению до ошибочного удаления без восстановления резервных копий.

1. Прочитайте историческое состояние таблицы до удаления клиента `420001`, подставив `<идентификатор_снапшота_до_удаления>`:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute "
     SELECT count(*) AS subject_before_delete
     FROM lakehouse.archive.orders_cold FOR VERSION AS OF <идентификатор_снапшота_до_удаления>
     WHERE customer_id = 420001;
   "
   ```

   Ожидаемый результат: возвращается исходное число архивных заказов клиента `420001`.

1. Выполните плановое уплотнение файлов и очистку устаревших снапшотов и потерянных (orphan) файлов в бакете {{ objstorage-name }}:

   ```bash
   TRINO_PASSWORD="$TOKEN_ADMIN" trino "$TRINO_URL" --user iam --password --execute "
     ALTER TABLE lakehouse.archive.orders_cold EXECUTE optimize;
     ALTER TABLE lakehouse.archive.orders_cold EXECUTE expire_snapshots(retention_threshold => '7d');
     ALTER TABLE lakehouse.archive.orders_cold EXECUTE remove_orphan_files(retention_threshold => '7d');
   "
   ```

## Ограничения и рекомендации по эксплуатации {#pitfalls}

### Права SSE-KMS и жизненный цикл бакета

Для работы {{ mtr-name }} и REST Catalog с зашифрованным бакетом данных требуются роли `storage.editor`, `storage.configurer` на бакет и `kms.keys.encrypterDecrypter` на ключ {{ kms-name }} (подробнее см. [имперсонация в {{ mtr-name }}](../../managed-trino/concepts/impersonation.md)). Не настраивайте правило `Expiration` по возрасту для текущих версий бакета {{ IBRG }} — это разрушает журнал метаданных таблицы. Используйте в {{ objstorage-name }} только `NoncurrentVersionExpiration`, а устаревшие файлы удаляйте процедурами `expire_snapshots` и `remove_orphan_files`.

### Особенности API {{ mtr-name }} и синтаксиса SQL

* Список допустимых параметров `iceberg.additional_properties` в {{ mtr-name }} ограничен белым списком. Параметр `iceberg.rest-catalog.warehouse = "lakehouse"` разрешен, а `iceberg.expire-snapshots.min-retention`, `iceberg.remove-orphan-files.min-retention` и `iceberg.rest-catalog.vended-credentials-enabled` отклоняются API (`non-whitelisted`). Поэтому в процедурах обслуживания используется стандартный порог `7d`.
* В системной таблице `"orders_cold$snapshots"` обращайтесь к полям карты `summary` через `element_at(summary, 'deleted-records')`. Оператор `summary['deleted-records']` возвращает ошибку `Key not present in map`, если ключ отсутствует в конкретном снапшоте.
* В регулярных выражениях для `columns.mask` в ANSI SQL {{ TR }} используйте `[+]` вместо `\\+` для экранирования знака плюс в телефонных номерах.
* В {{ TF }} сериализуйте `yandex_trino_catalog` и `yandex_trino_cluster_iam_binding` через `depends_on` и задавайте `iceberg.metastore.rest_uri` статической строкой.
* Блок `logging` в `yandex_trino_cluster` в конфигурации не задается из-за расхождения состояния провайдера {{ TF }}. Если вы включаете выгрузку логов в {{ cloud-logging-full-name }} отдельно, учитывайте тарифы хранения логов.

### Границы тестовой конфигурации для промышленного внедрения

* Контейнер `apache/iceberg-rest-fixture:1.10.1` запущен по HTTP без аутентификации внутри подсети `10.42.0.0/24` и хранит состояние каталога в SQLite. Для промышленной эксплуатации перенесите REST Catalog на отказоустойчивое хранилище метаданных ({{ mpg-name }}), включите HTTPS с доверенным УЦ (`rest_catalog_ca_pem`) и аутентификацию, а порт `8181` ограничьте группой безопасности кластера {{ mtr-name }}.
* В тестовом стенде секреты хранятся в локальном файле состояния {{ TF }} и `user-data` ВМ. В рабочей среде используйте удаленный зашифрованный backend {{ TF }} и [{{ lockbox-full-name }}](../../lockbox/concepts/index.md).
* Кластер {{ mtr-name }} развернут с одним воркером (`trino_worker_count = 1`), а {{ mpg-name }} и ВМ REST Catalog — в одной зоне доступности без `deletion_protection`. Такая топология подтверждает запись промежуточных буферов в бакет Exchange Manager (`retry_policy = TASK`), но для проверки перезапуска задач при отказе воркера потребуется кластер минимум с двумя воркерами.

## Контрольные замеры на тестовой конфигурации {#verification-results}

Ниже приведены фактические результаты проверки описанной конфигурации в {{ yandex-cloud }} (зона `ru-central1-a`, {{ mtr-name }} `483` `c4-m16`, {{ mpg-name }} 16 `s3-c2-m8`, `apache/iceberg-rest-fixture:1.10.1`, тестовый набор 5 000 заказов):

| Сценарий проверки | Наблюдаемый результат | Фактический замер |
| --- | --- | --- |
| Тиринг `pg -> lakehouse` и объединенный SQL | Перенос архивных заказов в {{ IBRG }} (SSE-KMS), `EXPLAIN` подтвердил partition pruning по `region = 'MSK'` | `3 500` архивных и `1 500` горячих строк за `21.13 с`; `orders_unified` вернул `[cold: 3500, hot: 1500]` |
| RLS, маскирование ПДн и 152-ФЗ `DELETE` | `sa-trino-analyst-msk` видит только регион `MSK` с масками `customer_email` и `phone`; администратор удалил записи клиента `420001` | `1 250` строк у аналитика (`iv***@example.ru`, `+7916*****04`); после `DELETE` осталось `0` строк |
| Защита от обхода через {{ objstorage-name }} и SQL | Прямой `ListObjectsV2`, запрос по региону `SPB` и `DELETE` от аналитика заблокированы | `403 AccessDenied` в {{ objstorage-name }}; `0` строк для `SPB`; `PERMISSION_DENIED` на `DELETE` |
| `SECURITY DEFINER` и `SECURITY INVOKER` | Чтение `orders_unified_definer_demo` отклонено; `orders_unified` применил RLS и маски | `PERMISSION_DENIED: View owner does not have sufficient privileges` vs `1 250` замаскированных строк |
| Time Travel и откат ошибочного `DELETE` | После массового `DELETE` (`3 498 -> 1 749` строк) исторический запрос вернул все строки; `rollback_to_snapshot` восстановил таблицу | `3 498` строк через `FOR VERSION AS OF`; откат выполнен за `0.52 с` |
| FTE (`retry_policy = TASK`) и ресурсные группы | Самосоединение `orders_cold` по 4 регионам выполнено в режиме `TASK`; запросы разведены по группам | `2.44 с`; `sa-trino-etl` → `global.etl_tiering`, `sa-trino-analyst-msk` → `global.adhoc_analysts` |
| Очистка и удаление ресурсов | Версии, маркеры удаления и составные загрузки очищены перед `terraform destroy` | `0` остаточных ресурсов после удаления |

## Удалите созданные ресурсы {#clear-out}

Версионированный бакет данных нельзя удалить через {{ TF }}, пока в нем остаются старые версии объектов и маркеры удаления ([Версионирование](../../storage/concepts/versioning.md)).

1. Остановите кластер {{ mtr-name }}, чтобы сразу остановить тарификацию вычислительных узлов, и дождитесь завершения операции:

   ```bash
   {{ yc-mdb-tr }} cluster stop "$TRINO_CLUSTER_ID"
   ```

1. Экспортируйте статические ключи доступа сервисного аккаунта с правами администратора бакетов (`storage.admin` и `kms.keys.encrypterDecrypter` на ключ {{ kms-name }}) и очистите все версии объектов, маркеры удаления и незавершенные составные загрузки:

   ```bash
   export AWS_ACCESS_KEY_ID="<идентификатор_статического_ключа>"
   export AWS_SECRET_ACCESS_KEY="<секретный_ключ>"

   python3 scripts/cleanup_buckets.py \
     --bucket "$LAKEHOUSE_BUCKET" \
     --bucket "$TRINO_EXCHANGE_BUCKET"
   ```

1. Удалите инфраструктуру {{ TF }} из корня репозитория и убедитесь, что в каталоге не осталось платных ресурсов:

   ```bash
   terraform -chdir=infra destroy
   {{ yc-mdb-tr }} cluster list
   yc managed-postgresql cluster list
   yc compute instance list
   yc storage bucket list
   yc kms symmetric-key list
   yc vpc gateway list
   ```
