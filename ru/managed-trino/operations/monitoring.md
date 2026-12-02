---
title: Мониторинг состояния кластера {{ mtr-name }}
description: Из статьи вы узнаете, как осуществлять мониторинг состояния кластера {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг состояния кластера {{ mtr-name }}

{% include [monitoring-introduction](../../_includes/mdb/monitoring-introduction.md) %}

Графики обновляются раз в 15 секунд.

{% include [note-monitoring-auto-units](../../_includes/mdb/note-monitoring-auto-units.md) %}

{% include [alerts](../../_includes/mdb/alerts.md) %}

## Мониторинг состояния кластера {#monitoring-cluster}

Для просмотра детальной информации о состоянии кластера {{ mtr-name }}:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}**.

  1. {% include [open-in-yandex-monitoring](../../_includes/mdb/open-in-yandex-monitoring.md) %}

  На странице отображаются графики:

  * В блоке **Cluster**:

    * **Total cluster nodes** — количество хостов кластера.
    * **Total Available Processors** — количество доступных CPU.
    * **Cluster distributed memory (cluster memory pool)** — объем распределенной памяти кластера.
        
      * **Total Distributed Bytes** — общий объем памяти (в гигабайтах).
      * **Free Distributed Bytes** — объем свободной памяти (в гигабайтах).

  * В блоке **Queries**:

    * **Queries (executing)** — запросы (выполняющиеся).

      * **Running** — выполняется хотя бы одна часть плана запроса.
      * **Queued** — запрос принят и ожидает выполнения.
      * **Progressing** — запрос выполняется, и его ничто не блокирует.
      * **Finishing** — выполнение запроса завершается.

    * **Queries (by status)** — запросы (по статусу).

      * **Submitted** — принятые запросы.
      * **Started** — выполняемые запросы.
      * **Failed** — запросы, выполнение которых завершилось ошибкой.
      * **Completed** — завершенные запросы, в том числе те, выполнение которых завершилось ошибкой.
      * **Canceled** — запросы, выполнение которых отменил пользователь.
      * **Abandoned** — запросы, результаты выполнения которых остались невостребованными.

    * **Errors** — ошибки и их типы. Указано число ошибок в секунду.

      * **UserError** — ошибки на стороне пользователя.
      * **Internal** — ошибки на стороне сервера.
      * **InsufficientResources** — ошибки, вызванные недостатком ресурсов.
      * **External** — внешние ошибки.

  * В блоке **Execution**:

      * **Timings, p95 (One minute)** — 95-й процентиль времени выполнения запросов с окном в одну минуту.

{% endlist %}

## Настройка алертов в {{ monium-full-name }} {#monitoring-integration}

Чтобы получать уведомления об изменении [показателей состояния кластера](#monitoring-cluster), создайте алерт по запросу с сервисного дашборда:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. [Перейдите]({{ link-monium }}) в **{{ ui-key.yacloud.iam.folder.dashboard.label_monium }}**.
  1. На панели сверху выберите [проект](../../monium/concepts/glossary.md#project), в который поступают метрики кластера.

      Метрики кластера передаются в проект {{ monium-name }} `folder__<идентификатор_каталога>`, автоматически созданный для [каталога](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором расположен этот кластер.
  1. На панели слева выберите ![layout-cells-large](../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}** и перейдите на вкладку **{{ ui-key.yacloud_monitoring.dashboard.tab.service-dashboards }}**.
  1. Откройте дашборд **{{ mtr-name }} — Cluster Overview**. Если на дашборде доступны параметры, выберите нужный кластер.
  1. На нужном графике нажмите ![rectangle-pulse](../../_assets/console-icons/rectangle-pulse.svg) **Перейти в Метрики**.
  1. На панели нужного запроса справа вверху нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите **Создать алерт по запросу** или **{{ ui-key.yacloud_monitoring.querystring.action.create-alert-from-all-queries }}**.
  1. Укажите название алерта. В блоке **Условия срабатывания** выберите запрос для проверки, функцию агрегации и функцию сравнения. Задайте пороги **Warning** и **Alarm**, окно и задержку вычисления.
  1. Добавьте [канал уведомлений](../../monium/operations/alert/create-channel.md) и выберите статусы для отправки уведомлений.
  1. Нажмите **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}** и проверьте график, значения запросов и статус алерта.
  1. Нажмите кнопку **{{ ui-key.yacloud_monitoring.actions.common.create }}**.

{% endlist %}

Подробнее о создании алерта по запросу в [инструкции {{ monium-name }}](../../monium/metrics/metric-explorer.md#create-alert), о параметрах алерта — в разделе [Создание алерта](../../monium/operations/alert/create-alert.md).

{% include [other-indicators](../../_includes/mdb/other-indicators.md) %}

Полный список поддерживаемых метрик приведен в [справочнике метрик](../metrics.md).

## Состояние и статус кластера {#cluster-health-and-status}

_{{ ui-key.yacloud.mdb.cluster.overview.label_health }}_ кластера указывает на его исправность, а _{{ ui-key.yacloud.mdb.cluster.overview.label_status }}_ показывает, запущен кластер, остановлен или находится в промежуточном состоянии.

Для просмотра состояния и статуса кластера:

1. В [консоли управления]({{ link-console-main }}) выберите каталог.
1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
1. В строке нужного кластера наведите курсор на индикатор в столбце **{{ ui-key.yacloud.mdb.clusters.column_availability }}**.

### Состояния кластера {#cluster-health}

Состояние | Описание | Предлагаемые действия
:--- | :--- | :---
**ALIVE** | Кластер работает в штатном режиме. | Действий не требуется.
**DEGRADED** | Кластер работает не на полную мощность. | [Составьте обращение в службу поддержки]({{ link-console-support }}), указав:<ul><li>Идентификатор кластера.</li><li>Идентификаторы последних операций, которые на нем выполнялись.</li><li>Время по [графикам доступности](#monitoring-cluster), когда кластер перешел в состояние `DEGRADED`.</li></ul>
**DEAD** | Кластер неработоспособен. | [Составьте обращение в службу поддержки]({{ link-console-support }}), указав:<ul><li>Идентификатор кластера.</li><li>Идентификаторы последних операций, которые на нем выполнялись.</li><li>Время по [графикам доступности](#monitoring-cluster), когда кластер перешел в состояние `DEAD`.</li></ul>
**UNKNOWN** | Состояние кластера неизвестно. | [Составьте обращение в службу поддержки]({{ link-console-support }}), указав:<ul><li>Идентификатор кластера.</li><li>Идентификаторы последних операций, которые на нем выполнялись.</li><li>Время по [графикам доступности](#monitoring-cluster), когда кластер перешел в состояние `UNKNOWN`.</li></ul>

### Статусы кластера {#cluster-status}

{% include [monitoring-cluster-status](../../_includes/mdb/monitoring-cluster-status.md) %}
