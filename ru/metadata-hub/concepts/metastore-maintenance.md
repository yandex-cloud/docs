---
title: Техническое обслуживание в {{ metastore-full-name }}
description: Техническое обслуживание в {{ metastore-full-name }} включает установку обновлений и исправлений компонента {{ metastore-name }}, а также другие сервисные работы.
alternate:
  - href: ru/metadata-hub/concepts/metastore-maintenance.md
    type: text/markdown
    title: Markdown version
---


# Техническое обслуживание в {{ metastore-name }}

Техническое обслуживание — это сервисные работы, которые поддерживают работоспособность кластера. Техническое обслуживание включает установку обновлений и исправлений компонента {{ metastore-name }}, а также другие сервисные работы. Операции по техническому обслуживанию проводятся для включенных и выключенных кластеров.


<iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvc7wxsl4ol5n6wjuw?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>


Изменение мажорной версии кластера в рамках технического обслуживания не выполняется.


## Окно обслуживания {#maintenance-window}

Предпочтительное время начала технического обслуживания можно задать с помощью интерфейсов {{ yandex-cloud }} ([консоль управления]({{ link-console-main }}), [CLI](../../cli/index.yaml), {{ TF }} и [API](../../glossary/rest-api.md)) при [создании кластера](../operations/metastore/cluster-create.md) или [изменении его настроек](../operations/metastore/cluster-update.md):

{% include [maintenance-windows](../../_includes/mdb/maintenance-windows.md) %}

Настройка расписания в консоли управления описана в [инструкции](../operations/metastore/cluster-maintenance.md#set-maintenance-window).

При настройке часового окна с помощью параметра `hour` укажите порядковый номер интервала от `1` до `24`.

> Например, чтобы начать обслуживание в интервале с `00:00` до `01:00`, укажите `1`, а с `04:00` до `05:00` — `5`.

{% note info %}

Чтобы просматривать информацию о заданиях на техническое обслуживание, необходима роль [managed-metastore.maintenanceTask.viewer](../security/metastore-roles.md#managed-metastore-maintenanceTask-viewer) или выше.

Чтобы управлять заданиями на техническое обслуживание, необходима роль [managed-metastore.maintenanceTask.editor](../security/metastore-roles.md#managed-metastore-maintenanceTask-editor) или выше.

{% endnote %}

## Мораторий на обслуживание {#freeze-maintenances}

{% include [freeze-info](../../_includes/mdb/freeze-info.md) %}

О том, как настроить мораторий на обслуживание, в [инструкции](../operations/metastore/cluster-maintenance.md#manage-maintenance-freeze).

{% include [metastore-trademark](../../_includes/metadata-hub/metastore-trademark.md) %}
