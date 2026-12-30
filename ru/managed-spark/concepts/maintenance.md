---
title: Техническое обслуживание в {{ msp-full-name }}
description: Под техническим обслуживанием в {{ msp-name }} понимается автоматическая установка обновлений и исправлений для хостов (в т. ч. для выключенных кластеров), изменение класса хостов и другие сервисные работы.
alternate:
  - href: ru/managed-spark/concepts/maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание в {{ msp-full-name }}

Под техническим обслуживанием понимается:

* автоматическая установка обновлений и исправлений {{ SPRK }} для хостов (в т. ч. для выключенных кластеров);
* другие сервисные работы.


<iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvc7wxsl4ol5n6wjuw?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Окно обслуживания {#maintenance-window}

Предпочтительное время технического обслуживания можно задать при [создании кластера](../operations/cluster-create.md) или [изменении его настроек](../operations/cluster-update.md#change-additional-settings):

{% include [maintenance-windows](../../_includes/mdb/maintenance-windows.md) %}

Настройка расписания в консоли управления описана в [инструкции](../operations/cluster-maintenance.md#set-maintenance-window).

При настройке часового окна с помощью параметра `hour` укажите порядковый номер интервала от `1` до `24`.

> Например, чтобы начать обслуживание в интервале с `00:00` до `01:00`, укажите `1`, а с `04:00` до `05:00` — `5`.

{% note info %}

Чтобы просматривать информацию о заданиях на техническое обслуживание, необходима [роль](../security.md#managed-spark-maintenanceTask-viewer) `managed-spark.maintenanceTask.viewer` или выше.

Чтобы управлять заданиями на техническое обслуживание, необходима [роль](../security.md#managed-spark-maintenanceTask-editor) `managed-spark.maintenanceTask.editor` или выше.

{% endnote %}

## Мораторий на обслуживание {#freeze-maintenances}

{% include [freeze-info](../../_includes/mdb/freeze-info.md) %}

О том, как настроить мораторий на обслуживание, в [инструкции](../operations/cluster-maintenance.md#manage-maintenance-freeze).
