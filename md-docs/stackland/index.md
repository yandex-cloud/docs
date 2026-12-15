[Документация Yandex Cloud](../index.md) > Yandex Cloud Stackland > Yandex Cloud Stackland

# Yandex Cloud Stackland

Платформа контейнеризации с интегрированными PaaS‑сервисами Yandex Cloud. Объединяет все необходимые компоненты для централизованного управления микросервисными и ИИ‑приложениями.

Stackland базируется на Kubernetes®, что позволяет работать с привычными инструментами для управления микросервисными приложениями, а также управлять платформенными сервисами Yandex Cloud через Kubernetes API.

В платформу интегрированы объектное хранилище, Managed Service for PostgreSQL, Managed Service for ClickHouse®, Managed Service for Apache Kafka®, а также готовый инструментарий для обеспечения приложений доступом к графическим ускорителям и высокопроизводительным сетям для задач распределенного инференса. Запланирована интеграция баз данных с поддержкой векторного поиска для RAG-сценариев.

Платформа позволит быстро развернуть в закрытом контуре AI Studio для разработки AI-приложений и агентов, а также SpeechSense для речевой аналитики и DataLens Platform для бизнес-аналитики и работы с каталогом метаданных.

# Yandex Cloud Stackland

 - [Что нового](release-notes.md)

 - [Установка через BareMetal Extend](tutorials/install-with-baremetal-extend.md)

 - [Самостоятельная установка](quickstart.md)

 - [Установка в существующий Kubernetes](kubernetes/index.md)

## Практические руководства

 - [Все руководства](tutorials/index.md)

 - [Установить Stackland на Yandex BareMetal](tutorials/install-on-yc-bms.md)

 - [Установка Stackland на Yandex BareMetal через PXE](tutorials/install-on-yc-bms-pxe.md)

 - [Установка Stackland на виртуальные машины в Yandex Cloud](tutorials/install-on-yc-vm.md)

 - [Настройка внешнего доступа к поду в кластере](tutorials/expose-app-domain.md)

 - [Проверка подписи собственных образов](tutorials/verify-own-image-signatures.md)

 - [Аутентификация через OpenID Connect](tutorials/connect-oidc-federation.md)

## Пошаговые инструкции

 - [Все инструкции](operations/index.md)

### Пользователи и группы

 - [Создать пользователя](operations/iam/create-user.md)

 - [Создать группу пользователей](operations/iam/create-group.md)

 - [Подключить SAML-федерацию](operations/iam/connect-saml-federation.md)

 - [Настроить SCIM](operations/iam/configure-scim.md)

 - [Заменить токен SCIM-подключения](operations/iam/rotate-scim-token.md)

 - [Отключить встроенных пользователей](operations/iam/disable-local-users.md)

 - [Назначить права доступа](operations/iam/assign-role.md)

 - [Создать резервную копию YDB](operations/iam/ydb-backup.md)

 - [Восстановить YDB из резервной копии](operations/iam/ydb-restore.md)

### Базы данных и аналитика

#### Managed Service for PostgreSQL

 - [Создать кластер PostgreSQL](operations/postgresql/create-cluster.md)

 - [Изменить настройки кластера](operations/postgresql/edit-cluster.md)

 - [Создать пользователя](operations/postgresql/create-user.md)

 - [Изменить пользователя](operations/postgresql/edit-user.md)

 - [Удалить пользователя](operations/postgresql/delete-user.md)

 - [Создать базу данных](operations/postgresql/create-database.md)

 - [Изменить базу данных](operations/postgresql/edit-database.md)

 - [Удалить базу данных](operations/postgresql/delete-database.md)

 - [Диагностика производительности](operations/postgresql/performance-diagnostics.md)

 - [Создать резервную копию](operations/postgresql/new-copy.md)

 - [Восстановить кластер](operations/postgresql/recover-copy.md)

 - [Удалить кластер](operations/postgresql/delete-cluster.md)

