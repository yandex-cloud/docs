---
title: Access management in {{ mmy-full-name }}
description: Access management in the {{ MY }} database creation and management service. This section describes the resources for which you can assign a role, the roles existing in this service, and the roles required for specific actions.
alternate:
  - href: en/managed-mysql/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ mmy-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required for specific actions](#required-roles).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-mysql.admin` role, or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% include [assign-roles-mdb](../../_includes/iam/assign-roles-mdb.md) %}

You can also assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../../cli), or [API](../api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-mysql](../../_mermaid/roles/managed-mysql.md) %}

### Service roles {#service-roles}

#### managed-mysql.clusters.connector {#managed-mysql-clusters-connector}

{% include [managed-mysql.clusters.connector](../../_roles/managed-mysql/clusters/connector.md) %}

#### managed-mysql.auditor {#managed-mysql-auditor}

{% include [managed-mysql.auditor](../../_roles/managed-mysql/auditor.md) %}

#### managed-mysql.viewer {#managed-mysql-viewer}

{% include [managed-mysql.viewer](../../_roles/managed-mysql/viewer.md) %}

#### managed-mysql.restorer {#managed-mysql-restorer}

{% include [managed-mysql.restorer](../../_roles/managed-mysql/restorer.md) %}

#### managed-mysql.user {#managed-mysql-user}

{% include [managed-mysql.user](../../_roles/managed-mysql/user.md) %}

#### managed-mysql.switcher {#managed-mysql-switcher}

{% include [managed-mysql.switcher](../../_roles/managed-mysql/switcher.md) %}

#### managed-mysql.operator {#managed-mysql-operator}

{% include [managed-mysql.operator](../../_roles/managed-mysql/operator.md) %}

#### managed-mysql.editor {#managed-mysql-editor}

{% include [managed-mysql.editor](../../_roles/managed-mysql/editor.md) %}

#### managed-mysql.admin {#managed-mysql-admin}

{% include [managed-mysql.admin](../../_roles/managed-mysql/admin.md) %}

#### managed-mysql.maintenanceTask.viewer {#managed-mysql-maintenanceTask-viewer}

{% include [managed-mysql.maintenanceTask.viewer](../../_roles/managed-mysql/maintenanceTask/viewer.md) %}

#### managed-mysql.maintenanceTask.editor {#managed-mysql-maintenanceTask-editor}

{% include [managed-mysql.maintenanceTask.editor](../../_roles/managed-mysql/maintenanceTask/editor.md) %}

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

As a user, you need the [managed-mysql.editor role or higher](../../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-mysql.viewer` role only allows you to view the list of clusters.

To create a {{ mmy-name }} cluster, you need the [vpc.user](../../vpc/security/index.md#vpc-user) role and the `managed-mysql.editor` role or higher.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-mysql.admin` instead of `managed-mysql.editor`.

## What's next {#whats-next}

* [How to assign a role](../../iam/operations/roles/grant.md).
* [How to revoke a role](../../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

