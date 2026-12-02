---
title: Мониторинг состояния кластера {{ msp-full-name }}
description: Отслеживайте состояние кластера {{ msp-name }} по графикам в консоли управления и {{ monium-name }}. Настройте алерты и уведомления об изменении метрик кластера.
alternate:
  - href: ru/managed-spark/operations/monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг состояния кластера {{ SPRK }}

{% include [monitoring-introduction](../../_includes/mdb/monitoring-introduction.md) %}

Графики обновляются раз в 15 секунд.

{% include [note-monitoring-auto-units](../../_includes/mdb/note-monitoring-auto-units.md) %}

{% include [alerts](../../_includes/mdb/alerts.md) %}

## Мониторинг состояния кластера {#monitoring-cluster}

Для просмотра детальной информации о состоянии кластера {{ SPRK }}:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-spark) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-spark }}**.
  1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}**.
  1. {% include [open-in-yandex-monitoring](../../_includes/mdb/open-in-yandex-monitoring.md) %}

  На странице отображаются графики:

  * В блоке **Cluster Resource Usage**:

    * **Total Allocated Nodes** — количество используемых хостов кластера.
    * **Total Running Containers & Total Running Jobs** — количество запущенных заданий и контейнеров.

      * **Spark Containers** — количество запущенных контейнеров.
      * **Spark Jobs** — количество запущенных заданий.

    * **Pending Containers** — количество контейнеров, ожидающих запуска.
    * **CPU Resources** — доступность процессорных ядер.
  
      * **Allocated CPU** — количество используемых CPU.
      * **Allocatable CPU** — количество доступных для контейнеров CPU.
      * **Capacity CPU** — общее количество CPU в кластере. Часть CPU может быть зарезервирована под системные нужды.

    * **Available CPU** — количество доступных CPU в кластере.
    * **CPU Usage/Limits** — расход CPU контейнерами.

      * **Additional containers CPU limited** — предел использования CPU для служебных контейнеров.
      * **Additional containers CPU usage** — количество CPU, используемое служебными контейнерами.
      * **Spark containers CPU usage** — количество CPU, используемое контейнерами Spark-приложений.
      * **Spark containers CPU limited** — предел использования CPU для контейнеров Spark-приложений.

    * **Memory Resources** — доступность памяти.

      * **Capacity Memory** — общий объем памяти хостов. Часть памяти может быть зарезервирована под системные нужды.
      * **Allocatable Memory** — объем доступной для контейнеров памяти хостов.
      * **Allocated Memory** — используемый объем памяти хостов.

    * **Available Memory** — объем доступной памяти в кластере.
    * **Memory Usage/Limits** — расход памяти контейнерами.

      * **Additional containers Memory limited** — предел памяти для служебных контейнеров.
      * **Additional containers Memory usage** — память, используемая служебными контейнерами.
      * **Spark containers Memory limited** — предел памяти для контейнеров Spark-приложений.
      * **Spark containers Memory usage** — память, используемая контейнерами Spark-приложений.

  * В блоке **Driver Pool**:

    * **Driver Pool: Allocated Nodes** — количество хостов драйверов {{ SPRK }}.
    * **Driver Pool: Running Containers** — количество работающих контейнеров в пуле драйверов.
    * **Spark Drivers: Running Containers By Nodes** — количество работающих контейнеров по хостам драйверов {{ SPRK }}.
    * **Spark Drivers: CPU Limits By Nodes** — лимит CPU по хостам драйверов {{ SPRK }}.
    * **Spark Drivers: Used CPU By Nodes** — используемые CPU по хостам драйверов {{ SPRK }}.
    * **Driver Pool: Available CPU By Nodes** — доступные CPU по хостам драйверов {{ SPRK }}.
    * **Spark Drivers: Memory Limits By Nodes** — лимит памяти по хостам драйверов {{ SPRK }}.
    * **Spark Drivers: Used Memory By Nodes** — используемая память по хостам драйверов {{ SPRK }}.
    * **Driver Pool: Available Memory By Nodes** — доступная память по хостам драйверов {{ SPRK }}.

  * В блоке **Executor Pool**:

    * **Executor Pool: Allocated Nodes** — количество хостов исполнителей {{ SPRK }}.
    * **Executor Pool: Running Containers** — количество работающих контейнеров в пуле исполнителей {{ SPRK }}.
    * **Spark Executors: Running Containers By Node** — количество работающих контейнеров по хостам исполнителей {{ SPRK }}.
    * **Spark Executors: CPU Limits By Nodes** — лимит CPU по хостам исполнителей {{ SPRK }}.
    * **Spark Executors: Used CPU By Nodes** — используемые CPU по хостам исполнителей {{ SPRK }}.
    * **Executor Pool: Available CPU By Nodes** — доступные CPU по хостам исполнителей {{ SPRK }}.
    * **Spark Executors: Memory Limits By Nodes** — лимит памяти по хостам исполнителей {{ SPRK }}.
    * **Spark Executors: Used Memory By Nodes** — используемая память по хостам исполнителей {{ SPRK }}.
    * **Executor Pool: Available Memory By Nodes** — доступная память по хостам исполнителей {{ SPRK }}.

  * В блоке **Spark Jobs**:

    * **Running Executors By Jobs** — количество хостов исполнителей {{ SPRK }} по выполняемым заданиям.
    * **Spark Application: Running Stages** — количество выполняемых этапов по заданиям.
    * **Spark Application: Active Tasks** — количество выполняемых задач по заданиям.
    * **Spark CPU Limits By Jobs** — лимит CPU по заданиям.
    * **Spark Used CPU By Jobs** — используемые CPU по заданиям.
    * **Spark Application: Completed Stages** — количество завершенных этапов по заданиям.
    * **Spark Memory Limits By Jobs** — лимит памяти по заданиям.
    * **Spark Used Memory By Jobs** — используемая память по заданиям.
    * **Spark Application: Completed Tasks** — количество завершенных задач по заданиям.
    * **Spark Application: Failed Stages** — количество этапов выполнения заданий, завершившихся с ошибками, по заданиям.
    * **Spark Application: Waiting Stages** — количество этапов выполнения заданий, находящихся в ожидании, по заданиям.
    * **Spark Application: Failed Tasks** — количество задач, завершенных с ошибками, по заданиям.

