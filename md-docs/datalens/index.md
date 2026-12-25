[Документация Yandex Cloud](../index.md) > Yandex DataLens > DataLens

# Yandex DataLens

## Знакомство с сервисом

 - [Обзор сервиса](concepts/index.md)

 - [Начало работы](quickstart.md)

 - [Квоты и лимиты](concepts/limits.md)

 - [Обучающие материалы](training.md)

 - [Разграничение зон контроля](concepts/datalens-responsibilities.md)

## Воркбуки и коллекции

 - [Обзор](workbooks-collections/index.md)

 - [Работа с воркбуком](workbooks-collections/workbooks-operations.md)

 - [Работа с коллекцией](workbooks-collections/collections-operations.md)

 - [Миграция объектов в воркбуки из папок](workbooks-collections/migrations.md)

 - [Экспорт и импорт воркбуков](workbooks-collections/export-and-import.md)

 - [Ошибки и предупреждения при экспорте и импорте](workbooks-collections/export-import-notifications.md)

## AI-агенты

 - [AI-агенты в DataLens](concepts/ai-agents.md)

 - [Нейроаналитик DataLens](concepts/neuroanalyst.md)

 - [Навыки Нейроаналитика](concepts/neuroanalyst-skills.md)

## Практические руководства

 - [Обзор](tutorials/index.md)

### Знакомство с DataLens

 - [Простой дашборд из CSV-файла](tutorials/data-from-csv-visualization.md)

 - [Публичный чарт с картой Москвы из CSV-файла](tutorials/data-from-csv-to-public-visualization.md)

 - [Дашборд сети магазинов из БД ClickHouse®](tutorials/data-from-ch-visualization.md)

### Работа с геоданными

 - [Анализ открытых данных ДТП на дорогах России](tutorials/data-from-csv-geo-visualization.md)

 - [Анализ продаж и локаций пиццерий на данных из БД ClickHouse® и Галереи DataLens](tutorials/data-from-ch-to-geolayers-visualization.md)

 - [Геокодинг с помощью API Яндекс Карт для визуализации в DataLens](tutorials/data-from-ch-geocoder.md)

 - [Визуализация данных с использованием инструмента Тепловые карты](tutorials/data-on-heat-map-dashboard.md)

### Аналитика сервисов

 - [Яндекс Метрика: прямое подключение](tutorials/data-from-metrica-visualization.md)

 - [Яндекс Метрика: экспорт, постобработка и визуализация данных](tutorials/data-from-metrica-yc-visualization.md)

 - [AppMetrica: прямое подключение](tutorials/data-from-appmetrica-visualization.md)

 - [AppMetrica: экспорт, постобоработка и визуализация данных](tutorials/data-from-appmetrica-yc-visualization.md)

 - [Битрикс24: прямое подключение](tutorials/data-from-bitrix24-visualization.md)

 - [Яндекс Трекер: экспорт и визуализация данных](tutorials/data-from-tracker.md)

 - [Анализ логов Object Storage при помощи DataLens](tutorials/storage-logs-analysis.md)

 - [Подкасты Яндекс Музыки: статистика](tutorials/data-from-podcasts.md)

 - [Визуализация данных Yandex Query](tutorials/data-from-yandex-query-visualization.md)

 - [Визуализация данных Yandex Monium](tutorials/data-from-monitoring-visualization.md)

 - [Визуализация данных из YTsaurus CHYT](tutorials/data-from-ch-over-yt.md)

 - [Передача событий Yandex Cloud Postbox в Yandex Data Streams и их анализ с помощью Yandex DataLens](tutorials/events-from-postbox-to-yds.md)

#### Поставка данных из Яндекс Формы в Yandex DataLens с использованием Yandex Cloud Functions и Yandex Query

 - [Обзор](tutorials/forms-and-datalens-integration/index.md)

 - [Консоль управления](tutorials/forms-and-datalens-integration/console.md)

 - [Terraform](tutorials/forms-and-datalens-integration/terraform.md)

 - [Миграция базы данных из Google BigQuery в Managed Service for ClickHouse®](tutorials/bigquery-to-clickhouse.md)

### Функциональные

 - [Использование параметров в вычисляемых полях](tutorials/data-from-ch-with-parameters.md)

 - [Параметризация источников](tutorials/data-from-ch-dataset-parametrization.md)

 - [Примеры создания QL-чартов](tutorials/data-from-ch-to-sql-chart.md)

 - [Примеры создания чартов в Editor](tutorials/create-chart-editor.md)

 - [Пример использования вкладки Activities в Editor](tutorials/create-editor-activities.md)

## Подключения

 - [Обзор](concepts/connection/index.md)

 - [Версионирование](concepts/connection/versioning.md)

 - [Кеширование](concepts/caching.md)

 - [Лимиты запросов к источнику](concepts/connection/request-limit.md)

 - [Объединение данных](concepts/data-join.md)

 - [Добавление информации о подключении](operations/connection/add-description.md)

### Базы данных

 - [Создание подключения к ClickHouse®](operations/connection/create-clickhouse.md)

 - [Создание подключения к PostgreSQL](operations/connection/create-postgresql.md)

 - [Создание подключения к MySQL®](operations/connection/create-mysql.md)

 - [Создание подключения к YDB](operations/connection/create-ydb.md)

#### Создание подключения к YTsaurus CHYT

 - [Подключение](operations/connection/chyt/create-chyt.md)

 - [Особенности JOIN](operations/connection/chyt/chyt-global-join.md)

 - [Рекомендации](operations/connection/chyt/chyt-recommendations.md)

 - [Создание подключения к Greenplum®](operations/connection/create-greenplum.md)

 - [Создание подключения к SQL Server](operations/connection/create-mssql-server.md)

 - [Создание подключения к Oracle Database](operations/connection/create-oracle.md)

 - [Создание подключения к StarRocks](operations/connection/create-starrocks.md)

 - [Создание подключения к Prometheus](operations/connection/create-prometheus.md)

 - [Создание подключения к Snowflake](operations/connection/create-snowflake.md)

 - [Создание подключения к Trino](operations/connection/create-trino.md)

### Файлы и сервисы

 - [Создание подключения к файлам](operations/connection/create-file.md)

 - [Создание подключения к Яндекс Документам](operations/connection/create-yadocs.md)

 - [Создание подключения к Google Sheets](operations/connection/create-google-sheets.md)

 - [Создание подключения к Yandex Query](operations/connection/create-yandex-query.md)

 - [Создание подключения к Metrica API](operations/connection/create-metrica-api.md)

 - [Создание подключения к AppMetrica](operations/connection/create-appmetrica.md)

 - [Создание подключения к Yandex Cloud Billing](operations/connection/create-cloud-billing.md)

 - [Создание подключения к Yandex Monium](operations/connection/create-monitoring.md)

#### Создание подключения к DataLens Usage Analytics

 - [Обзор](concepts/datalens-usage-analytics.md)

 - [Подключение](operations/connection/create-usage-tracking.md)

 - [Создание подключения API Connector](operations/connection/create-api-connector.md)

 - [Создание подключения к SpeechSense](operations/connection/create-speechsense.md)

### Партнерские подключения

 - [Создание подключения к Экстрактору 1С](operations/connection/create-extractor1c.md)

 - [Создание подключения к Битрикс24](operations/connection/create-bitrix24.md)

 - [Создание подключения к подкастам Яндекс Музыки](operations/connection/create-podcasts.md)

 - [Предложить свой партнерский коннектор](operations/marketplace/create-connector-for-partners.md)

## Датасеты

 - [Обзор](dataset/index.md)

 - [Работа с датасетом](dataset/create-dataset.md)

 - [Модель данных](dataset/data-model.md)

 - [Настройки датасета](dataset/settings.md)

 - [Версионирование](dataset/versioning.md)

 - [Добавление информации о датасете](dataset/add-description.md)

 - [Параметризация источников](dataset/parametrization.md)

 - [Системные параметры датасета](dataset/system-parameters.md)

 - [Инвалидация кешей](dataset/cache-invalidation.md)

 - [Типы данных](dataset/data-types.md)

 - [Соответствие типов данных](dataset/types-lookup-table.md)

## Вычисляемые поля

 - [Обзор](concepts/calculations/index.md)

 - [Синтаксис формул](concepts/calculations/formula-syntax.md)

 - [Нейроаналитик для создания вычисляемых полей](concepts/calculations/formulas-helper.md)

### Справочник функций

 - [Все функции](function-ref/all.md)

#### Агрегатные функции

 - [Обзор](function-ref/aggregation-functions.md)

 - [ALL_CONCAT](function-ref/ALL_CONCAT.md)

 - [ANY](function-ref/ANY.md)

 - [ARG_MAX](function-ref/ARG_MAX.md)

 - [ARG_MIN](function-ref/ARG_MIN.md)

 - [AVG](function-ref/AVG.md)

 - [AVG_IF](function-ref/AVG_IF.md)

 - [COUNT](function-ref/COUNT.md)

 - [COUNTD](function-ref/COUNTD.md)

 - [COUNTD_APPROX](function-ref/COUNTD_APPROX.md)

 - [COUNTD_IF](function-ref/COUNTD_IF.md)

 - [COUNT_IF](function-ref/COUNT_IF.md)

 - [MAX](function-ref/MAX.md)

 - [MEDIAN](function-ref/MEDIAN.md)

 - [MIN](function-ref/MIN.md)

 - [QUANTILE](function-ref/QUANTILE.md)

 - [QUANTILE_APPROX](function-ref/QUANTILE_APPROX.md)

 - [STDEV](function-ref/STDEV.md)

 - [STDEVP](function-ref/STDEVP.md)

 - [SUM](function-ref/SUM.md)

 - [SUM_IF](function-ref/SUM_IF.md)

 - [TOP_CONCAT](function-ref/TOP_CONCAT.md)

 - [VAR](function-ref/VAR.md)

 - [VARP](function-ref/VARP.md)

