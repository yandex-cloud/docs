---
title: 'Настройка таблиц: индексы пропуска данных'
description: В этом разделе вы рассмотрите индексы пропуска данных (скип-индексы) как дополнительный способ оптимизировать фильтрацию данных и на практике сможете проверить их эффективность для разных сценариев.
alternate:
  - href: ru/datalens/cookbook/ch-datamart/skip-indexes.md
    type: text/markdown
    title: Markdown version
---

# Настройка таблиц. Индексы пропуска данных


В этом разделе вы рассмотрите индексы пропуска данных (скип-индексы) как дополнительный способ оптимизировать фильтрацию данных и на практике сможете проверить их эффективность для разных сценариев.


## Когда применять индексы пропуска данных {#when-to-use}


Индексы пропуска данных дополняют, а не заменяют проекции и сортировку. Основная область применения: колонки невысокой кардинальности, с хорошей корреляцией с `ORDER BY` таблицы и неравномерным распределением значений, значительные пропуски данных. В таких сценариях индекс быстро отсекает гранулы, в которых нужного значения заведомо нет.

Если индексируемая колонка случайна (без корреляции с `ORDER BY`), нужные значения распределяются по всем гранулам и индекс пропуска данных малоэффективен.


## Практика: индексы minmax для числовых колонок {#practice-minmax}


Подходящая колонка:

`transaction_id` — монотонно возрастающий `UInt64`. Индекс `minmax` будет эффективен, так как значения естественно упорядочены внутри частей.

Неподходящие колонки:

* `account_id` — высокая кардинальность (~1 млн), но значения внутри гранул будут перемешаны (последний элемент `ORDER BY`). Индекс `minmax` даст слабую селективность — диапазоны min/max в каждой грануле будут широкими и перекрывающимися.
* `fee`, `cashback_amount`, `exchange_rate` — зависят от `amount` и `merchant_category`, корреляция с `ORDER BY` слабая. Индекс `minmax` может помочь, но эффект непредсказуем без реального тестирования.
* `payment_method`, `status` — всего четыре значения. Индекс `minmax` будет хранить `min=1`, `max=4` почти в каждой грануле — индекс никогда ничего не отсечет.

