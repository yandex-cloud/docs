---
title: Настройка правил доступа к объектам в {{ mtr-full-name }}
description: На странице собраны инструкции по просмотру, настройке и удалению правил доступа к объектам кластера {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/access-control.md
    type: text/markdown
    title: Markdown version
---

# Настройка правил доступа к объектам в {{ mtr-name }}

В инструкции для каждого типа объектов есть примеры конфигурации для нового и существующего кластера.

В {{ mtr-name }} вы можете:

* [Получить информацию о существующих правилах доступа](./access-control-get.md).
* Назначить правила доступа для:
  * [всех объектов каталога](./access-control-catalogs.md),
  * [схем](./access-control-schemas.md),
  * [таблиц](./access-control-tables.md),
  * пользовательских [функций](./access-control-functions.md) и [процедур](./access-control-procedures.md),
  * [запросов](./access-control-queries.md),
  * [системных свойств сессии](./access-control-session-properties.md),
  * [свойств сессии каталога](./access-control-catalog-properties.md).
* [Удалить одно или все правила доступа в кластере](./access-control-delete.md).
