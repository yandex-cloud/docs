---
title: Как создать домен в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы сможете создать домен в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/create-domain.md
    type: text/markdown
    title: Markdown version
---

# Создание домена


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите создать домен.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_domains }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.data-catalog.label_create-domain-action }}**.
  1. В поле **{{ ui-key.yacloud.common.name }}** задайте уникальное имя домена.
  1. (Опционально) Добавьте описание домена.
  1. {% include [markup-rules](../../../_includes/metadata-hub/data-catalog-ai-markup-rules.md) %}
  1. (Опционально) Добавьте [тег](../../concepts/data-catalog.md#classifications-and-tags) для разметки домена.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

    {% include [ai-domains](../../../_includes/metadata-hub/data-catalog-ai-markup-domains.md) %}

{% endlist %}
