---
title: Как создать загрузку данных в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы сможете создать загрузку данных в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-ingestion.md
    type: text/markdown
    title: Markdown version
---

# Создание загрузки данных


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


Если в группе безопасности подсети {{ yandex-cloud }} источника метаданных действуют правила, ограничивающие трафик, нужно добавить новое правило для разрешения входящего трафика:

  * по диапазону IP‑адресов CIDR 198.19.0.0/16 — для {{ data-catalog-name }};
  * по порту, который используется для подключения к источнику данных с целью создания загрузки. Например, для сервиса {{ mpg-name }} это порт 6432.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите создать загрузку.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_ingestions }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-ingestion-action }}**.
  1. Задайте параметры загрузки:

      * В поле **{{ ui-key.yacloud.common.name }}** задайте уникальное имя загрузки.
      * (Опционально) Добавьте описание загрузки.
      * Выберите или создайте источник данных.
      * Задайте конфигурацию загрузки для выбранного источника данных:

         * Выберите расписание запуска загрузки:

            {% include [schedule](../../../_includes/metadata-hub/schedule-ingestion.md) %}

         * (Опционально) В блоке **{{ ui-key.data-catalog.console.form.ingestion.PostgresConfigForm.data_filters.title }}** с помощью регулярных выражений укажите, какие бэкенды и объекты баз данных необходимо включить или исключить из загрузки.

         {% include [metadata-profiling](../../../_includes/metadata-hub/metadata-profiling.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}