#### Логические функции

 - [Обзор](function-ref/logical-functions.md)

 - [CASE](function-ref/CASE.md)

 - [IF](function-ref/IF.md)

 - [IFNULL](function-ref/IFNULL.md)

 - [ISNULL](function-ref/ISNULL.md)

 - [ZN](function-ref/ZN.md)

#### Математические функции

 - [Обзор](function-ref/numeric-functions.md)

 - [ABS](function-ref/ABS.md)

 - [ACOS](function-ref/ACOS.md)

 - [ASIN](function-ref/ASIN.md)

 - [ATAN](function-ref/ATAN.md)

 - [ATAN2](function-ref/ATAN2.md)

 - [CEILING](function-ref/CEILING.md)

 - [COMPARE](function-ref/COMPARE.md)

 - [COS](function-ref/COS.md)

 - [COT](function-ref/COT.md)

 - [DEGREES](function-ref/DEGREES.md)

 - [DIV](function-ref/DIV.md)

 - [DIV_SAFE](function-ref/DIV_SAFE.md)

 - [EXP](function-ref/EXP.md)

 - [FDIV_SAFE](function-ref/FDIV_SAFE.md)

 - [FLOOR](function-ref/FLOOR.md)

 - [GREATEST](function-ref/GREATEST.md)

 - [LEAST](function-ref/LEAST.md)

 - [LN](function-ref/LN.md)

 - [LOG](function-ref/LOG.md)

 - [LOG10](function-ref/LOG10.md)

 - [PI](function-ref/PI.md)

 - [POWER](function-ref/POWER.md)

 - [RADIANS](function-ref/RADIANS.md)

 - [ROUND](function-ref/ROUND.md)

 - [SIGN](function-ref/SIGN.md)

 - [SIN](function-ref/SIN.md)

 - [SQRT](function-ref/SQRT.md)

 - [SQUARE](function-ref/SQUARE.md)

 - [TAN](function-ref/TAN.md)

#### Нативные функции

 - [Обзор](function-ref/native-functions.md)

 - [DB_CALL_AGG_FLOAT](function-ref/DB_CALL_AGG_FLOAT.md)

 - [DB_CALL_AGG_INT](function-ref/DB_CALL_AGG_INT.md)

 - [DB_CALL_AGG_STRING](function-ref/DB_CALL_AGG_STRING.md)

 - [DB_CALL_ARRAY_FLOAT](function-ref/DB_CALL_ARRAY_FLOAT.md)

 - [DB_CALL_ARRAY_INT](function-ref/DB_CALL_ARRAY_INT.md)

 - [DB_CALL_ARRAY_STRING](function-ref/DB_CALL_ARRAY_STRING.md)

 - [DB_CALL_BOOL](function-ref/DB_CALL_BOOL.md)

 - [DB_CALL_FLOAT](function-ref/DB_CALL_FLOAT.md)

 - [DB_CALL_INT](function-ref/DB_CALL_INT.md)

 - [DB_CALL_STRING](function-ref/DB_CALL_STRING.md)

 - [DB_COLUMN](function-ref/DB_COLUMN.md)

#### Оконные функции

 - [Обзор](function-ref/window-functions.md)

 - [AVG](function-ref/AVG_WINDOW.md)

 - [AVG_IF](function-ref/AVG_IF_WINDOW.md)

 - [COUNT](function-ref/COUNT_WINDOW.md)

 - [COUNT_IF](function-ref/COUNT_IF_WINDOW.md)

 - [FIRST](function-ref/FIRST.md)

 - [LAG](function-ref/LAG.md)

 - [LAST](function-ref/LAST.md)

 - [MAVG](function-ref/MAVG.md)

 - [MAX](function-ref/MAX_WINDOW.md)

 - [MCOUNT](function-ref/MCOUNT.md)

 - [MIN](function-ref/MIN_WINDOW.md)

 - [MMAX](function-ref/MMAX.md)

 - [MMIN](function-ref/MMIN.md)

 - [MSUM](function-ref/MSUM.md)

 - [RANK](function-ref/RANK.md)

 - [RANK_DENSE](function-ref/RANK_DENSE.md)

 - [RANK_PERCENTILE](function-ref/RANK_PERCENTILE.md)

 - [RANK_UNIQUE](function-ref/RANK_UNIQUE.md)

 - [RAVG](function-ref/RAVG.md)

 - [RCOUNT](function-ref/RCOUNT.md)

 - [RMAX](function-ref/RMAX.md)

 - [RMIN](function-ref/RMIN.md)

 - [RSUM](function-ref/RSUM.md)

 - [SUM](function-ref/SUM_WINDOW.md)

 - [SUM_IF](function-ref/SUM_IF_WINDOW.md)

#### Операторы

 - [Обзор](function-ref/operator-functions.md)

 - [AND](function-ref/AND.md)

 - [BETWEEN](function-ref/BETWEEN.md)

 - [IN](function-ref/IN.md)

 - [IS FALSE](function-ref/ISFALSE.md)

 - [IS TRUE](function-ref/ISTRUE.md)

 - [LIKE](function-ref/LIKE.md)

 - [NOT](function-ref/OP_NOT.md)

 - [OR](function-ref/OR.md)

 - [Вычитание (-)](function-ref/OP_MINUS.md)

 - [Деление (/)](function-ref/OP_DIV.md)

 - [Остаток (%)](function-ref/OP_MOD.md)

 - [Отрицание (-)](function-ref/OP_NEGATION.md)

 - [Сложение и конкатенация (+)](function-ref/OP_PLUS.md)

 - [Сравнение](function-ref/OP_COMPARISON.md)

 - [Степень (^)](function-ref/OP_POWER.md)

 - [Умножение (*)](function-ref/OP_MULT.md)

#### Строковые функции

 - [Обзор](function-ref/string-functions.md)

 - [ASCII](function-ref/ASCII.md)

 - [CHAR](function-ref/CHAR.md)

 - [CONCAT](function-ref/CONCAT.md)

 - [CONTAINS](function-ref/CONTAINS.md)

 - [ENDSWITH](function-ref/ENDSWITH.md)

 - [FIND](function-ref/FIND.md)

 - [ICONTAINS](function-ref/ICONTAINS.md)

 - [IENDSWITH](function-ref/IENDSWITH.md)

 - [ISTARTSWITH](function-ref/ISTARTSWITH.md)

 - [LEFT](function-ref/LEFT.md)

 - [LEN](function-ref/LEN.md)

 - [LOWER](function-ref/LOWER.md)

 - [LTRIM](function-ref/LTRIM.md)

 - [REGEXP_EXTRACT](function-ref/REGEXP_EXTRACT.md)

 - [REGEXP_EXTRACT_ALL](function-ref/REGEXP_EXTRACT_ALL.md)

 - [REGEXP_EXTRACT_NTH](function-ref/REGEXP_EXTRACT_NTH.md)

 - [REGEXP_MATCH](function-ref/REGEXP_MATCH.md)

 - [REGEXP_REPLACE](function-ref/REGEXP_REPLACE.md)

 - [REPLACE](function-ref/REPLACE.md)

 - [RIGHT](function-ref/RIGHT.md)

 - [RTRIM](function-ref/RTRIM.md)

 - [SPACE](function-ref/SPACE.md)

 - [SPLIT](function-ref/SPLIT.md)

 - [STARTSWITH](function-ref/STARTSWITH.md)

 - [SUBSTR](function-ref/SUBSTR.md)

 - [TRIM](function-ref/TRIM.md)

 - [UPPER](function-ref/UPPER.md)

 - [UTF8](function-ref/UTF8.md)

#### Функции даты и времени

 - [Обзор](function-ref/date-functions.md)

 - [DATEADD](function-ref/DATEADD.md)

 - [DATEPART](function-ref/DATEPART.md)

 - [DATETRUNC](function-ref/DATETRUNC.md)

 - [DAY](function-ref/DAY.md)

 - [DAYOFWEEK](function-ref/DAYOFWEEK.md)

 - [HOUR](function-ref/HOUR.md)

 - [MINUTE](function-ref/MINUTE.md)

 - [MONTH](function-ref/MONTH.md)

 - [NOW](function-ref/NOW.md)

 - [QUARTER](function-ref/QUARTER.md)

 - [SECOND](function-ref/SECOND.md)

 - [TODAY](function-ref/TODAY.md)

 - [WEEK](function-ref/WEEK.md)

 - [YEAR](function-ref/YEAR.md)

#### Функции для работы с временными рядами

 - [Обзор](function-ref/time-series-functions.md)

 - [AGO](function-ref/AGO.md)

 - [AT_DATE](function-ref/AT_DATE.md)

