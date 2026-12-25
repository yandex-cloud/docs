---
title: Управление доступом в {{ mch-full-name }}
description: Управление доступом в сервисе создания и управления базами данных {{ CH }}. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
alternate:
  - href: ru/managed-clickhouse/security.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ mch-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

{% include [about-access-management](../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `mdb.admin`, `managed-clickhouse.admin` или одна из следующих ролей:

{% include [roles-list](../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../_includes/iam/assign-roles-mdb.md) %}

В [консоли управления]({{ link-console-main }}), через [CLI](../cli) или [API](./api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

На диаграмме показано, какие роли есть в сервисе и как они наследуют разрешения друг друга. Например, в `editor` входят все разрешения `viewer`. После диаграммы дано описание каждой роли.

{% include [roles-managed-clickhouse](../_mermaid/roles/managed-clickhouse.md) %}

### Сервисные роли {#service-roles}

#### managed-clickhouse.clusters.connector {#managed-clickhouse-clusters-connector}

{% include [managed-clickhouse.clusters.connector](../_roles/managed-clickhouse/clusters/connector.md) %}

#### managed-clickhouse.auditor {#managed-clickhouse-auditor}

{% include [managed-clickhouse.auditor](../_roles/managed-clickhouse/auditor.md) %}

#### managed-clickhouse.viewer {#managed-clickhouse-viewer}

{% include [managed-clickhouse.viewer](../_roles/managed-clickhouse/viewer.md) %}

#### managed-clickhouse.restorer {#managed-clickhouse-restorer}

{% include [managed-clickhouse.restorer](../_roles/managed-clickhouse/restorer.md) %}

#### managed-clickhouse.user {#managed-clickhouse-user}

{% include [managed-clickhouse.user](../_roles/managed-clickhouse/user.md) %}

#### managed-clickhouse.operator {#managed-clickhouse-operator}

{% include [managed-clickhouse.operator](../_roles/managed-clickhouse/operator.md) %}

#### managed-clickhouse.editor {#managed-clickhouse-editor}

{% include [managed-clickhouse.editor](../_roles/managed-clickhouse/editor.md) %}

#### managed-clickhouse.admin {#managed-clickhouse-admin}

{% include [managed-clickhouse.admin](../_roles/managed-clickhouse/admin.md) %}

#### managed-clickhouse.maintenanceTask.viewer {#managed-clickhouse-maintenanceTask-viewer}

{% include [managed-clickhouse.maintenanceTask.viewer](../_roles/managed-clickhouse/maintenanceTask/viewer.md) %}

#### managed-clickhouse.maintenanceTask.editor {#managed-clickhouse-maintenanceTask-editor}

{% include [managed-clickhouse.maintenanceTask.editor](../_roles/managed-clickhouse/maintenanceTask/editor.md) %}

#### mdb.auditor {#mdb-auditor}

{% include [mdb-auditor](../_roles/mdb/auditor.md) %}

#### mdb.viewer {#mdb-viewer}

{% include [mdb-viewer](../_roles/mdb/viewer.md) %}

#### mdb.admin {#mdb-admin}

{% include [mdb-admin](../_roles/mdb/admin.md) %}

#### mdb.restorer {#mdb-restorer}

{% include [mdb-restorer](../_roles/mdb/restorer.md) %}

#### mdb.maintenanceTask.viewer {#mdb-maintenanceTask-viewer}

{% include [mdb.maintenanceTask.viewer](../_roles/mdb/maintenanceTask/viewer.md) %}

#### mdb.maintenanceTask.editor {#mdb-maintenanceTask-editor}

{% include [mdb.maintenanceTask.editor](../_roles/mdb/maintenanceTask/editor.md) %}

#### vpc.publicAdmin {#vpc-public-admin}

{% include [vpc-publicadmin](../_roles/vpc/publicAdmin.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../_includes/primitive-roles-footnote.md) %}

## Какие роли необходимы {#required-roles}

Чтобы пользоваться сервисом, необходима роль [managed-clickhouse.editor или выше](../iam/concepts/access-control/roles.md) на каталог, в котором создается кластер. Роль `managed-clickhouse.viewer` позволит только просматривать список кластеров.

Чтобы создать кластер {{ mch-name }}, нужна роль [vpc.user](../vpc/security/index.md#vpc-user) и роль `managed-clickhouse.editor` или выше.

{% include [roles-mdb-viewer](../_includes/mdb/roles-mdb-viewer-access-control.md) %}

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `managed-clickhouse.admin` вместо `managed-clickhouse.editor`.

## Что дальше {#whats-next}

* [Как назначить роль](../iam/operations/roles/grant.md).
* [Как отозвать роль](../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).


{% include [clickhouse-disclaimer](../_includes/clickhouse-disclaimer.md) %}
