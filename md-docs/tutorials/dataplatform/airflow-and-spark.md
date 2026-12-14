[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Построение Data Platform](index.md) > Managed Service for Apache Spark™ > Интеграция Managed Service for Apache Spark™ и Managed Service for Apache Airflow™ > Автоматизация работы с таблицами в Managed Service for Apache Spark™ с помощью Managed Service for Apache Airflow™

# Автоматизация работы с таблицами в Yandex Managed Service for Apache Spark™ с помощью Yandex Managed Service for Apache Airflow™

# Автоматизация работы с таблицами в Yandex Managed Service for Apache Spark™ с помощью Yandex Managed Service for Apache Airflow™


С помощью кластера Yandex Managed Service for Apache Airflow™ можно автоматизировать работу с [сервисом Yandex Managed Service for Apache Spark™](../../managed-spark/index.md), включая создание кластеров Yandex Managed Service for Apache Spark™, запуск заданий и другие операции. Для этого создайте DAG — [направленный ациклический граф задач](../../managed-airflow/concepts/index.md) (DAG). Используя DAG, кластер Apache Airflow™ автоматически выполнит все необходимые действия по работе с Yandex Managed Service for Apache Spark™.

В этом руководстве показан пример использования DAG, включающего в себя:
1. Создание кластера Yandex Managed Service for Apache Spark™, подключенного к [Yandex Object Storage](../../storage/concepts/index.md) и [Apache Hive™ Metastore](../../metadata-hub/concepts/metastore.md).
1. Запуск PySpark-задания: создание таблицы в бакете Object Storage.
1. Удаление кластера Yandex Managed Service for Apache Spark™.

Чтобы реализовать описанный пример:

