---
title: Создание термина в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы создадите термин в глоссарии {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-term.md
    type: text/markdown
    title: Markdown version
---

# Создание термина


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите создать термин.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_terms-and-glossaries }}**.
  1. Выберите глоссарий, в котором вы хотите создать термин, или создайте новый глоссарий.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-term-action }}**.
  1. Задайте параметры термина:

      {% include [term-properties](../../../_includes/metadata-hub/term-properties.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

  {% include [ai-terms](../../../_includes/metadata-hub/data-catalog-ai-markup-terms.md) %}

{% endlist %}
