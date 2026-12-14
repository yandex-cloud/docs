[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Построение Data Platform](index.md) > Managed Service for Apache Spark™ > Интеграция Managed Service for Apache Spark™ и Managed Service for Apache Airflow™ > Запуск простого PySpark-задания в Managed Service for Apache Spark™ с помощью Managed Service for Apache Airflow™

# Запуск простого PySpark-задания в Yandex Managed Service for Apache Spark™ с помощью Yandex Managed Service for Apache Airflow™

# Запуск простого PySpark-задания в Yandex Managed Service for Apache Spark™ с помощью Yandex Managed Service for Apache Airflow™


С помощью кластера Yandex Managed Service for Apache Airflow™ можно автоматизировать работу с [сервисом Yandex Managed Service for Apache Spark™](../../managed-spark/index.md), включая создание кластеров Yandex Managed Service for Apache Spark™, запуск заданий и другие операции. Для этого создайте DAG — [направленный ациклический граф задач](../../managed-airflow/concepts/index.md) (DAG). Используя DAG, кластер Apache Airflow™ автоматически выполнит все необходимые действия по работе с Yandex Managed Service for Apache Spark™.

Такой подход позволяет:
* Выполнять задания по расписанию для создания отчетов и снимков данных, обслуживания, обновления метрик и т. п.
* Строить пайплайны, включающие анализ данных, эксперименты, переобучение моделей и другие задачи.
* Быстро обрабатывать большие объемы данных без необходимости платить за постоянную инфраструктуру с ресурсами большой мощности.

В этом руководстве показан пример использования простого DAG, включающего в себя:
1. Создание кластера Yandex Managed Service for Apache Spark™.
1. Запуск PySpark-задания: запись сообщений в лог.
1. Удаление кластера.

Чтобы реализовать описанный пример:

