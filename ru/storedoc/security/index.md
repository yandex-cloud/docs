---
title: Управление доступом в {{ mmg-full-name }}
description: Управление доступом в сервисе по созданию и управлению базами данных {{ SD }}. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
alternate:
  - href: ru/storedoc/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ mmg-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `mdb.admin`, `managed-mongodb.admin` или одна из следующих ролей:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../../_includes/iam/assign-roles-mdb.md) %}

В [консоли управления]({{ link-console-main }}), через [CLI](../../cli) или [API](../api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

На диаграмме показано, какие роли есть в сервисе и как они наследуют разрешения друг друга. Например, в `editor` входят все разрешения `viewer`. После диаграммы дано описание каждой роли.

{% include [roles-managed-storedoc](../../_mermaid/roles/managed-storedoc.md) %}

### Сервисные роли {#service-roles}

#### managed-mongodb.clusters.connector {#managed-mongodb-clusters-connector}

{% include [managed-mongodb.clusters.connector](../../_roles/managed-mongodb/clusters/connector.md) %}

#### managed-mongodb.auditor {#managed-mongodb-auditor}

{% include [managed-mongodb.auditor](../../_roles/managed-mongodb/auditor.md) %}

#### managed-mongodb.viewer {#managed-mongodb-viewer}

{% include [managed-mongodb.viewer](../../_roles/managed-mongodb/viewer.md) %}

#### managed-mongodb.restorer {#managed-mongodb-restorer}

{% include [managed-mongodb.restorer](../../_roles/managed-mongodb/restorer.md) %}

#### managed-mongodb.user {#managed-mongodb-user}

{% include [managed-mongodb.user](../../_roles/managed-mongodb/user.md) %}

#### managed-mongodb.switcher {#managed-mongodb-switcher}

{% include [managed-mongodb.switcher](../../_roles/managed-mongodb/switcher.md) %}

#### managed-mongodb.operator {#managed-mongodb-operator}

{% include [managed-mongodb.operator](../../_roles/managed-mongodb/operator.md) %}

#### managed-mongodb.editor {#managed-mongodb-editor}

{% include [managed-mongodb.editor](../../_roles/managed-mongodb/editor.md) %}

#### managed-mongodb.admin {#managed-mongodb-admin}

{% include [managed-mongodb.admin](../../_roles/managed-mongodb/admin.md) %}

#### managed-mongodb.maintenanceTask.viewer {#managed-mongodb-maintenanceTask-viewer}

{% include [managed-mongodb.maintenanceTask.viewer](../../_roles/managed-mongodb/maintenanceTask/viewer.md) %}

#### managed-mongodb.maintenanceTask.editor {#managed-mongodb-maintenanceTask-editor}

{% include [managed-mongodb.maintenanceTask.editor](../../_roles/managed-mongodb/maintenanceTask/editor.md) %}

#### mdb.auditor {#mdb-auditor}

{% include [mdb-auditor](../../_roles/mdb/auditor.md) %}

#### mdb.viewer {#mdb-viewer}

{% include [mdb-viewer](../../_roles/mdb/viewer.md) %}

#### mdb.admin {#mdb-admin}

{% include [mdb-admin](../../_roles/mdb/admin.md) %}

#### mdb.restorer {#mdb-restorer}

{% include [mdb-restorer](../../_roles/mdb/restorer.md) %}

#### mdb.switcher {#mdb-switcher}

{% include [mdb.switcher](../../_roles/mdb/switcher.md) %}

#### mdb.maintenanceTask.viewer {#mdb-maintenanceTask-viewer}

{% include [mdb.maintenanceTask.viewer](../../_roles/mdb/maintenanceTask/viewer.md) %}

#### mdb.maintenanceTask.editor {#mdb-maintenanceTask-editor}

{% include [mdb.maintenanceTask.editor](../../_roles/mdb/maintenanceTask/editor.md) %}

#### vpc.publicAdmin {#vpc-public-admin}

{% include [vpc-publicadmin](../../_roles/vpc/publicAdmin.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Какие роли необходимы {#required-roles}

Чтобы пользоваться сервисом, необходима роль [managed-mongodb.editor или выше](../../iam/concepts/access-control/roles.md) на каталог, в котором создается кластер. Роль `managed-mongodb.viewer` позволит только просматривать список кластеров.

Чтобы создать кластер {{ mmg-name }}, нужна роль [vpc.user](../../vpc/security/index.md#vpc-user) и роль `managed-mongodb.editor` или выше.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `managed-mongodb.admin` вместо `managed-mongodb.editor`.

## Что дальше {#whats-next}

* [Как назначить роль](../../iam/operations/roles/grant.md).
* [Как отозвать роль](../../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

