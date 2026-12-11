---
title: Как изменить загрузку данных в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы сможете изменить загрузку данных в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/update-ingestion.md
    type: text/markdown
    title: Markdown version
---

# Изменение загрузки данных


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите изменить загрузку.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_ingestions }}**.
  1. В списке загрузок нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужной загрузкой и выберите **{{ ui-key.yacloud.common.edit }}**.
  1. Измените параметры загрузки:

     * В поле **{{ ui-key.yacloud.common.name }}** задайте новое уникальное имя загрузки.
     * (Опционально) Измените описание загрузки.
     * Выберите новый источник данных.
     * В блоке **{{ ui-key.data-catalog.console.form.ingestion.PostgresConfigForm.title }}**:

       * Измените расписание запуска загрузки:

          {% include [schedule](../../../_includes/metadata-hub/schedule-ingestion.md) %}

       * (Опционально) В блоке **{{ ui-key.data-catalog.console.form.ingestion.PostgresConfigForm.data_filters.title }}** с помощью регулярных выражений укажите, какие базы данных и объекты баз данных необходимо включить или исключить из загрузки.

       {% include [metadata-profiling](../../../_includes/metadata-hub/metadata-profiling.md) %}

  1. Нажмите **{{ ui-key.yacloud.common.apply }}**.

{% endlist %}
