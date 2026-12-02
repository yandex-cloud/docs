---
title: Мониторинг состояния кластера {{ KF }} и хостов
description: Из статьи вы узнаете, как осуществлять мониторинг состояния кластера {{ KF }} и хостов.
alternate:
  - href: ru/managed-kafka/operations/monitoring.md
    type: text/markdown
    title: Markdown version
---

# Мониторинг состояния кластера {{ KF }} и хостов

{% include [monitoring-introduction](../../_includes/mdb/monitoring-introduction.md) %}

{% include [monitoring-freq](../../_includes/mdb/monitoring-freq.md) %}

{% include [note-monitoring-auto-units](../../_includes/mdb/note-monitoring-auto-units.md) %}

{% include [alerts](../../_includes/mdb/alerts.md) %}

## Мониторинг состояния кластера {#monitoring-cluster}

Для просмотра детальной информации о состоянии кластера {{ mkf-name }}:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-kafka) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kafka }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}**.
  
  1. {% include [open-in-yandex-monitoring](../../_includes/mdb/open-in-yandex-monitoring.md) %}

  На странице отображаются следующие графики:

  * **Alive brokers** — количество работоспособных брокеров, для каждого хоста с ролью `KAFKA`.
  * **Problematic partitions** — показывает значения параметров:
      * `Offline Replicas` — количество разделов, не имеющих брокера-лидера. Такие разделы не позволяют ни запись, ни чтение сообщений.
      * `UnderMinISR` — количество разделов, у которых число синхронизированных реплик (in-sync replicas, ISR) меньше минимально допустимого значения, указанного в [настройках](../concepts/settings-list.md).
      * `UnderReplicated` — количество разделов, у которых число синхронизированных реплик меньше фактора репликации.
  * **Errors** — количество неуспешных запросов по видам ошибок.
  * **Free space** — свободное дисковое пространство, для каждого хоста с ролью `KAFKA` (в байтах).
  * **Messages in** — интенсивность записи сообщений, для каждого хоста с ролью `KAFKA` (сообщений/с).
  * **Bytes In/Out** — скорость записи и скорость чтения сообщений, для каждого хоста с ролью `KAFKA` (байт/с).
  * **Top 5 topics by size** — объем данных для каждого из пяти наиболее объемных топиков (в байтах).
  * **Replicated bytes** — скорость потока данных репликации, для каждого хоста с ролью `KAFKA` (байт/с).
  * **Partitions** — общее количество реплик разделов.
  * **Replication lag [messages]** — наибольшее отставание репликации, для каждого хоста с ролью `KAFKA` (в сообщениях).
  * **Request time (0.95 quantile)** — время обработки запросов в квантиле 0.95 по видам запросов.
  * **Requests** — интенсивность запросов по видам (запросов/с).

{% endlist %}

## Мониторинг состояния хостов {#monitoring-hosts}

Для просмотра детальной информации о состоянии отдельных хостов {{ mkf-name }}:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-kafka) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kafka }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.cluster.switch_monitoring }}**.
  1. Перейдите на вкладку **Хосты** и выберите хост.

      Для каждого хоста указан его тип: `KAFKA`, `KRAFT` или `ZOOKEEPER`.

      {% include [open-in-yandex-monitoring](../../_includes/mdb/open-in-yandex-monitoring.md) %}

  На этой странице выводятся графики, показывающие нагрузку на отдельный хост кластера:

  * **CPU usage** — загрузка процессорных ядер. При повышении нагрузки значение `idle` уменьшается.
  * **Memory usage** — использование оперативной памяти (в байтах). При высоких нагрузках значение параметра `Free` уменьшается, а значения остальных — растут.
  * **Disk IOPS** — интенсивность дисковых операций (операций/с).
  * **Network packets** — интенсивность обмена данными по сети (пакетов/с).
  * **Free space** — свободное дисковое пространство (в байтах).
  * **Network bytes** — скорость обмена данными по сети (байт/с).

  В блоке **Disk Metrics Details**:

  * **Disk write latency (percentiles)** — время записи на диск, по процентилям.
  * **Disk write bytes** — средняя и максимальная скорость записи на диск.
  * **Disk write operations** — среднее и максимальное количество операций записи в секунду.
  * **Disk read latency (percentiles)** — время чтения с диска, по процентилям.
  * **Disk read bytes** — средняя и максимальная скорость чтения с диска.
  * **Disk read operations** — среднее и максимальное количество операций чтения в секунду.
  * **Disk write throttler latency (percentiles)** — задержка записи, внесенная при превышении квоты диска, по процентилям.
  * **Disk read throttler latency (percentiles)** — задержка чтения, внесенная при превышении квоты диска, по процентилям.
  * **Disk used quota** — использование квоты для дисковых операций.

