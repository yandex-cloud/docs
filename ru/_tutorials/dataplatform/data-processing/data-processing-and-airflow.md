# Автоматизация работы с {{ dataproc-full-name }} с помощью {{ maf-full-name }}


В сервисе {{ maf-full-name }} можно создать DAG — [направленный ациклический граф задач](../../../managed-airflow/concepts/index.md), который позволит автоматизировать работу с [сервисом {{ dataproc-full-name }}](../../../data-proc/index.yaml). Ниже рассматривается DAG, который включает в себя несколько задач:

1. Создать кластер {{ dataproc-name }}.
1. Создать и запустить [задание PySpark](../../../data-proc/concepts/jobs.md).
1. Удалить кластер {{ dataproc-name }}.

При таком DAG кластер существует непродолжительное время. Так как стоимость ресурсов {{ dataproc-name }} [зависит от времени их использования](../../../data-proc/pricing.md), в кластере можно задействовать ресурсы повышенной мощности и быстро обработать большее количество данных за те же деньги.

В этом DAG кластер {{ dataproc-name }} создается без сервиса Hive. Для хранения табличных метаданных в примере ниже используется [кластер {{ metastore-full-name }}](../../../metadata-hub/concepts/metastore.md). Сохраненные метаданные затем может использовать другой кластер {{ dataproc-name }}.

Чтобы автоматизировать работу с {{ dataproc-name }} с помощью {{ maf-name }}:

