---
title: Удаление дочернего термина в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы удалите дочерний термин из глоссария {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/delete-term-child.md
    type: text/markdown
    title: Markdown version
---

# Удаление дочернего термина


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите удалить термин.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_terms-and-glossaries }}** и выберите глоссарий, который содержит нужный термин.
  1. В списке терминов выберите нужный родительский термин. В разворачивающемся списке будут перечислены дочерние термины.

      {% include [search-tip](../../../_includes/metadata-hub/tip-search-term.md) %}

  1. Нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужным дочерним термином и выберите **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне нажмите кнопку **{{ ui-key.yacloud.common.delete }}**.

{% endlist %}
