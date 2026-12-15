---
alternate:
  - href: ru/stackland/concepts/components/datalens.md
    type: text/markdown
    title: Markdown version
---
# {{ datalens-platform-name }}

{{ datalens-platform-full-name }} — модуль {{ stackland-name }} для бизнес-аналитики и работы с каталогом метаданных. В текущую поставку входят два компонента:

| Компонент | Назначение | Ресурс конфигурации |
| --- | --- | --- |
| {{ datalens-name }} | Подключение к источникам данных, анализ и визуализация, создание датасетов, чартов и дашбордов. | `DataLensConfig/main` |
| {{ datacatalog-name }} | Сбор, поиск и управление метаданными, описаниями и связями объектов данных. | `DataCatalogConfig/main` |

В консоли {{ stackland-name }} оба компонента объединены в карточку **{{ datalens-platform-name }}**. Каждый компонент устанавливается и настраивается отдельно. {{ datacatalog-name }} — обязательная зависимость {{ datalens-name }}; включение `DataLensConfig` не включает `DataCatalogConfig` автоматически.

Образы модуля загружаются отдельно от базовой поставки {{ stackland-name }}. Для работы {{ datalens-name }} необходима лицензия, применённая на сервере лицензий {{ stackland-name }}. Порядок подготовки описан в [инструкции по включению](../../operations/datalens/configure.md).

## Основные возможности {#features}

* Создание интерактивных дашбордов и чартов.
* Подключение к источникам данных, создание датасетов и выполнение запросов.
* Совместная работа с коллекциями и воркбуками.
* Аутентификация и управление доступом через {{ iam-name }}.
* Управление подключениями через Connection Manager.
* Сбор и поиск метаданных с помощью {{ datacatalog-name }}.
* Файловые подключения CSV/XLSX, импорт и экспорт воркбуков, фоновые экспорты данных.
* Подключение AI-модели для нейроаналитика {{ datalens-name }} и генеративного AI в {{ datacatalog-name }}.

## Доступ к интерфейсу {#ui}

Веб-интерфейс модуля доступен по адресу `https://datalens.sys.<домен кластера>`. Его также можно открыть кнопкой **Открыть сервис** в карточке **{{ datalens-platform-name }}**. Для входа используется аутентификация через {{ iam-name }}.

## Управление доступом {#access}

Пользователи и их права управляются в {{ iam-name }}.

При первом включении {{ datalens-name }} автоматически создаётся группа `stackland-datalens-admins`, в которую добавляется администратор кластера. Пользователи этой группы получают роль `datalens.admin`. Чтобы выдать административный доступ к {{ datalens-name }}, добавьте пользователя в эту группу.

## Зависимости {#dependencies}

Для установки модуля включите следующие компоненты и дождитесь их готовности:

* [{{ certificate-manager-name }}](certificate-manager.md) и Ingress — TLS-сертификаты и доступ к сервисам.
* [{{ iam-name }}](iam.md) — аутентификация и авторизация пользователей.
* [{{ mpg-name }}](postgresql.md) — служебные базы {{ datalens-name }} и {{ datacatalog-name }}.
* Managed Service for OpenSearch — поисковый индекс {{ datacatalog-name }}.
* [{{ objstorage-name }}](storage.md) — резервные копии PostgreSQL, файлы и результаты экспорта {{ datalens-name }}.
* [{{ mch-name }}](clickhouse.md) — обработка файловых подключений {{ datalens-name }} и зависимость Connection Manager.
* [{{ mkf-name }}](kafka.md) — зависимость Connection Manager.
* Lockbox и Connection Manager — хранение секретов и управление подключениями к источникам данных.

После готовности Connection Manager включите {{ datacatalog-name }}, затем {{ datalens-name }}. Порядок действий описан в [инструкции по включению](../../operations/datalens/configure.md).

## Ресурсы {{ datacatalog-name }} {#datacatalog-resources}

При планировании ресурсов кластера учитывайте потребление {{ datacatalog-name }}. Основные запросы ресурсов при настройках по умолчанию:

| Подсистема | Число экземпляров | CPU и RAM на экземпляр | Диск на экземпляр |
| --- | --- | --- | --- |
| PostgreSQL | 1 | 2 CPU, 8 GiB | 50 GiB |
| Узлы хранения OpenSearch | 3 | 4 CPU, 16 GiB | 50 GiB |
| ML-сервис | 2 | 4 CPU, 6 GiB | — |