{% endlist %}


## Настройка алертов в {{ monium-name }} {#monitoring-integration}

Чтобы настроить алерты показателей состояния [кластера](#monitoring-cluster) и [хостов](#monitoring-hosts):

{% list tabs group=instructions %}

- Интерфейс {{ monium-name }} {#console}

  1. Откройте [{{ monium-name }}]({{ link-monium }}).
  1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится кластер.
  1. На панели слева выберите ![layout-cells-large](../../_assets/console-icons/layout-cells-large.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.dashboards.title }}** и перейдите на вкладку **{{ ui-key.yacloud_monitoring.dashboard.tab.service-dashboards }}**.
  1. Откройте **{{ mkf-name }} — Cluster Overview** или **{{ mkf-name }} — Host Overview**. Если на дашборде доступны параметры, выберите нужный кластер или хост.
  1. На нужном графике нажмите ![rectangle-pulse](../../_assets/console-icons/rectangle-pulse.svg) **Перейти в Метрики**.
  1. На панели нужного запроса справа вверху нажмите ![ellipsis](../../_assets/console-icons/ellipsis.svg) и выберите **Создать алерт по запросу** или **{{ ui-key.yacloud_monitoring.querystring.action.create-alert-from-all-queries }}**.
  1. Укажите название алерта.
  1. В блоке **Условия срабатывания** выберите запрос для проверки, функции агрегации и сравнения. Задайте пороги **Warning** и **Alarm**, окно и задержку вычисления. Подробнее о параметрах в разделе [{#T}](../../monium/operations/alert/create-alert.md).
  1. Чтобы получать уведомления, добавьте [канал уведомлений](../../monium/operations/alert/create-channel.md).
  1. Нажмите **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}**, чтобы проверить вычисление алерта.
  1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.create }}**.

{% endlist %}

{% include [other-indicators](../../_includes/mdb/other-indicators.md) %}

Рекомендуемые пороговые значения для некоторых метрик:

| Метрика                            | Обозначение                                             | `{{ ui-key.yacloud_monitoring.alert.label_alarm }}`                    | `{{ ui-key.yacloud_monitoring.alert.label_warning }}`                  |
|------------------------------------|---------------------------------------------------------|----------------------------|----------------------------|
| Количество работоспособных хостов  | `kafka_is_alive`                                        | `<количество хостов> - 2`  | `<количество хостов> - 1`  |
| Состояние репликации разделов      | `kafka_server_ReplicaManager_UnderReplicatedPartitions` | —                          | `Больше 0`                 |
| Число отстающих реплик             | `kafka_server_ReplicaManager_UnderMinIsrPartitionCount` | `Больше 0`                 | —                          |
| Объем использованного хранилища    | `disk.used_bytes`                                       | 90% от размера хранилища | 80% от размера хранилища |

Для метрики `disk.used_bytes` пороговые значения `{{ ui-key.yacloud_monitoring.alert.label_alarm }}` и `{{ ui-key.yacloud_monitoring.alert.label_warning }}` задаются только в байтах. Например, рекомендуемые значения для диска размером в 100 ГБ:

* `{{ ui-key.yacloud_monitoring.alert.label_alarm }}` — `96636764160` байт (90%).
* `{{ ui-key.yacloud_monitoring.alert.label_warning }}` — `85899345920` байт (80%).

Текущий размер хранилища можно посмотреть в [детальной информации о кластере](cluster-list.md#get-cluster). Полный список поддерживаемых метрик приведен в [справочнике метрик](../metrics.md).


## Состояние и статус кластера {#cluster-health-and-status}

{% include [health-and-status](../../_includes/mdb/monitoring-cluster-health-and-status.md) %}

Для просмотра состояния и статуса кластера:

1. В [консоли управления]({{ link-console-main }}) выберите каталог.
1. [Перейдите]({{ link-console-main }}/link/managed-kafka) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kafka }}**.
1. Наведите курсор на индикатор в столбце **{{ ui-key.yacloud.common.availability }}** в строке нужного кластера.

### Состояния кластера {#cluster-health}

{% include [monitoring-cluster-health](../../_includes/mdb/monitoring-cluster-health.md) %}

### Статусы кластера {#cluster-status}

{% include [monitoring-cluster-status](../../_includes/mdb/monitoring-cluster-status.md) %}


[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
