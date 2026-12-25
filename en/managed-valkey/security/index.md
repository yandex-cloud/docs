---
title: Access management in {{ mrd-full-name }}
description: Access management in the {{ VLK }} database creation and management service. This section describes the resources for which you can assign a role, the roles existing in this service, and the roles required for specific actions.
alternate:
  - href: en/managed-valkey/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ mrd-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required for specific actions](#required-roles).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-redis.admin` role, or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../../_includes/iam/assign-roles-mdb.md) %}

You can also assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../../cli), or [API](../api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-valkey](../../_mermaid/roles/managed-valkey.md) %}

### Service roles {#service-roles}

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


### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Required roles {#required-roles}

As a user, you need the [managed-redis.editor role or higher](../../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-redis.viewer` role only allows you to view the list of clusters.

To create a {{ mrd-name }} cluster, you need the [vpc.user](../../vpc/security/index.md#vpc-user) role and the `managed-redis.editor` role or higher.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-redis.admin` instead of `managed-redis.editor`.

## What's next {#whats-next}

* [How to assign a role](../../iam/operations/roles/grant.md).
* [How to revoke a role](../../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

