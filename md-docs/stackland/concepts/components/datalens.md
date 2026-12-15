[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Stackland](../../index.md) > Концепции > [Компоненты](overview.md) > DataLens Platform

# DataLens Platform

Yandex DataLens Platform — модуль Stackland для бизнес-аналитики и работы с каталогом метаданных. В текущую поставку входят два компонента:

| Компонент | Назначение | Ресурс конфигурации |
| --- | --- | --- |
| DataLens | Подключение к источникам данных, анализ и визуализация, создание датасетов, чартов и дашбордов. | `DataLensConfig/main` |
| DataCatalog | Сбор, поиск и управление метаданными, описаниями и связями объектов данных. | `DataCatalogConfig/main` |

В консоли Stackland оба компонента объединены в карточку **DataLens Platform**. Каждый компонент устанавливается и настраивается отдельно. DataCatalog — обязательная зависимость DataLens; включение `DataLensConfig` не включает `DataCatalogConfig` автоматически.

Образы модуля загружаются отдельно от базовой поставки Stackland. Для работы DataLens необходима лицензия, применённая на сервере лицензий Stackland. Порядок подготовки описан в [инструкции по включению](../../operations/datalens/configure.md).

## Основные возможности {#features}

* Создание интерактивных дашбордов и чартов.
* Подключение к источникам данных, создание датасетов и выполнение запросов.
* Совместная работа с коллекциями и воркбуками.
* Аутентификация и управление доступом через Identity and Access Management.
* Управление подключениями через Connection Manager.
* Сбор и поиск метаданных с помощью DataCatalog.
* Файловые подключения CSV/XLSX, импорт и экспорт воркбуков, фоновые экспорты данных.
* Подключение AI-модели для нейроаналитика DataLens и генеративного AI в DataCatalog.

## Доступ к интерфейсу {#ui}

Веб-интерфейс модуля доступен по адресу `https://datalens.sys.<домен кластера>`. Его также можно открыть кнопкой **Открыть сервис** в карточке **DataLens Platform**. Для входа используется аутентификация через Identity and Access Management.

## Управление доступом {#access}

Пользователи и их права управляются в Identity and Access Management.

При первом включении DataLens автоматически создаётся группа `stackland-datalens-admins`, в которую добавляется администратор кластера. Пользователи этой группы получают роль `datalens.admin`. Чтобы выдать административный доступ к DataLens, добавьте пользователя в эту группу.

## Зависимости {#dependencies}

Для установки модуля включите следующие компоненты и дождитесь их готовности:

* [Certificate Manager](certificate-manager.md) и Ingress — TLS-сертификаты и доступ к сервисам.
* [Identity and Access Management](iam.md) — аутентификация и авторизация пользователей.
* [Managed Service for PostgreSQL](postgresql.md) — служебные базы DataLens и DataCatalog.
* Managed Service for OpenSearch — поисковый индекс DataCatalog.
* [Object Storage](storage.md) — резервные копии PostgreSQL, файлы и результаты экспорта DataLens.
* [Managed Service for ClickHouse®](clickhouse.md) — обработка файловых подключений DataLens и зависимость Connection Manager.
* [Managed Service for Apache Kafka®](kafka.md) — зависимость Connection Manager.
* Lockbox и Connection Manager — хранение секретов и управление подключениями к источникам данных.

После готовности Connection Manager включите DataCatalog, затем DataLens. Порядок действий описан в [инструкции по включению](../../operations/datalens/configure.md).

## Ресурсы DataCatalog {#datacatalog-resources}

При планировании ресурсов кластера учитывайте потребление DataCatalog. Основные запросы ресурсов при настройках по умолчанию:

| Подсистема | Число экземпляров | CPU и RAM на экземпляр | Диск на экземпляр |
| --- | --- | --- | --- |
| PostgreSQL | 1 | 2 CPU, 8 GiB | 50 GiB |
| Узлы хранения OpenSearch | 3 | 4 CPU, 16 GiB | 50 GiB |
| ML-сервис | 2 | 4 CPU, 6 GiB | — |

Таблица не включает ресурсы остальных служебных процессов DataCatalog. При расчёте ёмкости кластера учитывайте их, а также потребление DataLens и общих зависимостей модуля.

