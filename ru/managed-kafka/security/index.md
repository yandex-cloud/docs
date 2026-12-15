---
title: Управление доступом в {{ mkf-full-name }}
description: Управление доступом в сервисе создания и управления кластерами Apache Kafka. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
alternate:
  - href: ru/managed-kafka/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ mkf-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `mdb.admin`, `managed-kafka.admin` или одна из следующих ролей:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

Чтобы разрешить доступ к ресурсам сервиса {{ mkf-name }} (кластеры и хосты, резервные копии кластеров, разделы и топики, пользователи), назначьте пользователю нужные роли на каталог, облако или организацию, в которых содержатся эти ресурсы.

В [консоли управления]({{ link-console-main }}), через [CLI](../../cli) или [API](../api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

На диаграмме показано, какие роли есть в сервисе и как они наследуют разрешения друг друга. Например, в `{{ roles-editor }}` входят все разрешения `{{ roles-viewer }}`. После диаграммы дано описание каждой роли.

{% include [roles-managed-kafka](../../_mermaid/roles/managed-kafka.md) %}

### Сервисные роли {#service-roles}

#### managed-kafka.auditor {#managed-kafka-auditor}

{% include [managed-kafka.auditor](../../_roles/managed-kafka/auditor.md) %}

#### managed-kafka.viewer {#managed-kafka-viewer}

{% include [managed-kafka.viewer](../../_roles/managed-kafka/viewer.md) %}


#### managed-kafka.user {#managed-kafka-user}

{% include [managed-kafka.user](../../_roles/managed-kafka/user.md) %}


#### managed-kafka.operator {#managed-kafka-operator}

{% include [managed-kafka.operator](../../_roles/managed-kafka/operator.md) %}


#### managed-kafka.editor {#managed-kafka-editor}

{% include [managed-kafka.editor](../../_roles/managed-kafka/editor.md) %}

#### managed-kafka.admin {#managed-kafka-admin}

{% include [managed-kafka.admin](../../_roles/managed-kafka/admin.md) %}

#### managed-kafka.maintenanceTask.viewer {#managed-kafka-maintenanceTask-viewer}

{% include [managed-kafka.maintenanceTask.viewer](../../_roles/managed-kafka/maintenanceTask/viewer.md) %}

#### managed-kafka.maintenanceTask.editor {#managed-kafka-maintenanceTask-editor}

{% include [managed-kafka.maintenanceTask.editor](../../_roles/managed-kafka/maintenanceTask/editor.md) %}

#### managed-kafka.interfaceUser {#managed-kafka-interface-user}

{% include [managed-kafka.interfaceUser](../../_roles/managed-kafka/interfaceUser.md) %}

#### mdb.auditor {#mdb-auditor}

{% include [mdb-auditor](../../_roles/mdb/auditor.md) %}

#### mdb.viewer {#mdb-viewer}

{% include [mdb-viewer](../../_roles/mdb/viewer.md) %}

#### mdb.admin {#mdb-admin}

{% include [mdb-admin](../../_roles/mdb/admin.md) %}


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

Чтобы пользоваться сервисом, необходима роль [{{ roles.mkf.editor }} или выше](../../iam/concepts/access-control/roles.md) на каталог, в котором создается кластер. Роль `{{ roles.mkf.viewer }}` позволит только просматривать список кластеров.

Чтобы создать кластер {{ mkf-name }}, нужна роль [{{ roles-vpc-user }}](../../vpc/security/index.md#vpc-user) и роль `{{ roles.mkf.editor }}` или выше.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `{{ roles.mkf.admin }}` вместо `{{ roles.mkf.editor }}`.

## Что дальше {#whats-next}

* [Как назначить роль](../../iam/operations/roles/grant.md).
* [Как отозвать роль](../../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

