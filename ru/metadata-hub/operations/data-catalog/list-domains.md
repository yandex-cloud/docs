---
title: Получение списка доменов и поддоменов в {{ data-catalog-full-name }}
description: Следуя данной инструкции, вы получите список доменов и поддоменов в {{ data-catalog-name }}.
alternate:
  - href: ru/metadata-hub/operations/data-catalog/list-domains.md
    type: text/markdown
    title: Markdown version
---

# Получение списка доменов и поддоменов


{% note info %}

{% include [preview-pp](../../../_includes/preview-pp.md) %}

{% endnote %}


{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог ресурсов](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором создан каталог метаданных.
  1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
  1. На вкладке **{{ ui-key.yacloud.metadata-hub.MetadataHub.Overview.label_manage-metadata }}** выберите **{{ ui-key.yacloud.iam.folder.dashboard.label_data-catalog }}**.
  1. В открывшемся списке выберите каталог метаданных, в котором созданы домены.
  1. Перейдите на вкладку **{{ ui-key.yacloud.data-catalog.label_domains }}**.

{% endlist %}

## Настройка списка доменов {#setting-list-domains}

С помощью консоли управления можно найти домены по их идентификатору или имени, отсортировать домены по имени, а также настроить отображение колонок в списке.

Чтобы найти домены, введите идентификатор или имя домена в поисковой строке над списком доменов.

Чтобы отсортировать домены по имени, нажмите на заголовок колонки **{{ ui-key.yacloud.common.name }}**. Домены будут отсортированы в алфавитном порядке. Второе нажатие на тот же заголовок сменит направление сортировки. Третье нажатие отменит сортировку.

Чтобы настроить отображение колонок:

1. В строке заголовков колонок нажмите кнопку ![image](../../../_assets/console-icons/gear.svg). Откроется список всех колонок.
1. Выполните в списке колонок нужные действия:

    * Чтобы скрыть ненужные колонки, снимите для них отметки.
    * Чтобы отобразить скрытые колонки, отметьте их.
    * Чтобы изменить порядок колонок, слева от названия колонки нажмите ![image](../../../_assets/console-icons/grip.svg) и перетяните колонку вверх или вниз на нужную позицию в списке.

1. Нажмите кнопку **{{ ui-key.yacloud.common.apply }}**.
