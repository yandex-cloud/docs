---
title: Изменение глоссария
description: Следуя данной инструкции, вы сможете изменить глоссарий в каталоге метаданных.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/update-glossary.md
    type: text/markdown
    title: Markdown version
---

# Изменение глоссария


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите изменить глоссарий.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_terms-and-glossaries }}**.
  1. В списке глоссариев нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужным глоссарием и выберите **{{ ui-key.yacloud.common.edit }}**.
  1. Измените параметры глоссария:

      * В поле **{{ ui-key.yacloud.common.name }}** задайте новое уникальное имя глоссария.
      * (Опционально) Измените описание глоссария.
      * {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}
      * (Опционально) Добавьте [тег](../../concepts/data-catalog.md#classifications-and-tags) для разметки глоссария.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

{% endlist %}
