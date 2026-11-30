---
title: Посмотреть метрики бакета в {{ objstorage-full-name }}
description: Следуя данной инструкции, вы сможете посмотреть метрики бакета в {{ objstorage-name }}.
alternate:
  - href: ru/storage/operations/buckets/get-stats.md
    type: text/markdown
    title: Markdown version
---

# Посмотреть метрики бакета

{{ objstorage-name }} автоматически отправляет метрики работы бакетов на платформу [{{ monium-full-name }}](../../../monium/metrics/overview.md).

Вы можете посмотреть общую статистику работы на [странице бакета](#storage-ui) или подробно в [интерфейсе {{ monium-name }}](#monitoring).

Полный список метрик представлен в [справочнике](../../metrics.md).

## Посмотреть общую статистику на странице бакета {#storage-ui}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storage) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_storage }}**.
  1. Выберите бакет, статистику которого вы хотите посмотреть.
  1. Перейдите на вкладку **{{ ui-key.yacloud.common.monitoring }}**.
  1. Выберите временной промежуток, за который хотите посмотреть статистику: 1 час, 3 часа, 1 день, 1 неделя, 1 месяц. 

      {% include [storage-monitoring-dashboards](../../_includes_service/storage-monitoring-dashboards.md) %}

{% endlist %}

## Посмотреть подробную статистику в {{ monium-full-name }} {#monitoring}

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. [Перейдите]({{ link-monium }}) в **{{ ui-key.yacloud.iam.folder.dashboard.label_monium }}**.
  1. На панели сверху выберите [проект](../../../monium/concepts/glossary.md#project) каталога, в котором находится бакет: `folder__<идентификатор_каталога>`.
  1. На панели слева выберите ![compass](../../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → ![rectangle-pulse](../../../_assets/console-icons/rectangle-pulse.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.explorer.title }}**.
  1. Вверху на шкале времени задайте промежуток поиска данных.
  1. В строке запроса укажите метки:

      * `project = folder__<идентификатор_каталога>`.

          {% include [query-select-different-project](../../../_includes/monium/query-select-different-project.md) %}

      * `cluster = default`.
      * `service = __storage__`.
      * `name` — имя метрики из [справочника](../../metrics.md).
      * `resource_type = bucket`.
      * `resource_id = <имя_бакета>`.

  1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.button.apply-and-parse }}**.

{% endlist %}
