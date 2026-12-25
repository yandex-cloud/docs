---
title: Управление доступом в {{ mspqr-full-name }}
description: Управление доступом в сервисе по созданию и управлению базами данных {{ SPQR }}. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
keywords:
  - keyword: роли для работы с {{ mspqr-name }}
  - keyword: шардированный кластер для PostgreSQL
  - keyword: SPQR
alternate:
  - href: ru/managed-spqr/security.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ mspqr-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

{% include [about-access-management](../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `mdb.admin`, `managed-spqr.admin` или одна из следующих ролей:

{% include [roles-list](../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../_includes/iam/assign-roles-mdb.md) %}

В [консоли управления]({{ link-console-main }}) или через [API](./api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

На диаграмме показано, какие роли есть в сервисе и как они наследуют разрешения друг друга. Например, в `editor` входят все разрешения `viewer`. После диаграммы дано описание каждой роли.

{% include [roles-managed-spqr](../_mermaid/roles/managed-spqr.md) %}

### Сервисные роли {#service-roles}

#### managed-spqr.auditor {#managed-spqr-auditor}

{% include [managed-spqr.auditor](../_roles/managed-spqr/auditor.md) %}

#### managed-spqr.viewer {#managed-spqr-viewer}

{% include [managed-spqr.viewer](../_roles/managed-spqr/viewer.md) %}

#### managed-spqr.restorer {#managed-spqr-restorer}

{% include [managed-spqr.restorer](../_roles/managed-spqr/restorer.md) %}

#### managed-spqr.operator {#managed-spqr-operator}

{% include [managed-spqr.operator](../_roles/managed-spqr/operator.md) %}

#### managed-spqr.editor {#managed-spqr-editor}

{% include [managed-spqr.editor](../_roles/managed-spqr/editor.md) %}

#### managed-spqr.admin {#managed-spqr-admin}

{% include [managed-spqr.admin](../_roles/managed-spqr/admin.md) %}

#### managed-spqr.maintenanceTask.viewer {#managed-spqr-maintenanceTask-viewer}

{% include [managed-spqr.maintenanceTask.viewer](../_roles/managed-spqr/maintenanceTask/viewer.md) %}

#### managed-spqr.maintenanceTask.editor {#managed-spqr-maintenanceTask-editor}

{% include [managed-spqr.maintenanceTask.editor](../_roles/managed-spqr/maintenanceTask/editor.md) %}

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

Чтобы пользоваться сервисом, необходима роль [managed-spqr.editor или выше](../iam/concepts/access-control/roles.md) на каталог, в котором создается кластер. Роль `managed-spqr.viewer` позволит только просматривать список кластеров.

Чтобы создать кластер {{ mspqr-name }}, нужна роль [vpc.user](../vpc/security/index.md#vpc-user) и роль `managed-spqr.editor` или выше.

{% include [roles-mdb-viewer](../_includes/mdb/roles-mdb-viewer-access-control.md) %}

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `managed-spqr.admin` вместо `managed-spqr.editor`.

## Что дальше {#whats-next}

* [Как назначить роль](../iam/operations/roles/grant.md).
* [Как отозвать роль](../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

