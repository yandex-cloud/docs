---
title: Изменение классификации в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы измените классификацию в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/update-classification.md
    type: text/markdown
    title: Markdown version
---

# Изменение классификации


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите изменить классификацию.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}**.
  1. В списке классификаций нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужной классификацией и выберите **{{ ui-key.yacloud.common.edit }}**.
  1. В поле **{{ ui-key.yacloud.common.name }}** задайте новое уникальное имя классификации.
  1. (Опционально) Измените описание классификации.
  1. {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}
  1. (Опционально) Включите или выключите опцию **{{ ui-key.yacloud.data-catalog.label_tag-mutual-exclusion }}**.

      Если опция включена, то на любой ресурс {{ data-catalog-name }} можно будет назначить не более одного тега классификации.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

{% endlist %}
