# Автоматизация работы с таблицами в {{ msp-full-name }} с помощью {{ maf-full-name }}


С помощью кластера {{ maf-full-name }} можно автоматизировать работу с [сервисом {{ msp-full-name }}](../../../managed-spark/index.yaml), включая создание кластеров {{ msp-full-name }}, запуск заданий и другие операции. Для этого создайте DAG — [направленный ациклический граф задач](../../../managed-airflow/concepts/index.md) (DAG). Используя DAG, кластер {{ AF }} автоматически выполнит все необходимые действия по работе с {{ msp-full-name }}.

В этом руководстве показан пример использования DAG, включающего в себя:
1. Создание кластера {{ msp-full-name }}, подключенного к [{{ objstorage-full-name }}](../../../storage/concepts/index.md) и [{{ metastore-full-name }}](../../../metadata-hub/concepts/metastore.md).
1. Запуск PySpark-задания: создание таблицы в бакете {{ objstorage-name }}.
1. Удаление кластера {{ msp-full-name }}.

Чтобы реализовать описанный пример:

1. [Перед началом работы](#before-you-begin).
1. [Подготовьте инфраструктуру](#infra).
1. [Подготовьте PySpark-задание](#prepare-a-job).
1. [Подготовьте и запустите DAG-файл](#dag).
1. [Проверьте результат](#check-out).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

{% note info %}

В этом примере {{ maf-name }} отвечает за оркестрацию, {{ msp-full-name }} выполняет задание, {{ objstorage-name }} хранит данные таблицы, а {{ metastore-name }} — ее метаданные. Для знакомства с интеграцией сервисов можно начать с руководства [{#T}](../../../managed-spark/tutorials/airflow-spark-min.md), в котором задание создает данные в памяти и выводит результат в лог.

{% endnote %}


## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../_tutorials_includes/before-you-begin.md) %}

### Необходимые платные ресурсы {#paid-resources}

* Кластер {{ maf-name }}: вычислительные ресурсы компонентов кластера ([тарифы {{ maf-name }}](../../../managed-airflow/pricing.md)).
* Кластер {{ metastore-name }}: вычислительные ресурсы компонентов кластера ([тарифы {{ metadata-hub-full-name }}](../../../metadata-hub/pricing.md#metastore)).
* Бакеты {{ objstorage-name }}: использование хранилища и выполнение операций с данными ([тарифы {{ objstorage-name }}](../../../storage/pricing.md)).
* Сервис {{ monium-full-name }}: объем записываемых логов ([тарифы {{ monium-name }}](../../../monium/pricing.md)).


## Подготовьте инфраструктуру {#infra}

В примере ниже рассматривается два сценария. Выберите наиболее подходящий:

* **Высокий уровень безопасности**. Такой сценарий рекомендуемый, так как в нем соблюдается [принцип минимальных привилегий](../../../iam/best-practices/using-iam-securely.md#restrict-access). Сценарий включает в себя следующие особенности:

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

  1. [Создайте сервисные аккаунты](../../../iam/operations/sa/create.md) со следующими ролями:

     #|
     || **Сервисный аккаунт** | **Его роли** ||
     || `airflow-agent` для кластера {{ AF }}. |
     * [{{ roles.maf.integrationProvider }}](../../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер {{ AF }} мог [взаимодействовать с другими ресурсами](../../../managed-airflow/concepts/impersonation.md).
     * [managed-spark.editor](../../../iam/roles-reference.md#managed-spark-editor) — чтобы управлять кластером {{ msp-full-name }} из DAG.
     * [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы указать сервисный аккаунт `spark-agent` при создании кластера {{ msp-full-name }}.
     * [{{ roles-vpc-user }}](../../../iam/roles-reference.md#vpc-user) — чтобы в кластере {{ AF }} использовать [подсеть {{ vpc-full-name }}](../../../vpc/concepts/network.md#subnet).
     * [monium.logs.reader](../../../iam/roles-reference.md#monium-logs-reader) — чтобы получать логи задания из {{ monium-name }} с помощью `get_job_log`.
     * [mdb.viewer](../../../iam/roles-reference.md#mdb-viewer) — чтобы получать статусы операций.
     * [{{ roles.metastore.viewer }}](../../../iam/roles-reference.md#managed-metastore-viewer) — чтобы просматривать информацию о кластерах {{ metastore-name }}. ||
     || `metastore-agent` для кластера {{ metastore-name }}. |
     * [{{ roles.metastore.integrationProvider }}](../../../iam/roles-reference.md#managed-metastore-integrationProvider) — чтобы кластер {{ metastore-name }} мог [взаимодействовать с другими ресурсами](../../../metadata-hub/concepts/metastore-impersonation.md). ||
     || `spark-agent` для кластера {{ msp-full-name }}. |
     * [managed-spark.integrationProvider](../../../iam/roles-reference.md#managed-spark-integrationProvider) — чтобы кластер {{ msp-full-name }} мог взаимодействовать с другими ресурсами. ||
     |#

  1. [Создайте бакеты](../../../storage/operations/buckets/create.md):

     * `<бакет_для_исходного_кода_Airflow_DAG>`.
     * `<бакет_для_исходного_кода_PySpark_задания>`.
     * `<бакет_для_выходных_данных_PySpark_задания>`.

     Бакетов нужно несколько, так как на них назначаются различные права доступа.

  1. [Предоставьте разрешения](../../../storage/operations/buckets/edit-acl.md) на следующие бакеты:

     * `<бакет_для_исходного_кода_Airflow_DAG>` — разрешение `READ` для сервисного аккаунта `airflow-agent`.
     * `<бакет_для_исходного_кода_PySpark_задания>` — разрешение `READ` для сервисного аккаунта `spark-agent`.
     * `<бакет_для_выходных_данных_PySpark_задания>` — разрешение `READ и WRITE` для сервисных аккаунтов `spark-agent` и `metastore-agent`.

  1. [Создайте облачную сеть](../../../vpc/operations/network-create.md) с именем `datalake-network`.

     Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../../overview/concepts/geo-scope.md).

  1. Для кластера {{ metastore-name }} [создайте группу безопасности](../../../vpc/operations/security-group-create.md) `metastore-sg` в сети `datalake-network`. Добавьте в группу следующие правила:

     * Для входящего трафика от клиентов:

        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-ingress }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `30000-32767`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

     * Для входящего трафика от балансировщика:

        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-ingress }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `10256`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-balancer }}`.

  1. Для кластера {{ AF }} создайте группу безопасности `airflow-sg` в сети `datalake-network`. Добавьте в группу следующее правило:

       * Для исходящего HTTPS-трафика:

          * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
          * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-https }}`.
          * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `TCP`.
          * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
          * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

  1. Для кластера {{ msp-full-name }} создайте группу безопасности `spark-sg` в сети `datalake-network`. Добавьте в группу следующее правило:

     * Для исходящего трафика, чтобы разрешить подключение кластера {{ msp-full-name }} к {{ metastore-name }}:

        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-metastore }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
        * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

  1. [Создайте кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

     * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `metastore-agent`.
     * **{{ ui-key.yacloud.mdb.forms.base_field_version }}** — `Metastore {{ metastore.integration-version }}`.
     * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `datalake-network`.
     * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }} в зоне {{ region-id }}-a** — `datalake-network-{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — `metastore-sg`.

     {% note info %}

     Дождитесь завершения операции.

     {% endnote %}

  1. [Создайте кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-create.md) с параметрами:

     * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `airflow-agent`.
     * **{{ ui-key.yacloud.compute.groups.create.field_zone }}** — `{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `datalake-network`.
     * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }}** — `datalake-network-{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — `airflow-sg`.
     * **{{ ui-key.yacloud.airflow.field_connector-bucket-name }}** — `<бакет_для_исходного_кода_Airflow_DAG>`.

- Упрощенная настройка

  Подготовьте инфраструктуру:

  1. [Создайте сервисный аккаунт](../../../iam/operations/sa/create.md) `integration-agent` со следующими ролями:

     * [{{ roles.maf.integrationProvider }}](../../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер {{ AF }} мог [взаимодействовать с другими ресурсами](../../../managed-airflow/concepts/impersonation.md).
     * [managed-spark.editor](../../../iam/roles-reference.md#managed-spark-editor) — чтобы управлять кластером {{ msp-full-name }} из DAG.
     * [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы указать сервисный аккаунт `spark-agent` при создании кластера {{ msp-full-name }}.
     * [{{ roles-vpc-user }}](../../../iam/roles-reference.md#vpc-user) — чтобы в кластере {{ AF }} использовать [подсеть {{ vpc-full-name }}](../../../vpc/concepts/network.md#subnet).
     * [monium.logs.reader](../../../iam/roles-reference.md#monium-logs-reader) — чтобы получать логи задания из {{ monium-name }} с помощью `get_job_log`.
     * [mdb.viewer](../../../iam/roles-reference.md#mdb-viewer) — чтобы получать статусы операций.
     * [{{ roles.metastore.viewer }}](../../../iam/roles-reference.md#managed-metastore-viewer) — чтобы просматривать информацию о кластерах {{ metastore-name }}.
     * [{{ roles.metastore.integrationProvider }}](../../../iam/roles-reference.md#managed-metastore-integrationProvider) — чтобы кластер {{ metastore-name }} мог [взаимодействовать с другими ресурсами](../../../metadata-hub/concepts/metastore-impersonation.md).
     * [managed-spark.integrationProvider](../../../iam/roles-reference.md#managed-spark-integrationProvider) — чтобы кластер {{ msp-full-name }} мог взаимодействовать с другими ресурсами.

  1. [Создайте бакет](../../../storage/operations/buckets/create.md) `<бакет_для_заданий_и_данных>` и [предоставьте разрешение](../../../storage/operations/buckets/edit-acl.md) `READ и WRITE` для сервисного аккаунта `integration-agent`.

  1. [Создайте облачную сеть](../../../vpc/operations/network-create.md) с именем `datalake-network`.

      Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../../overview/concepts/geo-scope.md) и группа безопасности.

  1. [Создайте кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

     * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `integration-agent`.
     * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `datalake-network`.
     * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }}** — `datalake-network-{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — группа по умолчанию в сети `datalake-network`.

     {% note info %}

     Дождитесь завершения операции.

     {% endnote %}

  1. [Создайте кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-create.md) с параметрами:

     * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `integration-agent`.
     * **{{ ui-key.yacloud.compute.groups.create.field_zone }}** — `{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `datalake-network`.
     * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }}** — `datalake-network-{{ region-id }}-a`.
     * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — группа по умолчанию в сети `datalake-network`.
     * **{{ ui-key.yacloud.airflow.field_connector-bucket-name }}** — `<бакет_для_заданий_и_данных>`.

{% endlist %}

## Подготовьте PySpark-задание {#prepare-a-job}

Для PySpark-задания будет использован Python-скрипт, который создает таблицу и хранится в бакете {{ objstorage-name }}. Подготовьте файл скрипта:

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. Создайте локально файл с именем `job_with_table.py` и скопируйте в него скрипт:

     {% cut "job_with_table.py" %}

     {% include [pyspark](../../_tutorials_includes/spark/job-with-table-pyspark.md) %}

     {% endcut %}

  1. Создайте в бакете `<бакет_для_исходного_кода_PySpark_задания>` папку `scripts` и [загрузите](../../../storage/operations/objects/upload.md#simple) в нее файл `job_with_table.py`.

* Упрощенная настройка

  1. Создайте локально файл с именем `job_with_table.py` и скопируйте в него скрипт:

     {% cut "job_with_table.py" %}

     {% include [pyspark](../../_tutorials_includes/spark/job-with-table-pyspark.md) %}

     {% endcut %}

  1. Создайте в бакете `<бакет_для_заданий_и_данных>` папку `scripts` и [загрузите](../../../storage/operations/objects/upload.md#simple) в нее файл `job_with_table.py`.

{% endlist %}

## Подготовьте и запустите DAG-файл {#dag}

DAG будет состоять из нескольких вершин, которые формируют цепочку последовательных действий:

1. {{ maf-full-name }} создает временный кластер {{ msp-full-name }} с настройками, заданными в DAG. Этот кластер автоматически подключается к созданному ранее кластеру {{ metastore-name }}.
1. Когда кластер {{ msp-full-name }} готов, запускается задание PySpark.
1. После выполнения задания временный кластер {{ msp-full-name }} удаляется.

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
     # 1 этап: создание кластера {{ msp-full-name }}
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
     # 3 этап: удаление кластера {{ msp-full-name }}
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

     * `YANDEX_CONN_ID` — идентификатор [подключения](../../../managed-airflow/concepts/impersonation.md#yc-airflow-provider-integration) {{ AF }} к {{ yandex-cloud }}. По умолчанию `yandexcloud_default`. Чтобы узнать идентификатор подключения, перейдите в раздел **Admin** → **Connections** веб-интерфейса {{ AF }}.
     * `FOLDER_ID` — идентификатор каталога, в котором будет создан кластер {{ msp-full-name }}.
     * `SERVICE_ACCOUNT_ID` — идентификатор сервисного аккаунта, который будет использоваться для создания кластера {{ msp-full-name }}.
     * `SUBNET_IDS` — идентификатор подсети.

        {% note info %}

        Подсеть для {{ msp-full-name }} и {{ metastore-name }} должна совпадать.

        {% endnote %}

     * `SECURITY_GROUP_IDS` — идентификатор группы безопасности для кластера {{ msp-full-name }}.
     * `METASTORE_CLUSTER_ID` — идентификатор кластера {{ metastore-name }}.
     * `JOB_NAME` — имя задания PySpark.
     * `JOB_SCRIPT` — путь к файлу с заданием PySpark.
     * `JOB_ARGS` — аргументы задания PySpark.
     * `JOB_PROPERTIES` — свойства задания PySpark.

     {% endcut %}

  1. Загрузите DAG в кластер {{ AF }}: создайте в бакете `<бакет_для_исходного_кода_Airflow_DAG>` папку `dags` и загрузите в нее файл `dag.py`.
  1. Откройте веб-интерфейс {{ AF }}.
  1. Убедитесь, что в разделе **DAGs** появился новый DAG `example_spark`.

     Загрузка DAG-файла из бакета может занять несколько минут.

  1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../../_assets/managed-airflow/trigger-dag.svg), затем — ![trigger-dag](../../../_assets/managed-airflow/trigger-dag.svg) **Trigger**.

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
     # 1 этап: создание кластера {{ msp-full-name }}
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
     # 3 этап: удаление кластера {{ msp-full-name }}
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

     * `YANDEX_CONN_ID` — идентификатор [подключения](../../../managed-airflow/concepts/impersonation.md#yc-airflow-provider-integration) {{ AF }} к {{ yandex-cloud }}. По умолчанию `yandexcloud_default`. Чтобы узнать идентификатор подключения, перейдите в раздел **Admin** → **Connections** веб-интерфейса {{ AF }}.
     * `FOLDER_ID` — идентификатор каталога, в котором будет создан кластер {{ msp-full-name }}.
     * `SERVICE_ACCOUNT_ID` — идентификатор сервисного аккаунта, который будет использоваться для создания кластера {{ msp-full-name }}.
     * `SUBNET_IDS` — идентификатор подсети.

        {% note info %}

        Подсеть для {{ msp-full-name }} и {{ metastore-name }} должна совпадать.

        {% endnote %}

     * `SECURITY_GROUP_IDS` — идентификатор группы безопасности для кластера {{ msp-full-name }}.
     * `METASTORE_CLUSTER_ID` — идентификатор кластера {{ metastore-name }}.
     * `JOB_NAME` — имя задания PySpark.
     * `JOB_SCRIPT` — путь к файлу с заданием PySpark.
     * `JOB_ARGS` — аргументы задания PySpark.
     * `JOB_PROPERTIES` — свойства задания PySpark.

     {% endcut %}

  1. Загрузите DAG в кластер {{ AF }}: создайте в бакете `<бакет_для_заданий_и_данных>` папку `dags` и загрузите в нее файл `dag.py`.
  1. Откройте веб-интерфейс {{ AF }}.
  1. Убедитесь, что в разделе **DAGs** появился новый DAG `example_spark`.

     Загрузка DAG-файла из бакета может занять несколько минут.

  1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../../_assets/managed-airflow/trigger-dag.svg).

{% endlist %}

{% note info %}

Параметр `logging_enabled=True` включает доставку логов кластера в {{ monium-name }}. Задача `run_spark_job` получает логи задания из {{ monium-name }} с помощью метода `get_job_log`. Для этого сервисному аккаунту, от имени которого выполняется DAG, нужна роль `monium.logs.reader` на каталог `FOLDER_ID`. Разрешение на чтение заданий входит в назначенную роль `managed-spark.editor`.

{% endnote %}

## Проверьте результат {#check-out}

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.
  1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления]({{ link-console-main }}) создается кластер {{ msp-full-name }}, выполняется задание PySpark и удаляется тот же кластер.
  1. Убедитесь, что в бакете `<бакет_для_выходных_данных_PySpark_задания>` появилась БД `database_1`. Теперь данные из созданной БД хранятся в бакете {{ objstorage-name }}, а метаинформация о ней — в кластере {{ metastore-name }}.

* Упрощенная настройка

  1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.
  1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления]({{ link-console-main }}) создается кластер {{ msp-full-name }}, выполняется задание PySpark и удаляется тот же кластер.
  1. Убедитесь, что в бакете `<бакет_для_заданий_и_данных>` появилась БД `database_1`. Теперь данные из созданной БД хранятся в бакете {{ objstorage-name }}, а метаинформация о ней — в кластере {{ metastore-name }}.

{% endlist %}

Логи задания также можно [просмотреть в {{ monium-name }}](../../../monium/logs/logs-explorer.md#logs-search). Выберите проект `folder__<идентификатор_каталога>`, где `<идентификатор_каталога>` — значение `FOLDER_ID`, кластер `default`, сервис `__managed-spark__` и период выполнения задания. Для поиска логов конкретного кластера используйте метку `meta.resource_id`, для задания — `meta.job_id`.

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Удалите ресурсы, которые вы больше не будете использовать, чтобы не платить за них:

{% list tabs group=instructions %}

* Высокий уровень безопасности

  1. [Сервисные аккаунты](../../../iam/operations/sa/delete.md).
  1. [Бакеты {{ objstorage-name }}](../../../storage/operations/buckets/delete.md).
  1. [Кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-delete.md).
  1. [Кластер {{ AF }}](../../../managed-airflow/operations/cluster-delete.md).
  1. [Группы безопасности](../../../vpc/operations/security-group-delete.md).
  1. [Облачные подсети](../../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `datalake-network`.
  1. [Облачную сеть](../../../vpc/operations/network-delete.md).

* Упрощенная настройка

  1. [Сервисный аккаунт](../../../iam/operations/sa/delete.md).
  1. [Бакет {{ objstorage-name }}](../../../storage/operations/buckets/delete.md).
  1. [Кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-delete.md).
  1. [Кластер {{ AF }}](../../../managed-airflow/operations/cluster-delete.md).
  1. [Группу безопасности](../../../vpc/operations/security-group-delete.md), созданную по умолчанию в сети `datalake-network`.
  1. [Облачные подсети](../../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `datalake-network`.
  1. [Облачную сеть](../../../vpc/operations/network-delete.md).

{% endlist %}
