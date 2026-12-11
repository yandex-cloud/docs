---
title: Изменение тега
description: Следуя данной инструкции, вы сможете изменить тег для метаданных в {{ data-catalog-full-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/update-tag.md
    type: text/markdown
    title: Markdown version
---

# Изменение тега


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите изменить тег.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}** и выберите классификацию, в которой вы хотите изменить тег.
  1. В списке тегов нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужным тегом и выберите **{{ ui-key.yacloud.common.edit }}**.
  1. Измените параметры тега:

      * В поле **{{ ui-key.yacloud.common.name }}** задайте новое уникальное имя тега.
      * (Опционально) Измените описание тега.
      * {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

{% endlist %}