#### Функции для работы с массивами

 - [Обзор](function-ref/array-functions.md)

 - [ARRAY](function-ref/ARRAY.md)

 - [ARR_AVG](function-ref/ARR_AVG.md)

 - [ARR_DISTINCT](function-ref/ARR_DISTINCT.md)

 - [ARR_INDEX_OF](function-ref/ARR_INDEX_OF.md)

 - [ARR_INTERSECT](function-ref/ARR_INTERSECT.md)

 - [ARR_MAX](function-ref/ARR_MAX.md)

 - [ARR_MIN](function-ref/ARR_MIN.md)

 - [ARR_PRODUCT](function-ref/ARR_PRODUCT.md)

 - [ARR_REMOVE](function-ref/ARR_REMOVE.md)

 - [ARR_STR](function-ref/ARR_STR.md)

 - [ARR_SUM](function-ref/ARR_SUM.md)

 - [CAST_ARR_FLOAT](function-ref/CAST_ARR_FLOAT.md)

 - [CAST_ARR_INT](function-ref/CAST_ARR_INT.md)

 - [CAST_ARR_STR](function-ref/CAST_ARR_STR.md)

 - [CONTAINS](function-ref/CONTAINS_ARRAY.md)

 - [CONTAINS_ALL](function-ref/CONTAINS_ALL.md)

 - [CONTAINS_ANY](function-ref/CONTAINS_ANY.md)

 - [CONTAINS_SUBSEQUENCE](function-ref/CONTAINS_SUBSEQUENCE.md)

 - [COUNT_ITEM](function-ref/COUNT_ITEM.md)

 - [GET_ITEM](function-ref/GET_ITEM.md)

 - [LEN](function-ref/LEN_ARRAY.md)

 - [REPLACE](function-ref/REPLACE_ARRAY.md)

 - [SLICE](function-ref/SLICE.md)

 - [STARTSWITH](function-ref/STARTSWITH_ARRAY.md)

 - [UNNEST](function-ref/UNNEST.md)

#### Функции преобразования типов

 - [Обзор](function-ref/type-conversion-functions.md)

 - [BOOL](function-ref/BOOL.md)

 - [DATE](function-ref/DATE.md)

 - [DATETIME](function-ref/DATETIME.md)

 - [DATETIME_PARSE](function-ref/DATETIME_PARSE.md)

 - [DATE_PARSE](function-ref/DATE_PARSE.md)

 - [DB_CAST](function-ref/DB_CAST.md)

 - [FLOAT](function-ref/FLOAT.md)

 - [GEOPOINT](function-ref/GEOPOINT.md)

 - [GEOPOLYGON](function-ref/GEOPOLYGON.md)

 - [INT](function-ref/INT.md)

 - [STR](function-ref/STR.md)

 - [TREE](function-ref/TREE.md)

#### Функции разметки

 - [Обзор](function-ref/markup-functions.md)

 - [BOLD](function-ref/BOLD.md)

 - [BR](function-ref/BR.md)

 - [COLOR](function-ref/COLOR.md)

 - [IMAGE](function-ref/IMAGE.md)

 - [ITALIC](function-ref/ITALIC.md)

 - [MARKUP](function-ref/MARKUP.md)

 - [SIZE](function-ref/SIZE.md)

 - [TOOLTIP](function-ref/TOOLTIP.md)

 - [URL](function-ref/URL.md)

 - [USER_INFO](function-ref/USER_INFO.md)

#### Хеш-функции

 - [Обзор](function-ref/hash-functions.md)

 - [CITYHASH64](function-ref/CITYHASH64.md)

 - [INTHASH64](function-ref/INTHASH64.md)

 - [MD5](function-ref/MD5.md)

 - [MURMURHASH2_64](function-ref/MURMURHASH2_64.md)

 - [SHA1](function-ref/SHA1.md)

 - [SHA256](function-ref/SHA256.md)

 - [SIPHASH64](function-ref/SIPHASH64.md)

 - [Поддержка функций](function-ref/availability.md)

### Примеры использования функций

 - [Агрегатные функции](concepts/aggregation-tutorial.md)

 - [Оконные функции](concepts/window-function-tutorial.md)

 - [LOD-выражения и управление фильтрацией в агрегатных функциях](concepts/lod-aggregation.md)

 - [Функции для работы с временными рядами](concepts/time-series-functions.md)

 - [Параметры](concepts/parameters.md)

## Чарты

 - [Обзор](concepts/chart/index.md)

### Чарты в визарде

 - [Обзор](concepts/chart/dataset-based-charts.md)

 - [Настройки чарта](concepts/chart/settings.md)

 - [Measure Values и Measure Names](concepts/chart/measure-values.md)

 - [Мультидатасетные чарты](concepts/chart/multidataset-chart.md)

#### Пошаговые инструкции

 - [Создание чарта](operations/chart/create-chart.md)

 - [Замена датасета в чарте](operations/chart/replace-dataset.md)

 - [Создание мультидатасетного чарта](operations/chart/create-multidataset-chart.md)

 - [Добавление иерархии](operations/chart/add-hierarchy.md)

 - [Настройка навигатора](operations/chart/config-chart-navigator.md)

 - [Настройка отображения пустых (null) значений](operations/chart/chart-null-settings.md)

 - [Настройка цветовой палитры](operations/chart/create-palette.md)

### QL-чарты

 - [Обзор](concepts/chart/ql-charts.md)

 - [Создание QL-чарта](operations/chart/create-sql-chart.md)

### Чарты в Editor

 - [Обзор](charts/editor/index.md)

#### Быстрый старт в Editor

 - [Обзор](charts/editor/quickstart/index.md)

 - [Создание таблицы на основе датасета](charts/editor/quickstart/from-dataset.md)

 - [Создание таблицы на основе SQL-запроса](charts/editor/quickstart/from-database.md)

 - [Создание таблицы через API](charts/editor/quickstart/from-api-connector.md)

 - [Нейроаналитик в Editor](charts/editor/code-helper.md)

 - [Вкладки](charts/editor/tabs.md)

 - [Источники](charts/editor/sources.md)

 - [Доступные методы](charts/editor/methods.md)

 - [Уведомления](charts/editor/notifications.md)

 - [Связи чарта в дашбордах и отчетах](charts/editor/links.md)

 - [Кросс-фильтрация](charts/editor/cross-filtration.md)

 - [Отладка чартов](charts/editor/debug.md)

#### Типы визуализаций

 - [Обзор](charts/editor/widgets/index.md)

 - [Таблица](charts/editor/widgets/table.md)

 - [График (Gravity UI Charts)](charts/editor/widgets/gravity-ui.md)

 - [Markdown](charts/editor/widgets/markdown.md)

 - [Advanced-чарт](charts/editor/widgets/advanced.md)

 - [Селектор](charts/editor/widgets/controls.md)

### Справочник визуализаций

 - [Все визуализации](visualization-ref/index.md)

 - [Линейная диаграмма](visualization-ref/line-chart.md)

 - [Диаграмма с областями](visualization-ref/area-chart.md)

 - [Нормированная диаграмма с областями](visualization-ref/normalized-area-chart.md)

 - [Столбчатая диаграмма](visualization-ref/column-chart.md)

 - [Нормированная столбчатая диаграмма](visualization-ref/normalized-column-chart.md)

 - [Линейчатая диаграмма](visualization-ref/bar-chart.md)

 - [Нормированная линейчатая диаграмма](visualization-ref/normalized-bar-chart.md)

 - [Воронка](visualization-ref/funnel.md)

 - [Точечная диаграмма](visualization-ref/scatter-chart.md)

 - [Круговая диаграмма](visualization-ref/pie-chart.md)

 - [Комбинированная диаграмма](visualization-ref/combined-chart.md)

 - [Древовидная диаграмма](visualization-ref/tree-chart.md)

 - [Кольцевая диаграмма](visualization-ref/ring-chart.md)

 - [Таблица](visualization-ref/table-chart.md)

 - [Сводная таблица](visualization-ref/pivot-table-chart.md)

 - [Индикатор](visualization-ref/indicator-chart.md)

#### Карта

 - [Обзор](visualization-ref/map-chart.md)

 - [Точечная карта](visualization-ref/point-map-chart.md)

 - [Точечная карта с кластеризацией](visualization-ref/cluster-point-map-chart.md)

 - [Полилинейная карта](visualization-ref/polyline-map-chart.md)

 - [Фоновая карта](visualization-ref/choropleth-map-chart.md)

 - [Тепловая карта](visualization-ref/heat-map-chart.md)

### Параметры в чартах

 - [Добавление параметров в настройках чарта на дашборде](operations/chart/add-parameters.md)

 - [Добавление ID в качестве параметра](operations/chart/add-guid.md)

 - [Добавление параметра в чарт](operations/chart/add-parameter-chart.md)

 - [Добавление информации о чарте](operations/chart/add-description.md)

 - [Открытие чарта как таблицы](operations/chart/open-as-table.md)

 - [Обновление чарта](operations/chart/update-chart.md)

 - [Сохранение чарта как изображения](operations/chart/save-as-image.md)

 - [Версионирование](concepts/chart/versioning.md)

 - [Экспорт данных из чартов](concepts/chart/data-export.md)

 - [Инспектор чартов](concepts/chart/inspector.md)

 - [Управление доступом](concepts/chart/access-management.md)

## Дашборды

 - [Обзор](concepts/dashboard.md)

 - [Виджеты](dashboard/widget.md)

 - [Связь](dashboard/link.md)

 - [Селекторы](dashboard/selector.md)

 - [Фильтрация чартов чартами](dashboard/chart-chart-filtration.md)

 - [Настройки дашборда](dashboard/settings.md)

 - [Версионирование](dashboard/versioning.md)

 - [Параметры](dashboard/dashboard_parameters.md)

 - [Нейроаналитик на дашборде](dashboard/insights.md)

 - [Тренды и сглаживания в чартах на дашборде](dashboard/trends-and-smoothing.md)

 - [Markdown](dashboard/markdown.md)

### Пошаговые инструкции

 - [Создание дашборда](operations/dashboard/create.md)

