---
title: Получение списка хранилищ данных в {{ data-catalog-name }}
description: Как получить список хранилищ данных в {{ data-catalog-full-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/list-data-store.md
    type: text/markdown
    title: Markdown version
---

# Получение списка хранилищ данных


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, содержащий нужные хранилища данных.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.layout.label.storage-new-layout_L4xQ8 }}**.

{% endlist %}

## Настройка списка хранилищ данных {#setting-list-data-store}

### Найти хранилища данных {#search-data-store}

Найдите нужное хранилище с помощью одного из инструментов:

* Используйте поисковую строку. Для этого над списком хранилищ введите имя хранилища, выберите тип кластера и тип подключения кластера.
* Настройте фильтрацию. Для этого нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_search-button-add-filter }}** над списком хранилищ и выберите фильтр:
  
  * **Домен** — выберите один или несколько доменов и нажмите **{{ ui-key.yacloud.common.save }}**. Будут найдены хранилища, размеченные выбранными доменами.
  * **Тег** — выберите один или несколько тегов и нажмите **{{ ui-key.yacloud.common.save }}**. Будут найдены хранилища, размеченные выбранными тегами.
  * **Термин** — выберите один или несколько терминов и нажмите **{{ ui-key.yacloud.common.save }}**. Будут найдены хранилища, размеченные выбранными терминами.

  Можно задать несколько фильтров. Для этого повторно нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_search-button-add-filter }}**.

### Отсортировать хранилища данных {#sort-data-store}

Нажмите на заголовок нужной колонки:

* **{{ ui-key.yacloud.common.name }}** — сортировка по названию хранилища в алфавитном порядке;
* **{{ ui-key.yacloud.common.created-at }}** — сортировка по дате создания в порядке возрастания дат.

Второе нажатие на тот же заголовок сменит направление сортировки. Третье нажатие отменит сортировку.

### Изменить отображение колонок {#setting-columns}

1. В строке заголовков колонок нажмите на значок ![image](../../../_assets/console-icons/gear.svg). Откроется список всех колонок.
1. Выполните в списке колонок нужные действия:

    * Чтобы скрыть ненужные колонки, снимите для них отметки.
    * Чтобы отобразить скрытые колонки, отметьте их.
    * Чтобы изменить порядок колонок, слева от названия колонки нажмите ![image](../../../_assets/console-icons/grip.svg) и перетяните колонку вверх или вниз на нужную позицию в списке.

1. Нажмите кнопку **{{ ui-key.yacloud.common.apply }}**.