---
title: Техническое обслуживание в {{ mkf-full-name }}
description: Под техническим обслуживанием в {{ mkf-name }} понимается автоматическая установка обновлений и исправлений СУБД для хостов (в т. ч. для выключенных кластеров), изменение класса хостов и размера хранилища и другие сервисные работы.
alternate:
  - href: ru/managed-kafka/concepts/maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание в {{ mkf-name }}

Под техническим обслуживанием понимается:

* автоматическая установка обновлений и исправлений {{ KF }} для хостов (в т. ч. для выключенных кластеров);
* плановое [автоматическое увеличение](./storage.md#auto-rescale) размера хранилища;
* другие сервисные работы.


<iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvc7wxsl4ol5n6wjuw?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


Техническое обслуживание включает изменения в рамках одной мажорной версии {{ KF }}. О том, как происходит переход между мажорными версиями, в разделе [{#T}](../operations/cluster-version-update.md).

## Окно обслуживания {#maintenance-window}

Предпочтительное время технического обслуживания можно задать при [создании кластера](../operations/cluster-create.md) или [изменении его настроек](../operations/cluster-update.md):

{% include [maintenance-windows](../../_includes/mdb/maintenance-windows.md) %}

Настройка расписания в консоли управления описана в [инструкции](../operations/cluster-maintenance.md#set-maintenance-window).

При настройке часового окна с помощью параметра `hour` укажите порядковый номер интервала от `1` до `24`.

> Например, чтобы начать обслуживание в интервале с `00:00` до `01:00`, укажите `1`, а с `04:00` до `05:00` — `5`.

{% note info %}

Чтобы просматривать информацию о заданиях на техническое обслуживание, необходима [роль](../security/index.md#managed-kafka-maintenanceTask-viewer) `managed-kafka.maintenanceTask.viewer` или выше.

Чтобы управлять заданиями на техническое обслуживание, необходима [роль](../security/index.md#managed-kafka-maintenanceTask-editor) `managed-kafka.maintenanceTask.editor` или выше.

{% endnote %}

{% note warning %}

Для устранения критических уязвимостей безопасности на кластере может выполняться техническое обслуживание, в том числе вне окна обслуживания.

{% endnote %}

## Порядок обслуживания {#maintenance-order}

В однохостовых кластерах {{ mkf-name }} техническое обслуживание проходит единственный [хост-брокер](brokers.md). Поэтому если во время технического обслуживания потребуется его перезагрузка, такой кластер станет недоступным.

В многохостовых кластерах хосты-брокеры последовательно проходят техническое обслуживание. Порядок хостов в очереди определяется случайным образом. Если во время технического обслуживания потребуется перезагрузка хоста-брокера, он станет недоступным на это время.

## Доступность сервиса Karapace {#karapace}

{% include [karapace-maintenance](../../_includes/mdb/mkf/karapace-maintenance.md) %}

[Подробнее об управлении схемами данных](managed-schema-registry.md).

## Мораторий на обслуживание {#freeze-maintenances}

{% include [freeze-info](../../_includes/mdb/freeze-info.md) %}

О том, как настроить мораторий на обслуживание, в [инструкции](../operations/cluster-maintenance.md#manage-maintenance-freeze).