#### Виджеты на дашборде

 - [Добавление чарта на дашборд](operations/dashboard/add-chart.md)

 - [Добавление селектора на дашборд](operations/dashboard/add-selector.md)

 - [Добавление текста на дашборд](operations/dashboard/add-text.md)

 - [Добавление заголовка на дашборд](operations/dashboard/add-title.md)

 - [Добавление изображения на дашборд](operations/dashboard/add-image.md)

 - [Добавление селектора JS на дашборд](charts/editor/add-js-selector.md)

 - [Добавление виджета с инсайтом на дашборд](operations/dashboard/add-ai.md)

 - [Копирование виджетов на дашборде](operations/dashboard/copying-widgets.md)

 - [Добавление информации о дашборде](operations/dashboard/add-description.md)

#### Настройки дашборда

 - [Изменение настроек дашборда](operations/dashboard/dash-settings.md)

 - [Добавление сообщения при обращении в поддержку](operations/dashboard/add-support-message.md)

 - [Добавление сообщения при ошибке доступа](operations/dashboard/add-access-message.md)

 - [Добавление параметров на дашборд](operations/dashboard/add-parameters.md)

 - [Автообновление дашборда](operations/dashboard/auto-update.md)

 - [Обновление чартов на дашборде](operations/dashboard/update-dashboard-charts.md)

 - [Запрет Нейроаналитика на дашборде](operations/dashboard/dashboard-neuroanalyst-off.md)

#### Настройки связей

 - [Настройка связей на дашборде](operations/dashboard/dashboard-links.md)

 - [Создание алиаса](operations/dashboard/create-alias.md)

 - [Удаление алиаса](operations/dashboard/edit-alias.md)

#### Настройки внешнего вида

 - [Настройка фона дашборда](operations/dashboard/add-dashboard-background.md)

 - [Настройка фона и прозрачности виджетов на дашборде](operations/dashboard/add-widget-background.md)

 - [Настройка скругления на дашборде](operations/dashboard/add-rounding.md)

 - [Настройка отступов на дашборде](operations/dashboard/add-margins.md)

 - [Настройка заголовка дашборда](operations/dashboard/add-title-dashboard.md)

 - [Добавление оглавления на дашборд](operations/dashboard/add-contents.md)

#### Управление вкладками дашборда

 - [Настройка вкладок дашборда](operations/dashboard/dashboard-tabs.md)

 - [Изменить отображение вкладок](operations/dashboard/dashboard-hide-tabs.md)

 - [Эталонная вкладка для AI](operations/dashboard/dashboard-ai-reference-tab.md)

 - [Порядок отображения виджетов на мобильном устройстве](operations/dashboard/display-modes.md)

 - [Настройка фильтрации чартами](operations/dashboard/add-filtration.md)

 - [Управление доступом к дашборду](operations/dashboard/manage-access.md)

## Отчеты

 - [Обзор](reports/index.md)

 - [Работа с отчетами](reports/report-operations.md)

 - [Селекторы в отчетах](reports/add-selector.md)

 - [Версионирование](reports/versioning.md)

 - [Нейроаналитик в отчетах](reports/insights.md)

## Рассылки

 - [Обзор](concepts/maillists.md)

 - [Список рассылок](concepts/maillists-list.md)

 - [Рассылки для дашборда](operations/dashboard/add-maillists.md)

 - [Рассылки для отчета](reports/add-report-maillists.md)

## HTML-страницы

 - [Обзор](html-pages/index.md)

 - [Версионирование](html-pages/versioning.md)

 - [Генератор HTML-отчетов](html-pages/reportgen.md)

## Публикация и встраивание

 - [Обзор](concepts/publishing-and-embedding.md)

 - [Публикация объектов](concepts/datalens-public.md)

 - [Публикация по временной ссылке](concepts/datalens-temporary-link.md)

 - [Публичное встраивание](security/embedded-objects.md)

 - [Поделиться объектом в организации](concepts/datalens-sharing.md)

 - [Встраивание через JWT](security/private-embedded-objects.md)

## Управление доступом

 - [Обзор](security/index.md)

 - [Роли в DataLens](security/roles.md)

### Организации в DataLens

 - [Обзор](concepts/organizations.md)

 - [Переключение между экземплярами DataLens](operations/organizations/change-organization.md)

### Доступ к объектам в воркбуках и коллекциях

 - [Обзор](security/workbooks-access.md)

 - [Базовая настройка](security/workbooks-access-basic.md)

 - [Продвинутая настройка (общие объекты)](security/workbooks-access-advanced.md)

### Доступ к объектам в папках

 - [Права доступа](security/manage-access.md)

 - [Назначение и изменение прав доступа](operations/permission/grant.md)

 - [Удаление прав доступа](operations/permission/revoke.md)

 - [Запрос прав доступа](operations/permission/request.md)

 - [Доступ к строкам данных](security/row-level-security.md)

## Настройки сервиса

 - [Обзор](settings/index.md)

 - [Рабочие места](settings/seats.md)

 - [Пользователи](security/add-new-user.md)

 - [Тарификация и оплата](settings/service-plan.md)

 - [Оформление](settings/appearance.md)

 - [Безопасность](settings/restrictions.md)

 - [Навигация](settings/navigation.md)

 - [Удаленные объекты](settings/deleted-objects.md)

 - [Галерея в DataLens](concepts/gallery.md)

## Правила тарификации

 - [Действующие правила](pricing.md)

### Архив

 - [Изменения в правилах тарификации 1 декабря](pricing-changes.md)

 - [Правила тарификации до 1 декабря 2025](pricing-old.md)

 - [Тарифные планы до 1 декабря 2025](concepts/service-plans-comparison.md)

## DataLens Public API

 - [Как пользоваться Public API](operations/api-start.md)

 - [Версионирование](operations/api-versioning.md)

 - [История изменений](release-notes/api-changelog.md)

### DataLens API (англ.)

 - [Overview](api-ref/index.md)

#### Collection

 - [Overview](api-ref/Collection/index.md)

 - [Create collection](api-ref/Collection/rpccreateCollection-post.md)

 - [Delete collection](api-ref/Collection/rpcdeleteCollection-post.md)

 - [Delete collections](api-ref/Collection/rpcdeleteCollections-post.md)

 - [Get collection breadcrumbs](api-ref/Collection/rpcgetCollectionBreadcrumbs-post.md)

 - [Get collection](api-ref/Collection/rpcgetCollection-post.md)

 - [Get collections list by ids](api-ref/Collection/rpcgetCollectionsByIds-post.md)

 - [Get collection content](api-ref/Collection/rpcgetCollectionContent-post.md)

 - [Get root collection permissions](api-ref/Collection/rpcgetRootCollectionPermissions-post.md)

 - [Move collection](api-ref/Collection/rpcmoveCollection-post.md)

 - [Move collections](api-ref/Collection/rpcmoveCollections-post.md)

 - [Update collection](api-ref/Collection/rpcupdateCollection-post.md)

 - [Update collection access bindings](api-ref/Collection/rpcupdateCollectionAccessBindings-post.md)

 - [List collection access bindings](api-ref/Collection/rpclistCollectionAccessBindings-post.md)

#### Connection

 - [Overview](api-ref/Connection/index.md)

 - [Get connection](api-ref/Connection/rpcgetConnection-post.md)

 - [Create connection](api-ref/Connection/rpccreateConnection-post.md)

 - [Update connection](api-ref/Connection/rpcupdateConnection-post.md)

 - [Delete connection](api-ref/Connection/rpcdeleteConnection-post.md)

#### Dashboard

 - [Overview](api-ref/Dashboard/index.md)

 - [Get dashboard](api-ref/Dashboard/rpcgetDashboard-post.md)

 - [Create dashboard](api-ref/Dashboard/rpccreateDashboard-post.md)

 - [Update dashboard](api-ref/Dashboard/rpcupdateDashboard-post.md)

 - [Delete dashboard](api-ref/Dashboard/rpcdeleteDashboard-post.md)

#### Dataset

 - [Overview](api-ref/Dataset/index.md)

 - [Get dataset](api-ref/Dataset/rpcgetDataset-post.md)

 - [Create dataset](api-ref/Dataset/rpccreateDataset-post.md)

 - [Update dataset](api-ref/Dataset/rpcupdateDataset-post.md)

 - [Delete dataset](api-ref/Dataset/rpcdeleteDataset-post.md)

 - [Validate dataset](api-ref/Dataset/rpcvalidateDataset-post.md)

#### Entries

 - [Overview](api-ref/Entries/index.md)

 - [Get entries relations](api-ref/Entries/rpcgetEntriesRelations-post.md)

 - [Rename entry](api-ref/Entries/rpcrenameEntry-post.md)

 - [Get entries permissions](api-ref/Entries/rpcgetEntriesPermissions-post.md)

 - [Get entry revisions](api-ref/Entries/rpcgetRevisions-post.md)

#### Navigation

 - [Overview](api-ref/Navigation/index.md)

 - [Get entries](api-ref/Navigation/rpcgetEntries-post.md)

 - [List directory](api-ref/Navigation/rpclistDirectory-post.md)

#### QL

 - [Overview](api-ref/QL/index.md)

 - [🚧 [Experimental] Get QL chart](api-ref/QL/rpcgetQLChart-post.md)

 - [Delete QL chart](api-ref/QL/rpcdeleteQLChart-post.md)

 - [🚧 [Experimental] Update QL chart](api-ref/QL/rpcupdateQLChart-post.md)

 - [🚧 [Experimental] Create QL chart](api-ref/QL/rpccreateQLChart-post.md)

