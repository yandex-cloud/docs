---
title: Язык запросов в {{ monium-name }}
description: В сервисе {{ monium-name }} можно искать данные по метрикам, логам и трейсам с помощью единого языка запросов.
alternate:
  - href: ru/monium/concepts/querying-functions.md
    type: text/markdown
    title: Markdown version
---

# Использование функций при поиске метрик

В разделе описаны функции, которые можно использовать в запросе на поиск метрик.

- [Условия примеров](#example-inputs)
- [Агрегация](#aggregation-functions)
  - [avg](#avg)
  - [count](#count)
  - [integrate](#integrate)
  - [iqr](#iqr)
  - [last](#last)
  - [max](#max)
  - [median](#median)
  - [min](#min)
  - [percentile](#percentile)
  - [random](#random)
  - [std](#std)
  - [sum](#sum)
- [Комбинирование](#combine-functions)
  - [histogram_avg](#histogram_avg)
  - [histogram_cdfp](#histogram_cdfp)
  - [histogram_count](#histogram_count)
  - [histogram_percentile](#histogram_percentile)
  - [histogram_sum](#histogram_sum)
  - [series_avg](#series_avg)
  - [series_count](#series_count)
  - [series_max](#series_max)
  - [series_min](#series_min)
  - [series_percentile](#series_percentile)
  - [series_sum](#series_sum)
- [Ранжирование](#rank-functions)
  - [bottom_avg](#bottom_avg)
  - [bottom_count](#bottom_count)
  - [bottom_last](#bottom_last)
  - [bottom_max](#bottom_max)
  - [bottom_min](#bottom_min)
  - [bottom_sum](#bottom_sum)
  - [top_avg](#top_avg)
  - [top_count](#top_count)
  - [top_last](#top_last)
  - [top_max](#top_max)
  - [top_min](#top_min)
  - [top_sum](#top_sum)
- [Преобразование](#transform-functions)
  - [abs](#abs)
  - [asap](#asap)
  - [ceil](#ceil)
  - [derivative](#derivative)
  - [diff](#diff)
  - [drop_above](#drop_above)
  - [drop_below](#drop_below)
  - [drop_nan](#drop_nan)
  - [exp](#exp)
  - [floor](#floor)
  - [fract](#fract)
  - [heaviside](#heaviside)
  - [integral](#integral)
  - [log](#log)
  - [moving_avg](#moving_avg)
  - [moving_percentile](#moving_percentile)
  - [moving_sum](#moving_sum)
  - [non_negative_derivative](#non_negative_derivative)
  - [pow](#pow)
  - [ramp](#ramp)
  - [replace_nan](#replace_nan)
  - [round](#round)
  - [shift](#shift)
  - [sign](#sign)
  - [sqrt](#sqrt)
  - [timestamps](#timestamps)
  - [trunc](#trunc)
- [Другое](#other-functions)
  - [alias](#alias)
  - [constant_line](#constant_line)
  - [drop_empty_series](#drop_empty_series)
- [Примеры запросов](#examples)

## Условия примеров {#example-inputs}

Примеры приведены для [текстового режима строки запроса](visualization/query-string.md#query-text). Строки `A`, `B`, `C` и `D` обозначают отдельные запросы на графике. В строку с соответствующим именем введите выражение после двоеточия. Замените значения в угловых скобках своими.

Для метрик ресурсов {{ yandex-cloud }} формат запроса зависит от способа перехода к графику.

* Если вы открыли [обзор метрик](../metrics/metric-explorer.md) напрямую в {{ monium-name }}, укажите `project="folder__<идентификатор_каталога>"`, `cluster="default"` и `service="__<идентификатор_сервиса>__"`.
* Если вы перешли к обзору метрик из раздела **Мониторинг** сервиса, опустите метку `cluster` и укажите идентификатор сервиса без подчеркиваний — `service="<идентификатор_сервиса>"`.

Большинство примеров используют [метрики {{ compute-name }}](../metrics-ref/compute-ref.md). Для них значение `service` — `__compute__` при прямом входе в обзор метрик и `compute` при переходе из раздела **Мониторинг**.

Вычисления выполняются по загруженным точкам. На результат влияют период, пропуски и [прореживание](decimation.md). При сравнении рядов используйте одинаковый период и настройки прореживания.

В примерах `sum`, `moving_sum`, `top_sum` и `bottom_sum` предполагается пользовательская метрика `requests_per_minute` со следующими свойствами.

* Тип — `Gauge`. Каждая точка содержит число запросов за завершенную минуту, включая ноль для минут без запросов.
* Для каждого хоста передается ровно одна точка в минуту. Метка `host` различает хосты, селектор выбирает один ряд на хост.
* В селекторе указаны проект, кластер и сервис, заданные при [настройке поставки метрики](../metrics/quickstart-app.md).

Выберите период без пропусков. Для суммы за весь период задайте функцию прореживания `Сумма` или отключите прореживание. Для скользящей суммы используйте исходные минутные точки.

## Агрегация {#aggregation-functions}

Функции агрегации агрегируют значения временного ряда в текущем временном диапазоне.

{% note warning %}

Агрегационные функции принимают в качестве входного аргумента вектор метрик _timeseries_vector_. Он должен содержать только один временной ряд, в противном случае функция вернет ошибку выполнения.

При использовании агрегационных функций убедитесь, что селектор возвращает один временной ряд. При необходимости воспользуйтесь [функциями комбинирования](#combine-functions).

{% endnote %}

### avg

Возвращает среднее значение (для временных рядов — взвешенное среднее) набора элементов или `NaN` для пустого временного ряда.

Функция **avg** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **avg**(_arg0_: _scalar[]_): _scalar_
* **avg**(_arg0_: _timeseries_vector_): _scalar_

Чтобы сравнить загрузку одной ВМ со средним значением за выбранный период, добавьте горизонтальную линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(avg(A))
```

### count

Возвращает количество точек метрики или элементов массива чисел.

Функция **count** имеет следующие варианты перегрузки в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **count**(_arg0_: _scalar[]_): _scalar_
* **count**(_arg0_: _timeseries_vector_): _scalar_

Чтобы посчитать загруженные точки с числовыми значениями для одной ВМ, удалите точки `NaN` и примените `count`. Результат зависит от выбранного периода и прореживания.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(count(drop_nan(A)))
```

### integrate

Возвращает определенный интеграл от временного ряда или 0 для пустого временного ряда.

Функция **integrate** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **integrate**(_arg0: scalar[]_): _scalar_
* **integrate**(_arg0_: _timeseries_vector_): _scalar_

Чтобы оценить объем данных, прочитанных с одного диска за выбранный период, проинтегрируйте скорость чтения. Метрика `disk.read_bytes` измеряется в байтах в секунду, поэтому линия `B` показывает объем в байтах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_bytes", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>"}
B: constant_line(integrate(A))
```

### iqr

Возвращает [межквартильный интервал](https://en.wikipedia.org/wiki/Interquartile_range) набора значений.

Функция **iqr** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **iqr**(_arg0_: _scalar[]_): _scalar_
* **iqr**(_arg0_: _timeseries_vector_): _scalar_

Чтобы оценить разброс загрузки одной ВМ, вычислите межквартильный интервал. Линия `B` показывает разность между 75-м и 25-м процентилями в процентных пунктах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(iqr(A))
```

### last

Возвращает последнее значение, отличное от `NaN`, или `NaN` для пустого временного ряда.

Функция **last** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **last**(_arg0_: _scalar[]_): _scalar_
* **last**(_arg0_: _timeseries_vector_): _scalar_

Чтобы отметить последнее доступное значение загрузки одной ВМ в выбранном периоде, добавьте линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(last(A))
```

### max

Возвращает максимальное значение или `NaN` для пустого временного ряда.

Функция **max** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **max**(_arg0_: _scalar[]_): _scalar_
* **max**(_arg0_: _timeseries_vector_): _scalar_

Чтобы отметить на графике максимальное загруженное значение CPU одной ВМ за выбранный период, добавьте линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(max(A))
```

### median

Возвращает медиану значений или `NaN` для пустого временного ряда.

Функция **median** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **median**(_arg0_: _scalar[]_): _scalar_
* **median**(_arg0_: _timeseries_vector_): _scalar_

Чтобы сравнить загрузку одной ВМ с медианой ее значений за выбранный период, добавьте линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(median(A))
```

### min

Возвращает минимальное значение или `NaN` для пустого временного ряда.

Функция **min** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **min**(_arg0_: _scalar[]_): _scalar_
* **min**(_arg0_: _timeseries_vector_): _scalar_

Чтобы отметить минимальное загруженное значение CPU одной ВМ за выбранный период, добавьте линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(min(A))
```

### percentile

Возвращает значение процентиля для набора значений. Уровень процентиля задается в обязательном параметре _level_ в виде числа от 0 до 100.

Функция **percentile** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра *values* (массив чисел, метрика или вектор метрик):

* **percentile**(_level_: _scalar_, _values: scalar[]_): _scalar_
* **percentile**(_level_: _scalar_, _values: timeseries_vector_): _scalar_

Чтобы отметить 95-й процентиль загруженных значений CPU одной ВМ за выбранный период, добавьте линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(percentile(95, A))
```

### random

Возвращает случайный элемент из набора значений.

Функция **random** имеет следующие варианты перегрузки в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **random**(_arg0_: _scalar[]_): _scalar_
* **random**(_arg0_: _timeseries_vector_): _scalar_

Для проверки случайного выбора из заданного набора используйте учебный пример. Линия может оказаться на уровне 20, 50 или 80.

```text
constant_line(random([20, 50, 80]))
```

### std

Возвращает несмещенную оценку стандартного отклонения для набора значений (или `NaN` для пустого временного ряда), вычисленную по следующей формуле:

$$\begin{array}{c}
s=\sqrt{\frac{1}{n-1}\sum_{i=1}^n\left(x_i-\bar{x}\right)^2}
\end{array}{}
,
$$

где:
* $x_i$ — значение из вектора значений (или точек временного ряда);
* $\bar{x}$ — среднее значение;
* $n$ – количество значений.

Функция **std** имеет следующие варианты перегрузки в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **std**(_arg0_: _scalar[]_): _scalar_
* **std**(_arg0_: _timeseries_vector_): _scalar_

Чтобы оценить изменчивость загрузки одной ВМ, вычислите стандартное отклонение за выбранный период. Результат измеряется в процентных пунктах. Для расчета нужны как минимум две точки.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(std(A))
```

### sum

Возвращает сумму всех значений из набора или 0 для пустого временного ряда.

Функция **sum** имеет следующие варианты перегрузки функции в зависимости от типа входного параметра _arg0_ (массив чисел, метрика или вектор метрик):

* **sum**(_arg0_: _scalar[]_): _scalar_
* **sum**(_arg0_: _timeseries_vector_): _scalar_

Чтобы получить число запросов за выбранный период, сложите значения пользовательской метрики `requests_per_minute`. Требования к этой метрике приведены в [условиях примеров](#example-inputs).

```text
A: {project="<идентификатор_проекта>", cluster="<кластер>", service="<сервис>", name="requests_per_minute", host="<хост>"}
B: constant_line(sum(A))
```

## Комбинирование {#combine-functions}

Функции комбинирования агрегируют вектор метрик в одну метрику или вектор метрик.

### histogram_avg

**histogram_avg**(*[bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*

Вычисляет среднее значение распределения, заданного гистограммой. Опциональный параметр _bucketLabel_ указывает, в какой метке содержатся значения интервалов гистограммы.

Чтобы оценить среднее время чтения с одного диска, примените `histogram_avg` к гистограмме `disk.read_latency`. Ряд `B` показывает оценку задержки в миллисекундах в каждый момент времени.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_latency", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>", bin="*"}
B: histogram_avg("bin", A)
```

Селектор должен выбирать все бакеты одной гистограммы. Здесь диск и ВМ заданы явно, а `bin="*"` выбирает границы бакетов.

### histogram_cdfp

Функция **histogram_cdfp** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входных параметров _from_ и _to_ (число или массив чисел):

- **histogram_cdfp**(*[from: number*, *to: number*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_cdfp**(*[from: number*, *to: number[]*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_cdfp**(*[from: number[]*, *to: number*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_cdfp**(*[from: number[]*, *to: number[]*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*

Вычисляет процент значений гистограммы в диапазоне, заданном опциональными параметрами _from_ и _to_. Если параметры не заданы, используются первый и последний интервалы соответственно. Опциональный параметр _bucketLabel_ указывает, в какой метке содержатся значения интервалов гистограммы.

Чтобы узнать процент операций чтения с задержкой в диапазоне от нуля до десяти миллисекунд, примените `histogram_cdfp`. Например, значение 95 у ряда `B` соответствует 95% операций.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_latency", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>", bin="*"}
B: histogram_cdfp(0, 10, "bin", A)
```

### histogram_count

Функция **histogram_count** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входных параметров _from_ и _to_ (число или массив чисел):

- **histogram_count**(*[from: number*, *to: number*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_count**(*[from: number*, *to: number[]*, *bucketLabel: string*], *source: timeseries_vector*): *timeseries_vector*
- **histogram_count**(*[from: number[]*, *to: number*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_count**(*[from: number[]*, *to: number[]*, *bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*

Вычисляет количество значений в гистограмме между интервалами, заданными в опциональных параметрах _from_ и _to_. Если параметры не заданы, будут использоваться первый и последний интервалы соответственно. Опциональный параметр _bucketLabel_ указывает, в какой метке содержатся значения интервалов гистограммы.

Чтобы оценить частоту операций чтения с задержкой от нуля до десяти миллисекунд, примените `histogram_count`. У `disk.read_latency` тип `HIST_RATE`, поэтому ряд `B` измеряется в операциях в секунду.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_latency", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>", bin="*"}
B: histogram_count(0, 10, "bin", A)
```

Для оценки количества таких операций за весь выбранный период добавьте запрос `C` с выражением `constant_line(integrate(B))`.

### histogram_percentile

Функция **histogram_percentile** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входных параметров _from_ и _to_ (число или массив чисел):

- **histogram_percentile**(*percentileLevel: number*, *[bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*
- **histogram_percentile**(*percentileLevel: number[]*, *[bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*

Вычисляет значения процентиля распределения, заданного гистограммой. Уровень процентиля задается в обязательном параметре _percentileLevel_ в виде одного числа или массива чисел от 0 до 100. Опциональный параметр _bucketLabel_ указывает, в какой метке содержатся значения интервалов гистограммы.

Чтобы отслеживать высокие задержки чтения с диска, вычислите 99-й процентиль гистограммы. Ряд `B` показывает оценку задержки в миллисекундах для каждого момента времени.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_latency", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>", bin="*"}
B: histogram_percentile(99, "bin", A)
```

Точность оценки зависит от границ бакетов гистограммы.

### histogram_sum

**histogram_sum**(*[bucketLabel: string]*, *source: timeseries_vector*): *timeseries_vector*

Вычисляет сумму значений гистограммы. Опциональный параметр _bucketLabel_ указывает, в какой метке содержатся значения интервалов гистограммы.

### series_avg

Функция **series_avg** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _key_ (строка или массив строк):

- **series_avg**(*[key: string]*, *source: timeseries_vector*): *timeseries_vector*
- **series_avg**(*[key: string[]]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию avg (среднее) для каждого момента времени. Опциональный параметр _key_ содержит строку или массив строк со списком меток, по которым выполняется группировка.

Чтобы сравнить загрузку ядер разных ВМ, сгруппируйте `cpu_utilization` по метке `resource_id`. Ряд `B` содержит среднюю загрузку ядер для каждой ВМ, а `C` — среднюю загрузку всех выбранных ядер.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_utilization", resource_type="vm", resource_id="*", cpu_name="*"}
B: series_avg("resource_id", A)
C: series_avg(A)
```

В расчете `C` каждое ядро имеет одинаковый вес. ВМ с большим числом ядер вносит больший вклад в результат.

### series_count

Функция **series_count** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _key_ (строка или массив строк):

- **series_count**(*[key: string]*, *source: timeseries_vector*): *timeseries_vector*
- **series_count**(*[key: string[]]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию count (количество) для каждого момента времени. Опциональный параметр _key_ содержит строку или массив строк со списком меток, по которым выполняется группировка. Примеры запросов с использованием параметра _key_ смотрите в разделе [series_avg](#series_avg).

### series_max

Функция **series_max** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _key_ (строка или массив строк):

- **series_max**(*[key: string]*, *source: timeseries_vector*): *timeseries_vector*
- **series_max**(*[key: string[]]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию max (максимум) для каждого момента времени. Опциональный параметр _key_ содержит строку или массив строк со списком меток, по которым выполняется группировка. Примеры запросов с использованием параметра _key_ смотрите в разделе [series_avg](#series_avg).

### series_min

Функция **series_min** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _key_ (строка или массив строк):

- **series_min**(*[key: string]*, *source: timeseries_vector*): *timeseries_vector*
- **series_min**(*[key: string[]]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию min (минимум) для каждого момента времени. Опциональный параметр _key_ содержит строку или массив строк со списком меток, по которым выполняется группировка. Примеры запросов с использованием параметра _key_ смотрите в разделе [series_avg](#series_avg).

### series_percentile

Функция **series_percentile** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _rank_ (число или массив чисел):

- **series_percentile**(*rank: number*, *source: timeseries_vector*): *timeseries_vector*
- **series_percentile**(*rank: number[]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию percentile (процентиль) для каждого момента времени.

Чтобы в каждый момент времени оценивать загрузку наиболее нагруженных ВМ в каталоге, вычислите 95-й процентиль значений CPU по выбранным рядам.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: series_percentile(95, A)
```

Процентиль вычисляется по ВМ в каждой временной точке. Для процентиля значений одной ВМ за весь период используйте [percentile](#percentile).

### series_sum

Функция **series_sum** имеет следующие варианты использования (перегрузки функции) в зависимости от типа входного параметра _key_ (строка или массив строк):

- **series_sum**(*[key: string]*, *source: timeseries_vector*): *timeseries_vector*
- **series_sum**(*[key: string[]]*, *source: timeseries_vector*): *timeseries_vector*

Агрегирует временные ряды в один (или несколько), применяя агрегационную функцию sum (сумма) для каждого момента времени. Опциональный параметр _key_ содержит строку или массив строк со списком меток, по которым выполняется группировка. Примеры запросов с использованием параметра _key_ смотрите в разделе [series_avg](#series_avg).


## Ранжирование {#rank-functions}

Функции ранжирования упорядочивают вектор метрик по значению агрегационной функции в текущем временном окне и возвращают из него несколько первых (верхних) или последних (нижних) временных рядов. Параметр _limit_ указывает, какое количество метрик вернет функция.

### bottom_avg

**bottom_avg**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным средним значением.

Чтобы выбрать до пяти рядов CPU ВМ с наименьшей средней загрузкой за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: bottom_avg(5, A)
```

### bottom_count

**bottom_count**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным количеством значений.

Чтобы выбрать до пяти рядов CPU ВМ с наименьшим числом загруженных точек с числовыми значениями, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: bottom_count(5, drop_nan(A))
```

Сравнивайте ряды за один период с одинаковыми настройками прореживания. Малое число точек может быть связано с пропусками или с недавним созданием ВМ.

### bottom_last

**bottom_last**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным последним значением.

Чтобы выбрать до пяти рядов CPU ВМ с наименьшим последним доступным значением загрузки в выбранном периоде, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: bottom_last(5, A)
```

### bottom_max

**bottom_max**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным значением максимума.

Чтобы выбрать до пяти рядов CPU ВМ с наименьшим максимумом загрузки за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: bottom_max(5, A)
```

### bottom_min

**bottom_min**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным значением минимума.

Чтобы выбрать до пяти рядов CPU ВМ с наименьшим минимумом загрузки за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: bottom_min(5, A)
```

### bottom_sum

**bottom_sum**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с минимальным значением суммы.

Чтобы выбрать до пяти хостов с наименьшим числом запросов за выбранный период, используйте пользовательскую метрику `requests_per_minute` из [условий примеров](#example-inputs).

```text
A: {project="<идентификатор_проекта>", cluster="<кластер>", service="<сервис>", name="requests_per_minute", host="*"}
B: bottom_sum(5, A)
```

Для сравнения нужны данные за одинаковый период без пропусков и с сохранением суммы при прореживании.

### top_avg

**top_avg**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным средним значением.

Чтобы выбрать до пяти рядов CPU ВМ с наибольшей средней загрузкой за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: top_avg(5, A)
```

### top_count

**top_count**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным количеством значений.

Чтобы выбрать до пяти рядов CPU ВМ с наибольшим числом загруженных точек с числовыми значениями, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: top_count(5, drop_nan(A))
```

Сравнивайте ряды за один период с одинаковыми настройками прореживания. Малое число точек может быть связано с пропусками или с недавним созданием ВМ.

### top_last

**top_last**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным последним значением.

Чтобы выбрать до пяти рядов CPU ВМ с наибольшим последним доступным значением загрузки в выбранном периоде, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: top_last(5, A)
```

### top_max

**top_max**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным значением максимума.

Чтобы выбрать до пяти рядов CPU ВМ с наибольшим максимумом загрузки за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: top_max(5, A)
```

### top_min

**top_min**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным значением минимума.

Чтобы выбрать до пяти рядов CPU ВМ с наибольшим минимумом загрузки за выбранный период, используйте следующий запрос.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: top_min(5, A)
```

### top_sum

**top_sum**(*limit: number*, *source: timeseries_vector*): *timeseries_vector*

Возвращает _limit_ метрик с максимальным значением суммы.

Чтобы выбрать до пяти хостов с наибольшим числом запросов за выбранный период, используйте пользовательскую метрику `requests_per_minute` из [условий примеров](#example-inputs).

```text
A: {project="<идентификатор_проекта>", cluster="<кластер>", service="<сервис>", name="requests_per_minute", host="*"}
B: top_sum(5, A)
```

Для сравнения нужны данные за одинаковый период без пропусков и с сохранением суммы при прореживании.

## Преобразование {#transform-functions}

Функции преобразования метрик для каждого временного ряда из набора метрик вычисляют в каждой точке новое значение.

### abs

**abs**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет абсолютное значение.

Чтобы оценить величину изменения CPU между соседними точками независимо от направления, примените `abs` к разности. Результат измеряется в процентных пунктах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: abs(diff(A))
```

### asap

**asap**(*source: timeseries_vector*): *timeseries_vector*

Сглаживает временные ряды по [алгоритму ASAP](http://futuredata.stanford.edu/asap/).
Точки временного ряда усредняются при помощи скользящего среднего с динамическим окном. Ширина окна автоматически выбирается таким образом, чтобы убрать как можно больше шума, сохраняя при этом важную информацию.

{% note warning %}

Ширина окна сглаживания зависит от данных в текущем временном диапазоне. При изменении диапазона, в том числе при увеличении масштаба графика, ширина окна может измениться. В результате значения сглаженного ряда на одном участке могут отличаться.

Чтобы сохранить ширину окна сглаживания при изменении масштаба графика, задайте ее явно с помощью функции [moving_avg](#moving_avg). Например, запрос `moving_avg({name="requests"}, 5m)` задает окно шириной пять минут.

{% endnote %}

Функция **asap** имеет две перегрузки в зависимости от типа входного параметра *source* — одна метрика или вектор метрик:

- **asap**(*source: timeseries*): *timeseries*
- **asap**(*source: timeseries_vector*): *timeseries_vector*

Чтобы сгладить загрузку одной ВМ с автоматически выбранным окном усреднения, примените `asap`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: asap(A)
```

### ceil

**ceil**(*source: timeseries_vector*): *timeseries_vector*

Округляет значения точек вверх до ближайшего целого числа.

Чтобы показать загрузку одной ВМ с округлением вверх до целого процента, примените `ceil`. Например, 42,3% превратится в 43%.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: ceil(A)
```

### derivative

**derivative**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет производную: разность между значениями соседних точек, деленную на интервал между ними.

Чтобы увидеть скорость изменения загрузки одной ВМ, примените `derivative`. Результат измеряется в процентных пунктах в секунду и может быть отрицательным.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: derivative(A)
```

### diff

**diff**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет разность между значениями каждой пары соседних точек.

Чтобы увидеть изменение загрузки одной ВМ между соседними точками, примените `diff`. Результат измеряется в процентных пунктах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: diff(A)
```

### drop_above

**drop_above**(*source: timeseries_vector*, *threshold: number*): *timeseries_vector*

Отбрасывает точки со значением выше порога _threshold_ (значение не включается). В отброшенных точках значение метрики будет равно `NaN`.

Чтобы рассмотреть значения загрузки одной ВМ до 80% включительно, примените `drop_above`. Значения выше 80% заменяются на `NaN`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: drop_above(A, 80)
```

### drop_below

**drop_below**(*source: timeseries_vector*, *threshold: number*): *timeseries_vector*

Отбрасывает точки со значением ниже порога _threshold_ (значение не включается). В отброшенных точках значение метрики будет равно `NaN`.

Чтобы выделить периоды высокой загрузки одной ВМ, оставьте значения от 80% включительно. Значения ниже порога заменяются на `NaN`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: drop_below(A, 80)
```

### drop_nan

**drop_nan**(*source: timeseries_vector*): *timeseries_vector*

Отбрасывает точки со значением `NaN`.

Чтобы удалить точки `NaN` из ряда загрузки одной ВМ перед подсчетом или дальнейшим преобразованием значений, примените `drop_nan`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: drop_nan(A)
```

### exp

**exp**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет экспоненциальную функцию: возводит _e_ в степень, равную значению точек, где _e = 2,718281..._ — основание натурального логарифма.

Чтобы вернуть значения CPU из логарифмического представления к процентам, примените обратное преобразование. В этом примере `B` содержит `log(1 + A / 100)`, а `C` восстанавливает значения исходного ряда.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: log(1 + A / 100)
C: 100 * (exp(B) - 1)
```

### floor

**floor**(*source: timeseries_vector*): *timeseries_vector*

Округляет значения точек вниз до ближайшего целого числа.

Чтобы показать загрузку одной ВМ с округлением вниз до целого процента, примените `floor`. Например, 42,7% превратится в 42%.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: floor(A)
```

### fract

**fract**(*source: timeseries_vector*): *timeseries_vector*

Выделяет вещественную часть значений точек.

Чтобы проверить дробную часть значений CPU перед округлением, примените `fract`. Например, для значения 42,7 результат равен 0,7.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: fract(A)
```

### heaviside

**heaviside**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет [функцию Хевисайда](https://ru.wikipedia.org/wiki/Функция_Хевисайда). Функция равна 1, если значения точек положительные, и равна 0, если значения точек отрицательные.

Чтобы получить индикатор превышения порога CPU, вычтите 80 из значения загрузки и примените `heaviside`. Результат равен единице при загрузке выше 80% и нулю при загрузке до 80% включительно.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: heaviside(A - 80)
```

### integral

**integral**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет неопределенный интеграл [методом трапеций](https://ru.wikipedia.org/wiki/Метод_трапеций).

Чтобы отобразить накопленный объем чтения с диска на протяжении выбранного периода, примените `integral` к скорости `disk.read_bytes`. Значения результирующего ряда измеряются в байтах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="disk.read_bytes", disk="<имя_или_идентификатор_диска>", instance="<имя_или_идентификатор_вм>"}
B: integral(A)
```

### log

**log**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет натуральный логарифм.

Чтобы уменьшить диапазон значений CPU перед дальнейшими вычислениями, нормируйте процент к единице и примените логарифм. При неотрицательной загрузке прибавление единицы обеспечивает положительный аргумент `log`, включая точки с нулевой загрузкой.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: log(1 + A / 100)
```

### moving_avg

**moving_avg**(*source: timeseries_vector*, *window: duration*): *timeseries_vector*

Вычисляет скользящее среднее с шириной окна _window_.

Чтобы сгладить загрузку одной ВМ с постоянным окном в пять минут, примените `moving_avg`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: moving_avg(A, 5m)
```

### moving_percentile

**moving_percentile**(*source: timeseries_vector*, *window: duration*, *rank: number*): *timeseries_vector*

Вычисляет скользящий процентиль: процентиль уровня _rank_ (от 0 до 100) среди точек, попавших в окно шириной _window_.

Чтобы отслеживать высокий уровень загрузки одной ВМ за последний час, вычисляйте 95-й процентиль в скользящем окне.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: moving_percentile(A, 1h, 95)
```

### moving_sum

**moving_sum**(*source: timeseries_vector*, *window: duration*): *timeseries_vector*

Вычисляет скользящую сумму с шириной окна _window_.

Чтобы отслеживать скользящую сумму минутных значений, используйте пользовательскую метрику `requests_per_minute` из [условий примеров](#example-inputs). Функция суммирует точки, попавшие в окно шириной пять минут.

```text
A: {project="<идентификатор_проекта>", cluster="<кластер>", service="<сервис>", name="requests_per_minute", host="<хост>"}
B: moving_sum(A, 5m)
```

Для этого примера выберите интервал до семи дней и отключите [прореживание](decimation.md#reading-decimation). Для точки с временем `t` окно охватывает интервал от `t - 5m` до `t`. При подсчете запросов учитывайте метки времени точек на границах окна.

### non_negative_derivative

**non_negative_derivative**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет производную: разность между значениями соседних точек, поделенную на интервал между ними. Если значение производной принимает отрицательное значение, вместо него используется значение `NaN`.

Чтобы получить число принимаемых Nginx соединений в секунду из накопительного счетчика, примените `non_negative_derivative` отдельно к каждому ряду.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="nginx", name="nginx_connections_accepted"}
B: non_negative_derivative(A)
```

Сначала настройте [сбор метрик Nginx](../collector/otel-k8s-nginx.md). Для примера нужны накопительные значения счетчика. При отрицательном скачке после сброса результат равен `NaN`.

### pow

**pow**(*source: timeseries_vector*, *power: number*): *timeseries_vector*

Вычисляет степенную функцию: возводит значение точек в степень *power*.

Чтобы подготовить расчет среднеквадратичного отклонения CPU от заданного уровня 50%, возведите разность в квадрат. Результат используется в примере [sqrt](#sqrt).

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: pow(A - 50, 2)
```

### ramp

**ramp**(*source: timeseries_vector*): *timeseries_vector*

Заменяет точки с отрицательным значением на 0.

Чтобы показать величину превышения порога CPU 80%, примените `ramp` к разности. При загрузке 90% результат равен десяти процентным пунктам, а при загрузке до 80% включительно — нулю.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: ramp(A - 80)
```

### replace_nan

**replace_nan**(*source: timeseries_vector*, *replace: number*): *timeseries_vector*

Заменяет точки со значением `NaN` на значение `replace`.

Чтобы показать только превышение порога CPU 80%, замените на нули точки, которые отфильтровала `drop_below`. Значения от 80% сохраняются.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: replace_nan(drop_below(A, 80), 0)
```

Исходные точки `NaN` также заменятся на нули. Используйте этот вариант для визуализации ряда с известной полнотой данных.

### round

**round**(*source: timeseries_vector*): *timeseries_vector*

Округляет значения до ближайшего целого.

Чтобы показать загрузку одной ВМ с точностью до целого процента, примените `round`. Например, 42,3% округлится до 42%, а 42,7% — до 43%.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: round(A)
```

### shift

**shift**(*source: timeseries_vector*, *window: duration*): *timeseries_vector*

Добавляет к временным меткам точек значение `window`. Эта функция позволяет сравнивать текущие значения метрики со значениями за другой временной интервал.

Чтобы сравнить загрузку одной ВМ с прошлой неделей, добавьте текущий ряд `A` и ряд `B` со сдвигом на неделю.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: shift({project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}, 1w)
```

В текущем временном окне `B` показывает значения недельной давности. Сравнение требует данных за оба периода.

### sign

**sign**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет функцию *sgn(x)*. Функция равна 1 для положительных значений точек, 0 — для нулевых значений и -1 — для отрицательных значений.

Чтобы получить направление изменения CPU, примените `sign` к разности соседних точек. Результат равен единице при росте, минус единице при снижении и нулю при одинаковых значениях.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: sign(diff(A))
```

### sqrt

**sqrt**(*source: timeseries_vector*): *timeseries_vector*

Вычисляет квадратный корень значения точек.

Чтобы оценить среднеквадратичное отклонение CPU от уровня 50% за последние пять минут, извлеките корень из среднего квадрата отклонения. Результат измеряется в процентных пунктах.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: sqrt(moving_avg(pow(A - 50, 2), 5m))
```

### timestamps {#timestamps}

Заменяет значение каждой точки временного ряда ее [временной меткой Unix](https://ru.wikipedia.org/wiki/Unix-время) в секундах. Временные метки самих точек сохраняются, а точки с исходным значением `NaN` пропускаются.

Для вектора метрик преобразование выполняется отдельно для каждого временного ряда. Количество рядов и их метки сохраняются.

Функция **timestamps** имеет следующие варианты использования:

* **timestamps**(*lines: Timeseries*): *Timeseries*
* **timestamps**(*lines: Vector\<Timeseries\>*): *Vector\<Timeseries\>*

Например, если в точке с временной меткой `2017-06-08T10:50:00Z` записано значение `123`, после вызова **timestamps** значение в этой точке будет равно `1496919000`.

Функция **timestamps** помогает определить, сколько времени прошло с последней успешной синхронизации данных, и настроить алерт при задержке. Например, приложение раз в минуту отправляет метрику `last_success_timestamp_ms` — Unix-время последней успешной синхронизации в миллисекундах. При сбое или зависании задачи метрика будет поступать с одинаковым значением.

Вычтите значение метрики в секундах из времени записи точки, которое возвращает **timestamps**:

```js
let last_success = {name="last_success_timestamp_ms"};
let elapsed = timestamps(last_success) - last_success / 1000;
```

Значение `elapsed` больше `600` означает, что к моменту записи точки успешной синхронизации не было более десяти минут. Этот порог можно использовать в [алерте](../alerts/alert-expression.md), а временной ряд `elapsed` — отобразить на графике.

В отличие от **get_timestamps**, функция **timestamps** возвращает временные ряды, которые можно отобразить на графике, а не вектор чисел.

### trunc

**trunc**(*source: timeseries_vector*): *timeseries_vector*

Отбрасывает вещественную часть значения точек.

Чтобы отбросить дробную часть загрузки одной ВМ, примените `trunc`. Например, 42,7% превратится в 42%.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: trunc(A)
```

## Другое {#other-functions}

### alias

**alias**(*source: timeseries_vector*, *arg1: string*): *timeseries_vector*

Переименовывает метрики. В аргументе можно использовать [mustache-шаблонизацию](https://mustache.github.io/) в формате `not_var{{label}}`, чтобы подставить в новое имя метрики значение метки.

Чтобы подписать ряды CPU именами или идентификаторами ВМ, используйте метку `resource_id` в шаблоне.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: alias(A, "CPU: not_var{{resource_id}}")
```

### constant_line

Возвращает постоянную линию, состоящую из двух точек в начале и конце интервала со значением *value*.

**constant_line**(*value: scalar*): *timeseries_vector*

При указании опционального параметра *grid* функция заполняет текущий временной интервал точками со значением *value* и шагом *grid* между точками.

**constant_line**(*value: scalar*, *grid: duration*): *timeseries_vector*

{% note warning %}

Функцию **constant_line** следует использовать только для отображения линий на графике. Использование функции в вычислениях приведет к некорректному результату, так как функция возвращает временной ряд только из двух точек — в начале и в конце интервала определения.

{% endnote %}

Чтобы добавить к графику загрузки одной ВМ порог 80%, создайте горизонтальную линию `B`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(80)
```

### drop_empty_series

**drop_empty_series**(*source: timeseries_vector*): *timeseries_vector*

Отбрасывает временные ряды, в которых в заданном временном диапазоне либо нет точек, либо все точки со значением `NaN`.

Чтобы убрать из результата ряды CPU без числовых значений за выбранный период, примените `drop_empty_series`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: drop_empty_series(A)
```

Ряды, у которых отсутствует только часть точек, остаются в результате.

## Примеры запросов {#examples}

Используйте следующие комбинации функций для настройки графиков. Подготовка данных описана в [условиях примеров](#example-inputs).

### CPU и процентили за выбранный период {#cpu-with-thresholds}

Ряд `A` показывает загрузку одной ВМ. Линии `B`, `C` и `D` отмечают 50-й, 95-й и 99-й процентили ее значений за выбранный период.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: constant_line(percentile(50, A))
C: constant_line(percentile(95, A))
D: constant_line(percentile(99, A))
```

При смене периода значения процентилей пересчитываются.

### Сравнение текущей и прошлой недели {#compare-with-last-week}

Чтобы сравнить загрузку одной ВМ с прошлой неделей, добавьте текущий ряд `A` и ряд `B` со сдвигом на неделю.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: shift({project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}, 1w)
```

В текущем временном окне `B` показывает значения недельной давности. Сравнение требует данных за оба периода.

### Пять ВМ с наибольшей средней загрузкой CPU {#top5-with-alias}

Запрос `B` исключает пустые ряды, выбирает до пяти ВМ с наибольшей средней загрузкой CPU за период и подписывает их по метке `resource_id`.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"}
B: alias(top_avg(5, drop_empty_series(A)), "CPU: not_var{{resource_id}}")
```

### Сглаживание и 99-й процентиль исходного ряда {#smoothed-with-p99}

Ряд `B` сглаживает загрузку одной ВМ, а линия `C` отмечает 99-й процентиль исходных загруженных значений.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="<имя_или_идентификатор_вм>"}
B: asap(A)
C: constant_line(percentile(99, A))
```

ASAP подбирает окно по выбранному периоду. Для постоянного окна замените `asap(A)` на `moving_avg(A, 5m)`.

### Производная счетчика со сглаживанием {#derivative-with-smoothing}

После настройки [сбора метрик Nginx](../collector/otel-k8s-nginx.md) используйте накопительный счетчик принятых соединений. Сначала вычислите скорость для каждого экземпляра, затем сложите полученные скорости и сгладьте результат.

```text
A: {project="folder__<идентификатор_каталога>", cluster="default", service="nginx", name="nginx_connections_accepted"}
B: series_sum(non_negative_derivative(A))
C: moving_avg(B, 5m)
```

Ряд `C` показывает среднее суммарное число принимаемых соединений в секунду за последние пять минут.

### Комбинирование функций {#combine-functions-example}

Чтобы сравнить усредненную загрузку ВМ с типичным высоким значением этого ряда, последовательно примените агрегацию по ВМ и сглаживание по времени.

```text
A: series_avg({project="folder__<идентификатор_каталога>", cluster="default", service="__compute__", name="cpu_usage", resource_type="vm", resource_id="*"})
B: moving_avg(A, 5m)
C: constant_line(percentile(95, B))
```

Линия `C` — 95-й процентиль сглаженного среднего по ВМ за выбранный период. Каждая ВМ имеет одинаковый вес независимо от числа ядер.
