---
title: Удаление домена в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы удалите домен в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/delete-domain.md
    type: text/markdown
    title: Markdown version
---

# Удаление домена


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите удалить домен.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_domains }}**.
  1. В списке доменов нажмите кнопку ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужным доменом и выберите **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне нажмите кнопку **{{ ui-key.yacloud.common.delete }}**.

{% endlist %}
