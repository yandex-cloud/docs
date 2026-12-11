---
alternate:
  - href: ru/metadata-hub/operations/data-catalog/delete-classification.md
    type: text/markdown
    title: Markdown version
---
# Удаление классификации


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


При удалении классификации удалятся все ее теги.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором вы хотите удалить классификацию.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_tags-and-classification }}**.
  1. В списке классификаций нажмите на значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке с нужной классификацией и выберите **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне нажмите кнопку **{{ ui-key.yacloud.common.delete }}**.

{% endlist %}