Подробнее о том, в каких случаях добавлять индексы пропуска данных, читайте в [документации {{ CH }}](https://clickhouse.com/docs/clickstack/managing/performance-tuning#when-to-add-skip-indexes).

Создайте индекс и проверьте его работу:

```sql
-- transaction_id — монотонно возрастает, minmax эффективен
-- Особенно полезен для запросов вида WHERE transaction_id BETWEEN X AND Y

-- Сначала удалите конкурирующую проекцию
ALTER TABLE financial_transactions
    DROP PROJECTION idx_by_transaction_id;
-- и создайте индекс
ALTER TABLE financial_transactions
    ADD INDEX idx_minmax_transaction_id transaction_id TYPE minmax GRANULARITY 1;

-- Материализация индексов (обязательно после ADD INDEX!)
ALTER TABLE financial_transactions MATERIALIZE INDEX idx_minmax_transaction_id;

-- Проверьте, что индекс реально отсекает гранулы
EXPLAIN indexes = 1
SELECT count(), sum(amount)
FROM financial_transactions
WHERE transaction_id = 97234;
```

В выводе найдите секцию `Skip`: чем меньше число слева в `Parts`, тем лучше работает индекс.

```text
Parts: 37/114
Granules: 2949/6149
```

Если индекс не отсекает датапарты, то, вероятно, значения `transaction_id` внутри датапартов не монотонны, то есть порядок вставки не коррелирует с ключом сортировки таблицы.


## Практика: фильтр Блума и OR по двум колонкам {#practice-bloom-filter}


Частный, но интересный случай — фильтр `OR` по двум колонкам. Он позволяет найти транзакции, в которых аккаунт участвует в любой роли (отправитель ИЛИ получатель), аналог `credit_account OR debit_account`. Ключом сортировки такой запрос не решается.

1. Добавьте индексы

    ```sql
    -- ============================================================
    -- ИНДЕКСЫ BLOOM_FILTER ДЛЯ OR-ФИЛЬТРАЦИИ ПО ДВУМ КОЛОНКАМ
    -- ============================================================
    -- Паттерн: найти транзакции, в которых аккаунт участвует в любой роли
    -- (отправитель ИЛИ получатель) — аналог credit_account OR debit_account

    -- Добавьте колонки
    ALTER TABLE financial_transactions
        ADD COLUMN sender_account_id   UInt32 DEFAULT account_id,
        ADD COLUMN receiver_account_id UInt32 DEFAULT toUInt32(rand() % 1000000);

    -- Материализуйте значения в существующих строках
    -- (DEFAULT заполняет только новые вставки, несуществующие строки)
    ALTER TABLE financial_transactions
        MATERIALIZE COLUMN sender_account_id;

    ALTER TABLE financial_transactions
        MATERIALIZE COLUMN receiver_account_id;

    -- Добавьте индексы bloom_filter
    -- false_positive_rate = 0.01: 1% ложных срабатываний
    -- GRANULARITY 1: индекс на каждую гранулу (8192 строки)
    ALTER TABLE financial_transactions
        ADD INDEX sender_account_bf sender_account_id
        TYPE bloom_filter(0.01) GRANULARITY 1;

    ALTER TABLE financial_transactions
        ADD INDEX receiver_account_bf receiver_account_id
        TYPE bloom_filter(0.01) GRANULARITY 1;

    -- Материализуйте для существующих данных
    ALTER TABLE financial_transactions
        MATERIALIZE INDEX sender_account_bf;

    ALTER TABLE financial_transactions
        MATERIALIZE INDEX receiver_account_bf;

    -- Проверьте, что индексы материализованы
    SELECT
        name,
        formatReadableSize(data_compressed_bytes)   AS compressed,
        formatReadableSize(data_uncompressed_bytes) AS uncompressed,
        marks_bytes
    FROM system.data_skipping_indices
    WHERE table = 'financial_transactions'
      AND name IN ('sender_account_bf', 'receiver_account_bf');
    ```

    Результат:

    ```text
    2 rows in set. Elapsed: 0.078 sec. Processed 15.00 rows, 1.12 KB (192.31 rows/s., 14.40 KB/s.)
    Peak memory usage: 4.02 MiB.
    ```

1. Выполните основной запрос.

    Этот запрос найдет все транзакции, в которых аккаунт 42345 участвует в любой роли.

    Автоматическое использование обоих индексов `bloom_filter` для `OR` появилось в версии 25.12. В более ранних версиях `OR` между разными колонками не позволяет использовать индексы пропуска данных. В этом случае следует переписать запрос с помощью `UNION ALL`:

    ```sql
    SELECT ... FROM financial_transactions
    WHERE sender_account_id = 42345
      AND transaction_date BETWEEN today() - INTERVAL 1 YEAR AND today()
     UNION ALL
    SELECT ... FROM financial_transactions
    WHERE receiver_account_id = 42345
      AND transaction_date BETWEEN today() - INTERVAL 1 YEAR AND today()
    ```

    Каждая ветка `UNION ALL` выполняется независимо и использует свой `bloom_filter` — `sender_account_bf` и `receiver_account_bf` соответственно.

    Как `UNION ALL` влияет на параллелизм: ветки выполняются одновременно, но общий пул потоков делится между ними — при `UNION` из двух запросов каждая ветка получает примерно половину. При большом числе подзапросов в `UNION ALL` все они открывают буферы чтения одновременно, что может приводить к пиковому потреблению памяти пропорционально числу веток. Настройка `max_streams_for_union_step` ограничивает число одновременно активных потоков на `UNION`-шаге и снижает пиковую память без потери параллелизма в целом. Она появилась в версии 26.5, в более ранних версиях число веток `UNION ALL` приходится ограничивать самостоятельно.

    В колоночных СУБД и в BI-практиках `UNION` часто является хорошей альтернативой `JOIN`.

    ```sql
    -- Основной запрос: OR по двум колонкам
    -- Найти все транзакции, в которых аккаунт 42345 участвует в любой роли
    -- Выполните запрос, чтобы найти реально существующие сгенерированные значения
    -- в sender_account_id и receiver_account_id

    SELECT
        transaction_id,
        sender_account_id,
        receiver_account_id,
        merchant_category,
        country,
        transaction_date,
        amount,
        status
    FROM financial_transactions
    WHERE (sender_account_id   = 42345 -- подставьте существующее значение
        OR receiver_account_id = 42345)
      AND transaction_date BETWEEN today() - INTERVAL 2 YEAR AND today();
    ```

    Результат:

    ```text
    60 rows in set. Elapsed: 0.046 sec. Processed 1.10 million rows, 16.49 MB (23.80 million rows/s., 358.48 MB/s.)
    Peak memory usage: 14.85 MiB.
    ```

    ```sql
    -- Проверка через EXPLAIN: оба индекса пропуска данных должны быть в выводе
    EXPLAIN indexes = 1
    SELECT
        transaction_id,
        sender_account_id,
        receiver_account_id,
        amount,
        status
    FROM financial_transactions
    WHERE (sender_account_id   = 42345 -- подставьте существующее значение
        OR receiver_account_id = 42345)
      AND transaction_date BETWEEN today() - INTERVAL 2 YEAR AND today();
    ```

    В выводе должна быть секция вида:

    ```text
    Skip
      Name: <Combined skip indexes>
      Description: Final set of granules after AND/OR processing
      Parts: 16/16
      Granules: 29/853
    ```

    ```sql
    -- Замер эффекта: с индексами и без индексов
    SELECT * FROM financial_transactions
    WHERE (sender_account_id   = 42345 -- подставьте существующее значение
        OR receiver_account_id = 42345)
      AND transaction_date BETWEEN today() - INTERVAL 2 YEAR AND today()
    FORMAT Null
    SETTINGS use_query_condition_cache = 0;
    ```

    Результат:

    ```text
    60 rows in set. Elapsed: 0.052 sec. Processed 1.10 million rows, 23.91 MB (21.06 million rows/s., 459.89 MB/s.)
    Peak memory usage: 24.75 MiB.
    ```

    ```sql
    SELECT * FROM financial_transactions
    WHERE (sender_account_id   = 42345 -- подставьте существующее значение
        OR receiver_account_id = 42345)
      AND transaction_date BETWEEN today() - INTERVAL 2 YEAR AND today()
    FORMAT Null
    SETTINGS use_query_condition_cache = 0, use_skip_indexes = 0;
    ```

    Результат:

    ```text
    64 rows in set. Elapsed: 0.248 sec. Processed 33.52 million rows, 212.40 MB (135.15 million rows/s., 856.44 MB/s.)
    Peak memory usage: 29.67 MiB.
    ```

    Без индексов пропуска данных читается почти вся таблица: 33,52 млн строк вместо 1,10 млн с индексами — почти в 31 раз больше данных. Сам запрос выполняется примерно в 4,8 раза медленнее, чем при использовании индексов пропуска данных.


## Итоги {#summary}


Вы разобрались, когда использовать индексы пропуска данных и как проверять их работу.

Что важно запомнить:

* Индексы пропуска данных дополняют `ORDER BY` и проекции, но не заменяют их.
* Они эффективны, когда значения позволяют быстро отсеивать гранулы, в которых нужного значения нет.
* Если индексируемая колонка случайна и не коррелирует с `ORDER BY`, индекс пропуска данных малоэффективен.
* Работу индекса нужно проверять через `EXPLAIN` и сравнивать объем прочитанных данных с индексом и без него.

{% include [clickhouse-disclaimer](../../../_includes/clickhouse-disclaimer.md) %}