1. [Подготовьте инфраструктуру](#infra).
1. [Подготовьте PySpark-задание](#prepare-a-job).
1. [Подготовьте и запустите DAG-файл](#dag).
1. [Проверьте результат](#check-out).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../_tutorials_includes/before-you-begin.md) %}


### Необходимые платные ресурсы {#paid-resources}

* Кластер {{ maf-name }}: вычислительные ресурсы компонентов кластера ([тарифы {{ maf-name }}](../../../managed-airflow/pricing.md)).
* Кластер {{ metastore-name }}: вычислительные ресурсы компонентов кластера ([тарифы {{ metadata-hub-full-name }}](../../../metadata-hub/pricing.md#metastore)).
* NAT-шлюз: почасовое использование шлюза и исходящий через него трафик ([тарифы {{ vpc-full-name }}](../../../vpc/pricing.md)).
* Бакеты {{ objstorage-full-name }}: использование хранилища и выполнение операций с данными ([тарифы {{ objstorage-name }}](../../../storage/pricing.md)).
* Кластер {{ dataproc-name }}: использование вычислительных ресурсов с наценкой за сервис {{ dataproc-name }}, использование сетевых дисков, получение и хранение логов, объем исходящего трафика ([тарифы {{ dataproc-name }}](../../../data-proc/pricing.md)).


## Подготовьте инфраструктуру {#infra}

В примере ниже рассматривается два сценария. Выберите наиболее подходящий:

* **Высокий уровень безопасности**. Такой сценарий рекомендуемый, так как в нем соблюдается [принцип минимальных привилегий](../../../iam/best-practices/using-iam-securely.md#restrict-access). Сценарий включает в себя следующие особенности:

   * Права доступа разделяются между сервисными аккаунтами. Для каждого кластера вы создаете отдельный сервисный аккаунт и назначаете ему роли, необходимые только для работы кластера этого аккаунта.
   * Используется несколько бакетов для разных задач, различные данные хранятся в разных бакетах. Например, результаты выполнения PySpark-задания записываются в один бакет, а логи — в другой.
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
      * [dataproc.editor](../../../iam/roles-reference.md#dataproc-editor) — чтобы управлять кластером {{ dataproc-name }} из DAG;
      * [{{ roles-vpc-user }}](../../../iam/roles-reference.md#vpc-user) — чтобы в кластере {{ AF }} использовать [подсеть {{ vpc-name }}](../../../vpc/concepts/network.md#subnet);
      * [{{ roles.maf.integrationProvider }}](../../../iam/roles-reference.md#managed-airflow-integrationProvider) — чтобы кластер {{ AF }} мог [взаимодействовать с другими ресурсами](../../../managed-airflow/concepts/impersonation.md);
      * [iam.serviceAccounts.user](../../../iam/roles-reference.md#iam-serviceAccounts-user) — чтобы указать сервисный аккаунт `data-processing-agent` при создании кластера {{ dataproc-name }}. ||
      || `metastore-agent` для кластера {{ metastore-name }}. |
      * [{{ roles.metastore.integrationProvider }}](../../../iam/roles-reference.md#managed-metastore-integrationProvider) — чтобы кластер {{ metastore-name }} мог [взаимодействовать с другими ресурсами](../../../metadata-hub/concepts/metastore-impersonation.md). ||
      || `data-processing-agent` для кластера {{ dataproc-name }}. |
      {% include [sa-roles](../../../_includes/data-processing/sa-roles.md) %}
      ||
      |#

   1. [Создайте бакеты](../../../storage/operations/buckets/create.md):

      * `<бакет_для_Managed_Airflow>`;
      * `<бакет_для_исходного_кода_PySpark_задания>`;
      * `<бакет_для_выходных_данных_PySpark_задания>`;
      * `<бакет_для_сбора_логов_Spark>`.

      Бакетов нужно несколько, так как на них назначаются различные права доступа.

   1. [Предоставьте разрешения](../../../storage/operations/buckets/edit-acl.md) на следующие бакеты:

      * `<бакет_для_Managed_Airflow>` — разрешение `READ` для сервисного аккаунта `airflow-agent`;
      * `<бакет_для_исходного_кода_PySpark_задания>` — разрешение `READ` для сервисного аккаунта `data-processing-agent`;
      * `<бакет_для_выходных_данных_PySpark_задания>` — разрешение `READ и WRITE` для сервисных аккаунтов `data-processing-agent` и `metastore-agent`;
      * `<бакет_для_сбора_логов_Spark>` — разрешение `READ и WRITE` для сервисного аккаунта `data-processing-agent`.

   1. [Создайте облачную сеть](../../../vpc/operations/network-create.md) с именем `data-processing-network`.

      Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../../overview/concepts/geo-scope.md).

   1. [Настройте NAT-шлюз](../../../vpc/operations/create-nat-gateway.md) для подсети `data-processing-network-{{ region-id }}-a`.
   1. Для кластера {{ metastore-name }} [создайте группу безопасности](../../../vpc/operations/security-group-create.md) `metastore-sg` в сети `data-processing-network`. Добавьте в группу следующие правила:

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
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-balancer }}`.

   1. Для кластеров {{ maf-name }} и {{ dataproc-name }} создайте группу безопасности `airflow-sg` в сети `data-processing-network`. Добавьте в группу следующие правила:

      * Для входящего служебного трафика:

         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-ingress }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-any }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-self }}`.

      * Для исходящего служебного трафика:

         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-any }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-sg-type-self }}`.

      * Для исходящего HTTPS-трафика:

         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-https }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `TCP`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}** — `0.0.0.0/0`.

      * Для исходящего трафика, чтобы разрешить подключение кластера {{ dataproc-name }} к {{ metastore-name }}:

         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}** — `{{ port-metastore }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}** — `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-sg }}`.
         * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-sg-type }}** — `metastore-sg`.

   1. [Создайте кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

      * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `metastore-agent`.
      * **{{ ui-key.yacloud.mdb.forms.base_field_version }}** — `Metastore {{ metastore.integration-version }}`.
      * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `data-processing-network`.
      * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }} в зоне {{ region-id }}-a** — `data-processing-network-{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — `metastore-sg`.

   1. [Создайте кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-create.md) с параметрами:

      * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `airflow-agent`.
      * **{{ ui-key.yacloud.compute.groups.create.field_zone }}** — `{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `data-processing-network`.
      * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }} в зоне {{ region-id }}-a** — `data-processing-network-{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — `airflow-sg`.
      * **{{ ui-key.yacloud.airflow.field_connector-bucket-name }}** — `<бакет_для_Managed_Airflow>`.

- Упрощенная настройка

   Подготовьте инфраструктуру:

   1. [Создайте сервисный аккаунт](../../../iam/operations/sa/create.md) `my-editor` со следующими ролями:

      * [dataproc.editor](../../../iam/roles-reference.md#dataproc-editor) — для управления кластером {{ dataproc-name }} из DAG;
      * [dataproc.agent](../../../iam/roles-reference.md#dataproc-agent) — чтобы кластер {{ dataproc-name }} мог взаимодействовать с сервисом;
      * [editor](../../../iam/roles-reference.md#editor) — для остальных необходимых операций.

   1. [Создайте бакет](../../../storage/operations/buckets/create.md) `<бакет_для_заданий_и_данных>`.

      На него не нужно [предоставлять разрешение](../../../storage/operations/buckets/edit-acl.md) сервисному аккаунту, так как роли `editor` достаточно.

   1. [Создайте облачную сеть](../../../vpc/operations/network-create.md) с именем `data-processing-network`.

      Вместе с ней автоматически создадутся три подсети в разных [зонах доступности](../../../overview/concepts/geo-scope.md) и группа безопасности.

   1. [Настройте NAT-шлюз](../../../vpc/operations/create-nat-gateway.md) для подсети `data-processing-network-{{ region-id }}-a`.
   1. [Создайте кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-create.md) с параметрами:

      * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `my-editor`.
      * **{{ ui-key.yacloud.mdb.forms.base_field_version }}** — `Metastore {{ metastore.integration-version }}`.
      * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `data-processing-network`.
      * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }} в зоне {{ region-id }}-a** — `data-processing-network-{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — группа по умолчанию в сети `data-processing-network`.

   1. [Создайте кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-create.md) с параметрами:

      * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — `my-editor`.
      * **{{ ui-key.yacloud.compute.groups.create.field_zone }}** — `{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.label_network }}** — `data-processing-network`.
      * **{{ ui-key.yacloud.mdb.forms.label_subnetwork }} в зоне {{ region-id }}-a** — `data-processing-network-{{ region-id }}-a`.
      * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — группа по умолчанию в сети `data-processing-network`.
      * **{{ ui-key.yacloud.airflow.field_connector-bucket-name }}** — `<бакет_для_заданий_и_данных>`.

{% endlist %}

## Подготовьте PySpark-задание {#prepare-a-job}

Для PySpark-задания будет использован Python-скрипт, который создает таблицу и хранится в бакете {{ objstorage-name }}. Подготовьте файл скрипта:

{% list tabs group=instructions %}

- Высокий уровень безопасности

   1. Создайте локально файл с именем `create-table.py` и скопируйте в него скрипт:

      {% cut "create-table.py" %}

      ```python
      from pyspark.sql.types import *
      from pyspark.sql import SparkSession

      # Создание Spark-сессии
      spark = SparkSession.builder \
          .appName("create-table") \
          .enableHiveSupport() \
          .getOrCreate()

      # Создание схемы данных
      schema = StructType([StructField('Name', StringType(), True),
      StructField('Capital', StringType(), True),
      StructField('Area', IntegerType(), True),
      StructField('Population', IntegerType(), True)])

      # Создание датафрейма
      df = spark.createDataFrame([('Австралия', 'Канберра', 7686850, 19731984), ('Австрия', 'Вена', 83855, 7700000)], schema)

      # Запись датафрейма в бакет в виде таблицы countries
      df.write.mode("overwrite").option("path","s3a://<бакет_для_выходных_данных_PySpark_задания>/countries").saveAsTable("countries")
      ```

      {% endcut %}

   1. Создайте в бакете `<бакет_для_исходного_кода_PySpark_задания>` папку `scripts` и [загрузите](../../../storage/operations/objects/upload.md#simple) в нее файл `create-table.py`.

- Упрощенная настройка

   1. Создайте локально файл с именем `create-table.py` и скопируйте в него скрипт:

      {% cut "create-table.py" %}

      ```python
      from pyspark.sql.types import *
      from pyspark.sql import SparkSession

      # Создание Spark-сессии
      spark = SparkSession.builder \
          .appName("create-table") \
          .enableHiveSupport() \
          .getOrCreate()

      # Создание схемы данных
      schema = StructType([StructField('Name', StringType(), True),
      StructField('Capital', StringType(), True),
      StructField('Area', IntegerType(), True),
      StructField('Population', IntegerType(), True)])

      # Создание датафрейма
      df = spark.createDataFrame([('Австралия', 'Канберра', 7686850, 19731984), ('Австрия', 'Вена', 83855, 7700000)], schema)

      # Запись датафрейма в бакет в виде таблицы countries
      df.write.mode("overwrite").option("path","s3a://<бакет_для_заданий_и_данных>/countries").saveAsTable("countries")
      ```

      {% endcut %}

   1. Создайте в бакете `<бакет_для_заданий_и_данных>` папку `scripts` и [загрузите](../../../storage/operations/objects/upload.md#simple) в нее файл `create-table.py`.

{% endlist %}

## Подготовьте и запустите DAG-файл {#dag}

DAG будет состоять из нескольких вершин, которые формируют цепочку последовательных действий:

1. {{ maf-name }} создает временный, легковесный кластер {{ dataproc-name }} с настройками, заданными в DAG. Этот кластер автоматически подключается к созданному ранее кластеру {{ metastore-name }}.
1. Когда кластер {{ dataproc-name }} готов, запускается задание PySpark.
1. После выполнения задания временный кластер {{ dataproc-name }} удаляется.

Чтобы подготовить DAG:

{% list tabs group=instructions %}

- Высокий уровень безопасности

   1. [Создайте SSH-ключ](../../../compute/operations/vm-connect/ssh.md#creating-ssh-keys). Сохраните открытую часть ключа — она понадобится для создания кластера {{ dataproc-name }}.
   1. Создайте локально файл с именем `Data-Processing-DAG.py`, скопируйте в него скрипт и подставьте данные вашей инфраструктуры в переменные:

      {% cut "Data-Processing-DAG.py" %}

      ```python
      import uuid
      import datetime
      from airflow import DAG
      from airflow.utils.trigger_rule import TriggerRule
      from airflow.providers.yandex.operators.dataproc import (
          DataprocCreateClusterOperator,
          DataprocCreatePysparkJobOperator,
          DataprocDeleteClusterOperator,
      )

      # Данные вашей инфраструктуры
      YC_DP_AZ = 'ru-central1-a'
      YC_DP_SSH_PUBLIC_KEY = '<открытая_часть_SSH-ключа>'
      YC_DP_SUBNET_ID = '<идентификатор_подсети>'
      YC_DP_SA_ID = '<идентификатор_сервисного_аккаунта_data-processing-agent>'
      YC_DP_METASTORE_URI = '<IP-адрес>'
      YC_SOURCE_BUCKET = '<бакет_для_исходного_кода_PySpark_задания>'
      YC_DP_LOGS_BUCKET = '<бакет_для_сбора_логов_Spark>'

      # Настройки DAG
      with DAG(
              'DATA_INGEST',
              schedule='@hourly',
              tags=['data-processing-and-airflow'],
              start_date=datetime.datetime.now(),
              max_active_runs=1,
              catchup=False
      ) as ingest_dag:
          # 1 этап: создание кластера Yandex Data Proc
          create_spark_cluster = DataprocCreateClusterOperator(
              task_id='dp-cluster-create-task',
              cluster_name=f'tmp-dp-{uuid.uuid4()}',
              cluster_description='Временный кластер для выполнения PySpark-задания под оркестрацией {{ maf-name }}',
              ssh_public_keys=YC_DP_SSH_PUBLIC_KEY,
              service_account_id=YC_DP_SA_ID,
              subnet_id=YC_DP_SUBNET_ID,
              s3_bucket=YC_DP_LOGS_BUCKET,
              zone=YC_DP_AZ,
              cluster_image_version='2.1',
              masternode_resource_preset='s2.small',
              masternode_disk_type='network-ssd',
              masternode_disk_size=200,
              computenode_resource_preset='m2.large',
              computenode_disk_type='network-ssd',
              computenode_disk_size=200,
              computenode_count=2,
              computenode_max_hosts_count=5,  # Количество подкластеров для обработки данных будет автоматически масштабироваться в случае большой нагрузки.
              services=['YARN', 'SPARK'],     # Создается легковесный кластер.
              datanode_count=0,               # Без подкластеров для хранения данных.
              properties={                    # С указанием на удаленный кластер {{ metastore-name }}.
                  'spark:spark.hive.metastore.uris': f'thrift://{YC_DP_METASTORE_URI}:9083',
              },
          )

          # 2 этап: запуск задания PySpark
          poke_spark_processing = DataprocCreatePysparkJobOperator(
              task_id='dp-cluster-pyspark-task',
              cluster_id=create_spark_cluster.output,
              main_python_file_uri=f's3a://{YC_SOURCE_BUCKET}/scripts/create-table.py',
          )

          # 3 этап: удаление кластера {{ dataproc-name }}
          delete_spark_cluster = DataprocDeleteClusterOperator(
              task_id='dp-cluster-delete-task',
              cluster_id=create_spark_cluster.output,
              trigger_rule=TriggerRule.ALL_DONE,
          )

          # Формирование DAG из указанных выше этапов
          create_spark_cluster >> poke_spark_processing >> delete_spark_cluster
      ```

      Где:

      * `YC_DP_AZ` — зона доступности для кластера {{ dataproc-name }};
      * `YC_DP_SSH_PUBLIC_KEY` — открытая часть SSH-ключа для кластера {{ dataproc-name }};
      * `YC_DP_SUBNET_ID` — идентификатор подсети;
      * `YC_DP_SA_ID` — идентификатор сервисного аккаунта для {{ dataproc-name }};
      * `YC_DP_METASTORE_URI` — IP-адрес кластера {{ metastore-name }};
      * `YC_SOURCE_BUCKET` — бакет с Python-скриптом для задания PySpark;
      * `YC_DP_LOGS_BUCKET` — бакет для логов.

      {% endcut %}

   1. [Измените настройки кластера](../../../managed-airflow/operations/cluster-update.md#change-dependencies) {{ maf-name }}: в блоке **{{ ui-key.yacloud.mdb.forms.section_dependencies }}** добавьте `apache-airflow-providers-yandex` в список pip-пакетов и сохраните изменения.
   1. Загрузите DAG в кластер {{ maf-name }}: создайте в бакете `<бакет_для_Managed_Airflow>` папку `dags` и загрузите в нее файл `Data-Processing-DAG.py`.
   1. Откройте веб-интерфейс {{ AF }}.
   1. Убедитесь, что в разделе **DAGs** появился новый DAG `DATA_INGEST` с тегом `data-processing-and-airflow`.

      Загрузка DAG-файла из бакета может занять несколько минут.

   1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../../_assets/managed-airflow/trigger-dag.svg), затем — ![trigger-dag](../../../_assets/managed-airflow/trigger-dag.svg) **Trigger**.

- Упрощенная настройка

   1. [Создайте SSH-ключ](../../../compute/operations/vm-connect/ssh.md#creating-ssh-keys). Сохраните открытую часть ключа — она понадобится для создания кластера {{ dataproc-name }}.
   1. Создайте локально файл с именем `Data-Processing-DAG.py`, скопируйте в него скрипт и подставьте данные вашей инфраструктуры в переменные:

      {% cut "Data-Processing-DAG.py" %}

      ```python
      import uuid
      import datetime
      from airflow import DAG
      from airflow.utils.trigger_rule import TriggerRule
      from airflow.providers.yandex.operators.dataproc import (
          DataprocCreateClusterOperator,
          DataprocCreatePysparkJobOperator,
          DataprocDeleteClusterOperator,
      )

      # Данные вашей инфраструктуры
      YC_DP_AZ = 'ru-central1-a'
      YC_DP_SSH_PUBLIC_KEY = '<открытая_часть_SSH-ключа>'
      YC_DP_SUBNET_ID = '<идентификатор_подсети>'
      YC_DP_SA_ID = '<идентификатор_сервисного_аккаунта_my-editor>'
      YC_DP_METASTORE_URI = '<IP-адрес>'
      YC_BUCKET = '<бакет_для_заданий_и_данных>'

      # Настройки DAG
      with DAG(
              'DATA_INGEST',
              schedule='@hourly',
              tags=['data-processing-and-airflow'],
              start_date=datetime.datetime.now(),
              max_active_runs=1,
              catchup=False
      ) as ingest_dag:
          # 1 этап: создание кластера Yandex Data Proc
          create_spark_cluster = DataprocCreateClusterOperator(
              task_id='dp-cluster-create-task',
              cluster_name=f'tmp-dp-{uuid.uuid4()}',
              cluster_description='Временный кластер для выполнения PySpark-задания под оркестрацией {{ maf-name }}',
              ssh_public_keys=YC_DP_SSH_PUBLIC_KEY,
              service_account_id=YC_DP_SA_ID,
              subnet_id=YC_DP_SUBNET_ID,
              s3_bucket=YC_BUCKET,
              zone=YC_DP_AZ,
              cluster_image_version='2.1',
              masternode_resource_preset='s2.small',
              masternode_disk_type='network-ssd',
              masternode_disk_size=200,
              computenode_resource_preset='m2.large',
              computenode_disk_type='network-ssd',
              computenode_disk_size=200,
              computenode_count=2,
              computenode_max_hosts_count=5,  # Количество подкластеров для обработки данных будет автоматически масштабироваться в случае большой нагрузки.
              services=['YARN', 'SPARK'],     # Создается легковесный кластер.
              datanode_count=0,               # Без подкластеров для хранения данных.
              properties={                    # С указанием на удаленный кластер {{ metastore-name }}.
                  'spark:spark.hive.metastore.uris': f'thrift://{YC_DP_METASTORE_URI}:9083',
              },
          )

          # 2 этап: запуск задания PySpark
          poke_spark_processing = DataprocCreatePysparkJobOperator(
              task_id='dp-cluster-pyspark-task',
              cluster_id=create_spark_cluster.output,
              main_python_file_uri=f's3a://{YC_BUCKET}/scripts/create-table.py',
          )

          # 3 этап: удаление кластера {{ dataproc-name }}
          delete_spark_cluster = DataprocDeleteClusterOperator(
              task_id='dp-cluster-delete-task',
              cluster_id=create_spark_cluster.output,
              trigger_rule=TriggerRule.ALL_DONE,
          )

          # Формирование DAG из указанных выше этапов
          create_spark_cluster >> poke_spark_processing >> delete_spark_cluster
      ```

      Где:

      * `YC_DP_AZ` — зона доступности для кластера {{ dataproc-name }};
      * `YC_DP_SSH_PUBLIC_KEY` — открытая часть SSH-ключа для кластера {{ dataproc-name }};
      * `YC_DP_SUBNET_ID` — идентификатор подсети;
      * `YC_DP_SA_ID` — идентификатор сервисного аккаунта `my-editor`;
      * `YC_DP_METASTORE_URI` — IP-адрес кластера {{ metastore-name }};
      * `YC_BUCKET` — `<бакет_для_заданий_и_данных>`.

      {% endcut %}

   1. [Измените настройки кластера](../../../managed-airflow/operations/cluster-update.md#change-dependencies) {{ maf-name }}: в блоке **{{ ui-key.yacloud.mdb.forms.section_dependencies }}** добавьте `apache-airflow-providers-yandex` в список pip-пакетов и сохраните изменения.
   1. Загрузите DAG в кластер {{ maf-name }}: создайте в бакете `<бакет_для_заданий_и_данных>` папку `dags` и загрузите в нее файл `Data-Processing-DAG.py`.
   1. Откройте веб-интерфейс {{ AF }}.
   1. Убедитесь, что в разделе **DAGs** появился новый DAG `DATA_INGEST` с тегом `data-processing-and-airflow`.

      Загрузка DAG-файла из бакета может занять несколько минут.

   1. Чтобы запустить DAG, в строке с его именем нажмите кнопку ![image](../../../_assets/managed-airflow/trigger-dag.svg).

{% endlist %}

## Проверьте результат {#check-out}

{% list tabs group=instructions %}

- Высокий уровень безопасности

   1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.

      {% list tabs %}

      - Версия {{ AF }} ниже 3.0

        Результаты отображаются во вкладке **Grid**.

      - Версия {{ AF }} 3.0 и выше

        В центральной панели во вкладке **Overview** под графиком **Last Dag Run** нажмите на дату и время конкретного запуска.

      {% endlist %}

   1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления]({{ link-console-main }}) создается кластер {{ dataproc-name }}, выполняется задание PySpark и удаляется тот же кластер.
   1. Убедитесь, что в бакете `<бакет_для_выходных_данных_PySpark_задания>` появилась папка `countries`, а в ней — файл `part-00000-...`. Теперь данные из созданной таблицы хранятся в бакете {{ objstorage-name }}, а метаинформация о ней — в кластере {{ metastore-name }}.
   1. Проверьте, что в бакете `<бакет_для_сбора_логов_Spark>` появились логи выполнения PySpark-задания.

- Упрощенная настройка

   1. Чтобы отслеживать результаты выполнения задач, нажмите на название DAG.

      {% list tabs %}

      - Версия {{ AF }} ниже 3.0

        Результаты отображаются во вкладке **Grid**.

      - Версия {{ AF }} 3.0 и выше

        В центральной панели во вкладке **Overview** под графиком **Last Dag Run** нажмите на дату и время конкретного запуска.

      {% endlist %}

   1. Дождитесь, когда все три задачи в DAG перейдут в статус **Success**. Параллельно вы можете проверить, что в [консоли управления]({{ link-console-main }}) создается кластер {{ dataproc-name }}, выполняется задание PySpark и удаляется тот же кластер.
   1. Убедитесь, что в бакете `<бакет_для_заданий_и_данных>` появилась папка `countries`, а в ней — файл `part-00000-...`. Теперь данные из созданной таблицы хранятся в бакете {{ objstorage-name }}, а метаинформация о ней — в кластере {{ metastore-name }}.
   1. Проверьте, что в бакете `<бакет_для_заданий_и_данных>` появились логи выполнения PySpark-задания. Они записываются в папки `dataproc`, `user` и `var`.

{% endlist %}

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Чтобы за них не списывалась плата, удалите ресурсы, которые вы больше не будете использовать:

{% list tabs group=instructions %}

- Высокий уровень безопасности

   1. [Сервисные аккаунты](../../../iam/operations/sa/delete.md).
   1. [Бакеты {{ objstorage-name }}](../../../storage/operations/buckets/delete.md).
   1. [Кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-delete.md).
   1. [Кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-delete.md).
   1. [Таблицу маршрутизации](../../../vpc/operations/delete-route-table.md).
   1. [NAT-шлюз](../../../vpc/operations/delete-nat-gateway.md).
   1. [Группы безопасности](../../../vpc/operations/security-group-delete.md).
   1. [Облачные подсети](../../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `data-processing-network`.
   1. [Облачную сеть](../../../vpc/operations/network-delete.md).

- Упрощенная настройка

   1. [Сервисный аккаунт](../../../iam/operations/sa/delete.md).
   1. [Бакет {{ objstorage-name }}](../../../storage/operations/buckets/delete.md).
   1. [Кластер {{ metastore-name }}](../../../metadata-hub/operations/metastore/cluster-delete.md).
   1. [Кластер {{ maf-name }}](../../../managed-airflow/operations/cluster-delete.md).
   1. [Таблицу маршрутизации](../../../vpc/operations/delete-route-table.md).
   1. [NAT-шлюз](../../../vpc/operations/delete-nat-gateway.md).
   1. [Группу безопасности](../../../vpc/operations/security-group-delete.md), созданную по умолчанию в сети `data-processing-network`.
   1. [Облачные подсети](../../../vpc/operations/subnet-delete.md), созданные по умолчанию в сети `data-processing-network`.
   1. [Облачную сеть](../../../vpc/operations/network-delete.md).

{% endlist %}