#### Managed OpenSearch

 - [Создать кластер](operations/opensearch/create-cluster.md)

 - [Изменить настройки кластера](operations/opensearch/edit-cluster.md)

 - [Подключиться к кластеру](operations/opensearch/connect.md)

 - [Управлять резервными копиями](operations/opensearch/backups.md)

 - [Восстановить кластер](operations/opensearch/recover-copy.md)

 - [Удалить кластер](operations/opensearch/delete-cluster.md)

#### Managed Service for ClickHouse®

 - [Создать кластер ClickHouse®](operations/clickhouse/create-cluster.md)

 - [Изменить настройки кластера](operations/clickhouse/edit-cluster.md)

 - [Создать резервную копию](operations/clickhouse/new-copy.md)

 - [Восстановить кластер](operations/clickhouse/recover-copy.md)

 - [Удалить кластер](operations/clickhouse/delete-cluster.md)

 - [Создать базу данных](operations/clickhouse/create-database.md)

 - [Изменить базу данных](operations/clickhouse/edit-database.md)

 - [Удалить базу данных](operations/clickhouse/delete-database.md)

 - [Создать роль](operations/clickhouse/create-role.md)

 - [Изменить роль](operations/clickhouse/edit-role.md)

 - [Удалить роль](operations/clickhouse/delete-role.md)

 - [Создать пользователя](operations/clickhouse/create-user.md)

 - [Изменить пользователя](operations/clickhouse/edit-user.md)

 - [Удалить пользователя](operations/clickhouse/delete-user.md)

#### Iceberg REST Catalog

 - [Создать каталог](operations/rest-catalog/create-catalog.md)

 - [Изменить каталог](operations/rest-catalog/edit-catalog.md)

 - [Назначить права на каталог](operations/rest-catalog/create-principal.md)

 - [Отозвать права на каталог](operations/rest-catalog/delete-principal.md)

 - [Удалить каталог](operations/rest-catalog/delete-catalog.md)

#### Managed Service for Trino

 - [Создать кластер Trino](operations/trino/create-cluster.md)

 - [Изменить настройки кластера](operations/trino/edit-cluster.md)

 - [Удалить кластер](operations/trino/delete-cluster.md)

 - [Создать каталог](operations/trino/create-catalog.md)

 - [Изменить настройки каталога](operations/trino/edit-catalog.md)

 - [Удалить каталог](operations/trino/delete-catalog.md)

#### YTsaurus

 - [Включить YTsaurus](operations/ytsaurus/enable.md)

 - [Изменить настройки кластера](operations/ytsaurus/edit-cluster.md)

 - [Получить пароль и токен администратора](operations/ytsaurus/get-admin-credentials.md)

 - [Открыть веб-интерфейс](operations/ytsaurus/connect-ui.md)

 - [Подключиться к HTTP-прокси](operations/ytsaurus/connect-api.md)

 - [Отключить YTsaurus](operations/ytsaurus/disable.md)

### Оркестрация данных

#### Managed Service for Apache Airflow™

 - [Включить Managed Service for Apache Airflow™](operations/airflow/enable.md)

 - [Создать кластер Apache Airflow™](operations/airflow/create-cluster.md)

 - [Изменить настройки кластера Apache Airflow™](operations/airflow/edit-cluster.md)

 - [Получить учетные данные администратора Apache Airflow™](operations/airflow/get-admin-credentials.md)

 - [Открыть веб-интерфейс Apache Airflow™](operations/airflow/connect-ui.md)

 - [Загрузить DAG-файлы в Apache Airflow™](operations/airflow/upload-dags.md)

 - [Запустить DAG в Apache Airflow™](operations/airflow/run-dag.md)

 - [Посмотреть результаты и логи задач Apache Airflow™](operations/airflow/view-logs.md)

 - [Настроить Connections в Apache Airflow™](operations/airflow/manage-connections.md)

 - [Настроить Variables в Apache Airflow™](operations/airflow/manage-variables.md)

 - [Сохранить и восстановить Connections и Variables в Apache Airflow™](operations/airflow/export-settings.md)

 - [Приостановить или возобновить кластер Apache Airflow™](operations/airflow/pause-resume.md)

 - [Удалить кластер Apache Airflow™](operations/airflow/delete-cluster.md)

 - [Устранение неполадок Apache Airflow™](operations/airflow/troubleshooting.md)

 - [Отключить Managed Service for Apache Airflow™](operations/airflow/disable.md)

