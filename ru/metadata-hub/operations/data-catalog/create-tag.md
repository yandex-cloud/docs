---
title: Создание тега
description: Следуя данной инструкции, вы сможете создать тег для метаданных в {{ data-catalog-full-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-tag.md
    type: text/markdown
    title: Markdown version
---

# Создание тега


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите создать тег.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}**.
  1. Выберите классификацию, в которой вы хотите создать тег, или создайте новую классификацию.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-tag-action }}**.
  1. Задайте параметры тега:

     * В поле **{{ ui-key.yacloud.common.name }}** задайте уникальное имя тега.
     * (Опционально) Добавьте описание тега.
     * {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

  {% include [ai-tags](../../../_includes/metadata-hub/data-catalog-ai-markup-tags.md) %}

{% endlist %}
