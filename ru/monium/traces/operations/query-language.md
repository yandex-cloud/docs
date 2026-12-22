---
title: Язык запросов
description: Справочник по языку запросов для поиска трейсов и спанов в {{ traces-name }}.
alternate:
  - href: ru/monium/traces/operations/query-language.md
    type: text/markdown
    title: Markdown version
---

# Язык запросов

Язык запросов {{ traces-name }} позволяет фильтровать трейсы и спаны по атрибутам. Запросы вводятся в строку поиска на странице [{#T}](traces-explorer.md). Интерфейс поддерживает автодополнение: начните вводить имя атрибута — система предложит доступные варианты, затем начните вводить значение — автодополнение сработает и для него.

## Синтаксис {#syntax}

Запрос состоит из пар «ключ — значение», заключенных в фигурные скобки:

```text
{ key="value", key="value", ... }
```

Условия внутри запроса объединяются по логике **И** (AND) — результат должен удовлетворять всем условиям одновременно.

Пример запроса:

```text
{ project="folder__b1g86q4m5vej********", service="checkout", span.duration>=1s }
```

Запрос найдет спаны приложения `checkout` длительностью не менее секунды. В режиме поиска трейсов в результаты попадут трейсы, в которых есть хотя бы один такой спан.


## Поддерживаемые ключи {#keys}

### Системные ключи {#system-keys}

* `project` — точный идентификатор одного проекта.
* `cluster` — окружение (например, `production`, `staging`).
* `service` — имя сервиса или приложения.
* `trace.id` — идентификатор трейса. Чтобы [найти трейс или его спаны без указания проекта](traces-explorer.md#open-by-id), в строке поиска задайте один идентификатор трейса.

От значений `service` и `cluster` зависит, [на какие ресурсы нужны права](../../security/index.md#granular-query-authorization) для поиска в проекте.


### Атрибуты спанов {#span-attributes}

Помимо системных ключей, можно искать по атрибутам спанов. Часть атрибутов является стандартной:

* `span.name` — имя спана.
* `span.kind` — тип спана: `server`, `client`, `producer`, `consumer` или `internal`.
* `span.status` — статус спана: `OK`, `ERROR` или `UNSET`.
* `span.duration` — длительность спана.

Также можно искать по любым атрибутам, которые были добавлены при инструментации. Атрибуты указываются напрямую по имени:

```text
{ project="folder__b1g86q4m5vej********", http.method="GET", http.status_code=200 }
```

## Операторы {#operators}

### Строковые операторы {#string-operators}

#|
|| Оператор | Описание | Пример ||
|| `=` | Точное совпадение или glob-шаблон | `service="api-*"` — сервисы, начинающиеся с `api-` ||
|| `!=` | Не равно (поддерживает glob) | `service!="test-*"` — все сервисы, кроме тех, что начинаются с `test-` ||
|| `==` | Точное совпадение без glob | `span.name=="GET /users"` — только точное совпадение ||
|| `!==` | Не равно без glob | `span.name!=="GET /users"` ||
|| `=~` | Регулярное выражение (синтаксис [re2](https://github.com/google/re2/wiki/Syntax)) | `span.name=~"GET /users/[0-9]+"` ||
|| `!~` | Не соответствует регулярному выражению | `span.name!~"POST.*"` ||
|#

### Операторы сравнения {#comparison-operators}

Для числовых значений и длительности:

#|
|| Оператор | Описание | Пример ||
|| `>` | Больше | `span.duration>500ms` ||
|| `>=` | Больше или равно | `span.duration>=1s` ||
|| `<` | Меньше | `span.duration<100ms` ||
|| `<=` | Меньше или равно | `span.duration<=2s` ||
|#

### Операторы длительности {#duration-operators}

Длительность указывается с единицами измерения:

* `ms` — миллисекунды, например `span.duration>=500ms`;
* `s` — секунды, например `span.duration<2s`;
* `m` — минуты;
* `h` — часы.

### Специальные селекторы {#special-selectors}

#|
|| Селектор | Описание | Пример ||
|| `*` | Любое значение (атрибут присутствует) | `http.method="*"` — все спаны с атрибутом `http.method` ||
|| `-` | Отсутствие атрибута | `http.method="-"` — спаны без атрибута `http.method` ||
|| `\|` | Одно из нескольких значений (ИЛИ) | `span.kind="client\|server"` — спаны с типом `client` или `server` ||
|#

## Примеры запросов {#examples}

Найти трейсы со спанами приложения `checkout`:

```text
{ project="folder__b1g86q4m5vej********", service="checkout" }
```

Найти трейсы из production-окружения, исключая тестовые сервисы:

```text
{ project="folder__b1g86q4m5vej********", cluster="production", service!="test-*" }
```

Найти спаны со статусом ERROR:

```text
{ project="folder__b1g86q4m5vej********", span.status="ERROR" }
```

Найти медленные HTTP-запросы к конкретному эндпоинту:

```text
{ project="folder__b1g86q4m5vej********", service="checkout", http.route="/users/:id", span.duration>=500ms }
```

Найти ошибки в запросах к базе данных:

```text
{ project="folder__b1g86q4m5vej********", db.system="postgresql", span.status="ERROR" }
```

Найти клиентские и серверные спаны:

```text
{ project="folder__b1g86q4m5vej********", span.kind="client|server" }
```

Найти спаны с retry-попытками:

```text
{ project="folder__b1g86q4m5vej********", http.resend_count="*" }
```
