---
title: Мониторинг BI-нагрузки
description: 'В этом рецепте покажем, как отслеживать BI-нагрузку. Ключевое правило: оценивайте total_cpu_sec, то есть суммарное время всех выполнений одного типа запроса, а не max_ms отдельного запроса. Именно суммарная нагрузка показывает, что нагружает…'
alternate:
  - href: ru/datalens/cookbook/ch-datamart/bi-load-monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг BI-нагрузки


В этом рецепте покажем, как отслеживать BI-нагрузку. Ключевое правило: оценивайте `total_cpu_sec`, то есть суммарное время всех выполнений одного типа запроса, а не `max_ms` отдельного запроса. Именно суммарная нагрузка показывает, что нагружает систему, когда BI-система присылает пачки запросов.

```sql
-- Текущие активные запросы прямо сейчас
-- Что выполняется в данный момент, сгруппировано по типу нагрузки
SELECT
    user,
    count()                                AS query_count,
    sum(elapsed)                           AS total_elapsed_sec,
    max(elapsed)                           AS max_elapsed_sec,
    formatReadableSize(sum(memory_usage))  AS total_memory,
    formatReadableSize(max(memory_usage))  AS max_memory,
    formatReadableQuantity(sum(read_rows)) AS total_read_rows,
    groupArray(left(query, 80))            AS sample_queries
FROM system.processes
GROUP BY user
ORDER BY total_elapsed_sec DESC;
```

Результат:

```text
1 rows in set. Elapsed: 0.004 sec. Processed 1.00 rows, 3.38 KB (250.00 rows/s., 843.75 KB/s.)
Peak memory usage: 4.02 MiB.
```

Если других активных сессий нет, в выводе будет только сам этот запрос: `system.processes` показывает срез на текущий момент, а не историю.

```sql
-- Каких ресурсов не хватает системе: CPU vs IO vs Memory
-- Агрегированная статистика за последние N минут
-- Показывает узкие места по типам запросов
SELECT
    toStartOfMinute(query_start_time)              AS minute,
    count()                                        AS total_queries,
    countIf(query_duration_ms > 1000)              AS slow_queries,
    countIf(hasAny(tables, [currentDatabase() || '.financial_transactions'])) AS ft_queries,

    -- CPU
    formatReadableQuantity(sum(read_rows))         AS rows_read,
    round(avg(query_duration_ms))                  AS avg_duration_ms,
    max(query_duration_ms)                         AS max_duration_ms,

    -- IO
    formatReadableSize(sum(read_bytes))            AS bytes_read,
    formatReadableSize(sum(written_bytes))         AS bytes_written,

    -- Memory
    formatReadableSize(max(memory_usage))          AS peak_memory,
    formatReadableSize(sum(memory_usage))          AS total_memory,

    -- Параллелизм: сколько запросов шло одновременно
    max(ProfileEvents['ConcurrentQueriesCount'])   AS max_concurrent
FROM system.query_log
WHERE type = 'QueryFinish'
  AND query_start_time >= now() - INTERVAL 30 MINUTE
  AND query_start_time < now()
GROUP BY minute
ORDER BY minute DESC;
```

Результат:

```text
31 rows in set. Elapsed: 0.016 sec. Processed 272.38 thousand rows, 1.48 MB (17.02 million rows/s., 92.20 MB/s.)
Peak memory usage: 4.49 MiB.
```

`hasAny()` ищет точное совпадение строки, а в `system.query_log` таблица записана с префиксом БД. Поэтому сравнивать нужно с полным именем `(currentDatabase() || '.financial_transactions')`, иначе `ft_queries` всегда будет `0`.

```sql
-- Топ тяжелых запросов за период
-- Найти запросы, которые суммарно потребляют больше всего ресурсов
-- normalized_query_hash группирует похожие запросы с разными параметрами
SELECT
    normalized_query_hash,
    count()                                AS executions,
    any(left(query, 120))                  AS sample_query,
    round(avg(query_duration_ms))          AS avg_ms,
    max(query_duration_ms)                 AS max_ms,
    round(sum(query_duration_ms) / 1000)   AS total_cpu_sec,
    formatReadableSize(avg(memory_usage))  AS avg_memory,
    formatReadableSize(max(memory_usage))  AS max_memory,
    formatReadableQuantity(avg(read_rows)) AS avg_rows_read,
    formatReadableSize(avg(read_bytes))    AS avg_bytes_read,
    countIf(exception != '')               AS error_count
FROM system.query_log
WHERE type = 'QueryFinish'
  AND query_start_time >= now() - INTERVAL 1 HOUR
  AND user != 'system'
GROUP BY normalized_query_hash
ORDER BY total_cpu_sec DESC
LIMIT 20;
```

Результат:

```text
20 rows in set. Elapsed: 0.020 sec. Processed 271.90 thousand rows, 3.20 MB (13.60 million rows/s., 160.11 MB/s.)
Peak memory usage: 5.31 MiB.
```

На распределенном инстансе {{ mch-name }} в топ-20 по `total_cpu_sec` попадают и запросы других пользователей кластера. Эта метрика нужна именно для того, чтобы такие запросы не терялись за `max_ms` одного запроса. Строки, относящиеся к примерам этого рецепта, выглядят так:

* `avg_ms=5473`, `max_memory=2.09 GiB`, `avg_rows_read=50.00 million` — запрос из раздела [Стоимость оконных функций](./views-window-functions.md#window-functions-cost) (представление и несколько оконных функций)
* `avg_ms=1153`, `avg_rows_read=50.00 million` — `dictGet` без индексов пропуска данных из раздела [Практика: замеры производительности](./join-dictionaries.md#practice-benchmarks)
* `avg_ms=804`, `avg_rows_read=50.00 million` — backfill `INSERT` в разделе [Инкрементальное MV — триггер на вставку](./materialized-views.md#incremental-mv)

```sql
-- Конкурентность: пиковая нагрузка по временным слотам
-- Видны моменты, когда BI-система присылает пачки запросов одновременно
SELECT
    toStartOfMinute(query_start_time)                   AS minute,
    count()                                             AS queries_started,
    countIf(hasAny(tables, [currentDatabase() || '.financial_transactions'])) AS on_main_table,
    -- Запросы с подзапросами обычно длиннее и тяжелее
    countIf(query_duration_ms > 2000)                   AS heavy_queries,
    countIf(query_duration_ms <= 500)                   AS fast_queries,
    formatReadableSize(sum(read_bytes))                 AS total_io
FROM system.query_log
WHERE type = 'QueryFinish'
  AND query_start_time >= now() - INTERVAL 2 HOUR
  AND user != 'system'
GROUP BY minute
ORDER BY minute DESC;
```

Результат:

```text
121 rows in set. Elapsed: 0.013 sec. Processed 272.42 thousand rows, 1.84 MB (20.96 million rows/s., 141.25 MB/s.)
Peak memory usage: 4.41 MiB.
```

На распределенном инстансе {{ mch-name }} в выводе видна устойчивая фоновая активность (десятки запросов в минуту), не связанная с примерами рецепта. Учитывайте это при интерпретации пиковой нагрузки: без фильтра по своему пользователю или по своей таблице вывод смешивает вашу нагрузку с чужой.

```sql
-- Ожидания на слияниях и вставках (конкуренция за ресурсы)
-- Если BI-запросы конкурируют с фоновыми слияниями
SELECT
    event_time,
    metric,
    value
FROM system.metric_log
ARRAY JOIN
    ['BackgroundMergesAndMutationsPoolTask',
     'BackgroundMergesAndMutationsPoolSize',
     'MemoryTracking',
     'Query',
     'MergeTreeDataSelectExecutorThreads'] AS metric,
    [CurrentMetric_BackgroundMergesAndMutationsPoolTask,
     CurrentMetric_BackgroundMergesAndMutationsPoolSize,
     CurrentMetric_MemoryTracking,
     CurrentMetric_Query,
     CurrentMetric_MergeTreeDataSelectExecutorThreads] AS value
WHERE event_time >= now() - INTERVAL 10 MINUTE
ORDER BY event_time DESC, metric ASC
LIMIT 10;
```


## Итоги {#summary}


Вы разобрались, как отслеживать BI-нагрузку в {{ CH }}.

Что важно запомнить:

* Оценивайте `total_cpu_sec` (суммарное время всех выполнений одного типа запроса), не только `max_ms` отдельного запроса.
* `system.processes` показывает активные запросы в текущий момент, `system.query_log` позволяет анализировать историю нагрузки.
* Тяжелые запросы нужно искать по суммарному потреблению ресурсов, группируя похожие запросы по `normalized_query_hash`.
* При анализе нагрузки фильтруйте данные по своему пользователю или таблице, чтобы не смешивать свою нагрузку с чужой.


## Чек-лист подготовки данных для {{ datalens-full-name }} {#checklist}


* Настройте `ORDER BY` и `PRIMARY KEY` под реальные паттерны фильтрации.
* Если для управления данными нужно партиционирование, настройте его так, чтобы количество партиций не было избыточным.
* Проверьте базовую таблицу на типовых BI-запросах и по результатам определите, нужна ли дополнительная оптимизация.
* Если для запросов нужен другой порядок сортировки, заранее подготовленные агрегаты или дополнительный способ поиска по отдельным полям, используйте проекции.
* Если нужно ускорить фильтрацию по колонкам с подходящим распределением значений и хорошей корреляцией с `ORDER BY`, используйте индексы пропуска данных.
* Если для аналитики нужны данные из отдельных справочников, используйте `JOIN` или словари.
* Если для аналитики нужны производные показатели, которые можно рассчитывать при запросе, используйте представления `VIEW`.
* Если рассчитывать производные показатели при каждом обращении к `VIEW` слишком затратно, подготовьте результаты заранее с помощью материализованных представлений.
* Если агрегаты нужно обновлять при каждом `INSERT`, используйте инкрементальное материализованное представление; если нужен полный пересчет по расписанию — обновляемое материализованное представление.
* После подключения к {{ datalens-short-name }} проверьте реальную BI-нагрузку с учетом запросов от чартов и селекторов.

---

Будем благодарны за обратную связь — это поможет нам улучшить рецепты. Опрос займет не более 3 минут. [Пройти опрос](https://forms.yandex.ru/surveys/13904409.de2ec464d13f519954a1fab7fa333720a58d7c10/)

{% include [clickhouse-disclaimer](../../../_includes/clickhouse-disclaimer.md) %}
