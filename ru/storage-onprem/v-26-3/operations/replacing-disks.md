---
title: Замена дисков в {{ objstorage-onprem-name }}
description: Подготовка к замене неисправного диска в {{ objstorage-onprem-name }}.
alternate:
  - href: ru/storage-onprem/v-26-3/operations/replacing-disks.md
    type: text/markdown
    title: Markdown version
---

# Замена дисков

В разделе [Статус](../quickstart.md#check-status) консоли управления проверьте [диаграмму состояния дисков](../monitoring/index.md#disks-status). Если на диаграмме есть красный сектор, определите, с какими дисками возникли проблемы.

![Статусы дисков](../_assets/operations/disks-chart.png =300x)

{% note warning %}

Статус диска на диаграмме и результаты запроса в Grafana не показывают, завершилось ли восстановление избыточности данных. Преждевременная замена диска может привести к потере данных.

{% endnote %}

1. [Откройте Grafana](../monitoring/index.md) и перейдите на вкладку **Explore**.
1. Выберите источник системных метрик **MimirSystem**. Если для сбора метрик в кластере используется Prometheus, выберите **Prometheus**.
1. Выполните запрос в режиме **Instant**:

    ```promql
    max by (instance, device, sn) (
      hw_watcher_disk_missing{mountpoint=~"/srv/angel/([0-9]+/)?disks/[0-9]+"} == 1
    )
    or max by (instance, device, sn) (
      hw_watcher_disk_smart_status{mountpoint=~"/srv/angel/([0-9]+/)?disks/[0-9]+"} == 0
    )
    or (
      (max by (instance, device, sn) (
        hw_watcher_disk_missing{mountpoint=~"/srv/angel/([0-9]+/)?disks/[0-9]+"}
      ))
      and on (instance, device) max by (instance, device) (
        hw_watcher_disk_fs_status{mountpoint=~"/srv/angel/([0-9]+/)?disks/[0-9]+"} == 0
      )
    )
    ```

    Запрос возвращает диски, которые система не обнаружила, а также диски с ошибками S.M.A.R.T. или файловой системы. Учитывайте все строки результата, в том числе со значением `0`.

1. Для каждого диска сохраните адрес источника метрик (`instance`), имя устройства (`device`) и серийный номер (`sn`). По адресу источника метрик определите сервер, а по имени устройства и серийному номеру найдите нужный диск в сервере.

    Если не удалось определить, какой диск нужно заменить, [обратитесь в техническую поддержку](../quickstart.md#support). Передайте результаты запроса и архив с отладочной информацией.

1. Сверьте серийный номер диска на сервере со значением `sn` в результатах запроса.
1. Замените диск физически.
