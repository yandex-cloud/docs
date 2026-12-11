---
title: Получение списка источников метаданных
description: Следуя данной инструкции, вы сможете получить список источников метаданных в {{ data-catalog-full-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/source-list.md
    type: text/markdown
    title: Markdown version
---

# Получение списка источников


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором нужно получить список каталогов метаданных.
    1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
    1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
    1. В открывшемся списке выберите каталог метаданных, в котором созданы [источники](../../concepts/data-catalog-sources.md).
    1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.layout.label.sources-new-layout_N6vT1 }}**.

{% endlist %}

## Настройка списка источников {#setting-list-sources}

### Найти источники по их идентификатору, имени или типу {#search-sources}

В поисковой строке над списком источников введите идентификатор, имя или тип источника.

### Отобразить только собственные источники {#filter_sources}

* Нажмите кнопку **{{ ui-key.yacloud.data-transfer.switch_my }}**, чтобы отобразить только собственные источники.
* Нажмите кнопку **{{ ui-key.yacloud.data-transfer.switch_all }}**, чтобы отобразить все источники.

### Отсортировать источники {#sort-sources}

Нажмите на заголовок нужной колонки:

* **{{ ui-key.yacloud.common.name }}** — сортировка по названию источника в алфавитном порядке;
* **{{ ui-key.yacloud.data-catalog.label_ingestion-count }}** — сортировка по количеству загрузок в порядке возрастания;
* **{{ ui-key.yacloud.common.created-at }}** — сортировка по дате создания в порядке возрастания дат;
* **{{ ui-key.yacloud.common.label_author }}** — сортировка по имени автора в алфавитном порядке.

Второе нажатие на тот же заголовок сменит направление сортировки. Третье нажатие отменит сортировку.

### Изменить отображение колонок {#setting-columns}

Чтобы настроить отображение колонок:

1. В строке заголовков колонок нажмите кнопку ![image](../../../_assets/console-icons/gear.svg). Откроется список всех колонок.
1. Выполните в списке колонок нужные действия:

    * Чтобы скрыть ненужные колонки, снимите для них отметки.
    * Чтобы отобразить скрытые колонки, отметьте их.
    * Чтобы изменить порядок колонок, слева от названия колонки нажмите ![image](../../../_assets/console-icons/grip.svg) и перетяните колонку вверх или вниз на нужную позицию в списке.

1. Нажмите кнопку **{{ ui-key.yacloud.common.apply }}**.
