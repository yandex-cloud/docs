---
title: Access management in {{ mpg-full-name }}
description: Access management in the {{ PG }} database creation and management service. This section describes the resources for which you can assign a role, the roles existing in this service, and the roles required for specific actions.
alternate:
  - href: en/managed-postgresql/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ mpg-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required for specific actions](#required-roles).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-postgresql.admin` role, or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../../_includes/iam/assign-roles-mdb.md) %}

You can also assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../../cli), or [API](../api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-postgresql](../../_mermaid/roles/managed-postgresql.md) %}

### Service roles {#service-roles}

#### managed-postgresql.clusters.connector {#managed-postgresql-clusters-connector}

{% include [managed-postgresql.clusters.connector](../../_roles/managed-postgresql/clusters/connector.md) %}

#### managed-postgresql.auditor {#managed-postgresql-auditor}

{% include [managed-postgresql.auditor](../../_roles/managed-postgresql/auditor.md) %}

#### managed-postgresql.viewer {#managed-postgresql-viewer}

{% include [managed-postgresql.viewer](../../_roles/managed-postgresql/viewer.md) %}

#### managed-postgresql.restorer {#managed-postgresql-restorer}

{% include [managed-postgresql.restorer](../../_roles/managed-postgresql/restorer.md) %}

#### managed-postgresql.user {#managed-postgresql-user}

{% include [managed-postgresql.user](../../_roles/managed-postgresql/user.md) %}

#### managed-postgresql.switcher {#managed-postgresql-switcher}

{% include [managed-postgresql.switcher](../../_roles/managed-postgresql/switcher.md) %}

#### managed-postgresql.operator {#managed-postgresql-operator}

{% include [managed-postgresql.operator](../../_roles/managed-postgresql/operator.md) %}

#### managed-postgresql.editor {#managed-postgresql-editor}

{% include [managed-postgresql.editor](../../_roles/managed-postgresql/editor.md) %}

#### managed-postgresql.admin {#managed-postgresql-admin}

{% include [managed-postgresql.admin](../../_roles/managed-postgresql/admin.md) %}

#### managed-postgresql.maintenanceTask.viewer {#managed-postgresql-maintenanceTask-viewer}

{% include [managed-postgresql.maintenanceTask.viewer](../../_roles/managed-postgresql/maintenanceTask/viewer.md) %}

#### managed-postgresql.maintenanceTask.editor {#managed-postgresql-maintenanceTask-editor}

{% include [managed-postgresql.maintenanceTask.editor](../../_roles/managed-postgresql/maintenanceTask/editor.md) %}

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

As a user, you need the [managed-postgresql.editor role or higher](../../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-postgresql.viewer` role only allows you to view the list of clusters.

To create a {{ mpg-name }} cluster, you need the [vpc.user](../../vpc/security/index.md#vpc-user) role and the `managed-postgresql.editor` role or higher.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-postgresql.admin` instead of `managed-postgresql.editor`.

## What's next {#whats-next}

* [How to assign a role](../../iam/operations/roles/grant.md).
* [How to revoke a role](../../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