#### Wizard

 - [Overview](api-ref/Wizard/index.md)

 - [🚧 [Experimental] Get wizard chart](api-ref/Wizard/rpcgetWizardChart-post.md)

 - [Delete wizard chart](api-ref/Wizard/rpcdeleteWizardChart-post.md)

 - [🚧 [Experimental] Update wizard chart](api-ref/Wizard/rpcupdateWizardChart-post.md)

 - [🚧 [Experimental] Create wizard chart](api-ref/Wizard/rpccreateWizardChart-post.md)

#### Workbook

 - [Overview](api-ref/Workbook/index.md)

 - [Create workbook](api-ref/Workbook/rpccreateWorkbook-post.md)

 - [Delete workbook](api-ref/Workbook/rpcdeleteWorkbook-post.md)

 - [Delete workbooks](api-ref/Workbook/rpcdeleteWorkbooks-post.md)

 - [Get workbook](api-ref/Workbook/rpcgetWorkbook-post.md)

 - [Get workbooks list](api-ref/Workbook/rpcgetWorkbooksList-post.md)

 - [Get workbook list by ids](api-ref/Workbook/rpcgetWorkbooksByIds-post.md)

 - [Move workbook](api-ref/Workbook/rpcmoveWorkbook-post.md)

 - [Move workbooks](api-ref/Workbook/rpcmoveWorkbooks-post.md)

 - [Update workbook](api-ref/Workbook/rpcupdateWorkbook-post.md)

 - [Get workbook entries](api-ref/Workbook/rpcgetWorkbookEntries-post.md)

 - [Update workbook access bindings](api-ref/Workbook/rpcupdateWorkbookAccessBindings-post.md)

 - [List workbook access bindings](api-ref/Workbook/rpclistWorkbookAccessBindings-post.md)

#### WorkbookExport

 - [Overview](api-ref/WorkbookExport/index.md)

 - [Start workbook export](api-ref/WorkbookExport/rpcstartWorkbookExport-post.md)

 - [Get workbook export status](api-ref/WorkbookExport/rpcgetWorkbookExportStatus-post.md)

 - [Get workbook export result](api-ref/WorkbookExport/rpcgetWorkbookExportResult-post.md)

 - [Cancel workbook export](api-ref/WorkbookExport/rpccancelWorkbookExport-post.md)

#### WorkbookImport

 - [Overview](api-ref/WorkbookImport/index.md)

 - [Start workbook import](api-ref/WorkbookImport/rpcstartWorkbookImport-post.md)

 - [Get workbook import status](api-ref/WorkbookImport/rpcgetWorkbookImportStatus-post.md)

#### Editor

 - [Overview](api-ref/Editor/index.md)

 - [🚧 [Experimental] Get editor chart](api-ref/Editor/rpcgetEditorChart-post.md)

 - [Delete editor chart](api-ref/Editor/rpcdeleteEditorChart-post.md)

 - [🚧 [Experimental] Create editor chart](api-ref/Editor/rpccreateEditorChart-post.md)

 - [🚧 [Experimental] Update editor chart](api-ref/Editor/rpcupdateEditorChart-post.md)

#### Embeds

 - [Overview](api-ref/Embeds/index.md)

 - [Create embed](api-ref/Embeds/rpccreateEmbed-post.md)

 - [List embeds](api-ref/Embeds/rpclistEmbeds-post.md)

 - [Delete embed](api-ref/Embeds/rpcdeleteEmbed-post.md)

 - [Update embed](api-ref/Embeds/rpcupdateEmbed-post.md)

#### Permissions

 - [Overview](api-ref/Permissions/index.md)

 - [Get entries, workbooks and collections permissions](api-ref/Permissions/rpcgetPermissionsBulk-post.md)

#### EmbeddingSecrets

 - [Overview](api-ref/EmbeddingSecrets/index.md)

 - [Create embedding secret](api-ref/EmbeddingSecrets/rpccreateEmbeddingSecret-post.md)

 - [List embedding secrets](api-ref/EmbeddingSecrets/rpclistEmbeddingSecrets-post.md)

 - [Delete embedding secret](api-ref/EmbeddingSecrets/rpcdeleteEmbeddingSecret-post.md)

 - [Get embedding secret](api-ref/EmbeddingSecrets/rpcgetEmbeddingSecret-post.md)

#### Reports

 - [Overview](api-ref/Reports/index.md)

 - [Get report](api-ref/Reports/rpcgetReport-post.md)

 - [Create report](api-ref/Reports/rpccreateReport-post.md)

 - [Update report](api-ref/Reports/rpcupdateReport-post.md)

 - [Delete report](api-ref/Reports/rpcdeleteReport-post.md)

#### Audit

 - [Overview](api-ref/Audit/index.md)

 - [Get updated entries for audit](api-ref/Audit/rpcgetAuditEntriesUpdates-post.md)

 - [Get entry permissions for user](api-ref/Audit/rpcgetAuditEntryPermissionsForUser-post.md)

#### Folder

 - [Overview](api-ref/Folder/index.md)

 - [CreateFolder](api-ref/Folder/rpccreateFolder-post.md)

 - [Get permissions](api-ref/Folder/rpcgetPermissions-post.md)

 - [Modify permissions](api-ref/Folder/rpcmodifyPermissions-post.md)

 - [DLS suggest](api-ref/Folder/rpcdlsSuggest-post.md)

 - [Delete folder](api-ref/Folder/rpcdeleteFolder-post.md)

 - [Move folder entry](api-ref/Folder/rpcmoveFolderEntry-post.md)

#### SharedEntry

 - [Overview](api-ref/SharedEntry/index.md)

 - [List common object access bindings](api-ref/SharedEntry/rpclistSharedEntryAccessBindings-post.md)

 - [Update common objects access bindings](api-ref/SharedEntry/rpcupdateSharedEntryAccessBindings-post.md)

#### Licensing

 - [Overview](api-ref/Licensing/index.md)

 - [Get licenses](api-ref/Licensing/rpcgetLicenses-post.md)

 - [Get licenses limit](api-ref/Licensing/rpcgetLicensesLimit-post.md)

 - [Set licenses limit](api-ref/Licensing/rpcsetLicenseLimit-post.md)

 - [Assign licenses](api-ref/Licensing/rpcassignLicenses-post.md)

#### EntryLock

 - [Overview](api-ref/EntryLock/index.md)

 - [Create entry lock](api-ref/EntryLock/rpccreateEntryLock-post.md)

 - [Extend entry lock](api-ref/EntryLock/rpcextendEntryLock-post.md)

 - [Delete entry lock](api-ref/EntryLock/rpcdeleteEntryLock-post.md)

#### Access

 - [Overview](api-ref/Access/index.md)

 - [Batch list members](api-ref/Access/rpcbatchListMembers-post.md)

#### HtmlPages

 - [Overview](api-ref/HtmlPages/index.md)

 - [Create HTML page](api-ref/HtmlPages/rpccreateHtmlPage-post.md)

 - [Get HTML page](api-ref/HtmlPages/rpcgetHtmlPage-post.md)

 - [Update HTML page](api-ref/HtmlPages/rpcupdateHtmlPage-post.md)

 - [Delete HTML page](api-ref/HtmlPages/rpcdeleteHtmlPage-post.md)

 - [Get HTML page preview URL](api-ref/HtmlPages/rpcgetHtmlPagePreviewUrl-post.md)

#### Data

 - [Overview](api-ref/Data/index.md)

 - [🚧 [Experimental] Get dataset data](api-ref/Data/rpcgetDatasetData-post.md)

 - [🚧 [Experimental] Get chart data](api-ref/Data/rpcgetChartData-post.md)

#### Subscriptions

 - [Overview](api-ref/Subscriptions/index.md)

 - [Add subscription](api-ref/Subscriptions/rpccreateSubscription-post.md)

 - [Get subscription by id](api-ref/Subscriptions/rpcgetSubscription-post.md)

 - [Update subscription](api-ref/Subscriptions/rpcupdateSubscription-post.md)

 - [Delete subscription by id](api-ref/Subscriptions/rpcdeleteSubscription-post.md)

 - [Get subscription list](api-ref/Subscriptions/rpcgetSubscriptions-post.md)

#### Favorites

 - [Overview](api-ref/Favorites/index.md)

 - [Check favorites](api-ref/Favorites/rpccheckFavorites-post.md)

 - [List favorites](api-ref/Favorites/rpclistFavorites-post.md)

#### Screenshots

 - [Overview](api-ref/Screenshots/index.md)

 - [🚧 [Experimental] Get chart screenshot](api-ref/Screenshots/rpcgetChartScreenshot-post.md)

 - [🚧 [Experimental] Get dashboard screenshot](api-ref/Screenshots/rpcgetDashScreenshot-post.md)

#### Tenants

 - [Overview](api-ref/Tenants/index.md)

 - [Get tenant details](api-ref/Tenants/rpcgetTenantDetails-post.md)

#### DataCatalog

 - [Overview](api-ref/DataCatalog/index.md)

 - [🚧 [Experimental] Search objects](api-ref/DataCatalog/rpcsearchObjects-post.md)

#### SqlQueries

 - [Overview](api-ref/SqlQueries/index.md)

 - [🚧 [Experimental] Get SQL query](api-ref/SqlQueries/rpcgetSqlQuery-post.md)

 - [🚧 [Experimental] Create SQL query](api-ref/SqlQueries/rpccreateSqlQuery-post.md)

 - [🚧 [Experimental] Update SQL query](api-ref/SqlQueries/rpcupdateSqlQuery-post.md)

 - [🚧 [Experimental] Delete SQL query](api-ref/SqlQueries/rpcdeleteSqlQuery-post.md)

 - [🚧 [Experimental] Run SQL query](api-ref/SqlQueries/rpcrunSqlQuery-post.md)

