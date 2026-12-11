---
title: Создание классификации в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы создадите классификацию в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-classification.md
    type: text/markdown
    title: Markdown version
---

# Создание классификации


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите создать классификацию.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-classification-action }}**.
  1. В поле **{{ ui-key.yacloud.common.name }}** задайте уникальное имя классификации.
  1. (Опционально) Добавьте описание классификации.
  1. {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}
  1. (Опционально) Выберите опцию **{{ ui-key.yacloud.data-catalog.label_tag-mutual-exclusion }}**.

      Если опция включена, то на любой ресурс {{ data-catalog-name }} можно будет назначить не более одного тега классификации.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

  {% include [ai-tags](../../../_includes/metadata-hub/data-catalog-ai-markup-tags.md) %}

{% endlist %}
