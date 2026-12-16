[Документация Yandex Cloud](../index.md) > Yandex Managed Service for Apache Spark™ > Managed Service for Apache Spark™

# Yandex Managed Service for Apache Spark™

 - [Начало работы](quickstart.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

### Кластеры

 - [Информация об имеющихся кластерах](operations/cluster-list.md)

 - [Создание кластера](operations/cluster-create.md)

 - [Подключение к кластеру](operations/connect.md)

 - [Изменение кластера](operations/cluster-update.md)

 - [Обновление версии Apache Spark™](operations/cluster-version-update.md)

 - [Техническое обслуживание](operations/cluster-maintenance.md)

 - [Остановка и запуск кластера](operations/cluster-stop.md)

 - [Управление доступом к кластеру](operations/cluster-access.md)

 - [Удаление кластера](operations/cluster-delete.md)

### Окружения

 - [Создание окружения](operations/environment-create.md)

 - [Изменение окружения](operations/environment-update.md)

 - [Удаление окружения](operations/environment-delete.md)

### Задания (jobs)

 - [Задания Spark](operations/jobs-spark.md)

 - [Задания PySpark](operations/jobs-pyspark.md)

 - [Задания SparkConnect](operations/jobs-sparkconnect.md)

 - [Использование OpenLineage](operations/openlineage.md)

### Логи и мониторинг

 - [Мониторинг состояния кластера](operations/monitoring.md)

 - [Просмотр логов кластера](operations/cluster-logs.md)

 - [Мониторинг состояния Spark-приложений](operations/spark-monitoring.md)

 - [Диагностика и примеры устранения проблем производительности Spark-приложений](operations/spark-diagnostics.md)

## Практические руководства

 - [Все руководства](tutorials/index.md)

### Работа с данными в Object Storage

 - [Обзор](tutorials/object-storage-overview.md)

 - [Работа с Yandex Object Storage без использования Hive](tutorials/spark-without-hive.md)

 - [Использование локального каталога Hive](tutorials/spark-objstorage-integration.md)

 - [Интеграция с Apache Hive™ Metastore](tutorials/metastore-and-spark.md)

 - [Работа с таблицей формата Apache Iceberg™](tutorials/spark-simple-rw-job.md)

### Интеграция с Managed Service for Apache Airflow™

 - [Обзор](tutorials/airflow-overview.md)

 - [Запуск простого PySpark-задания](tutorials/airflow-spark-min.md)

 - [Работа с таблицами с использованием Apache Hive™ Metastore](tutorials/airflow-automation.md)

 - [Использование секрета Yandex Lockbox в PySpark-задании для подключения к Yandex Managed Service for PostgreSQL](tutorials/job-pyspark-secret-access.md)

 - [Интеграция с DataSphere](tutorials/spark-and-datasphere.md)

## Концепции

 - [Взаимосвязь ресурсов сервиса](concepts/index.md)

 - [Сеть в Yandex Managed Service for Apache Spark™](concepts/network.md)

 - [Квоты и лимиты](concepts/limits.md)

 - [Классы хостов](concepts/instance-types.md)

 - [Техническое обслуживание](concepts/maintenance.md)

 - [Автоматическое масштабирование](concepts/autoscaling.md)

 - [Свойства Apache Spark™](concepts/spark-properties.md)

 - [Управление доступом](security.md)

 - [Правила тарификации](pricing.md)

 - [Справочник метрик](metrics.md)

 - [Аудитные логи Audit Trails](at-ref.md)

## Справочник CLI (англ.)

 - [Overview](cli-ref/index.md)

### v0

 - [Overview](cli-ref/v0/index.md)

#### cluster

 - [Overview](cli-ref/v0/cluster/index.md)

 - [add-access-binding](cli-ref/v0/cluster/add-access-binding.md)

 - [create](cli-ref/v0/cluster/create.md)

 - [delete](cli-ref/v0/cluster/delete.md)

 - [get](cli-ref/v0/cluster/get.md)

 - [list](cli-ref/v0/cluster/list.md)

 - [list-access-bindings](cli-ref/v0/cluster/list-access-bindings.md)

 - [list-operations](cli-ref/v0/cluster/list-operations.md)

 - [remove-access-binding](cli-ref/v0/cluster/remove-access-binding.md)

 - [set-access-bindings](cli-ref/v0/cluster/set-access-bindings.md)

 - [start](cli-ref/v0/cluster/start.md)

 - [stop](cli-ref/v0/cluster/stop.md)

 - [update](cli-ref/v0/cluster/update.md)

#### job

 - [Overview](cli-ref/v0/job/index.md)

 - [cancel](cli-ref/v0/job/cancel.md)

 - [create-pyspark](cli-ref/v0/job/create-pyspark.md)

 - [create-spark](cli-ref/v0/job/create-spark.md)

 - [create-spark-connect](cli-ref/v0/job/create-spark-connect.md)

 - [get](cli-ref/v0/job/get.md)

 - [list](cli-ref/v0/job/list.md)

 - [log](cli-ref/v0/job/log.md)

#### maintenance

 - [Overview](cli-ref/v0/maintenance/index.md)

##### change-freeze

 - [Overview](cli-ref/v0/maintenance/change-freeze/index.md)

 - [create](cli-ref/v0/maintenance/change-freeze/create.md)

 - [get](cli-ref/v0/maintenance/change-freeze/get.md)

 - [get-limits](cli-ref/v0/maintenance/change-freeze/get-limits.md)

 - [list](cli-ref/v0/maintenance/change-freeze/list.md)

 - [terminate](cli-ref/v0/maintenance/change-freeze/terminate.md)

### cluster

 - [Overview](cli-ref/cluster/index.md)

 - [add-access-binding](cli-ref/cluster/add-access-binding.md)

 - [create](cli-ref/cluster/create.md)

 - [delete](cli-ref/cluster/delete.md)

 - [get](cli-ref/cluster/get.md)

 - [list](cli-ref/cluster/list.md)

 - [list-access-bindings](cli-ref/cluster/list-access-bindings.md)

 - [list-operations](cli-ref/cluster/list-operations.md)

 - [remove-access-binding](cli-ref/cluster/remove-access-binding.md)

 - [set-access-bindings](cli-ref/cluster/set-access-bindings.md)

 - [start](cli-ref/cluster/start.md)

 - [stop](cli-ref/cluster/stop.md)

 - [update](cli-ref/cluster/update.md)

### job

 - [Overview](cli-ref/job/index.md)

 - [cancel](cli-ref/job/cancel.md)

 - [create-pyspark](cli-ref/job/create-pyspark.md)

 - [create-spark](cli-ref/job/create-spark.md)

 - [create-spark-connect](cli-ref/job/create-spark-connect.md)

 - [get](cli-ref/job/get.md)

 - [list](cli-ref/job/list.md)

 - [log](cli-ref/job/log.md)

### maintenance

 - [Overview](cli-ref/maintenance/index.md)

#### change-freeze

 - [Overview](cli-ref/maintenance/change-freeze/index.md)

 - [create](cli-ref/maintenance/change-freeze/create.md)

 - [get](cli-ref/maintenance/change-freeze/get.md)

 - [get-limits](cli-ref/maintenance/change-freeze/get-limits.md)

 - [list](cli-ref/maintenance/change-freeze/list.md)

 - [terminate](cli-ref/maintenance/change-freeze/terminate.md)

 - [Справочник Terraform](tf-ref.md)

## Справочник API

 - [Аутентификация в API](api-ref/authentication.md)

### gRPC (англ.)

 - [Overview](api-ref/grpc/index.md)

#### ChangeFreeze

 - [Overview](api-ref/grpc/ChangeFreeze/index.md)

 - [Create](api-ref/grpc/ChangeFreeze/create.md)

 - [Get](api-ref/grpc/ChangeFreeze/get.md)

 - [List](api-ref/grpc/ChangeFreeze/list.md)

 - [Terminate](api-ref/grpc/ChangeFreeze/terminate.md)

 - [GetLimits](api-ref/grpc/ChangeFreeze/getLimits.md)

#### Cluster

 - [Overview](api-ref/grpc/Cluster/index.md)

 - [Get](api-ref/grpc/Cluster/get.md)

 - [List](api-ref/grpc/Cluster/list.md)

 - [Create](api-ref/grpc/Cluster/create.md)

 - [Update](api-ref/grpc/Cluster/update.md)

 - [Delete](api-ref/grpc/Cluster/delete.md)

 - [Start](api-ref/grpc/Cluster/start.md)

 - [Stop](api-ref/grpc/Cluster/stop.md)

 - [ListOperations](api-ref/grpc/Cluster/listOperations.md)

 - [ListAccessBindings](api-ref/grpc/Cluster/listAccessBindings.md)

 - [SetAccessBindings](api-ref/grpc/Cluster/setAccessBindings.md)

 - [UpdateAccessBindings](api-ref/grpc/Cluster/updateAccessBindings.md)

#### Job

 - [Overview](api-ref/grpc/Job/index.md)

 - [List](api-ref/grpc/Job/list.md)

 - [Create](api-ref/grpc/Job/create.md)

 - [Get](api-ref/grpc/Job/get.md)

 - [ListLog](api-ref/grpc/Job/listLog.md)

 - [Cancel](api-ref/grpc/Job/cancel.md)

#### Maintenance

 - [Overview](api-ref/grpc/Maintenance/index.md)

 - [List](api-ref/grpc/Maintenance/list.md)

 - [Get](api-ref/grpc/Maintenance/get.md)

 - [Reschedule](api-ref/grpc/Maintenance/reschedule.md)

#### Operation

 - [Overview](api-ref/grpc/Operation/index.md)

 - [Get](api-ref/grpc/Operation/get.md)

 - [Cancel](api-ref/grpc/Operation/cancel.md)

#### Managed Spark Environment API

 - [Overview](environment/api-ref/grpc/index.md)

##### Environment

 - [Overview](environment/api-ref/grpc/Environment/index.md)

 - [Get](environment/api-ref/grpc/Environment/get.md)

 - [GetBase](environment/api-ref/grpc/Environment/getBase.md)

 - [List](environment/api-ref/grpc/Environment/list.md)

 - [ListBase](environment/api-ref/grpc/Environment/listBase.md)

 - [Create](environment/api-ref/grpc/Environment/create.md)

 - [Update](environment/api-ref/grpc/Environment/update.md)

 - [Delete](environment/api-ref/grpc/Environment/delete.md)

 - [ListOperations](environment/api-ref/grpc/Environment/listOperations.md)

##### Operation

 - [Overview](environment/api-ref/grpc/Operation/index.md)

 - [Get](environment/api-ref/grpc/Operation/get.md)

 - [Cancel](environment/api-ref/grpc/Operation/cancel.md)

 - [История изменений](release-notes.md)