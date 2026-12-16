---
title: Использование OpenLineage в {{ msp-full-name }}
description: Как включить OpenLineage в {{ msp-name }}, вывести события в логи и отправить их HTTP-получателю.
alternate:
  - href: ru/managed-spark/operations/openlineage.md
    type: text/markdown
    title: Markdown version
---

# Использование OpenLineage

OpenLineage собирает метаданные о выполнении заданий {{ SPRK }} и о данных, которые они читают и записывают. В {{ msp-full-name }} библиотека OpenLineage входит в базовое окружение.

Чтобы включить сбор метаданных, добавьте обработчик OpenLineage в свойства задания и выберите способ вывода событий. Для проверки можно записывать события в логи. Для хранения и анализа передавайте их системе, которая принимает события OpenLineage.

## Перед началом работы {#before-you-begin}

Подготовьте кластер {{ msp-name }} и приложение Spark или PySpark. Для первой проверки используйте приложение, которое читает и записывает тестовые данные.

До запуска задания убедитесь, что в кластере включена [запись логов](cluster-create.md#create-cluster).

Если планируете отправлять события по HTTP, подготовьте получатель OpenLineage: узнайте его адрес, путь API и требования к авторизации. Получатель должен быть доступен по сети из окружения задания. Если получатель находится в интернете, настройте [исходящий доступ из подсети кластера](../concepts/network.md#addresses).

## Выберите способ вывода событий {#configure-openlineage}

Для обоих способов вывода подключите обработчик OpenLineage с помощью свойства:

```properties
spark.extraListeners=io.openlineage.spark.agent.OpenLineageSparkListener
```

Если в `spark.extraListeners` уже перечислены другие обработчики, сохраните их и добавьте обработчик OpenLineage через запятую.

Свойство `spark.openlineage.namespace` задает пространство имен заданий в событиях OpenLineage. В примерах используется `my-project`. При проверке задавайте отдельное пространство имен для каждого тестового запуска, чтобы отличить его события от других. Описание параметров приведено в [справочнике параметров OpenLineage](https://openlineage.io/docs/integrations/spark/configuration/spark_conf/).

### Вывод в логи {#console}

Для проверки сбора используйте следующие свойства:

#|
|| **Ключ** | **Значение** ||
|| `spark.extraListeners` | `io.openlineage.spark.agent.OpenLineageSparkListener` ||
|| `spark.openlineage.transport.type` | `console` ||
|| `spark.openlineage.namespace` | `my-project` ||
|#

Транспорт `console` записывает JSON-события через логгер `ConsoleTransport` на уровне `INFO`. Внешний получатель для такой проверки не нужен. Подробности — в [описании транспорта Console](https://openlineage.io/docs/integrations/spark/configuration/transport/#console).

Пример объекта `properties` для API:

```json
{
  "spark.extraListeners": "io.openlineage.spark.agent.OpenLineageSparkListener",
  "spark.openlineage.transport.type": "console",
  "spark.openlineage.namespace": "my-project"
}
```

### Отправка по HTTP {#http}

Для отправки событий подготовленному получателю используйте свойства:

#|
|| **Ключ** | **Значение** ||
|| `spark.extraListeners` | `io.openlineage.spark.agent.OpenLineageSparkListener` ||
|| `spark.openlineage.transport.type` | `http` ||
|| `spark.openlineage.transport.url` | `https://lineage.example.com` ||
|| `spark.openlineage.transport.endpoint` | `/api/v1/lineage` ||
|| `spark.openlineage.namespace` | `my-project` ||
|#

Замените `https://lineage.example.com` базовым адресом получателя. В свойстве `spark.openlineage.transport.endpoint` укажите путь API получателя. По умолчанию HTTP-транспорт использует путь `/api/v1/lineage`.

Пример не содержит авторизации. Если получатель ее требует, добавьте параметры `spark.openlineage.transport.auth.*` согласно его требованиям и [документации HTTP-транспорта](https://openlineage.io/docs/integrations/spark/configuration/transport/#http).

Пример объекта `properties` для API:

```json
{
  "spark.extraListeners": "io.openlineage.spark.agent.OpenLineageSparkListener",
  "spark.openlineage.transport.type": "http",
  "spark.openlineage.transport.url": "https://lineage.example.com",
  "spark.openlineage.transport.endpoint": "/api/v1/lineage",
  "spark.openlineage.namespace": "my-project"
}
```

Оба JSON-примера содержат только объект `properties`. Остальные поля запроса заполните по инструкции создания задания [Spark](jobs-spark.md#create) или [PySpark](jobs-pyspark.md#create).

## Настройте и запустите задание {#job-settings}

{% note warning %}

Создание задания сразу запускает его выполнение.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. Откройте кластер, перейдите в раздел **{{ ui-key.yacloud.mdb.cluster.switch_jobs }}** и нажмите **{{ ui-key.yacloud.spark.jobs.create_action }}**.
    1. Заполните параметры приложения и выберите базовое окружение по инструкции создания задания [Spark](jobs-spark.md#create) или [PySpark](jobs-pyspark.md#create).
    1. Раскройте блок **{{ ui-key.yacloud.dataproc.jobs.label_advanced-settings }}**. В блоке **{{ ui-key.yacloud.dataproc.jobs.field_properties }}** укажите свойства для [вывода в логи](#console) или [отправки по HTTP](#http). Для каждого свойства нажмите **{{ ui-key.yacloud.dataproc.jobs.button_add-value }}** и укажите ключ и значение.
    1. В форме создания задания Spark или PySpark нажмите **{{ ui-key.yacloud.dataproc.jobs.button_create }}**.

- gRPC API {#grpc-api}

    1. [Получите IAM-токен](../api-ref/authentication.md) и сохраните его в переменной окружения `IAM_TOKEN`.

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Установите {{ api-examples.grpc.tool }}.

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Получите список базовых окружений вызовом [EnvironmentService/ListBase](../environment/api-ref/grpc/Environment/listBase.md). В поле `folder_id` передайте [идентификатор каталога](../../resource-manager/operations/folder/get-id.md), в котором находится кластер.

        ```bash
        grpcurl \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto yandex/cloud/spark/v1/environment/environment_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{"folder_id": "<идентификатор_каталога>"}' \
          {{ api-host-spark }}:{{ port-https }} \
          yandex.cloud.spark.v1.environment.EnvironmentService.ListBase
        ```

        Выберите окружение из массива `environments` и скопируйте его идентификатор из поля `info.id`.

    1. Подготовьте файл `job.json` с телом запроса [JobService/Create](../api-ref/grpc/Job/create.md). Пример создает задание PySpark, которое выводит события OpenLineage в логи.

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "name": "openlineage-test",
          "environment_id": "<идентификатор_базового_окружения>",
          "pyspark_job": {
            "main_python_file_uri": "<путь_к_файлу_python>",
            "properties": {
              "spark.extraListeners": "io.openlineage.spark.agent.OpenLineageSparkListener",
              "spark.openlineage.transport.type": "console",
              "spark.openlineage.namespace": "my-project"
            }
          }
        }
        ```

        Заполните поля запроса:

        * В `cluster_id` укажите идентификатор кластера из [списка кластеров](cluster-list.md#list-clusters).
        * В `environment_id` укажите идентификатор выбранного базового окружения.
        * В `main_python_file_uri` укажите путь к файлу `.py`, доступному для задания. Форматы пути и требования к правам приведены в [инструкции создания задания PySpark](jobs-pyspark.md#create).

        Для задания Spark замените объект `pyspark_job` на `spark_job`. Укажите путь к JAR-файлу в `main_jar_file_uri`, класс приложения в `main_class` и передайте настройки OpenLineage в `spark_job.properties`. Подробнее в [инструкции создания задания Spark](jobs-spark.md#create).

        В `properties` укажите значения для выбранного способа вывода событий — [в логи](#console) или [по HTTP](#http).

    1. Выполните вызов `JobService/Create` из каталога с файлом `job.json`.

        ```bash
        grpcurl \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto yandex/cloud/spark/v1/job_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-spark }}:{{ port-https }} \
          yandex.cloud.spark.v1.JobService.Create \
          < job.json
        ```

    1. Возьмите идентификатор операции из поля `id` ответа и проверьте результат создания задания вызовом [OperationService/Get](../api-ref/grpc/Operation/get.md). Затем [проверьте события OpenLineage](#verify).

{% endlist %}

## Проверьте события {#verify}

После запуска проверьте события выбранным способом:

* Для `console` откройте логи задания [Spark](jobs-spark.md#get-logs) или [PySpark](jobs-pyspark.md#get-logs) и найдите JSON-события от `ConsoleTransport`. Если событий нет, убедитесь, что в кластере включена запись логов.

* Для `http` проверьте прием событий на стороне получателя. При ошибке изучите сообщения OpenLineage в логах задания, затем проверьте адрес, сетевой доступ и авторизацию.

Найдите события, в которых значение `job.namespace` совпадает со значением `spark.openlineage.namespace` для теста. Чтобы сопоставить события одного запуска OpenLineage, сравните их значения `run.runId`. Например, у событий `START` и `COMPLETE` одного запуска идентификатор совпадает.

Фрагмент события об успешном завершении пакетного запуска:

```json
{
  "eventType": "COMPLETE",
  "run": {
    "runId": "c1b44568-ac51-4e31-b409-624c450617f2"
  },
  "job": {
    "namespace": "my-project"
  }
}
```

Хранение метаданных и отображение связей зависят от возможностей выбранного получателя. Состав метаданных также зависит от операций задания и поддержки источников данных библиотекой OpenLineage.