1. [Перед началом работы](#before-you-begin).
1. [Подготовьте инфраструктуру](#infra).
1. [Подготовьте PySpark-задание](#prepare-a-job).
1. [Подготовьте и запустите DAG-файл](#dag).
1. [Проверьте результат](#check-out).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

{% note info %}

В этом примере Managed Service for Apache Airflow™ отвечает за оркестрацию, Yandex Managed Service for Apache Spark™ выполняет задание, Object Storage хранит данные таблицы, а Apache Hive™ Metastore — ее метаданные. Для знакомства с интеграцией сервисов можно начать с руководства [Запуск простого PySpark-задания с помощью Yandex Managed Service for Apache Airflow™](../../managed-spark/tutorials/airflow-spark-min.md), в котором задание создает данные в памяти и выводит результат в лог.

{% endnote %}


## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md) и [привяжите](../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

* Кластер Managed Service for Apache Airflow™: вычислительные ресурсы компонентов кластера ([тарифы Managed Service for Apache Airflow™](../../managed-airflow/pricing.md)).
* Кластер Apache Hive™ Metastore: вычислительные ресурсы компонентов кластера ([тарифы Yandex MetaData Hub](../../metadata-hub/pricing.md#metastore)).
* Бакеты Object Storage: использование хранилища и выполнение операций с данными ([тарифы Object Storage](../../storage/pricing.md)).
* Сервис Yandex Monium: объем записываемых логов ([тарифы Monium](../../monium/pricing.md)).


## Подготовьте инфраструктуру {#infra}

В примере ниже рассматривается два сценария. Выберите наиболее подходящий:

* **Высокий уровень безопасности**. Такой сценарий рекомендуемый, так как в нем соблюдается [принцип минимальных привилегий](../../iam/best-practices/using-iam-securely.md#restrict-access). Сценарий включает в себя следующие особенности:

   * Права доступа разделяются между сервисными аккаунтами. Для каждого кластера вы создаете отдельный сервисный аккаунт и назначаете ему роли, необходимые только для работы кластера этого аккаунта.
   * Используется несколько бакетов для разных задач, различные данные хранятся в разных бакетах. Например, DAG загружается в один бакет, а результаты выполнения PySpark-задания записываются в другой бакет.
   * Настроены группы безопасности. Вы ограничиваете трафик, и в результате доступ получают только разрешенные ресурсы.

* **Упрощенная настройка**. Предусматривает более низкий уровень безопасности:

   * Используется один сервисный аккаунт, который обладает большими привилегиями, чем необходимо.
   * Все данные хранятся только в одном бакете, но в разных папках.
   * Группы безопасности не настраиваются.

{% list tabs group=instructions %}

- Высокий уровень безопасности

  Подготовьте инфраструктуру:

  1. [Создайте сервисные аккаунты](../../iam/operations/sa/create.md) со следующими ролями:

     #|
     || **Сервисный аккаунт** | **Его роли** ||
     || `airflow-agent` для кластера Apache Airflow™. |
     * [managed-airflow.integrationProvider](../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер Apache Airflow™ мог [взаимодействовать с другими ресурсами](../../managed-airflow/concepts/impersonation.md).
     * [managed-spark.editor](../../iam/roles-reference.md#managed-spark-editor) — чтобы управлять кластером Yandex Managed Service for Apache Spark™ из DAG.
     * [iam.serviceAccounts.user](../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы указать сервисный аккаунт `spark-agent` при создании кластера Yandex Managed Service for Apache Spark™.
     * [vpc.user](../../iam/roles-reference.md#vpc-user) — чтобы в кластере Apache Airflow™ использовать [подсеть Yandex Virtual Private Cloud](../../vpc/concepts/network.md#subnet).
     * [monium.logs.reader](../../iam/roles-reference.md#monium-logs-reader) — чтобы получать логи задания из Monium с помощью `get_job_log`.
     * [mdb.viewer](../../iam/roles-reference.md#mdb-viewer) — чтобы получать статусы операций.
     * [managed-metastore.viewer](../../iam/roles-reference.md#managed-metastore-viewer) — чтобы просматривать информацию о кластерах Apache Hive™ Metastore. ||
     || `metastore-agent` для кластера Apache Hive™ Metastore. |
     * [managed-metastore.integrationProvider](../../iam/roles-reference.md#managed-metastore-integrationProvider) — чтобы кластер Apache Hive™ Metastore мог [взаимодействовать с другими ресурсами](../../metadata-hub/concepts/metastore-impersonation.md). ||
     || `spark-agent` для кластера Yandex Managed Service for Apache Spark™. |
     * [managed-spark.integrationProvider](../../iam/roles-reference.md#managed-spark-integrationProvider) — чтобы кластер Yandex Managed Service for Apache Spark™ мог взаимодействовать с другими ресурсами. ||
     |#

  1. [Создайте бакеты](../../storage/operations/buckets/create.md):

     * `<бакет_для_исходного_кода_Airflow_DAG>`.
     * `<бакет_для_исходного_кода_PySpark_задания>`.
     * `<бакет_для_выходных_данных_PySpark_задания>`.

     Бакетов нужно несколько, так как на них назначаются различные права доступа.

  1. [Предоставьте разрешения](../../storage/operations/buckets/edit-acl.md) на следующие бакеты:

     * `<бакет_для_исходного_кода_Airflow_DAG>` — разрешение `READ` для сервисного аккаунта `airflow-agent`.
     * `<бакет_для_исходного_кода_PySpark_задания>` — разрешение `READ` для сервисного аккаунта `spark-agent`.
     * `<бакет_для_выходных_данных_PySpark_задания>` — разрешение `READ и WRITE` для сервисных аккаунтов `spark-agent` и `metastore-agent`.

  1. [Создайте облачную сеть](../../vpc/operations/network-create.md) с именем `datalake-network`.

     Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../overview/concepts/geo-scope.md).

  1. Для кластера Apache Hive™ Metastore [создайте группу безопасности](../../vpc/operations/security-group-create.md) `metastore-sg` в сети `datalake-network`. Добавьте в группу следующие правила:

     * Для входящего трафика от клиентов:

        * **Направление трафика** — `Входящий`.
        * **Диапазон портов** — `30000-32767`.
        * **Протокол** — `Любой`.
        * **Источник** — `Диапазон адресов`.
        * **IPv4 CIDR** — `0.0.0.0/0`.

     * Для входящего трафика от балансировщика:

        * **Направление трафика** — `Входящий`.
        * **Диапазон портов** — `10256`.
        * **Протокол** — `Любой`.
        * **Источник** — `Проверки состояния балансировщика`.

  1. Для кластера Apache Airflow™ создайте группу безопасности `airflow-sg` в сети `datalake-network`. Добавьте в группу следующее правило:

       * Для исходящего HTTPS-трафика:

          * **Направление трафика** — `Исходящий`.
          * **Диапазон портов** — `443`.
          * **Протокол** — `TCP`.
          * **Назначение** — `Диапазон адресов`.
          * **IPv4 CIDR** — `0.0.0.0/0`.

  1. Для кластера Yandex Managed Service for Apache Spark™ создайте группу безопасности `spark-sg` в сети `datalake-network`. Добавьте в группу следующее правило:

     * Для исходящего трафика, чтобы разрешить подключение кластера Yandex Managed Service for Apache Spark™ к Apache Hive™ Metastore:

        * **Направление трафика** — `Исходящий`.
        * **Диапазон портов** — `9083`.
        * **Протокол** — `Любой`.
        * **Назначение** — `Диапазон адресов`.
        * **IPv4 CIDR** — `0.0.0.0/0`.

  1. [Создайте кластер Apache Hive™ Metastore](../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

     * **Сервисный аккаунт** — `metastore-agent`.
     * **Версия** — `Metastore 3.1`.
     * **Сеть** — `datalake-network`.
     * **Подсеть в зоне ru-central1-a** — `datalake-network-ru-central1-a`.
     * **Группы безопасности** — `metastore-sg`.

     {% note info %}

     Дождитесь завершения операции.

     {% endnote %}

  1. [Создайте кластер Managed Service for Apache Airflow™](../../managed-airflow/operations/cluster-create.md) с параметрами:

     * **Сервисный аккаунт** — `airflow-agent`.
     * **Зона доступности** — `ru-central1-a`.
     * **Сеть** — `datalake-network`.
     * **Подсеть** — `datalake-network-ru-central1-a`.
     * **Группы безопасности** — `airflow-sg`.
     * **Имя бакета** — `<бакет_для_исходного_кода_Airflow_DAG>`.

- Упрощенная настройка

  Подготовьте инфраструктуру:

  1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md) `integration-agent` со следующими ролями:

     * [managed-airflow.integrationProvider](../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер Apache Airflow™ мог [взаимодействовать с другими ресурсами](../../managed-airflow/concepts/impersonation.md).
     * [managed-spark.editor](../../iam/roles-reference.md#managed-spark-editor) — чтобы управлять кластером Yandex Managed Service for Apache Spark™ из DAG.
     * [iam.serviceAccounts.user](../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы указать сервисный аккаунт `spark-agent` при создании кластера Yandex Managed Service for Apache Spark™.
     * [vpc.user](../../iam/roles-reference.md#vpc-user) — чтобы в кластере Apache Airflow™ использовать [подсеть Yandex Virtual Private Cloud](../../vpc/concepts/network.md#subnet).
     * [monium.logs.reader](../../iam/roles-reference.md#monium-logs-reader) — чтобы получать логи задания из Monium с помощью `get_job_log`.
     * [mdb.viewer](../../iam/roles-reference.md#mdb-viewer) — чтобы получать статусы операций.
     * [managed-metastore.viewer](../../iam/roles-reference.md#managed-metastore-viewer) — чтобы просматривать информацию о кластерах Apache Hive™ Metastore.
     * [managed-metastore.integrationProvider](../../iam/roles-reference.md#managed-metastore-integrationProvider) — чтобы кластер Apache Hive™ Metastore мог [взаимодействовать с другими ресурсами](../../metadata-hub/concepts/metastore-impersonation.md).
     * [managed-spark.integrationProvider](../../iam/roles-reference.md#managed-spark-integrationProvider) — чтобы кластер Yandex Managed Service for Apache Spark™ мог взаимодействовать с другими ресурсами.

  1. [Создайте бакет](../../storage/operations/buckets/create.md) `<бакет_для_заданий_и_данных>` и [предоставьте разрешение](../../storage/operations/buckets/edit-acl.md) `READ и WRITE` для сервисного аккаунта `integration-agent`.

  1. [Создайте облачную сеть](../../vpc/operations/network-create.md) с именем `datalake-network`.

      Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../overview/concepts/geo-scope.md) и группа безопасности.

  1. [Создайте кластер Apache Hive™ Metastore](../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

     * **Сервисный аккаунт** — `integration-agent`.
     * **Сеть** — `datalake-network`.
     * **Подсеть** — `datalake-network-ru-central1-a`.
     * **Группы безопасности** — группа по умолчанию в сети `datalake-network`.

     {% note info %}

     Дождитесь завершения операции.

     {% endnote %}

  1. [Создайте кластер Managed Service for Apache Airflow™](../../managed-airflow/operations/cluster-create.md) с параметрами:

     * **Сервисный аккаунт** — `integration-agent`.
     * **Зона доступности** — `ru-central1-a`.
     * **Сеть** — `datalake-network`.
     * **Подсеть** — `datalake-network-ru-central1-a`.
     * **Группы безопасности** — группа по умолчанию в сети `datalake-network`.
     * **Имя бакета** — `<бакет_для_заданий_и_данных>`.

{% endlist %}

## Подготовьте PySpark-задание {#prepare-a-job}

Для PySpark-задания будет использован Python-скрипт, который создает таблицу и хранится в бакете Object Storage. Подготовьте файл скрипта:

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. Создайте локально файл с именем `job_with_table.py` и скопируйте в него скрипт:

     {% cut "job_with_table.py" %}

     ```python
     import random
     from pyspark.sql import SparkSession
     
     
     def prepare_table(spark, database, table):
         create_database_sql = "create database if not exists {database}"
         create_table_sql = """
         create table if not exists {database}.{table} (
             id int,
             value double
         )
         using iceberg
         """
         truncate_table_sql = "truncate table {database}.{table}"
     
         spark.sql(create_database_sql.format(database=database))
         spark.sql(create_table_sql.format(database=database, table=table))
         spark.sql(truncate_table_sql.format(database=database, table=table))
     
     
     def write_data(spark, database, table):
         data = [(i, random.random()) for i in range(100_000)]
         # Создание датафрейма
         df = spark.createDataFrame(data, schema=['id', 'value'])
         table_full_name = "{database}.{table}".format(database=database, table=table)
         df.writeTo(table_full_name).append()
     
     
     def main():
         # Создание Spark-сессии
         spark = (
             SparkSession
             .builder
             .appName('job_with_table')
             .enableHiveSupport()
             .getOrCreate()
         )
         database, table = 'database_1', 'table_1'
         prepare_table(spark, database, table)
         write_data(spark, database, table)
     
     
     if __name__ == '__main__':
         main()
     
     ```

     {% endcut %}

  1. Создайте в бакете `<бакет_для_исходного_кода_PySpark_задания>` папку `scripts` и [загрузите](../../storage/operations/objects/upload.md#simple) в нее файл `job_with_table.py`.

* Упрощенная настройка

  1. Создайте локально файл с именем `job_with_table.py` и скопируйте в него скрипт:

     {% cut "job_with_table.py" %}

     ```python
     import random
     from pyspark.sql import SparkSession
     
     
     def prepare_table(spark, database, table):
         create_database_sql = "create database if not exists {database}"
         create_table_sql = """
         create table if not exists {database}.{table} (
             id int,
             value double
         )
         using iceberg
         """
         truncate_table_sql = "truncate table {database}.{table}"
     
         spark.sql(create_database_sql.format(database=database))
         spark.sql(create_table_sql.format(database=database, table=table))
         spark.sql(truncate_table_sql.format(database=database, table=table))
     
     
     def write_data(spark, database, table):
         data = [(i, random.random()) for i in range(100_000)]
         # Создание датафрейма
         df = spark.createDataFrame(data, schema=['id', 'value'])
         table_full_name = "{database}.{table}".format(database=database, table=table)
         df.writeTo(table_full_name).append()
     
     
     def main():
         # Создание Spark-сессии
         spark = (
             SparkSession
             .builder
             .appName('job_with_table')
             .enableHiveSupport()
             .getOrCreate()
         )
         database, table = 'database_1', 'table_1'
         prepare_table(spark, database, table)
         write_data(spark, database, table)
     
     
     if __name__ == '__main__':
         main()
     
     ```

     {% endcut %}

  1. Создайте в бакете `<бакет_для_заданий_и_данных>` папку `scripts` и [загрузите](../../storage/operations/objects/upload.md#simple) в нее файл `job_with_table.py`.

{% endlist %}

## Подготовьте и запустите DAG-файл {#dag}

DAG будет состоять из нескольких вершин, которые формируют цепочку последовательных действий:

1. Yandex Managed Service for Apache Airflow™ создает временный кластер Yandex Managed Service for Apache Spark™ с настройками, заданными в DAG. Этот кластер автоматически подключается к созданному ранее кластеру Apache Hive™ Metastore.
1. Когда кластер Yandex Managed Service for Apache Spark™ готов, запускается задание PySpark.
1. После выполнения задания временный кластер Yandex Managed Service for Apache Spark™ удаляется.

Чтобы подготовить DAG:

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. Создайте локально файл с именем `dag.py`, скопируйте в него скрипт и подставьте данные вашей инфраструктуры в переменные:

     {% cut "dag.py" %}

     ```python
     import logging
     import pendulum
     from airflow.models.dag import DAG
     from airflow.decorators import task
     from airflow.providers.yandex.hooks.yandex import YandexCloudBaseHook

     from yandexcloud.operations import OperationError


     YANDEX_CONN_ID = '<идентификатор_подключения>'

     # Данные вашей инфраструктуры
     FOLDER_ID = '<идентификатор_каталога>'
     SERVICE_ACCOUNT_ID = '<идентификатор_сервисного_аккаунта_spark-agent>'
     SUBNET_IDS = [<идентификатор_подсети>]
     SECURITY_GROUP_IDS = [<идентификатор_группы_безопасности>]
     METASTORE_CLUSTER_ID = '<идентификатор_кластера_Apache_Hive™_Metastore>'

     JOB_NAME = 'job_with_table'
     JOB_SCRIPT = 's3a://<бакет_для_исходного_кода_PySpark_задания>/scripts/job_with_table.py'
     JOB_ARGS = []
     JOB_PROPERTIES = {
         'spark.executor.instances': '1',
         'spark.sql.warehouse.dir': 's3a://<бакет_для_выходных_данных_PySpark_задания>/warehouse',
     }


     @task
     # 1 этап: создание кластера Yandex Managed Service for Apache Spark™
     def create_cluster(yc_hook, cluster_spec):
         spark_client = yc_hook.sdk.wrappers.Spark()
         try:
             spark_client.create_cluster(cluster_spec)
         except OperationError as job_error:
             cluster_id = job_error.operation_result.meta.cluster_id
             if cluster_id:
                 spark_client.delete_cluster(cluster_id=cluster_id)
             raise
         return spark_client.cluster_id


     @task
     # 2 этап: запуск задания PySpark
     def run_spark_job(yc_hook, cluster_id, job_spec):
         spark_client = yc_hook.sdk.wrappers.Spark()
         try:
             job_operation = spark_client.create_pyspark_job(cluster_id=cluster_id, spec=job_spec)
             job_id = job_operation.response.id
             job_info = job_operation.response
         except OperationError as job_error:
             job_id = job_error.operation_result.meta.job_id
             job_info, _ = spark_client.get_job(cluster_id=cluster_id, job_id=job_id)
             raise
         finally:
             job_log = spark_client.get_job_log(cluster_id=cluster_id, job_id=job_id)
             for line in job_log:
                 logging.info(line)
             logging.info("Job info: %s", job_info)


     @task(trigger_rule="all_done")
     # 3 этап: удаление кластера Yandex Managed Service for Apache Spark™
     def delete_cluster(yc_hook, cluster_id):
         if cluster_id:
             spark_client = yc_hook.sdk.wrappers.Spark()
             spark_client.delete_cluster(cluster_id=cluster_id)


     # Настройки DAG
     with DAG(
         dag_id="example_spark",
         start_date=pendulum.datetime(2025, 1, 1),
         schedule=None,
     ):
         yc_hook = YandexCloudBaseHook(yandex_conn_id=YANDEX_CONN_ID)

         cluster_spec = yc_hook.sdk.wrappers.SparkClusterParameters(
             folder_id=FOLDER_ID,
             service_account_id=SERVICE_ACCOUNT_ID,
             subnet_ids=SUBNET_IDS,
             security_group_ids=SECURITY_GROUP_IDS,
             logging_enabled=True,
             driver_pool_resource_preset="c2-m8",
             driver_pool_size=1,
             executor_pool_resource_preset="c4-m16",
             executor_pool_min_size=1,
             executor_pool_max_size=2,
             metastore_cluster_id=METASTORE_CLUSTER_ID,
         )
         cluster_id = create_cluster(yc_hook, cluster_spec)

         job_spec = yc_hook.sdk.wrappers.PysparkJobParameters(
             name=JOB_NAME,
             main_python_file_uri=JOB_SCRIPT,
             args=JOB_ARGS,
             properties=JOB_PROPERTIES,
         )
         task_job = run_spark_job(yc_hook, cluster_id, job_spec)
         task_delete = delete_cluster(yc_hook, cluster_id)

         task_job >> task_delete
     ```

     Где:

     * `YANDEX_CONN_ID` — идентификатор [подключения](../../managed-airflow/concepts/impersonation.md#yc-airflow-provider-integration) Apache Airflow™ к Yandex Cloud. По умолчанию `yandexcloud_default`. Чтобы узнать идентификатор подключения, перейдите в раздел **Admin** → **Connections** веб-интерфейса Apache Airflow™.
     * `FOLDER_ID` — идентификатор каталога, в котором будет создан кластер Yandex Managed Service for Apache Spark™.
     * `SERVICE_ACCOUNT_ID` — идентификатор сервисного аккаунта, который будет использоваться для создания кластера Yandex Managed Service for Apache Spark™.
     * `SUBNET_IDS` — идентификатор подсети.

        {% note info %}

        Подсеть для Yandex Managed Service for Apache Spark™ и Apache Hive™ Metastore должна совпадать.

        {% endnote %}

     * `SECURITY_GROUP_IDS` — идентификатор группы безопасности для кластера Yandex Managed Service for Apache Spark™.
     * `METASTORE_CLUSTER_ID` — идентификатор кластера Apache Hive™ Metastore.
     * `JOB_NAME` — имя задания PySpark.
     * `JOB_SCRIPT` — путь к файлу с заданием PySpark.
     * `JOB_ARGS` — аргументы задания PySpark.
     * `JOB_PROPERTIES` — свойства задания PySpark.

     {% endcut %}

  1. Загрузите DAG в кластер Apache Airflow™: создайте в бакете `<бакет_для_исходного_кода_Airflow_DAG>` папку `dags` и загрузите в нее файл `dag.py`.
  1. Откройте веб-интерфейс Apache Airflow™.
  1. Убедитесь, что в разделе **DAGs** появился новый DAG `example_spark`.

     Загрузка DAG-файла из бакета может занять несколько минут.

  1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../_assets/managed-airflow/trigger-dag.svg), затем — ![trigger-dag](../../_assets/managed-airflow/trigger-dag.svg) **Trigger**.

* Упрощенная настройка

  1. Создайте локально файл с именем `dag.py`, скопируйте в него скрипт и подставьте данные вашей инфраструктуры в переменные:

     {% cut "dag.py" %}

     ```python
     import logging
     import pendulum
     from airflow.models.dag import DAG
     from airflow.decorators import task
     from airflow.providers.yandex.hooks.yandex import YandexCloudBaseHook

     from yandexcloud.operations import OperationError


     YANDEX_CONN_ID = '<идентификатор_подключения>'

     # Данные вашей инфраструктуры
     FOLDER_ID = '<идентификатор_каталога>'
     SERVICE_ACCOUNT_ID = '<идентификатор_сервисного_аккаунта_integration-agent>'
     SUBNET_IDS = [<идентификатор_подсети>]
     SECURITY_GROUP_IDS = [<идентификатор_группы_безопасности>]
     METASTORE_CLUSTER_ID = '<идентификатор_кластера_Apache_Hive™_Metastore>'

     JOB_NAME = 'job_with_table'
     JOB_SCRIPT = 's3a://<бакет_для_заданий_и_данных>/scripts/job_with_table.py'
     JOB_ARGS = []
     JOB_PROPERTIES = {
         'spark.executor.instances': '1',
         'spark.sql.warehouse.dir': 's3a://<бакет_для_заданий_и_данных>/warehouse',
     }


     @task
     # 1 этап: создание кластера Yandex Managed Service for Apache Spark™
     def create_cluster(yc_hook, cluster_spec):
         spark_client = yc_hook.sdk.wrappers.Spark()
         try:
             spark_client.create_cluster(cluster_spec)
         except OperationError as job_error:
             cluster_id = job_error.operation_result.meta.cluster_id
             if cluster_id:
                 spark_client.delete_cluster(cluster_id=cluster_id)
             raise
         return spark_client.cluster_id


     @task
     # 2 этап: запуск задания PySpark
     def run_spark_job(yc_hook, cluster_id, job_spec):
         spark_client = yc_hook.sdk.wrappers.Spark()
         try:
             job_operation = spark_client.create_pyspark_job(cluster_id=cluster_id, spec=job_spec)
             job_id = job_operation.response.id
             job_info = job_operation.response
         except OperationError as job_error:
             job_id = job_error.operation_result.meta.job_id
             job_info, _ = spark_client.get_job(cluster_id=cluster_id, job_id=job_id)
             raise
         finally:
             job_log = spark_client.get_job_log(cluster_id=cluster_id, job_id=job_id)
             for line in job_log:
                 logging.info(line)
             logging.info("Job info: %s", job_info)


     @task(trigger_rule="all_done")
     # 3 этап: удаление кластера Yandex Managed Service for Apache Spark™
     def delete_cluster(yc_hook, cluster_id):
         if cluster_id:
             spark_client = yc_hook.sdk.wrappers.Spark()
             spark_client.delete_cluster(cluster_id=cluster_id)


     # Настройки DAG
     with DAG(
         dag_id="example_spark",
         start_date=pendulum.datetime(2025, 1, 1),
         schedule=None,
     ):
         yc_hook = YandexCloudBaseHook(yandex_conn_id=YANDEX_CONN_ID)

         cluster_spec = yc_hook.sdk.wrappers.SparkClusterParameters(
             folder_id=FOLDER_ID,
             service_account_id=SERVICE_ACCOUNT_ID,
             subnet_ids=SUBNET_IDS,
             security_group_ids=SECURITY_GROUP_IDS,
             logging_enabled=True,
             driver_pool_resource_preset="c2-m8",
             driver_pool_size=1,
             executor_pool_resource_preset="c4-m16",
             executor_pool_min_size=1,
             executor_pool_max_size=2,
             metastore_cluster_id=METASTORE_CLUSTER_ID,
         )
         cluster_id = create_cluster(yc_hook, cluster_spec)

         job_spec = yc_hook.sdk.wrappers.PysparkJobParameters(
             name=JOB_NAME,
             main_python_file_uri=JOB_SCRIPT,
             args=JOB_ARGS,
             properties=JOB_PROPERTIES,
         )
         task_job = run_spark_job(yc_hook, cluster_id, job_spec)
         task_delete = delete_cluster(yc_hook, cluster_id)

         task_job >> task_delete
     ```

     Где:

     * `YANDEX_CONN_ID` — идентификатор [подключения](../../managed-airflow/concepts/impersonation.md#yc-airflow-provider-integration) Apache Airflow™ к Yandex Cloud. По умолчанию `yandexcloud_default`. Чтобы узнать идентификатор подключения, перейдите в раздел **Admin** → **Connections** веб-интерфейса Apache Airflow™.
     * `FOLDER_ID` — идентификатор каталога, в котором будет создан кластер Yandex Managed Service for Apache Spark™.
     * `SERVICE_ACCOUNT_ID` — идентификатор сервисного аккаунта, который будет использоваться для создания кластера Yandex Managed Service for Apache Spark™.
     * `SUBNET_IDS` — идентификатор подсети.

        {% note info %}

        Подсеть для Yandex Managed Service for Apache Spark™ и Apache Hive™ Metastore должна совпадать.

        {% endnote %}

     * `SECURITY_GROUP_IDS` — идентификатор группы безопасности для кластера Yandex Managed Service for Apache Spark™.
     * `METASTORE_CLUSTER_ID` — идентификатор кластера Apache Hive™ Metastore.
     * `JOB_NAME` — имя задания PySpark.
     * `JOB_SCRIPT` — путь к файлу с заданием PySpark.
     * `JOB_ARGS` — аргументы задания PySpark.
     * `JOB_PROPERTIES` — свойства задания PySpark.

     {% endcut %}

  1. Загрузите DAG в кластер Apache Airflow™: создайте в бакете `<бакет_для_заданий_и_данных>` папку `dags` и загрузите в нее файл `dag.py`.
  1. Откройте веб-интерфейс Apache Airflow™.
  1. Убедитесь, что в разделе **DAGs** появился новый DAG `example_spark`.

     Загрузка DAG-файла из бакета может занять несколько минут.

  1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../_assets/managed-airflow/trigger-dag.svg).

{% endlist %}

{% note info %}

Параметр `logging_enabled=True` включает доставку логов кластера в Monium. Задача `run_spark_job` получает логи задания из Monium с помощью метода `get_job_log`. Для этого сервисному аккаунту, от имени которого выполняется DAG, нужна роль `monium.logs.reader` на каталог `FOLDER_ID`. Разрешение на чтение заданий входит в назначенную роль `managed-spark.editor`.

{% endnote %}

## Проверьте результат {#check-out}

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.
  1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления](https://console.yandex.cloud) создается кластер Yandex Managed Service for Apache Spark™, выполняется задание PySpark и удаляется тот же кластер.
  1. Убедитесь, что в бакете `<бакет_для_выходных_данных_PySpark_задания>` появилась БД `database_1`. Теперь данные из созданной БД хранятся в бакете Object Storage, а метаинформация о ней — в кластере Apache Hive™ Metastore.

* Упрощенная настройка

  1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.
  1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления](https://console.yandex.cloud) создается кластер Yandex Managed Service for Apache Spark™, выполняется задание PySpark и удаляется тот же кластер.
  1. Убедитесь, что в бакете `<бакет_для_заданий_и_данных>` появилась БД `database_1`. Теперь данные из созданной БД хранятся в бакете Object Storage, а метаинформация о ней — в кластере Apache Hive™ Metastore.

{% endlist %}

Логи задания также можно [просмотреть в Monium](../../monium/logs/logs-explorer.md#logs-search). Выберите проект `folder__<идентификатор_каталога>`, где `<идентификатор_каталога>` — значение `FOLDER_ID`, кластер `default`, сервис `__managed-spark__` и период выполнения задания. Для поиска логов конкретного кластера используйте метку `meta.resource_id`, для задания — `meta.job_id`.

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Удалите ресурсы, которые вы больше не будете использовать, чтобы не платить за них:

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. [Сервисные аккаунты](../../iam/operations/sa/delete.md).
  1. [Бакеты Object Storage](../../storage/operations/buckets/delete.md).
  1. [Кластер Apache Hive™ Metastore](../../metadata-hub/operations/metastore/cluster-delete.md).
  1. [Кластер Apache Airflow™](../../managed-airflow/operations/cluster-delete.md).
  1. [Группы безопасности](../../vpc/operations/security-group-delete.md).
  1. [Облачные подсети](../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `datalake-network`.
  1. [Облачную сеть](../../vpc/operations/network-delete.md).

* Упрощенная настройка

  1. [Сервисный аккаунт](../../iam/operations/sa/delete.md).
  1. [Бакет Object Storage](../../storage/operations/buckets/delete.md).
  1. [Кластер Apache Hive™ Metastore](../../metadata-hub/operations/metastore/cluster-delete.md).
  1. [Кластер Apache Airflow™](../../managed-airflow/operations/cluster-delete.md).
  1. [Группу безопасности](../../vpc/operations/security-group-delete.md), созданную по умолчанию в сети `datalake-network`.
  1. [Облачные подсети](../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `datalake-network`.
  1. [Облачную сеть](../../vpc/operations/network-delete.md).

{% endlist %}