#### RestCatalogs

 - [Overview](api-ref/RestCatalogs/index.md)

 - [🚧 [Experimental] List REST catalogs](api-ref/RestCatalogs/rpclistCatalogs-post.md)

 - [🚧 [Experimental] Create REST catalog](api-ref/RestCatalogs/rpccreateRestCatalog-post.md)

#### CloudEnvironments

 - [Overview](api-ref/CloudEnvironments/index.md)

 - [🚧 [Experimental] List cloud environments](api-ref/CloudEnvironments/rpclistCloudEnvironments-post.md)

 - [🚧 [Experimental] Get cloud environment](api-ref/CloudEnvironments/rpcgetCloudEnvironment-post.md)

 - [🚧 [Experimental] Create cloud environment](api-ref/CloudEnvironments/rpccreateCloudEnvironment-post.md)

 - [🚧 [Experimental] Update cloud environment](api-ref/CloudEnvironments/rpcupdateCloudEnvironment-post.md)

 - [🚧 [Experimental] Delete cloud environment](api-ref/CloudEnvironments/rpcdeleteCloudEnvironment-post.md)

#### CloudEnvironmentStorage

 - [Overview](api-ref/CloudEnvironmentStorage/index.md)

 - [🚧 [Experimental] Create bucket object download URL](api-ref/CloudEnvironmentStorage/rpccreateBucketDownloadUrl-post.md)

 - [🚧 [Experimental] Create bucket object upload URL](api-ref/CloudEnvironmentStorage/rpccreateBucketUploadUrl-post.md)

 - [🚧 [Experimental] Get bucket object metadata](api-ref/CloudEnvironmentStorage/rpcgetBucketObjectMetadata-post.md)

 - [🚧 [Experimental] List bucket objects](api-ref/CloudEnvironmentStorage/rpclistBucketObjects-post.md)

#### SparkClusters

 - [Overview](api-ref/SparkClusters/index.md)

 - [🚧 [Experimental] List Spark clusters](api-ref/SparkClusters/rpclistSparkClusters-post.md)

 - [🚧 [Experimental] Get Spark cluster](api-ref/SparkClusters/rpcgetSparkCluster-post.md)

 - [🚧 [Experimental] Create Spark cluster](api-ref/SparkClusters/rpccreateSparkCluster-post.md)

 - [🚧 [Experimental] Delete Spark cluster](api-ref/SparkClusters/rpcdeleteSparkCluster-post.md)

 - [🚧 [Experimental] Start Spark cluster](api-ref/SparkClusters/rpcstartSparkCluster-post.md)

 - [🚧 [Experimental] Stop Spark cluster](api-ref/SparkClusters/rpcstopSparkCluster-post.md)

 - [🚧 [Experimental] List Spark resource presets](api-ref/SparkClusters/rpclistSparkResourcePresets-post.md)

 - [🚧 [Experimental] Get Spark resource preset](api-ref/SparkClusters/rpcgetSparkResourcePreset-post.md)

#### TrinoClusters

 - [Overview](api-ref/TrinoClusters/index.md)

 - [🚧 [Experimental] List Trino clusters](api-ref/TrinoClusters/rpclistTrinoClusters-post.md)

 - [🚧 [Experimental] Get Trino cluster](api-ref/TrinoClusters/rpcgetTrinoCluster-post.md)

 - [🚧 [Experimental] Create Trino cluster](api-ref/TrinoClusters/rpccreateTrinoCluster-post.md)

 - [🚧 [Experimental] Update Trino cluster](api-ref/TrinoClusters/rpcupdateTrinoCluster-post.md)

 - [🚧 [Experimental] Delete Trino cluster](api-ref/TrinoClusters/rpcdeleteTrinoCluster-post.md)

 - [🚧 [Experimental] Start Trino cluster](api-ref/TrinoClusters/rpcstartTrinoCluster-post.md)

 - [🚧 [Experimental] Stop Trino cluster](api-ref/TrinoClusters/rpcstopTrinoCluster-post.md)

 - [🚧 [Experimental] Add REST catalog to Trino cluster](api-ref/TrinoClusters/rpcaddTrinoClusterCatalog-post.md)

 - [🚧 [Experimental] Delete REST catalog from Trino cluster](api-ref/TrinoClusters/rpcdeleteTrinoClusterCatalog-post.md)

 - [🚧 [Experimental] List Trino resource presets](api-ref/TrinoClusters/rpclistTrinoResourcePresets-post.md)

 - [🚧 [Experimental] Get Trino resource preset](api-ref/TrinoClusters/rpcgetTrinoResourcePreset-post.md)

#### SparkApplications

 - [Overview](api-ref/SparkApplications/index.md)

 - [🚧 [Experimental] List Spark applications](api-ref/SparkApplications/rpclistSparkApplications-post.md)

 - [🚧 [Experimental] Get Spark application](api-ref/SparkApplications/rpcgetSparkApplication-post.md)

 - [🚧 [Experimental] Create Spark application](api-ref/SparkApplications/rpccreateSparkApplication-post.md)

 - [🚧 [Experimental] Cancel Spark application](api-ref/SparkApplications/rpccancelSparkApplication-post.md)

 - [🚧 [Experimental] List Spark application log](api-ref/SparkApplications/rpclistSparkApplicationLog-post.md)

#### DataTransfers

 - [Overview](api-ref/DataTransfers/index.md)

 - [🚧 [Experimental] List data transfers](api-ref/DataTransfers/rpclistDataTransfers-post.md)

 - [🚧 [Experimental] Get data transfer](api-ref/DataTransfers/rpcgetDataTransfer-post.md)

 - [🚧 [Experimental] Create data transfer](api-ref/DataTransfers/rpccreateDataTransfer-post.md)

 - [🚧 [Experimental] Update data transfer](api-ref/DataTransfers/rpcupdateDataTransfer-post.md)

 - [🚧 [Experimental] Delete data transfer](api-ref/DataTransfers/rpcdeleteDataTransfer-post.md)

 - [🚧 [Experimental] Activate data transfer](api-ref/DataTransfers/rpcactivateDataTransfer-post.md)

 - [🚧 [Experimental] Deactivate data transfer](api-ref/DataTransfers/rpcdeactivateDataTransfer-post.md)

 - [🚧 [Experimental] Get data transfer logs](api-ref/DataTransfers/rpcgetDataTransferLogs-post.md)

#### LakehouseOperations

 - [Overview](api-ref/LakehouseOperations/index.md)

 - [🚧 [Experimental] Get Lakehouse operation](api-ref/LakehouseOperations/rpcgetLakehouseOperation-post.md)

 - [Аудитные логи Audit Trails](at-ref.md)

## История изменений

 - [Декабрь 2026](release-notes/index.md)

 - [Ноябрь 2026](release-notes/2611.md)

 - [Октябрь 2026](release-notes/2610.md)

 - [Сентябрь 2026](release-notes/2609.md)

 - [Август 2026](release-notes/2608.md)

 - [Июль 2026](release-notes/2607.md)

 - [Обзорные видео обновлений](release-notes/videos.md)

### Архив

 - [Июнь 2026](release-notes/2606.md)

 - [Май 2026](release-notes/2605.md)

 - [Апрель 2026](release-notes/2604.md)

 - [Март 2026](release-notes/2603.md)

 - [Февраль 2026](release-notes/2602.md)

 - [Январь 2026](release-notes/2601.md)

 - [Декабрь 2025](release-notes/2512.md)

 - [Ноябрь 2025](release-notes/2511.md)

 - [Октябрь 2025](release-notes/2510.md)

 - [Сентябрь 2025](release-notes/2509.md)

 - [Август 2025](release-notes/2508.md)

 - [Июль 2025](release-notes/2507.md)

 - [Июнь 2025](release-notes/2506.md)

 - [Май 2025](release-notes/2505.md)

 - [Апрель 2025](release-notes/2504.md)

 - [Март 2025](release-notes/2503.md)

 - [Февраль 2025](release-notes/2502.md)

 - [Январь 2025](release-notes/2501.md)

 - [Декабрь 2024](release-notes/2412.md)

 - [Ноябрь 2024](release-notes/2411.md)

 - [Октябрь 2024](release-notes/2410.md)

 - [Сентябрь 2024](release-notes/2409.md)

 - [Август 2024](release-notes/2408.md)

 - [Июль 2024](release-notes/2407.md)

 - [Июнь 2024](release-notes/2406.md)

 - [Май 2024](release-notes/2405.md)

 - [Апрель 2024](release-notes/2404.md)

 - [Март 2024](release-notes/2403.md)

 - [Февраль 2024](release-notes/2402.md)

 - [Январь 2024](release-notes/2401.md)

## Решение проблем

 - [Рекомендации по оптимизации](concepts/optimization_recommendations.md)

 - [Ошибки DataLens](troubleshooting/errors/all.md)

