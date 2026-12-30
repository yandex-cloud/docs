---
title: Техническое обслуживание в {{ maf-full-name }}
description: Под техническим обслуживанием в {{ maf-name }} понимается автоматическая установка обновлений и исправлений для компонентов кластера (в т. ч. для выключенных кластеров), изменение конфигурации компонентов и другие сервисные работы.
alternate:
  - href: ru/managed-airflow/concepts/maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание в {{ maf-full-name }}

Под техническим обслуживанием понимается:

* автоматическая установка обновлений и исправлений {{ AF }} для [компонентов](index.md#components) кластера (в т. ч. для выключенных кластеров);
* другие сервисные работы.



<iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvc7wxsl4ol5n6wjuw?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


## Окно обслуживания {#maintenance-window}

Предпочтительное время технического обслуживания можно задать при [создании кластера](../operations/cluster-create.md) или [изменении его настроек](../operations/cluster-update.md):

{% include [maintenance-windows](../../_includes/mdb/maintenance-windows.md) %}

Настройка расписания в консоли управления описана в [инструкции](../operations/cluster-maintenance.md#set-maintenance-window).

При настройке часового окна с помощью параметра `hour` укажите порядковый номер интервала от `1` до `24`.

> Например, чтобы начать обслуживание в интервале с `00:00` до `01:00`, укажите `1`, а с `04:00` до `05:00` — `5`.

{% note info %}

Чтобы просматривать информацию о заданиях на техническое обслуживание, необходима [роль](../security/index.md#managed-airflow-maintenanceTask-viewer) `managed-airflow.maintenanceTask.viewer` или выше.

Чтобы управлять заданиями на техническое обслуживание, необходима [роль](../security/index.md#managed-airflow-maintenanceTask-editor) `managed-airflow.maintenanceTask.editor` или выше.

{% endnote %}

## Мораторий на обслуживание {#freeze-maintenances}

{% include [freeze-info](../../_includes/mdb/freeze-info.md) %}

О том, как настроить мораторий на обслуживание, в [инструкции](../operations/cluster-maintenance.md#manage-maintenance-freeze).

## Полезные ссылки {#see-also}

[Управление техническим обслуживанием в кластере {{ maf-name }}](../operations/cluster-maintenance.md)
