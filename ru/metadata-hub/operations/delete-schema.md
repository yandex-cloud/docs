---
title: Удаление схемы
description: Следуя данной инструкции, вы сможете удалить схему.
alternate:
  - href: ru/metadata-hub/operations/delete-schema.md
    type: text/markdown
    title: Markdown version
---

# Удаление схемы


{% include [deprecation](../../_includes/metadata-hub/sr-deprecate.md) %}


Если в субъекте только одна схема, ее удаление приведет к удалению субъекта.

{% list tabs group=instructions %}

- Консоль управления {#console}
  
  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором нужно удалить схему. 
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_schema-registry }}**.
  1. Выберите пространство имен, в котором вы хотите удалить схему.
  1. Перейдите на вкладку **{{ ui-key.yacloud.schema-registry.label_schemas }}**.
  1. Справа от имени схемы, которую вы хотите удалить, нажмите ![horizontal-ellipsis](../../_assets/horizontal-ellipsis.svg) и выберите **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне нажмите кнопку **{{ ui-key.yacloud.common.delete }}**.

{% endlist %}
