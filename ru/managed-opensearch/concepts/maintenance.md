---
title: Техническое обслуживание в {{ mos-full-name }}
description: Под техническим обслуживанием в {{ mos-name }} понимается автоматическая установка обновлений и исправлений СУБД для хостов (в т. ч. для выключенных кластеров), изменение класса хостов и объема хранилища и другие сервисные работы.
alternate:
  - href: ru/managed-opensearch/concepts/maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание в {{ mos-name }}

Под техническим обслуживанием понимается:

* автоматическая установка обновлений и исправлений {{ OS }} для групп хостов (в т. ч. для выключенных кластеров);
* плановое [автоматическое увеличение размера хранилища](storage.md#auto-rescale);
* другие сервисные работы.


<iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvc7wxsl4ol5n6wjuw?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


Изменение мажорной версии СУБД не включено в техническое обслуживание. Подробнее о переходе между мажорными версиями в разделе [{#T}](../operations/cluster-version-update.md).

## Окно обслуживания {#maintenance-window}

Предпочтительное время технического обслуживания можно задать при [создании кластера](../operations/cluster-create.md) или [изменении его настроек](../operations/update.md):

{% include [Maintenance window](../../_includes/mdb/maintenance-window.md) %}

В консоли управления время начала обслуживания выбирается в виде часового интервала. В других интерфейсах задается порядковый номер этого интервала от `1` до `24`.

> Например, чтобы начать обслуживание в интервале с `00:00` до `01:00`, укажите `1`, а с `04:00` до `05:00` — `5`.

{% note info %}

Чтобы просматривать информацию о заданиях на техническое обслуживание, необходима [роль](../security/index.md#managed-opensearch-maintenanceTask-viewer) `managed-opensearch.maintenanceTask.viewer` или выше.

Чтобы управлять заданиями на техническое обслуживание, необходима [роль](../security/index.md#managed-opensearch-maintenanceTask-editor) `managed-opensearch.maintenanceTask.editor` или выше.

{% endnote %}

## Порядок обслуживания {#maintenance-order}

В однохостовых кластерах {{ mos-name }} техническое обслуживание проходит единственный хост. Поэтому если во время технического обслуживания потребуется его перезагрузка, такой кластер станет недоступным.

В многохостовых кластерах хосты последовательно проходят техническое обслуживание. Порядок хостов в очереди определяется случайным образом. Если во время технического обслуживания потребуется перезагрузка хоста, он станет недоступным на это время. Если вы используете для доступа к кластеру [FQDN хоста {{ OS }}](../operations/connect/fqdn.md), такой кластер может стать недоступным. Если запрос на запись завершился ошибкой, повторите его позднее.

## Влияние обслуживания на кластер {#impact-on-cluster}

{% include [impact-on-cluster](../../_includes/impact-on-cluster.md) %}

## Мораторий на обслуживание {#freeze-maintenances}

{% include [freeze general info](../../_includes/mdb/freeze-info.md) %}

О том, как настроить мораторий на обслуживание, читайте в [инструкции](../operations/cluster-maintenance.md#manage-maintenance-freeze).