По умолчанию хранилища DataCatalog используют класс `stackland-other`. Перед установкой проверьте его наличие или выберите существующие классы в [конфигурации DataCatalog](#datacatalog-configuration). Смена класса хранилища не переносит существующие данные; класс OpenSearch после создания изменить нельзя.

## Конфигурация {#configuration}

Компоненты управляются ресурсами `DataLensConfig/main` и `DataCatalogConfig/main`. По умолчанию оба компонента выключены. При изменении существующей конфигурации сохраняйте остальные параметры.

### DataLens {#datalens-configuration}

Пример:

```yaml
apiVersion: stackland.yandex.cloud/v1alpha1
kind: DataLensConfig
metadata:
  name: main
spec:
  enabled: true
  settings:
    clusterIssuer: "stackland-default"
    redis:
      storageSize: "1Gi"
      storageClass: ""
    database:
      instances: 3
      storageSize: "2Gi"
      logLevel: "info"
      storageClass: ""
      resources:
        requests:
          cpu: "200m"
          memory: "256Mi"
        limits:
          cpu: "1000m"
          memory: "1Gi"
```

Где:

* `enabled` — включает или отключает DataLens.
* `settings.files.clickhouse` и `settings.files.keeper` — размер диска (`storageSize`), класс хранилища (`storageClass`) и ресурсы (`resources`) обработки файлов. Подробнее см. в [инструкции](../../operations/datalens/configure.md#files).
* `settings.redis.storageSize` — размер постоянного хранилища очередей и служебных данных. При установке по умолчанию `1Gi`. После установки размер можно увеличить.
* `settings.redis.storageClass` — класс постоянного хранилища очередей и служебных данных. Задаётся при установке. По умолчанию используется платформенный класс хранилища.
* `settings.clusterIssuer` — имя ClusterIssuer для TLS-сертификатов. По умолчанию `stackland-default`.
* `settings.database.instances` — количество инстансов PostgreSQL. По умолчанию один.
* `settings.database.storageSize` — размер хранилища базы данных. По умолчанию `2Gi`.
* `settings.database.storageClass` — класс хранилища. По умолчанию используется платформенный класс хранилища.
* `settings.database.logLevel` — уровень логирования PostgreSQL. По умолчанию `info`.
* `settings.database.resources` — ресурсы для подов базы данных:
  * `requests` — минимальные требования к ресурсам.
  * `limits` — максимальные ограничения ресурсов.
* `settings.ai.secretRef` — ссылка на Secret с конфигурацией модели и токеном нейроаналитика. Подробнее см. в [инструкции по подключению модели](../../operations/datalens/configure.md#ai-analyst).

### DataCatalog {#datacatalog-configuration}

```yaml
apiVersion: stackland.yandex.cloud/v1alpha1
kind: DataCatalogConfig
metadata:
  name: main
spec:
  enabled: true
  datacatalogd:
    replicas: 2
  ml:
    replicas: 2
  postgresql:
    storage:
      storageClass: stackland-other
  opensearch:
    storage:
      storageClass: stackland-other
    managerNodes:
      storage:
        storageClass: stackland-other
```

Где:

* `enabled` — включает или отключает DataCatalog.
* `datacatalogd.replicas` — число реплик API-сервера. По умолчанию `2`, минимальное значение — `1`.
* `ml.replicas` — число реплик встроенного ML-сервиса. По умолчанию `2`, минимальное значение — `1`.
* `postgresql.storage.storageClass` — класс хранилища служебной базы PostgreSQL.
* `opensearch.storage.storageClass` — класс хранилища узлов данных OpenSearch.
* `opensearch.managerNodes.storage.storageClass` — класс хранилища управляющих узлов OpenSearch.
* `settings.ai.secretRef` — необязательная ссылка на Secret с настройками генеративного AI. Подробнее см. в [инструкции](../../operations/datalens/configure.md#datacatalog-ai).

Для всех параметров `storageClass` пустое или отсутствующее значение означает `stackland-other`, независимо от платформенного класса хранилища по умолчанию.

## Переход с прежней реализации DataLens {#legacy-installation}

Автоматический перенос данных и настроек из прежней реализации DataLens не поддерживается.

Если в кластере уже используется прежняя реализация, согласуйте перенос данных с технической поддержкой до обновления. Отключение компонента удаляет его ресурсы и может привести к потере данных: порядок действий описан в [инструкции по отключению](../../operations/datalens/disable.md).

## См. также {#see-also}

* [Загрузить образы DataLens Platform](../../operations/datalens/install-images.md)
* [Включить DataLens Platform](../../operations/datalens/configure.md)
* [Отключить DataLens Platform](../../operations/datalens/disable.md)