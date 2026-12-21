[Документация Yandex Cloud](../index.md) > [Yandex Cloud Detection and Response](index.md) > Справочник KQL

# Справочник KQL

{% note info %}

Раздел YCDR появится в интерфейсе Cloud Center на вкладке Security после одобрения заявки на доступ. О том, как подключить организацию к сервису, в разделе [Подключение к Yandex Cloud Detection and Response](operations/connect.md).

{% endnote %}

В этом разделе представлен справочник по подмножеству [KQL (Kusto Query Language)](https://learn.microsoft.com/en-us/kusto/), используемому в Yandex Cloud Detection and Response.

## Системные таблицы {#system-tables}

В YCDR доступны следующие системные таблицы:

* **Events** — нормализованные события в базе или потоке.
* **EVENT_CLASS** — названия классов событий, указанные в классификаторе, с соответствующей фильтрацией полей.

## Операторы выражений в запросе {#expression-operators}

### Set {#set-operator}

Оператор `set` позволяет задать параметры запроса.

```sql
set rule_name = "SomeRuleName";
set window_step = 35m;
set runtime = "database";
```

**Поддерживаемые параметры:**

#|
|| Параметр | Тип | Описание ||
|| `rule_name` | строка | Название правила, используется при запуске через расследование ||
|| `window_step` | интервал | Временной сдвиг для периодических запусков через расследование ||
|| `runtime` | строка | Тип запуска по базе: `database` ||
|#

### Let {#let-operator}

Оператор `let` позволяет создавать табличные переменные.

```sql
let someTable = ATiamDetectLeakedCredential | limit 10;
```

## Табличные операторы {#pipeline-operators}

### Where {#where-operator}

Оператор `where` фильтрует данные по условию.

```sql
where at_iam_subject_name !contains "test"
where region != "" and 1 != 4 + 2 or x == y
```

### Lookup {#lookup-operator}

Оператор `lookup` выполняет объединение таблиц. Поддерживается только `left outer join`.

```sql
lookup (
    abc.quotas | project lookup_c_group, lookup_srv, limits_list
) on $left.service.service_id == $right.lookup_srv,
   $left.c_group == $right.lookup_c_group
```

**Ограничение:** при обогащении необходимо указывать нужные поля внешней таблицы через `project`.

### Summarize {#summarize-operator}

Оператор `summarize` выполняет агрегацию данных.

```sql
summarize cnt = count(),
            uniq_subjects = dcount(at_iam_subject_id),
            last_event = max(time),
            first_event = min(time),
            sum_logon_type = sum(user_logon_type),
            avg_logon_type = avg(user_logon_type),
            p95_logon_type = percentile(user_logon_type, 95)
by region, bin(time, 1d)
```

**Ограничения:**
* Не поддерживаются названия полей по умолчанию (`count_` и т.д.) — их нужно указывать явно.
* Ограничен список агрегирующих функций.

### Extend {#extend-operator}

Оператор `extend` добавляет вычисляемые столбцы.

```sql
extend use = extract("user=(^ ]+)\s+ip=(?<ip>[0-9.]+)", 1, Message),
          a = 5, b = c
```

### Mv-expand {#mv-expand-operator}

Оператор `mv-expand` раскрывает массивы в отдельные строки.

```sql
mv-expand grant = grants
```

**Ограничение:** поддерживается только `kind = bag` и раскрытие только одной колонки.

### Project {#project-operator}

Оператор `project` выбирает и переименовывает столбцы.

```sql
| project event_class = "Alert", time, foundHostid = hostid
```

### Top, Sort и Order {#top-sort-operators}

Операторы `top` и `sort` (алиас — `order`) сортируют и ограничивают результат.

```sql
sort by field desc
order by field asc
top 5 by anotherField
```

### Limit {#limit-operator}

Оператор `limit` ограничивает количество строк.

```sql
limit 10000
```

## Условия оператора where {#where-conditions}

### Логические операторы {#logical-operators}

#|
|| Оператор | Описание ||
|| `and` | Логическое И ||
|| `or` | Логическое ИЛИ ||
|| `not` | Логическое НЕ ||
|| `()` | Группировка условий ||
|#

```sql
not (ivan >= 1337 or lesha <= 1337)
```

### Операторы сравнения {#comparison-operators}

#|
|| Оператор | Описание ||
|| `==` | Равенство ||
|| `!=` | Неравенство ||
|| `>`, `<` | Сравнение чисел и временных значений ||
|| `>=`, `<=` | Сравнение с включением границ ||
|#

### Операторы вхождения {#inclusion-operators}

#|
|| Оператор | Описание ||
|| `between` / `!between` | Проверка вхождения в интервал ||
|| `in` / `!in` | Проверка вхождения в список ||
|| `has_any` / `!has` | Проверка наличия любого из слов ||
|| `contains` / `!contains` | Проверка наличия подстроки (без учета регистра) ||
|| `matches regex` | Проверка соответствия регулярному выражению ||
|#

```sql
time between (ago(60m) .. now())
age in (18, 19, 20)
array.obj has_any ('tesla', 'bmw')
field contains "substring"
file_category@object matches regex "app\.compute\..*"
```

## Функции {#functions}

### Функции преобразования типов {#type-conversion-functions}

#|
|| Функция | Описание ||
|| `tostring()` | Преобразует в строку ||
|| `toint()` | Преобразует в целочисленное значение ||
|| `todouble()` / `toreal()` | Преобразует в нецелочисленное значение ||
|| `todatetime()` | Преобразует строку в дату и время ||
|| `parse_json()` | Парсит строку в JSON ||
|#

### Функции извлечения {#extraction-functions}

#|
|| Функция | Описание ||
|| `extract()` | Извлекает группу регулярного выражения из строки ||
|| `external_table()` | Позволяет обращаться к внешней таблице ||
|#

### Функции времени {#time-functions}

#|
|| Функция | Описание ||
|| `now()` | Возвращает текущее время ||
|| `ago(1h)` | Возвращает время в прошлом ||
|#

### Прочие функции {#other-functions}

#|
|| Функция | Описание ||
|| `isnull()` / `isnotnull()` | Проверка на null ||
|| `bag_pack_columns()` | Создает dynamic (JSON) с полями из указанных колонок ||
|| `pack_array()` | Создает dynamic (JSON) массив из переданных значений любых типов ||
|| `case()` | Выбор значения в зависимости от условия ||
|| `coalesce()` | Возвращает первое не-null значение из списка переданных (null, если все значения null) ||
|| `tolower()` | Преобразует входную строку в нижний регистр ||
|#

```sql
pack_array(intColumn, str, jsonColumn)
coalesce(someColumn, maybeDefaultValue)
tolower(message)
```

```sql
case([predicate, valueIfTrue]+, defaultValue)
```

## Агрегатные функции для summarize {#aggregate-functions}

#|
|| Функция | Описание ||
|| `count()` | Подсчитывает общее количество строк ||
|| `count_distinct()` | Подсчитывает количество уникальных значений ||
|| `avg()` | Вычисляет среднее значение ||
|| `max()` | Возвращает максимальное значение ||
|| `min()` | Возвращает минимальное значение ||
|| `percentile()` | Возвращает значение на заданном процентиле ||
|| `stdev()` | Вычисляет стандартное отклонение ||
|| `sum()` | Суммирует значения ||
|| `dcount()` | Подсчитывает количество уникальных значений с заданной точностью (от 0 до 4) ||
|| `make_list()` | Создает список значений переданной колонки ||
|| `make_set()` | Создает сет уникальных значений переданной колонки (порядок не сохраняется) ||
|| `bin()` | Определяет бакет, к которому относится временное значение. Обычно используется для группировки по временным окнам ||
|#

```sql
summarize s = make_list(ip) by hostid
summarize s = make_set(ip) by hostid
summarize c = count() by bin(time, 1h)
```

## UDF-функции {#udf-functions}

#|
|| Функция | Описание ||
|| `geo_ip_resolve()` | Определяет географическое положение по IP-адресу ||
|| `pan()` | Проверяет, является ли переданная строка допустимым номером платежной карты или нет. Пример: `pan(message)` ||
|| `in_subnet()` | Проверяет, входит ли IP-адрес в указанную подсеть. Пример: `in_subnet(ip, [ "2a02:6b8::/32" ])` ||
|#

## Пример запроса {#example-query}

```sql
set window_step = 55m;
set runtime = "database";

let suspiciousHostTimes = Events
| where class == "OsQDaemonMonitoring"
| where time between (ago(60m) .. now())
| where osquery_tag matches regex "ycloud-mdb-*"
| where hostid matches regex "*mdb.yandexcloud.net"
| summarize lastHostEventTime = max(time) by hostid
| where lastHostEventTime < ago(20m);

let filteredDeletedEvents = Events
| where class == "ATComputeDeleteInstance"
| where time > ago(20m)
| extend deleted_host = extract("^([^.]+)", 1, compute_instance_name@object)
| project deleted_at = time, deleted_host;

suspiciousHostTimes
| lookup filteredDeletedEvents on $left.hostid == $right.deleted_host
| where isnull(deleted_at)
| project lastHostEventTime, hostid, event_class = "test_base_detect", description = "test on kql";
```

Описание работы запроса:

* **`suspiciousHostTimes`**. Запрос фильтрует по тегу и имени хоста события `OsQDaemonMonitoring` за последний час. Затем с помощью `summarize max(time)` находит последнее подходящее событие для каждого `hostid`. В результате остаются хосты, для которых последнее событие произошло более 20 минут назад. Если за последний час от хоста не поступало подходящих событий, строка для него не появляется.
* **`filteredDeletedEvents`** собирает события удаления. Запрос обрабатывает события `ATComputeDeleteInstance` за последние 20 минут. Он извлекает из имени ВМ часть до первой точки и сохраняет ее в поле `deleted_host`, а время события — в поле `deleted_at`.
* **`lookup`** убирает совпавшие удаления. В YCDR этот оператор выполняет левое внешнее объединение. Для хоста без совпадения справа значение `deleted_at` остается `null`, поэтому строка проходит фильтр `where isnull(deleted_at)`. Последний `project` формирует поля результата: время последнего события, `hostid`, класс и описание.