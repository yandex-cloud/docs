---
title: Создание дочернего термина в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы создадите дочерний термин в глоссарии {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-term-child.md
    type: text/markdown
    title: Markdown version
---

# Создание дочернего термина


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
  1. Выберите глоссарий с термином, для которого вы хотите создать дочерний термин.
  1. В списке терминов нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужным термином и выберите **{{ ui-key.yacloud.data-catalog.label_create-term-action }}**.

      {% include [search-tip](../../../_includes/metadata-hub/tip-search-term.md) %}

  1. Задайте параметры термина:

      {% include [term-properties](../../../_includes/metadata-hub/term-properties.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}
