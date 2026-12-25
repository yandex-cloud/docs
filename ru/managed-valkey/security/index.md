---
title: Управление доступом в {{ mrd-full-name }}
description: Управление доступом в сервисе по созданию и управлению базами данных {{ VLK }}. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
alternate:
  - href: ru/managed-valkey/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ mrd-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `mdb.admin`, `managed-redis.admin` или одна из следующих ролей:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../../_includes/iam/assign-roles-mdb.md) %}

В [консоли управления]({{ link-console-main }}), через [CLI](../../cli) или [API](../api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

На диаграмме показано, какие роли есть в сервисе и как они наследуют разрешения друг друга. Например, в `editor` входят все разрешения `viewer`. После диаграммы дано описание каждой роли.

{% include [roles-managed-valkey](../../_mermaid/roles/managed-valkey.md) %}

### Сервисные роли {#service-roles}

#### managed-redis.clusters.connector {#managed-redis-clusters-connector}

{% include [managed-redis.clusters.connector](../../_roles/managed-redis/clusters/connector.md) %}

#### managed-redis.auditor {#managed-redis-auditor}

{% include [managed-redis.auditor](../../_roles/managed-redis/auditor.md) %}

#### managed-redis.viewer {#managed-redis-viewer}

{% include [managed-redis.viewer](../../_roles/managed-redis/viewer.md) %}

#### managed-redis.restorer {#managed-redis-restorer}

{% include [managed-redis.restorer](../../_roles/managed-redis/restorer.md) %}

#### managed-redis.user {#managed-redis-user}

{% include [managed-redis.user](../../_roles/managed-redis/user.md) %}

#### managed-redis.switcher {#managed-redis-switcher}

{% include [managed-redis.switcher](../../_roles/managed-redis/switcher.md) %}

#### managed-redis.operator {#managed-redis-operator}

{% include [managed-redis.operator](../../_roles/managed-redis/operator.md) %}

#### managed-redis.editor {#managed-redis-editor}

{% include [managed-redis.editor](../../_roles/managed-redis/editor.md) %}

#### managed-redis.admin {#managed-redis-admin}

{% include [managed-redis.admin](../../_roles/managed-redis/admin.md) %}

#### managed-redis.maintenanceTask.viewer {#managed-redis-maintenanceTask-viewer}

{% include [managed-redis.maintenanceTask.viewer](../../_roles/managed-redis/maintenanceTask/viewer.md) %}

#### managed-redis.maintenanceTask.editor {#managed-redis-maintenanceTask-editor}

{% include [managed-redis.maintenanceTask.editor](../../_roles/managed-redis/maintenanceTask/editor.md) %}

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

Чтобы пользоваться сервисом, необходима роль [managed-redis.editor или выше](../../iam/concepts/access-control/roles.md) на каталог, в котором создается кластер. Роль `managed-redis.viewer` позволит только просматривать список кластеров.

Чтобы создать кластер {{ mrd-name }}, нужна роль [vpc.user](../../vpc/security/index.md#vpc-user) и роль `managed-redis.editor` или выше.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `managed-redis.admin` вместо `managed-redis.editor`.

## Что дальше {#whats-next}

* [Как назначить роль](../../iam/operations/roles/grant.md).
* [Как отозвать роль](../../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

