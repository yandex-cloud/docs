---
title: Поставки данных в {{ datalens-platform-full-name }}
description: Из статьи вы узнаете, какие бывают поставки данных в {{ datalens-platform-full-name }}
alternate:
  - href: ru/datalens/datalens-platform/concepts/data-transfer/index.md
    type: text/markdown
    title: Markdown version
---

# Поставки данных в {{ datalens-platform-full-name }}

Поставка данных переносит данные из внешнего [подключения-источника](../../../concepts/connection/index.md) (например, базы {{ PG }}) в хранилище на основе [REST-каталога](../rest-catalog/index.md). В {{ datalens-platform-full-name }} вы можете создавать поставки разных типов:

* [регулярное копирование](#regular-copy) — используйте, когда есть постоянная потребность в поставке данных и необходимость поддерживать приемник данных в актуальном состоянии;
* [разовое копирование](#one-time-copy) — используйте, когда нет постоянной потребности в поставке данных, например, для развертывания тестовых сред или для загрузки первичной порции данных;
* [захват изменений данных (CDC)](#cdc) — используйте для сценариев, когда важно отслеживать изменения данных в реальном времени.

{% include [sources](../../../../_includes/dlp/transfer/sources.md) %}

После создания поставки вы можете [просматривать статистику, изменять настройки, приостанавливать или удалять поставку](../../operations/data-transfer/manage-transfer.md).

## Жизненный цикл поставки {#lifecycle}

Когда поставка будет подготовлена к работе, она автоматически перейдет в статус {{ dt-status-copy }}. В этом статусе она будет находиться до тех пор, пока все данные, находящиеся в источнике, не будут перенесены на приемник. Затем поставка автоматически деактивируется и перейдет в статус {{ dt-status-finished }}. Переход между статусами показан на схеме:

![lifecycle-copy](../../../../_assets/data-transfer/lifecycle/copy.svg)

## Регулярное копирование {#regular-copy}

{% include [regular copy](../../../../_includes/dlp/transfer/regular-copy.md) %}

Подробнее о том, [как создать регулярное копирование](../../operations/data-transfer/regular-copy.md).

## Разовое копирование {#one-time-copy}

{% include [one-time copy](../../../../_includes/dlp/transfer/one-time-copy.md) %}

Подробнее о том, [как создать разовое копирование](../../operations/data-transfer/one-time-copy.md).

## CDC (непрерывная передача изменений) {#cdc}

{% include [cdc-pg](../../../../_includes/dlp/transfer/cdc-pg.md) %}

{% include [cdc](../../../../_includes/dlp/transfer/cdc.md) %}

Подробнее о том, [как создать поставку в режиме CDC](../../operations/data-transfer/cdc.md).
