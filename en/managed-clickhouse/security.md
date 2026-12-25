---
title: Access management in {{ mch-full-name }}
description: Access management in {{ CH }}, a database creation and management service. This section describes the resources you can assign a role for, the roles this service has, and the roles required for specific actions.
alternate:
  - href: en/managed-clickhouse/security.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ mch-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required](#required-roles) for specific actions.

{% include [about-access-management](../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-clickhouse.admin` role, or one of the following roles for that resource:

{% include [roles-list](../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../_includes/iam/assign-roles-mdb.md) %}

You can also assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../cli), or [API](./api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-clickhouse](../_mermaid/roles/managed-clickhouse.md) %}

### Service roles {#service-roles}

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

### Primitive roles {#primitive-roles}

{% include [roles-primitive](../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../_includes/primitive-roles-footnote.md) %}

## Required roles {#required-roles}

As a user, you need the [managed-clickhouse.editor role or higher](../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-clickhouse.viewer` role only allows you to view the list of clusters.

To create a {{ mch-name }} cluster, you need the [vpc.user](../vpc/security/index.md#vpc-user) role and the `managed-clickhouse.editor` role or higher.

{% include [roles-mdb-viewer](../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-clickhouse.admin` instead of `managed-clickhouse.editor`.

## What's next {#whats-next}

* [How to assign a role](../iam/operations/roles/grant.md).
* [How to revoke a role](../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).


{% include [clickhouse-disclaimer](../_includes/clickhouse-disclaimer.md) %}
