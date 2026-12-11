---
title: Изменение настроек субъекта
description: Следуя данной инструкции, вы сможете изменить настройки субъекта.
alternate:
  - href: ru/metadata-hub/operations/update-subject.md
    type: text/markdown
    title: Markdown version
---

# Изменение настроек субъекта


{% include [deprecation](../../_includes/metadata-hub/sr-deprecate.md) %}


{% list tabs group=instructions %}

- Консоль управления {#console}
  
  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором нужно изменить настройки субъекта.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_schema-registry }}**.
  1. Выберите пространство имен, в котором вы хотите изменить субъект.
  1. Перейдите на вкладку **{{ ui-key.yacloud.schema-registry.label_subjects }}**.
  1. Справа от имени субъекта, который вы хотите изменить, нажмите ![horizontal-ellipsis](../../_assets/horizontal-ellipsis.svg) и выберите **{{ ui-key.yacloud.common.edit }}**.
  1. Отредактируйте настройки и нажмите кнопку **{{ ui-key.yacloud.common.save-changes }}**.

{% endlist %}