### Вопросы и ответы

 - [Все вопросы](qa/index.md)

 - [Пользователи и управление доступом](qa/permissions.md)

 - [Тарификация и оплата](qa/pricing.md)

 - [Подключения](qa/connections.md)

 - [Датасеты](qa/datasets.md)

 - [Чарты](qa/charts.md)

 - [Вычисляемые поля](qa/calculation-fields.md)

 - [Дашборды](qa/dashboards.md)

 - [Воркбуки и коллекции](qa/workbooks-collections.md)

 - [Отчеты](qa/reports.md)

 - [Непубличное встраивание](qa/embedded.md)

 - [Другое](qa/other.md)

 - [Access denied](troubleshooting/errors/ERR-DS_API-US-ACCESS_DENIED.md)

 - [Access to clique <название_клики> for user <логин_пользователя> was denied](troubleshooting/errors/ERR-DS_API-DB-CHYT-CLIQUE-ACCESS_DENIED.md)

 - [Access to table was denied](troubleshooting/errors/ERR-DS_API-DB-CHYT-TABLE_ACCESS_DENIED.md)

 - [Authentication failed](troubleshooting/errors/ERR-DS_API-DB-CHYT-AUTH_FAILED.md)

 - [Backend app request timeout exceeded](troubleshooting/errors/ERR-DS_API-REQUEST_TIMEOUT.md)

 - [Blocks have different column count](troubleshooting/errors/ERR-DS_API-BLOCK-UNEVEN_COLUMN_COUNT.md)

 - [Cannot join a concatenation of tables with another table](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-MORE_THAN_ONE_TABLE.md)

 - [Cannot parse](troubleshooting/errors/ERR-DS_API-DB-CANNOT_PARSE.md)

 - [Cannot parse datetime](troubleshooting/errors/ERR-DS_API-DB-CANNOT_PARSE-DATETIME.md)

 - [Cannot parse number](troubleshooting/errors/ERR-DS_API-DB-CANNOT_PARSE-NUMBER.md)

 - [Clique <название_клики> is not running](troubleshooting/errors/ERR-DS_API-DB-CHYT-CLIQUE-NOT_RUNNING.md)

 - [Clique <название_клики> is suspended](troubleshooting/errors/ERR-DS_API-DB-CHYT-CLIQUE-SUSPENDED.md)

 - [Column used in join expression is not a key column](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-NOT_A_KEY_COLUMN.md)

 - [Invalid argument type](troubleshooting/errors/ERR-DS_API-DB-INVALID_ARGUMENT_TYPE.md)

 - [Unknown function](troubleshooting/errors/ERR-DS_API-DB-INVALID_FUNCTION.md)

 - [ROUND with precision parameter is not supported for double precision data type in PostgreSQL](troubleshooting/errors/ERR-DS_API-DB-INVALID_FUNCTION-PG_DOUBLE_PRECISION_ROUND.md)

 - [Invalid SQL query to the database](troubleshooting/errors/ERR-DS_API-DB-INVALID_QUERY.md)

 - [Invalid separator for splitting](troubleshooting/errors/ERR-DS_API-DB-INVALID_SPLIT_SEPARATOR.md)

 - [Metrica API error](troubleshooting/errors/ERR-DS_API-DB-METRICA.md)

 - [No space left on device](troubleshooting/errors/ERR-DS_API-DB-NO_SPACE_LEFT.md)

 - [Number out of range](troubleshooting/errors/ERR-DS_API-DB-NUMBER_OUT_OF_RANGE.md)

 - [Columns in JOIN have different types](troubleshooting/errors/ERR-DS_API-DB-JOIN_COLUMN_TYPE_MISMATCH.md)

 - [Data source is unavailable](troubleshooting/errors/ERR-DS_API-DATABASE_UNAVAILABLE.md)

 - [Data source (table) does not exist](troubleshooting/errors/ERR-DS_API-DB-SOURCE_DOES_NOT_EXIST.md)

 - [Data source refused connection](troubleshooting/errors/ERR-DS_API-DB-SOURCE_CONNECT_ERROR.md)

 - [Data source timed out](troubleshooting/errors/ERR-DS_API-DB-SOURCE_ERROR-TIMEOUT.md)

 - [Database authentication failed](troubleshooting/errors/ERR-DS_API-DB-AUTHENTICATION_FAILED.md)

 - [Division by zero](troubleshooting/errors/ERR-DS_API-DB-ZERO_DIVISION.md)

 - [Field title conflicts with another field](troubleshooting/errors/ERR-DS_API-FIELD-TITLE-CONFLICT.md)

 - [File check failed](troubleshooting/errors/ERR-FILE-UNSUPPORTED_DOCUMENT.md)

 - [Неверный формат ссылки на Яндекс Документы](troubleshooting/errors/ERR-FILE-INVALID_LINK-YADOCS_INVALID_PUBLIC_LINK_PREFIX.md)

 - [Incompatible dimensions](troubleshooting/errors/ERR-DS_API-FORMULA-VALIDATION-LOD-INCOMPATIBLE_DIMENSIONS.md)

 - [Inconsistent aggregation among operands](troubleshooting/errors/ERR-DS_API-FORMULA-VALIDATION-AGG-INCONSISTENT.md)

 - [Inconsistent aggregation status among SELECT items](troubleshooting/errors/ERR-DS_API-INVALID_QUERY_STRUCTURE-INCONSISTENT_AGGREGATION.md)

 - [Изменение источника данных недоступно](troubleshooting/errors/ERR-DS_API-PREVIEW_SOURCE_MODIFICATION_NOT_ALLOWED.md)

 - [Internal server error](troubleshooting/errors/ERR-DS_API.md)

 - [Не удалось распарсить название клики](troubleshooting/errors/ERR-DS_API-DB-CHYT-CLIQUE-INVALID_GUID.md)

 - [Invalid clique specification. Probably, clique does not exists](troubleshooting/errors/ERR-DS_API-DB-CHYT-CLIQUE-INVALID_SPECIFICATION.md)

 - [Invalid grouping configuration](troubleshooting/errors/ERR-DS_API-INVALID_GROUP_BY_CONFIGURATION.md)

 - [Invalid top-level LOD dimension found in expression](troubleshooting/errors/ERR-DS_API-FORMULA-VALIDATION-LOD-INVALID_TOPLEVEL_DIMENSIONS.md)

 - [Invalid user token](troubleshooting/errors/ERR-DS_API-SOURCE_ACCESS_DENIED-INVALID_TOKEN.md)

 - [Template is disabled for this connection](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-CONNECTION_TEMPLATE_DISABLED.md)

 - [Value constraint is required](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-PARAMETER_VALUE_CONSTRAINT_REQUIRED.md)

 - [Invalid parameter value](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-PARAMETER_VALUE_INVALID.md)

 - [Internal Server Error](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-TABLE_NAME_INVALID.md)

 - [Invalid template](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-TEMPLATE_INVALID.md)

 - [Joined columns should form prefix of joined table key columns](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-NOT_KEY_PREFIX_COLUMN.md)

 - [Measure filter is unsupported for this type of query](troubleshooting/errors/ERR-DS_API-FILTER-MEASURE_UNSUPPORTED.md)

 - [Подготовка данных еще не завершилась](troubleshooting/errors/ERR-DS_API-DB-MATERIALIZATION_NOT_FINISHED.md)

 - [Memory limit has been exceeded during query execution](troubleshooting/errors/ERR-DS_API-DB-MEMORY_LIMIT_EXCEEDED.md)

 - [Received too many result data rows](troubleshooting/errors/ERR-DS_API-ROW_COUNT_LIMIT.md)

 - [Referenced connection <идентификатор_подключения> cannot be loaded access denied](troubleshooting/errors/ERR-DS_API-REFERENCED_ENTRY_ACCESS_DENIED.md)

 - [Request size limit exceeded](troubleshooting/errors/ERR-CHARTS-REQUEST_SIZE_LIMIT_EXCEEDED.md)

 - [Response processing timeout](troubleshooting/errors/ERR-CHARTS-RUNTIME_TIMEOUT.md)

 - [Requested database column does not exist](troubleshooting/errors/ERR-DS_API-DB-COLUMN_DOES_NOT_EXIST.md)

 - [Failed to COMMIT or ROLLBACK](troubleshooting/errors/ERR-DS_API-DB-COMMIT_OR_ROLLBACK_FAILED.md)

 - [Подготовка данных еще не завершилась](troubleshooting/errors/ERR-DS_API-DB-DATA_PREPARATION_NOT_FINISHED.md)

 - [Subquery exceeds data weight limit](troubleshooting/errors/ERR-DS_API-DB-CHYT-SUBQ_WEIGHT_LIMIT_EXCEEDED.md)

 - [Использование QL-чартов запрещено на уровне подключения](troubleshooting/errors/ERR-DS_API-CONNECTION_CONFIG-DASHSQL_NOT_ALLOWED.md)

 - [Subquery source is disallowed in the connection settings](troubleshooting/errors/ERR-DS_API-CONNECTION_CONFIG-SUBSELECT_NOT_ALLOWED.md)

 - [Internal Server Error](troubleshooting/errors/ERR-DS_API-SOURCE_ACCESS_DENIED.md)

 - [Нарушена конфигурация таблицы](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-TABLE_NOT_CONFIGURED.md)

 - [Попытка переопределения значения системного параметра в запросе](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-PARAMETER_VALUE_INVALID-SYSTEM_PARAMETER_NOT_SETTABLE.md)

 - [Используется неизвестный системный параметр](troubleshooting/errors/ERR-DS_API-SOURCE_CONFIG-UNKNOWN_SYSTEM_PARAMETER_TYPE.md)

 - [Empty document](troubleshooting/errors/ERR-DS_API-SOURCE-FILE-NO_DATA.md)

 - [Data sources are inconsistent](troubleshooting/errors/ERR-DS_API-SOURCE-INCONSISTENT.md)

 - [Data source not found](troubleshooting/errors/ERR-DS_API-SOURCE-NOT_FOUND.md)

 - [Data source title conflicts with another source](troubleshooting/errors/ERR-DS_API-SOURCE-TITLE-CONFLICT.md)

 - [Too many series on the chart](troubleshooting/errors/ERR-CK_TOO_MANY_LINES.md)

 - [Unknown field](troubleshooting/errors/ERR-DS_API-FIELD-NOT_FOUND.md)

 - [Unknown field found in formula](troubleshooting/errors/ERR-DS_API-FORMULA-UNKNOWN_FIELD_IN_FORMULA.md)

 - [Unknown referenced source column](troubleshooting/errors/ERR-DS_API-FORMULA-UNKNOWN_SOURCE_COLUMN.md)

 - [Unknown dimension for window](troubleshooting/errors/ERR-DS_API-FORMULA-UNKNOWN_WINDOW_DIMENSION.md)

 - [Window function has unselected dimension](troubleshooting/errors/ERR-DS_API-FORMULA-VALIDATION-WIN_FUNC-BFB_UNSELECTED_DIMENSION.md)

 - [Window function has no aggregated expressions among its arguments](troubleshooting/errors/ERR-DS_API-FORMULA-VALIDATION-WIN_FUNC-NO_AGG.md)

 - [YT table has no schema. Only schematized tables are supported](troubleshooting/errors/ERR-DS_API-DB-CHYT-TABLE_HAS_NO_SCHEMA.md)

 - [Data source database does not exist.](troubleshooting/errors/ERR-DS_API-DB-DATABASE_DOES_NOT_EXIST.md)

 - [Не удалось создать <тип_объекта>](troubleshooting/errors/ERR-DS_API-DB-DB_OPERATIONAL_ERROR.md)

 - [Estimated query execution time is too long. Maximum: 14400](troubleshooting/errors/ERR-DS_API-DB-EST_EXEC_TOO_LONG.md)

 - [Filtration by any of indexed columns required.](troubleshooting/errors/ERR-DS_API-DB-INDEX_NOT_USED.md)

 - [Неверный формат файла](troubleshooting/errors/ERR-FILE-PARSE_FAILED-INVALID_EXCEL.md)

 - [Невозможно обновить данные](troubleshooting/errors/ERR-FILE-CANNOT_UPDATE_DATA.md)

 - [Ошибка в запросе к объекту](troubleshooting/errors/ERR-DS_API-US-BAD_REQUEST.md)

 - [Ошибка выполнения запроса в источнике данных](troubleshooting/errors/ERR-DS_API-DB.md)

 - [Ошибка на стороне БД](troubleshooting/errors/ERR-US-BAD_REQUEST-ALREADY_EXISTS.md)

 - [Access to the connection was denied](troubleshooting/errors/ERR-DS_API-US-ACCESS_DENIED-CONNECTION.md)

 - [Connection not found](troubleshooting/errors/ERR-DS_API-US-OBJ_NOT_FOUND-CONNECTION.md)

 - [Invalid input data: validation failed](troubleshooting/errors/ERR-DS_API-US-VALIDATION_FAILED.md)

 - [Invalid connection ID](troubleshooting/errors/ERR-DS_API-US-VALIDATION_FAILED-CONNECTION.md)

 - [Ошибка при обработке ответа](troubleshooting/errors/SDK_REQUEST_ERROR.md)

 - [Ошибка в синтаксисе формулы](troubleshooting/errors/ERR-DS_API-FORMULA-PARSE-UNEXPECTED_TOKEN.md)

 - [Ошибка преобразования типа данных](troubleshooting/errors/ERR-DS_API-TYPE_CAST-FAILED.md)

 - [Обращение к несуществующему объекту](troubleshooting/errors/ERR-DS_API-REFERENCED_ENTRY_NOT_FOUND.md)

 - [Got an unexpected response from an external API](troubleshooting/errors/ERR-AUTH_API-UNEXPECTED_RESPONSE.md)

 - [Internal Server Error](troubleshooting/errors/ERR-DS_API-ACTION_NOT_ALLOWED.md)

 - [Field references an unknown source avatar](troubleshooting/errors/ERR-DS_API-AVATAR-NOT_FOUND-FIELD_REF.md)

 - [Source avatar not found](troubleshooting/errors/ERR-DS_API-AVATAR-NOT_FOUND.md)

 - [Source avatar title conflicts with another avatar](troubleshooting/errors/ERR-DS_API-AVATAR-TITLE-CONFLICT.md)

 - [Invalid connection type value](troubleshooting/errors/ERR-DS_API-BAD_CONN_TYPE.md)

 - [Got items with incompatible roles in block](troubleshooting/errors/ERR-DS_API-BLOCK-ITEM_COMPATIBILITY.md)

 - [Got more than one block with root placement](troubleshooting/errors/ERR-DS_API-BLOCK-MULTIPLE_ROOTS.md)

 - [This API does not support multiple query blocks](troubleshooting/errors/ERR-DS_API-BLOCK-MULTIPLE_UNSUPPORTED.md)

 - [Got no blocks with root placement](troubleshooting/errors/ERR-DS_API-BLOCK-NO_ROOT.md)

 - [Failed to load description of table columns](troubleshooting/errors/ERR-DS_API-COLUMN_SCHEMA_FAILED.md)

 - [Internal server error](troubleshooting/errors/ERR-DS_API-CONNECTION_CONFIG.md)

 - [Подключение уже мигрировано](https://yandex.cloud/ru/troubleshooting/errors/ERR-DS_API-CONNECTION-MIGRATION-ALREADY_MIGRATED.md)

 - [Недостаточно прав для создания подключения](https://yandex.cloud/ru/troubleshooting/errors/ERR-DS_API-CONNECTION-MIGRATION-CONNMAN-CREATOR_ROLE_REQUIRED.md)

 - [Нет доступа к подключению Connection Manager](https://yandex.cloud/ru/troubleshooting/errors/ERR-DS_API-CONNECTION-MIGRATION-CONNMAN-INSUFFICIENT_USE_PERMISSION.md)

 - [Не удалось подобрать подключение Connection Manager](https://yandex.cloud/ru/troubleshooting/errors/ERR-DS_API-CONNECTION-MIGRATION-NO_MATCHING_CONNECTION.md)

 - [Миграция не поддерживается](https://yandex.cloud/ru/troubleshooting/errors/ERR-DS_API-CONNECTION-MIGRATION-NOT_SUPPORTED.md)

 - [Internal server error](troubleshooting/errors/ERR-DS_API-DASHSQL-PARAMETER.md)

 - [Internal server error](troubleshooting/errors/ERR-DS_API-DASHSQL.md)

 - [There are too many fields in the dataset](troubleshooting/errors/ERR-DS_API-DATASET-TOO_MANY_FIELDS.md)

 - [Dataset version mismatch. Refresh the page to continue](troubleshooting/errors/ERR-DS_API-DATASET_REVISION_MISMATCH.md)

 - [Ошибка при блокировке всплывающего окна](troubleshooting/errors/ERR-CLIENT-POPUP_BLOCKED.md)

 - [Cannot convert NULL value to non-Nullable type](troubleshooting/errors/ERR-DS_API-DB-CANNOT_INSERT_NULL_IN_ORDINARY_COLUMN.md)

 - [ClickHouse® could not parse the data in the specified source](troubleshooting/errors/ERR-DS_API-DB-CH-INCORRECT_DATA.md)

 - [ClickHouse® user must be correctly configured to use readonly 1 option (see docs). For other readonly options user should have parameter readonly set to 0 or 2](troubleshooting/errors/ERR-DS_API-DB-CH-READONLY_USER.md)

 - [Invalid sorted JOIN](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN.md)

 - [CHYT does not support compound expressions in ON/USING clause](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-COMPOUND_EXPR_NOT_SUPPORTED.md)

 - [Joining concatenation of multiple tables is not supported](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-CONCAT_NOT_SUPPORTED.md)

 - [Cannot join: key is empty](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-KEY_IS_EMPTY.md)

 - [Joined columns do not occupy same positions in key columns of joined tables](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-NOT_SAME_KEY_POSITION.md)

 - [Tables should be sorted](troubleshooting/errors/ERR-DS_API-DB-CHYT-INVALID_SORTED_JOIN-TABLE_NOT_SORTED.md)

 - [Reading multiple dynamic tables or dynamic table together with static table is not supported in CHYT](troubleshooting/errors/ERR-DS_API-DB-CHYT-MULTI_DYN_NOT_SUPPORTED.md)

 - [CHYT Error](troubleshooting/errors/ERR-DS_API-DB-CHYT.md)

 - [Превышен лимит запросов на подключение](troubleshooting/errors/CONNECTION_REQUEST_LIMIT_EXCEEDED.md)

## Сборник рецептов для Yandex DataLens

### Построение оптимальной витрины в ClickHouse®

 - [Обзор](cookbook/ch-datamart/index.md)

 - [Развертывание ClickHouse®](cookbook/ch-datamart/deploy-clickhouse.md)

 - [Проектирование и подготовка таблиц](cookbook/ch-datamart/table-design.md)

 - [Настройка таблиц. Проекции](cookbook/ch-datamart/projections.md)

 - [Настройка таблиц. Индексы пропуска данных](cookbook/ch-datamart/skip-indexes.md)

 - [Использование таблиц. JOIN и словари](cookbook/ch-datamart/join-dictionaries.md)

 - [Использование таблиц. Представления и оконные функции](cookbook/ch-datamart/views-window-functions.md)

 - [Производные таблицы. Материализованные представления](cookbook/ch-datamart/materialized-views.md)

 - [Использование таблиц и витрин в Yandex DataLens](cookbook/ch-datamart/datalens-connection.md)

 - [Мониторинг BI-нагрузки](cookbook/ch-datamart/bi-load-monitoring.md)