- Интерфейс {{ monium-name }} {#monium}

  1. Откройте [{{ monium-name }}]({{ link-monium }}).
  1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится кластер.
  1. В меню слева выберите ![dashboards](../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}**.
  1. Перейдите на вкладку **{{ ui-key.yacloud_monitoring.dashboard.tab.service-dashboards }}** и выберите **{{ msp-name }} — Cluster Overview**.
  1. В параметрах дашборда выберите нужный кластер и задайте период просмотра данных.

  Дашборд отображает использование ресурсов кластера, состояние пулов драйверов и исполнителей, а также показатели выполнения заданий {{ SPRK }}.

{% endlist %}

## Настройка алертов в {{ monium-name }} {#monitoring-integration}

Чтобы получать уведомления об изменении показателей состояния [кластера](#monitoring-cluster), [создайте канал уведомлений](../../monium/operations/alert/create-channel.md) и настройте алерт:

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. Откройте [{{ monium-name }}]({{ link-monium }}).
  1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится кластер.
  1. В меню слева выберите ![alerts](../../_assets/console-icons/shield-exclamation.svg) **Алерты и SLO** → ![megaphone](../../_assets/console-icons/megaphone.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.alerts.title }}**.
  1. Вверху справа нажмите **{{ ui-key.yacloud_monitoring.homepage.button_alerts-action }}** → **{{ ui-key.yacloud_monitoring.monitoring-alerts.button.create-custom-title }}**.
  1. Укажите **{{ ui-key.yacloud_monitoring.alert.title_name }}** и при необходимости заполните описание алерта.
  1. В блоке **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.alert-config }}** добавьте запрос для нужного показателя. В строке запроса укажите:

      * `project = folder__<идентификатор_каталога>`.
      * `cluster = default`.
      * `service = __managed-spark__`.
      * `cluster_id = <идентификатор_кластера>` — идентификатор кластера {{ SPRK }}.
      * `name` — имя метрики из [справочника](../metrics.md).

      Для контроля отдельного хоста добавьте метку `node_name`, а для пула драйверов или исполнителей — `node_role`. Описание меток приведено в [справочнике метрик](../metrics.md).

  1. В блоке **{{ ui-key.yacloud_monitoring.monitoring-alerts.title.alert-conditions }}** выберите запрос для проверки, функцию агрегации и функцию сравнения. Задайте пороги **{{ ui-key.yacloud_monitoring.alert-template.threshold-status.warn }}** и **{{ ui-key.yacloud_monitoring.alert-template.threshold-status.alarm }}**, окно и задержку вычисления. Подробнее о параметрах в разделе [Условие срабатывания алерта](../../monium/concepts/alerting/alert.md#condition).
  1. Настройте [политики обработки отсутствия данных](../../monium/concepts/alerting/alert.md#no-data-policy). Учитывайте, что при автомасштабировании отдельные хосты могут исчезать.
  1. В настройках уведомлений добавьте созданный канал и выберите статусы алерта, о которых нужно сообщать.
  1. Вверху справа нажмите **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}**. Убедитесь, что запрос получает данные нужного кластера, а условие срабатывания соответствует выбранным порогам.
  1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.create }}**.

{% endlist %}

{% include [other-indicators](../../_includes/mdb/other-indicators.md) %}

Полный список поддерживаемых метрик приведен в [справочнике метрик {{ msp-name }}](../metrics.md).

## Состояние и статус кластера {#cluster-health-and-status}

{% include [health-and-status](../../_includes/mdb/monitoring-cluster-health-and-status.md) %}

Для просмотра состояния и статуса кластера:

1. В [консоли управления]({{ link-console-main }}) выберите каталог.
1. [Перейдите]({{ link-console-main }}/link/managed-spark) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-spark }}**.
1. Наведите указатель на индикатор в столбце **{{ ui-key.yacloud.mdb.clusters.column_availability }}** в строке нужного кластера.

### Состояния кластера {#cluster-health}

{% include [monitoring-cluster-health](../../_includes/mdb/monitoring-cluster-health.md) %}

### Статусы кластера {#cluster-status}

{% include [monitoring-cluster-status](../../_includes/mdb/monitoring-cluster-status.md) %}

[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
