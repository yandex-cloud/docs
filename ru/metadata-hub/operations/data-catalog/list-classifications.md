---
title: Получение списка классификаций в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы получите список классификаций в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/list-classifications.md
    type: text/markdown
    title: Markdown version
---

# Получение списка классификаций


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором созданы классификации.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}**.

{% endlist %}

## Настройка списка классификаций {#setting-list-classifications}

С помощью консоли управления можно найти классификации по их идентификатору или имени, отсортировать классификации по имени, а также настроить отображение колонок в списке.

Чтобы найти классификацию, введите ее идентификатор или имя в поисковой строке над списком классификаций.

Чтобы отсортировать классификации по имени, нажмите на заголовок колонки **{{ ui-key.yacloud.common.name }}**. Классификации будут отсортированы в алфавитном порядке. Второе нажатие на тот же заголовок сменит направление сортировки. Третье нажатие отменит сортировку.

{% include [display-columns](../../../_includes/metadata-hub/display-columns.md) %}