1. [Перед началом работы](#before-you-begin).
1. [Подготовьте инфраструктуру](#infra).
1. [Подготовьте PySpark-задание](#prepare-a-job).
1. [Подготовьте и запустите DAG-файл](#dag).
1. [Проверьте результат](#check-out).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

{% note info %}

В этом примере бакет [Yandex Object Storage](../../storage/concepts/index.md) используется для хранения DAG-файла Managed Service for Apache Airflow™ и скрипта PySpark-задания. Задание создает данные в памяти и выводит результат в лог, без сохранения таблиц в бакете. Кластер [Apache Hive™ Metastore](../../metadata-hub/concepts/metastore.md) не используется. Пример сохранения таблиц в Object Storage с использованием Apache Hive™ Metastore приведен в руководстве [Автоматизация работы с таблицами с помощью Yandex Managed Service for Apache Airflow™](../../managed-spark/tutorials/airflow-automation.md).

{% endnote %}


## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md) и [привяжите](../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

* Кластер Managed Service for Apache Airflow™: вычислительные ресурсы компонентов кластера ([тарифы Managed Service for Apache Airflow™](../../managed-airflow/pricing.md)).
* Бакет Object Storage: использование хранилища и выполнение операций с данными ([тарифы Object Storage](../../storage/pricing.md)).
* Сервис Yandex Monium: объем записываемых логов ([тарифы Monium](../../monium/pricing.md)).
* Кластер Yandex Managed Service for Apache Spark™: вычислительные ресурсы компонентов кластера ([тарифы Yandex Managed Service for Apache Spark™](../../managed-spark/pricing.md)).


## Подготовьте инфраструктуру {#infra}

В этом руководстве используется упрощенная настройка инфраструктуры:

* один сервисный аккаунт с расширенными привилегиями;
* один бакет для хранения DAG-файла и скрипта PySpark-задания;
* группа безопасности по умолчанию.

Такая настройка подходит для тестирования, но не предоставляет достаточный для решения реальных задач уровень безопасности. Чтобы повысить безопасность решения, обеспечьте соблюдение [принципа минимальных привилегий](../../iam/best-practices/using-iam-securely.md#restrict-access).

Подготовьте инфраструктуру:

1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md) `integration-agent` со следующими ролями:

   * [managed-airflow.integrationProvider](../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер Apache Airflow™ мог [взаимодействовать с другими ресурсами](../../managed-airflow/concepts/impersonation.md).
   * [managed-spark.editor](../../iam/roles-reference.md#managed-spark-editor) — чтобы управлять кластером Yandex Managed Service for Apache Spark™ из DAG.
   * [iam.serviceAccounts.user](../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы выбрать сервисный аккаунт `integration-agent` при создании кластера Yandex Managed Service for Apache Spark™.
   * [vpc.user](../../iam/roles-reference.md#vpc-user) — чтобы использовать в кластере Apache Airflow™ [подсеть Yandex Virtual Private Cloud](../../vpc/concepts/network.md#subnet).
   * [monium.logs.reader](../../iam/roles-reference.md#monium-logs-reader) — чтобы получать логи задания из Monium с помощью `get_job_log`.
   * [mdb.viewer](../../iam/roles-reference.md#mdb-viewer) — чтобы получать статусы операций.

1. [Создайте бакет](../../storage/operations/buckets/create.md).

1. [Предоставьте разрешение](../../storage/operations/buckets/edit-acl.md) `READ и WRITE` на бакет для сервисного аккаунта `integration-agent`.

1. [Создайте облачную сеть](../../vpc/operations/network-create.md) с именем `datalake-network`.

   Вместе с ней будут автоматически созданы три подсети в разных [зонах доступности](../../overview/concepts/geo-scope.md) и группа безопасности.

1. [Создайте кластер Managed Service for Apache Airflow™](../../managed-airflow/operations/cluster-create.md) с параметрами:

   * **Сервисный аккаунт** — `integration-agent`.
   * **Зона доступности** — `ru-central1-a`.
   * **Сеть** — `datalake-network`.
   * **Подсеть** — `datalake-network-ru-central1-a`.
   * **Группы безопасности** — группа по умолчанию в сети `datalake-network`.
   * **Имя бакета** — имя созданного ранее бакета.

## Подготовьте PySpark-задание {#prepare-a-job}

Для PySpark-задания будет использован Python-скрипт, который:

1. Создает DataFrame с числами от 0 до 9.
1. Выводит количество строк в созданном DataFrame.
1. Выводит первые пять строк в табличном виде.

Скрипт будет храниться в бакете Object Storage.

Подготовьте файл скрипта:

1. Создайте локально файл с именем `job_minimal.py` и скопируйте в него скрипт:

   ```python
   from pyspark.sql import SparkSession

   spark = (SparkSession.builder.appName("hello_spark").getOrCreate())

   df = spark.range(10).toDF("id")

   print("Row count:", df.count())
   df.show(5, truncate=False)

   spark.stop()
   ```

1. Создайте в бакете папку `scripts` и [загрузите](../../storage/operations/objects/upload.md#simple) в нее файл `job_minimal.py`.

## Подготовьте и запустите DAG-файл {#dag}

DAG будет состоять из нескольких вершин, которые формируют цепочку последовательных действий:

1. Managed Service for Apache Airflow™ создает временный кластер Yandex Managed Service for Apache Spark™ с настройками, заданными в DAG.
1. Когда кластер Yandex Managed Service for Apache Spark™ готов, запускается задание PySpark.
1. После выполнения задания временный кластер Yandex Managed Service for Apache Spark™ удаляется.

Чтобы подготовить DAG:

1. Создайте локально файл с именем `dag.py`, скопируйте в него скрипт и подставьте данные вашей инфраструктуры в переменные:

   {% cut "dag.py" %}

   ```python
   import logging
   import pendulum
   from airflow.models.dag import DAG
   from airflow.decorators import task
   from airflow.providers.yandex.hooks.yandex import YandexCloudBaseHook
   from airflow.exceptions import AirflowSkipException

   from yandexcloud.operations import OperationError

   # Данные вашей инфраструктуры
   FOLDER_ID = '<идентификатор_каталога>'
   SERVICE_ACCOUNT_ID = '<идентификатор_сервисного_аккаунта_integration-agent>'
   SUBNET_IDS = ['<идентификатор_подсети>']
   SECURITY_GROUP_IDS = ['<идентификатор_группы_безопасности>']

   JOB_NAME = 'job_minimal'
   JOB_SCRIPT = 's3a://<имя_бакета>/scripts/job_minimal.py'
   JOB_ARGS = []
   JOB_PROPERTIES = {
       'spark.executor.instances': '1',
   }


   @task
   # 1 этап: создание кластера Yandex Managed Service for Apache Spark™
   def create_cluster(yc_hook, cluster_spec):
       spark_client = yc_hook.sdk.wrappers.Spark()
       spark_client.create_cluster(cluster_spec)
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
       else:
           raise AirflowSkipException("cluster_id is empty; nothing to delete")

   # Настройки DAG
   with DAG(
       dag_id="example_spark",
       start_date=pendulum.datetime(2025, 1, 1),
       schedule=None,
   ):
       yc_hook = YandexCloudBaseHook()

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

   * `FOLDER_ID` — идентификатор каталога, в котором будет создан кластер Yandex Managed Service for Apache Spark™.
   * `SERVICE_ACCOUNT_ID` — идентификатор сервисного аккаунта, который будет использоваться для создания кластера Yandex Managed Service for Apache Spark™.
   * `SUBNET_IDS` — идентификатор подсети `datalake-network-ru-central1-a`.
   * `SECURITY_GROUP_IDS` — идентификатор группы безопасности для кластера Yandex Managed Service for Apache Spark™.
   * `JOB_NAME` — имя задания PySpark.
   * `JOB_SCRIPT` — путь к файлу с заданием PySpark в бакете.
   * `JOB_ARGS` — аргументы задания PySpark.
   * `JOB_PROPERTIES` — свойства задания PySpark.

   {% endcut %}

   {% note info %}

   Параметр `logging_enabled=True` включает доставку логов кластера в Monium. Задача `run_spark_job` получает логи задания из Monium с помощью метода `get_job_log`. Для этого сервисному аккаунту, от имени которого выполняется DAG, нужна роль `monium.logs.reader` на каталог `FOLDER_ID`. Разрешение на чтение заданий входит в назначенную роль `managed-spark.editor`.

   {% endnote %}

1. Загрузите DAG в кластер Apache Airflow™: создайте в бакете папку `dags` и загрузите в нее файл `dag.py`.
1. Откройте [веб-интерфейс Apache Airflow™](../../managed-airflow/operations/af-interfaces.md#web-gui).
1. Убедитесь, что в разделе **DAGs** появился новый DAG `example_spark`.

   Загрузка DAG-файла из бакета может занять несколько минут.

1. Запустите DAG, для этого в строке с его именем нажмите кнопку ![image](../../_assets/managed-airflow/trigger-dag.svg), затем — ![trigger-dag](../../_assets/managed-airflow/trigger-dag.svg) **Trigger**.

## Проверьте результат {#check-out}

1. В [веб-интерфейсе Apache Airflow™](../../managed-airflow/operations/af-interfaces.md#web-gui) нажмите на название DAG `example_spark` и отслеживайте выполнение задач.
1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**.
1. Откройте логи задачи `run_spark_job`:

   {% list tabs group=instructions %}

   - Версия Apache Airflow™ ниже 3.0 {#version-2}

     1. Перейдите на вкладку `Graph`.
     1. В открывшемся графе нажмите на задачу `run_spark_job` и перейдите на вкладку `Logs`.

   - Версия Apache Airflow™ 3.0 и выше {#version-3}

     1. Перейдите на вкладку **Tasks**.
     1. Нажмите на задачу `run_spark_job` и выберите нужный запуск задачи.
     1. Перейдите на вкладку **Logs**.

   {% endlist %}

1. Проверьте, что [PySpark-задание](#prepare-a-job) выполнило корректный вывод в лог. Для этого найдите в логе строки:

   ```
   Row count: 10
   ```

   ```
   +---+
   |id |
   +---+
   |0  |
   |1  |
   |2  |
   |3  |
   |4  |
   +---+
   ```

{% note info %}

В [консоли управления](https://console.yandex.cloud) вы можете следить за созданием кластера Yandex Managed Service for Apache Spark™, выполнением задания PySpark и удалением кластера.

{% endnote %}

Логи задания также можно [просмотреть в Monium](../../monium/logs/logs-explorer.md#logs-search). Выберите проект `folder__<идентификатор_каталога>`, где `<идентификатор_каталога>` — значение `FOLDER_ID`, кластер `default`, сервис `__managed-spark__` и период выполнения задания. Для поиска логов конкретного кластера используйте метку `meta.resource_id`, для задания — `meta.job_id`.

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Удалите ресурсы, которые вы больше не будете использовать, чтобы не платить за них:

1. [Сервисный аккаунт](../../iam/operations/sa/delete.md).
1. [Бакет Object Storage](../../storage/operations/buckets/delete.md).
1. [Кластер Apache Airflow™](../../managed-airflow/operations/cluster-delete.md).
1. [Группу безопасности](../../vpc/operations/security-group-delete.md), созданную по умолчанию в сети `datalake-network`.
1. [Облачные подсети](../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `datalake-network`.
1. [Облачную сеть](../../vpc/operations/network-delete.md) `datalake-network`.