Таблица не включает ресурсы остальных служебных процессов {{ datacatalog-name }}. При расчёте ёмкости кластера учитывайте их, а также потребление {{ datalens-name }} и общих зависимостей модуля.

По умолчанию хранилища {{ datacatalog-name }} используют класс `stackland-other`. Перед установкой проверьте его наличие или выберите существующие классы в [конфигурации {{ datacatalog-name }}](#datacatalog-configuration). Смена класса хранилища не переносит существующие данные; класс OpenSearch после создания изменить нельзя.

## Конфигурация {#configuration}

Компоненты управляются ресурсами `DataLensConfig/main` и `DataCatalogConfig/main`. По умолчанию оба компонента выключены. При изменении существующей конфигурации сохраняйте остальные параметры.

### {{ datalens-name }} {#datalens-configuration}

Пример:

{% include notitle [YAML-файл](../../_includes/yamls/components/datalensconfig.md) %}

Где:

* `enabled` — включает или отключает {{ datalens-name }}.
* `settings.files.clickhouse` и `settings.files.keeper` — размер диска (`storageSize`), класс хранилища (`storageClass`) и ресурсы (`resources`) обработки файлов. Подробнее см. в [инструкции](../../operations/datalens/configure.md#files).
* `settings.redis.storageSize` — размер постоянного хранилища очередей и служебных данных. При установке по умолчанию `1Gi`. После установки размер можно увеличить.
* `settings.redis.storageClass` — класс постоянного хранилища очередей и служебных данных. Задаётся при установке. По умолчанию используется платформенный класс хранилища.
* `settings.clusterIssuer` — имя ClusterIssuer для TLS-сертификатов. По умолчанию `stackland-default`.
* `settings.database.instances` — количество инстансов {{ PG }}. По умолчанию один.
* `settings.database.storageSize` — размер хранилища базы данных. По умолчанию `2Gi`.
* `settings.database.storageClass` — класс хранилища. По умолчанию используется платформенный класс хранилища.
* `settings.database.logLevel` — уровень логирования {{ PG }}. По умолчанию `info`.
* `settings.database.resources` — ресурсы для подов базы данных:
  * `requests` — минимальные требования к ресурсам.
  * `limits` — максимальные ограничения ресурсов.
* `settings.ai.secretRef` — ссылка на Secret с конфигурацией модели и токеном нейроаналитика. Подробнее см. в [инструкции по подключению модели](../../operations/datalens/configure.md#ai-analyst).

### {{ datacatalog-name }} {#datacatalog-configuration}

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

* `enabled` — включает или отключает {{ datacatalog-name }}.
* `datacatalogd.replicas` — число реплик API-сервера. По умолчанию `2`, минимальное значение — `1`.
* `ml.replicas` — число реплик встроенного ML-сервиса. По умолчанию `2`, минимальное значение — `1`.
* `postgresql.storage.storageClass` — класс хранилища служебной базы PostgreSQL.
* `opensearch.storage.storageClass` — класс хранилища узлов данных OpenSearch.
* `opensearch.managerNodes.storage.storageClass` — класс хранилища управляющих узлов OpenSearch.
* `settings.ai.secretRef` — необязательная ссылка на Secret с настройками генеративного AI. Подробнее см. в [инструкции](../../operations/datalens/configure.md#datacatalog-ai).

Для всех параметров `storageClass` пустое или отсутствующее значение означает `stackland-other`, независимо от платформенного класса хранилища по умолчанию.

## Переход с прежней реализации {{ datalens-name }} {#legacy-installation}

Автоматический перенос данных и настроек из прежней реализации {{ datalens-name }} не поддерживается.

Если в кластере уже используется прежняя реализация, согласуйте перенос данных с технической поддержкой до обновления. Отключение компонента удаляет его ресурсы и может привести к потере данных: порядок действий описан в [инструкции по отключению](../../operations/datalens/disable.md).

## См. также {#see-also}

* [{#T}](../../operations/datalens/install-images.md)
* [{#T}](../../operations/datalens/configure.md)
* [{#T}](../../operations/datalens/disable.md)
