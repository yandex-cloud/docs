---
title: Просмотр схемы
description: Следуя данной инструкции, вы сможете посмотреть схему.
alternate:
  - href: ru/metadata-hub/operations/view-schema.md
    type: text/markdown
    title: Markdown version
---

# Просмотр схемы


{% include [deprecation](../../_includes/metadata-hub/sr-deprecate.md) %}


Вы можете посмотреть схему на [странице субъекта](#from-subject-page) или на [странице со списком схем](#from-schema-list).

## Посмотреть схему на странице субъекта {#from-subject-page}

{% list tabs group=instructions %}

- Консоль управления {#console}
  
  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится схема.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_schema-registry }}**.
  1. Выберите пространство имен, в котором находится схема.
  1. Перейдите на вкладку **{{ ui-key.yacloud.schema-registry.label_subjects }}**.
  1. Выберите субъект, в котором находится схема.
  1. В блоке **{{ ui-key.yacloud.schema-registry.label_versions }}** выберите схему, которую вы хотите посмотреть.

{% endlist %}

## Посмотреть схему на странице со списком схем {#from-schema-list}

{% list tabs group=instructions %}

- Консоль управления {#console}
  
  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором находится схема.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_schema-registry }}**.
  1. Выберите пространство имен, в котором находится схема.
  1. Перейдите на вкладку **{{ ui-key.yacloud.schema-registry.label_schemas }}**.
  1. Выберите схему, которую вы хотите посмотреть.

{% endlist %}