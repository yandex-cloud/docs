[Документация Yandex Cloud](../../index.md) > [Monium](../index.md) > [Метрики](../metrics/overview.md) > [Справочник метрик](index.md) > Managed Service for Trino

# Метрики Yandex Managed Service for Trino


В этом разделе описаны метрики сервиса [Managed Service for Trino](../../managed-trino/index.md), поставляемые в Monium Metrics.

Метрики сервиса Managed Service for Trino автоматически передаются в [Monium](../metrics/overview.md) — в [проект каталога](*monium-folder-project), в котором находится кластер.

Если вы просматриваете метрики в интерфейсе сервиса или переходите к графику из [сервисного дашборда](../operations/dashboard/service-dashboards.md), значение метки `service` используется без подчеркиваний.

Если вы вводите запрос в Monium в [разделе метрик](../metrics/metric-explorer.md#add-graph) или при создании алерта, укажите проект каталога с ресурсом (`project = folder__<идентификатор_каталога>`), `cluster = default` и `service = __<идентификатор_сервиса>__`.

Имя метрики пишется в метку `name`.

Общие метки для всех метрик сервиса Managed Service for Trino: 

Метка | Значение
----|----
service | Идентификатор сервиса: `managed-trino`
cluster_id | Идентификатор кластера
component | Тип компонента: `coordinator`

## Метрики сервиса {#managed-trino-metrics}

#|
|| **Имя**

**Тип, единицы измерения** | **Описание** ||
|| `trino_memory_discoverynodemanager_activenodecount.gauge`<br/>`DGAUGE`, штуки | Количество хостов кластера. ||
|| `trino_memory_clustermemorymanager_totalavailableprocessors.gauge`<br/>`DGAUGE`, штуки | Количество доступных CPU. ||
|| `trino_memory_clustermemorypool_freedistributedbytes.gauge`<br/>`DGAUGE`, гигабайты | Объем свободной памяти кластера. ||
|| `trino_execution_querymanager_queries_in_progress.gauge`<br/>`DGAUGE`, штуки | Запросы (выполняющиеся).

Дополнительная метка `status` может принимать следующие значения:
* **Running** — выполняется хотя бы одна часть плана запроса.
* **Queued** — запрос принят и ожидает выполнения.
* **Progressing** — запрос выполняется, и его ничто не блокирует.
* **Finishing** — выполнение запроса завершается. ||
|| `trino_execution_querymanager_queries_totalcount.gauge`<br/>`DGAUGE`, штуки | Запросы (по статусу).

Дополнительная метка `status` может принимать следующие значения:
* **Submitted** — принятые запросы.
* **Started** — выполняемые запросы.
* **Failed** — запросы, выполнение которых завершилось ошибкой.
* **Completed** — завершенные запросы, в том числе те, выполнение которых завершилось ошибкой.
* **Canceled** — запросы, выполнение которых отменил пользователь.
* **Abandoned** — запросы, результаты выполнения которых остались невостребованными. ||
|| `trino_execution_querymanager_failures_totalcount.gauge`<br/>`DGAUGE`, штуки | Количество ошибок.

Дополнительная метка `error` может принимать следующие значения:
* **UserError** — ошибки на стороне пользователя.
* **Internal** — ошибки на стороне сервера.
* **InsufficientResources** — ошибки, вызванные недостатком ресурсов.
* **External** — внешние ошибки. ||
|| `trino_execution_querymanager_execution_time_oneminute.gauge`<br/>`DGAUGE`, миллисекунды | Процентиль времени выполнения запросов с окном в одну минуту.

Дополнительная метка `quantile` может принимать следующие значения:
* **0.50**.
* **0.75**.
* **0.90**.
* **0.95**.
* **0.99**. ||
|#

[*monium-folder-project]: Для каждого каталога Yandex Cloud автоматически создается проект Monium с идентификатором `folder__<идентификатор_каталога>`. По умолчанию выбран проект текущего каталога. [Идентификатор каталога](../../resource-manager/operations/folder/get-id.md) можно скопировать в консоли управления или получить с помощью CLI.