---
title: Использование таблиц и витрин в {{ datalens-full-name }}
description: В этом рецепте в качестве сквозного примера мы взяли не саму таблицу financial_transactions, а представление financial_transactions_analytics из рецепта Использование таблиц. Представления и оконные функции. В нем уже посчитаны оконные функции —…
alternate:
  - href: ru/datalens/cookbook/ch-datamart/datalens-connection.md
    type: text/markdown
    title: Markdown version
---

# Использование таблиц и витрин в {{ datalens-full-name }}


В этом рецепте в качестве сквозного примера мы взяли не саму таблицу `financial_transactions`, а представление `financial_transactions_analytics` из рецепта [Использование таблиц. Представления и оконные функции](./views-window-functions.md). В нем уже посчитаны оконные функции — `amount_rank_in_segment`, `risk_percentile_in_country` и другие. Принцип оптимизации тот же, что и в упомянутом рецепте: BI-система получает уже готовые колонки и ничего не досчитывает сама.


## Практика: датасет и чарт на представлении с оконными функциями {#practice-dataset-chart}


1. **Подключение.** Если подключение к {{ CH }} в {{ datalens-short-name }} еще не создано, создайте его: **Подключения → Создать подключение → {{ CH }}**. Для {{ mch-name }} указываются хост, порт HTTP-интерфейса, пользователь и пароль. Для BI-системы имеет смысл заводить отдельного пользователя с доступом только на чтение (подробнее в рецепте [Развертывание {{ CH }}](deploy-clickhouse.md)). Уровень доступа SQL-запросов: **SQL на чтение**. После проверки соединения нажмите **Создать подключение**.

1. **Создание датасета.** На странице подключения нажмите **Создать датасет**. В списке таблиц источника выберите не `financial_transactions`, а `financial_transactions_analytics`. Представления {{ CH }} видны в этом списке наравне с обычными таблицами, отдельно выбирать режим SQL не требуется. Переместите таблицу в рабочую область, перейдите на вкладку **Поля**, назовите и сохраните датасет.

1. **Вычисляемое поле.** На вкладке **Поля** нажмите **Добавить поле**. Пример, который основан на уже посчитанных в представлении оконных функциях, — метка риск-сегмента по перцентилю `risk_percentile_in_country`:

   ```text
   IF([risk_percentile_in_country] > 0.9, 'Высокий риск (топ 10%)',
      IF([risk_percentile_in_country] > 0.5, 'Средний риск', 'Низкий риск'))
   ```

   Назовите поле, например, `Риск-сегмент` и создайте его.

1. **Чарт.** На странице датасета нажмите **Создать чарт**. Раскладка для примера: `merchant_category` — в **Измерения** (по оси X), `Риск-сегмент` — в **Измерения** как разбивку (легенда/цвет), количество транзакций `count()` по `transaction_id` — в **Показатели** (ось Y). {{ datalens-short-name }} при этом просто группирует и считает `count()` — сам перцентиль он не рассчитывает, вся тяжелая часть уже отработала в {{ CH }} при обращении к представлению.


## Параметры датасета и параметризованные представления в БД {#parameterized-views}


{{ datalens-short-name }} умеет передавать значения параметров датасета в SQL-подзапрос источника через плейсхолдер `{{имя_параметра}}`. Однако это работает, только если датасет описан произвольным SQL-запросом, а не выбором таблицы из списка, как в разделе «Практика: датасет и чарт на представлении с оконными функциями».

Общий порядок работы:

1. В датасете включить параметризацию, на вкладке **Параметры** добавить параметр (название, тип, значение по умолчанию), включить для него **Разрешить использовать в настройке источника**.
1. В SQL-запросе источника подставить `{{имя_параметра}}`, например, в `WHERE` или, как в этом рецепте, в качестве значения параметра параметризованного представления {{ CH }}. В самом {{ CH }} это отдельная сущность: `CREATE VIEW ... AS SELECT ... WHERE col = {p:Type}`, вызывается как `view_name(p = значение)`.

Вариант такого представления над `financial_transactions_analytics` — вывод топа сегмента по стране с фильтром по минимальному риск-перцентилю, задаваемому параметром:

```sql
CREATE VIEW financial_transactions_top_by_country AS
SELECT
    transaction_id,
    account_id,
    merchant_category,
    country,
    transaction_date,
    amount,
    risk_score,
    amount_rank_in_segment,
    risk_percentile_in_country
FROM financial_transactions_analytics
WHERE country = {country:String}
  AND risk_percentile_in_country >= {min_risk_percentile:Float64}
ORDER BY amount_rank_in_segment;
```

Проверка из `clickhouse-client`:

```sql
SELECT count()
FROM financial_transactions_top_by_country(country = 'US', min_risk_percentile = 0.9);
```

Результат:

```text
1 rows in set. Elapsed: 3.662 sec. Processed 50.00 million rows, 700.02 MB (13.65 million rows/s., 191.16 MB/s.)
Peak memory usage: 545.29 MiB.
```


Ниже пример того, как выглядит источник в {{ datalens-short-name }}. Кавычки для `country` нужны явно — `not_var{{...}}`, в {{ datalens-short-name }} это текстовая подстановка, а не параметр с типом:

```sql
SELECT *
FROM financial_transactions_top_by_country(
    country = 'not_var{{country_param}}',
    min_risk_percentile = not_var{{min_risk_percentile_param}}
);
```


## Очистка тестовых структур {#cleanup}


```sql
-- Шаг 1: Удалить все материализованные представления (зависимые объекты первыми)
DROP VIEW IF EXISTS financial_transactions_daily_summary_mv;
DROP VIEW IF EXISTS financial_transactions_risk_by_country_mv;
DROP VIEW IF EXISTS financial_transactions_risk_snapshots_mv;
DROP VIEW IF EXISTS financial_transactions_status_report_mv;

-- Шаг 2: Удалить таблицы-получатели (target tables)
DROP TABLE IF EXISTS financial_transactions_daily_summary;
DROP TABLE IF EXISTS financial_transactions_risk_by_country;
DROP TABLE IF EXISTS financial_transactions_risk_snapshots;
DROP TABLE IF EXISTS financial_transactions_status_report;
DROP TABLE IF EXISTS financial_transactions_analytics;
DROP TABLE IF EXISTS financial_transactions_top_by_country;

-- Шаг 3: Удалить словари
DROP DICTIONARY IF EXISTS merchant_category_dict;
DROP TABLE IF EXISTS merchant_category_dict_source;

-- Шаг 4: Удалить исходную таблицу (source table) последней
DROP TABLE IF EXISTS financial_transactions;
```


## Итоги {#summary}


Вы разобрались, как использовать подготовленные в {{ CH }} таблицы и представления в {{ datalens-short-name }}.

Что важно запомнить:

* Представления {{ CH }} можно использовать в {{ datalens-short-name }} как обычные таблицы.
* Если производные показатели уже рассчитаны в {{ CH }}, {{ datalens-short-name }} использует готовые колонки и не пересчитывает их сам.
* Параметры датасета можно передавать в SQL-запрос источника через `{{имя_параметра}}`, если датасет построен на произвольном SQL-запросе.
* Параметризованные представления {{ CH }} можно вызывать из {{ datalens-short-name }}, передавая в них значения параметров датасета.

{% include [clickhouse-disclaimer](../../../_includes/clickhouse-disclaimer.md) %}
