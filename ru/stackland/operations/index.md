---
alternate:
  - href: ru/stackland/operations/index.md
    type: text/markdown
    title: Markdown version
---
# Пошаговые инструкции

## {{ iam-name }} {#iam}

* [Создать пользователя](iam/create-user.md)
* [Создать группу пользователей](iam/create-group.md)
* [Подключить SAML-федерацию](iam/connect-saml-federation.md)
* [Настроить SCIM](iam/configure-scim.md)
* [Заменить токен SCIM-подключения](iam/rotate-scim-token.md)
* [Отключить встроенных пользователей](iam/disable-local-users.md)
* [Назначить права доступа](iam/assign-role.md)
* [Создать резервную копию YDB](iam/ydb-backup.md)
* [Восстановить YDB из резервной копии](iam/ydb-restore.md)

## Базы данных {#databases}

{{ mpg-name }}:

* [Создать кластер PostgreSQL](postgresql/create-cluster.md)
* [Изменить настройки кластера](postgresql/edit-cluster.md)
* [Создать пользователя](postgresql/create-user.md)
* [Изменить пользователя](postgresql/edit-user.md)
* [Удалить пользователя](postgresql/delete-user.md)
* [Создать базу данных](postgresql/create-database.md)
* [Изменить базу данных](postgresql/edit-database.md)
* [Удалить базу данных](postgresql/delete-database.md)
* [Создать резервную копию](postgresql/new-copy.md)
* [Восстановить кластер](postgresql/recover-copy.md)
* [Удалить кластер](postgresql/delete-cluster.md)

Managed OpenSearch:

* [Создать кластер](opensearch/create-cluster.md)
* [Изменить настройки кластера](opensearch/edit-cluster.md)
* [Подключиться к кластеру](opensearch/connect.md)
* [Управлять резервными копиями](opensearch/backups.md)
* [Восстановить кластер](opensearch/recover-copy.md)
* [Удалить кластер](opensearch/delete-cluster.md)

{{ mch-name }}:

* [Создать кластер {{ CH }}](clickhouse/create-cluster.md)
* [Изменить настройки кластера](clickhouse/edit-cluster.md)
* [Создать резервную копию](clickhouse/new-copy.md)
* [Восстановить кластер](clickhouse/recover-copy.md)
* [Удалить кластер](clickhouse/delete-cluster.md)
* [Создать базу данных](clickhouse/create-database.md)
* [Изменить базу данных](clickhouse/edit-database.md)
* [Удалить базу данных](clickhouse/delete-database.md)
* [Создать роль](clickhouse/create-role.md)
* [Изменить роль](clickhouse/edit-role.md)
* [Удалить роль](clickhouse/delete-role.md)
* [Создать пользователя](clickhouse/create-user.md)
* [Изменить пользователя](clickhouse/edit-user.md)
* [Удалить пользователя](clickhouse/delete-user.md)

{{ yt-name }}:

* [Включить {{ yt-name }}](ytsaurus/enable.md)
* [Изменить настройки кластера](ytsaurus/edit-cluster.md)
* [Получить пароль и токен администратора](ytsaurus/get-admin-credentials.md)
* [Открыть веб-интерфейс](ytsaurus/connect-ui.md)
* [Подключиться к HTTP-прокси](ytsaurus/connect-api.md)
* [Отключить {{ yt-name }}](ytsaurus/disable.md)

## Оркестрация данных {#airflow}

{{ maf-name }}:

* [Включить {{ maf-name }}](airflow/enable.md)
* [Создать кластер {{ AF }}](airflow/create-cluster.md)
* [Изменить настройки кластера {{ AF }}](airflow/edit-cluster.md)
* [Получить учетные данные администратора {{ AF }}](airflow/get-admin-credentials.md)
* [Открыть веб-интерфейс {{ AF }}](airflow/connect-ui.md)
* [Загрузить DAG-файлы в {{ AF }}](airflow/upload-dags.md)
* [Запустить DAG в {{ AF }}](airflow/run-dag.md)
* [Посмотреть результаты и логи задач {{ AF }}](airflow/view-logs.md)
* [Настроить Connections в {{ AF }}](airflow/manage-connections.md)
* [Настроить Variables в {{ AF }}](airflow/manage-variables.md)
* [Сохранить и восстановить Connections и Variables в {{ AF }}](airflow/export-settings.md)
* [Приостановить или возобновить кластер {{ AF }}](airflow/pause-resume.md)
* [Удалить кластер {{ AF }}](airflow/delete-cluster.md)
* [Устранение неполадок {{ AF }}](airflow/troubleshooting.md)
* [Отключить {{ maf-name }}](airflow/disable.md)

