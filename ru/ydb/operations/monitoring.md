---
title: Мониторинг состояния базы данных {{ ydb-full-name }}
description: Вы можете отслеживать состояние базы данных {{ ydb-name }} с помощью инструментов мониторинга в консоли управления. Эти инструменты предоставляют диагностическую информацию в виде графиков. Также вы можете настроить алерты в {{ monium-name }} для автоматического мониторинга состояния БД.
alternate:
  - href: ru/ydb/operations/monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг состояния базы данных

Данные о состоянии базы данных доступны в консоли управления. Их можно посмотреть на вкладке **{{ ui-key.yacloud.common.monitoring }}** страницы управления БД или на платформе {{ monium-full-name }}.

Диагностическая информация о состоянии БД представлена в виде графиков. Период обновления графиков — 1 минута.

{% include [note-monitoring-auto-units](../../_includes/mdb/note-monitoring-auto-units.md) %}


Вы можете [настроить алерты](#monitoring-integration) в {{ monium-name }} для получения уведомлений о сбоях в работе БД. В {{ monium-name }} используются два порога срабатывания алерта: `{{ ui-key.yacloud_monitoring.alert.status_warn }}` и `{{ ui-key.yacloud_monitoring.alert.status_alarm }}`. При превышении заданного порога вы получите оповещения через настроенные [каналы уведомлений](../../monium/concepts/alerting/notification-channel.md).


## Просмотр графиков мониторинга {#monitoring-database}

Для просмотра детальной информации о состоянии базы данных {{ ydb-name }}:

1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится БД.
1. [Перейдите]({{ link-console-main }}/link/ydb) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_ydb }}**.
1. Нажмите на имя нужной базы данных и выберите вкладку **{{ ui-key.yacloud.common.monitoring }}**.
1. {% include [open-in-yandex-monitoring](../../_includes/mdb/open-in-yandex-monitoring.md) %}

На открывшейся странице вы увидите графики состояния БД.

## Интеграция с {{ monium-name }} {#monitoring-integration}

Чтобы настроить алерты показателей состояния базы данных:

1. [Откройте графики состояния БД](#monitoring-database) в {{ monium-name }}.
1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится БД.
1. На нужном графике нажмите ![rectangle-pulse](../../_assets/console-icons/rectangle-pulse.svg) **Перейти в Метрики**.
1. На панели нужного запроса справа вверху нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите **Создать алерт по запросу** или **{{ ui-key.yacloud_monitoring.querystring.action.create-alert-from-all-queries }}**.
1. Укажите название алерта.
1. В блоке **Условия срабатывания** выберите запрос для проверки, функции агрегации и сравнения. Задайте пороги **Warning** и **Alarm**, окно и задержку вычисления. Подробнее о параметрах в разделе [{#T}](../../monium/operations/alert/create-alert.md).
1. Чтобы получать уведомления, добавьте [канал уведомлений](../../monium/operations/alert/create-channel.md).
1. Нажмите **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}**, чтобы проверить условие на текущих данных.
1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.create }}**.

Подробнее о метриках состояния {{ ydb-name }} смотрите в [справочнике метрик](../metrics.md).

[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