### Бакеты

 - [Создать бакет](operations/storage/create-bucket.md)

 - [Создать AccessKey](operations/storage/create-accesskey.md)

 - [Удалить бакет](operations/storage/delete-bucket.md)

 - [Удалить AccessKey](operations/storage/delete-accesskey.md)

### Брокер сообщений

 - [Создать кластер](operations/kafka/create-cluster.md)

 - [Создать топик](operations/kafka/create-topic.md)

 - [Создать пользователя](operations/kafka/create-user.md)

 - [Подключиться к кластеру](operations/kafka/connect-to-kafka.md)

 - [Удалить кластер](operations/kafka/delete-cluster.md)

 - [Удалить топик](operations/kafka/delete-topic.md)

 - [Удалить пользователя](operations/kafka/delete-user.md)

### Логирование

 - [Посмотреть логи](operations/logging/logs-view.md)

 - [Восстановить Loki в standalone-режиме при заполнении PVC](operations/logging/loki-recovery.md)

### Мониторинг

 - [Создать дашборд](operations/monitoring/dashboard-create.md)

 - [Изменить дашборд](operations/monitoring/dashboard-update.md)

 - [Удалить дашборд](operations/monitoring/dashboard-delete.md)

 - [Управление доступом к дашбордам](operations/monitoring/dashboard-access.md)

 - [Создать канал уведомлений](operations/monitoring/alerts-create-contact-point.md)

 - [Создать правило алертинга](operations/monitoring/alerts-create-rule.md)

### DataLens Platform

 - [Загрузить образы](operations/datalens/install-images.md)

 - [Включить DataLens Platform](operations/datalens/configure.md)

 - [Отключить DataLens Platform](operations/datalens/disable.md)

### Политики

 - [Активировать пресет с политиками](operations/policy-manager/apply-preset.md)

 - [Деактивировать политику](operations/policy-manager/apply-mute.md)

 - [Удалить пресет с политиками](operations/policy-manager/delete-preset.md)

 - [Посмотреть отчеты об уязвимостях](operations/policy-manager/view-vulnerability-reports.md)

### Проекты

 - [Все инструкции](operations/projects/index.md)

 - [Создать проект](operations/projects/create-project.md)

 - [Управлять пространствами имен](operations/projects/manage-namespaces.md)

 - [Настроить роли проекта](operations/projects/project-roles.md)

 - [Установить квоты в пространствах имен](operations/projects/namespace-quotas.md)

 - [Создать квоту для проекта](operations/projects/quotas.md)

### SpeechSense

 - [Загрузить образы](operations/speechsense/install-images.md)

 - [Настроить и активировать](operations/speechsense/configure.md)

 - [Отключить](operations/speechsense/disable.md)

### Secrets Store

 - [Инъекция секретов в переменные окружения](operations/secrets-store/inject-secrets-env.md)

 - [Инъекция секретов через ConfigMap](operations/secrets-store/inject-secrets-configmap.md)

 - [Диагностика Secrets Store](operations/secrets-store/troubleshooting.md)

### AI Studio generic 3.0

 - [Загрузить образы](operations/ai-studio-3/install-images.md)

 - [Включить AI Studio](operations/ai-studio-3/configure.md)

 - [Отключить AI Studio](operations/ai-studio-3/disable.md)

### Model Gallery и Agent Atelier (устарело)

 - [Загрузить образы](operations/ai-studio/install-images.md)

 - [Включить модули](operations/ai-studio/configure.md)

 - [Отключить модули](operations/ai-studio/disable.md)

### Дисковая подсистема

 - [Диагностика дисковой подсистемы](operations/disk-storage/troubleshooting.md)

 - [Переключить класс хранилища компонента](operations/disk-storage/change-storage-class.md)

### Управление кластером

 - [Обновить кластер](operations/cluster/upgrade-cluster.md)

 - [Масштабирование кластера](operations/cluster/scale-cluster.md)