## {{ rest-catalog-name }} {#rest-catalog}

* [Создать каталог](rest-catalog/create-catalog.md)
* [Изменить каталог](rest-catalog/edit-catalog.md)
* [Назначить права на каталог](rest-catalog/create-principal.md)
* [Отозвать права на каталог](rest-catalog/delete-principal.md)
* [Удалить каталог](rest-catalog/delete-catalog.md)

## Бакеты {#buckets}

* [Создать бакет](storage/create-bucket.md)
* [Создать AccessKey](storage/create-accesskey.md)
* [Удалить бакет](storage/delete-bucket.md)
* [Удалить AccessKey](storage/delete-accesskey.md)

## Брокер сообщений {#broker}

* [Создать кластер {{ KF }}](kafka/create-cluster.md)
* [Создать топик](kafka/create-topic.md)
* [Создать пользователя](kafka/create-user.md)
* [Подключиться к кластеру](kafka/connect-to-kafka.md)
* [Удалить кластер](kafka/delete-cluster.md)
* [Удалить топик](kafka/delete-topic.md)
* [Удалить пользователя](kafka/delete-user.md)

## Логирование {#logging}

* [Посмотреть логи](logging/logs-view.md)
* [Восстановить Loki в standalone-режиме при заполнении PVC](logging/loki-recovery.md)

## Мониторинг {#monitoring}

* [Создать дашборд](monitoring/dashboard-create.md)
* [Изменить дашборд](monitoring/dashboard-update.md)
* [Удалить дашборд](monitoring/dashboard-delete.md)
* [Управлять доступом к дашбордам](monitoring/dashboard-access.md)
* [Создать канал уведомлений](monitoring/alerts-create-contact-point.md)
* [Создать правило алертинга](monitoring/alerts-create-rule.md)

## {{ datalens-platform-name }} {#datalens}

* [Установить образы](datalens/install-images.md)
* [Включить {{ datalens-platform-name }}](datalens/configure.md)
* [Отключить {{ datalens-platform-name }}](datalens/disable.md)

## Политики {#policies}

* [Активировать пресет с политиками](policy-manager/apply-preset.md)
* [Деактивировать политику](policy-manager/apply-mute.md)
* [Удалить пресет с политиками](policy-manager/delete-preset.md)
* [Посмотреть отчеты об уязвимостях](policy-manager/view-vulnerability-reports.md)

## {{ speechsense-name }} {#speechsense}

* [Загрузить образы](speechsense/install-images.md)
* [Настроить и активировать](speechsense/configure.md)
* [Отключить](speechsense/disable.md)

## {{ ai-studio-name }} generic 3.0 {#ai-studio}

* [Загрузить образы](ai-studio-3/install-images.md)
* [Включить {{ ai-studio-name }}](ai-studio-3/configure.md)
* [Отключить {{ ai-studio-name }}](ai-studio-3/disable.md)

## {{ model-gallery-name }} и {{ agent-atelier-name }} (устарело) {#legacy-ai-studio}

* [Загрузить образы](ai-studio/install-images.md)
* [Включить модули](ai-studio/configure.md)
* [Отключить модули](ai-studio/disable.md)

## Проекты {#projects}

* [Создать проект](projects/create-project.md)
* [Управлять пространствами имен](projects/manage-namespaces.md)
* [Настроить роли проекта](projects/project-roles.md)
* [Установить квоты проекта](projects/namespace-quotas.md)

## Дисковая подсистема {#disk-storage}

* [Диагностика дисковой подсистемы](disk-storage/troubleshooting.md)
* [Переключить класс хранилища компонента](disk-storage/change-storage-class.md)

## Управление кластером {#cluster-management}

* [Обновить кластер](cluster/upgrade-cluster.md)
* [Масштабирование кластера](cluster/scale-cluster.md)