## Концепции

 - [Проекты](concepts/projects.md)

 - [Ресурсная модель](concepts/resource-model.md)

 - [Синхронизация пользователей и групп по SCIM](concepts/scim.md)

 - [Масштабирование кластера](concepts/cluster-scaling.md)

 - [Лицензирование](concepts/licensing.md)

### Компоненты

 - [Обзор](concepts/components/overview.md)

 - [Certificate Manager](concepts/components/certificate-manager.md)

 - [DNS](concepts/components/dns.md)

 - [IAM](concepts/components/iam.md)

 - [Logging Stack](concepts/components/logging.md)

 - [Managed Service for Apache Kafka®](concepts/components/kafka.md)

 - [Managed Service for PostgreSQL](concepts/components/postgresql.md)

 - [Managed OpenSearch](concepts/components/opensearch.md)

 - [Managed Service for Apache Airflow™](concepts/components/airflow.md)

 - [Managed Service for ClickHouse®](concepts/components/clickhouse.md)

 - [Iceberg REST Catalog](concepts/components/rest-catalog.md)

 - [Managed Service for Trino](concepts/components/trino.md)

 - [YTsaurus](concepts/components/ytsaurus.md)

 - [DataLens Platform](concepts/components/datalens.md)

 - [Monitoring](concepts/components/monitoring.md)

 - [Object Storage](concepts/components/storage.md)

 - [Дисковая подсистема](concepts/components/disk-storage.md)

 - [Поддержка NVIDIA® GPU](concepts/components/gpu.md)

 - [Policy Manager](concepts/components/policy-manager.md)

 - [Secrets Store](concepts/components/secrets-store.md)

 - [SpeechSense](concepts/components/speechsense.md)

 - [AI Studio generic 3.0](concepts/components/ai-studio-3.md)

 - [Model Gallery и Agent Atelier (устарело)](concepts/components/ai-studio.md)

### Мониторинг кластера

 - [Мониторинг ClickHouse](concepts/cluster-monitoring/clickhouse-monitoring.md)

 - [Метрики дашборда NVIDIA® DCGM](concepts/cluster-monitoring/nvidia-dcgm-monitoring.md)

 - [Метрики дашборда NVIDIA® DCGM с MIG](concepts/cluster-monitoring/nvidia-dcgm-mig-monitoring.md)

 - [Метрики дашборда NVIDIA® DCGM без MIG](concepts/cluster-monitoring/nvidia-dcgm-no-mig-monitoring.md)

 - [Мониторинг оборудования](concepts/hardware-monitoring.md)

 - [Управление доступом](access-management.md)

 - [Правила тарификации](pricing.md)

 - [Диагностика и устранение неполадок](operations/troubleshooting.md)

## Сборник рецептов администратора Stackland

 - [Все рецепты](cookbooks/index.md)

### Проектирование и развертывание инсталляции Stackland

 - [Архитектура Yandex Cloud Stackland и роли компонентов](cookbooks/installation/01-architecture-and-components.md)

 - [Подготовка к инсталляции](cookbooks/installation/02-installation-preparation.md)

 - [Запуск инсталляции](cookbooks/installation/03-installation-launch.md)

 - [Диагностика компонентов](cookbooks/installation/04-components-diagnostics.md)

 - [Первичная настройка](cookbooks/installation/05-initial-setup.md)

### Запуск команды разработки в инсталляцию

 - [Проектирование модели доступов](cookbooks/dev-team-onboarding/01-access-model-design.md)

 - [Подготовка проекта и пространств имен команды](cookbooks/dev-team-onboarding/02-project-and-namespaces.md)

 - [Настройка прав в IAM](cookbooks/dev-team-onboarding/03-iam-permissions.md)

 - [Настройка квот](cookbooks/dev-team-onboarding/04-quotas.md)

### Политики, безопасность и эксплуатационные ограничения

 - [Внедрение политик безопасности и аудит конфигураций](cookbooks/security-policies/01-security-policies-and-audit.md)

### Обновления Stackland

 - [Обновление кластера](cookbooks/updates/01-cluster-update.md)