---
title: Access to {{ mgp-name }}
description: To allow access to {{ mgp-name }} resources (DB clusters and hosts, cluster backups, databases and their users), assign the user the appropriate roles for the folder, cloud, or organization containing these resources.
keywords:
  - access
  - configuring access
  - '{{ GP }} access'
  - '{{ CB }} access'
  - green plum
  - cloudberry
  - '{{ GP }}'
  - '{{ CB }}'
alternate:
  - href: en/managed-greenplum/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ mgp-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required for specific actions](#required-roles).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-greenplum.admin` role, or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

To allow access to {{ mgp-name }} resources, assign the user the appropriate roles for the folder, cloud, or organization containing these resources.

You can assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../../cli), or [API](../api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-greenplum](../../_mermaid/roles/managed-greenplum.md) %}

### Service roles {#service-roles}

#### managed-greenplum.clusters.connector {#managed-greenplum-clusters-connector}

{% include [managed-greenplum.clusters.connector](../../_roles/managed-greenplum/clusters/connector.md) %}

#### managed-greenplum.auditor {#managed-greenplum-auditor}

{% include [managed-greenplum.auditor](../../_roles/managed-greenplum/auditor.md) %}

#### managed-greenplum.viewer {#managed-greenplum-viewer}

{% include [managed-greenplum.viewer](../../_roles/managed-greenplum/viewer.md) %}

#### managed-greenplum.restorer {#managed-greenplum-restorer}

{% include [managed-greenplum.restorer](../../_roles/managed-greenplum/restorer.md) %}

#### managed-greenplum.user {#managed-greenplum-user}

{% include [managed-greenplum.user](../../_roles/managed-greenplum/user.md) %}

#### managed-greenplum.operator {#managed-greenplum-operator}

{% include [managed-greenplum.operator](../../_roles/managed-greenplum/operator.md) %}

#### managed-greenplum.editor {#managed-greenplum-editor}

{% include [managed-greenplum.editor](../../_roles/managed-greenplum/editor.md) %}

#### managed-greenplum.admin {#managed-greenplum-admin}

{% include [managed-greenplum.admin](../../_roles/managed-greenplum/admin.md) %}

#### managed-greenplum.maintenanceTask.viewer {#managed-greenplum-maintenanceTask-viewer}

{% include [managed-greenplum.maintenanceTask.viewer](../../_roles/managed-greenplum/maintenanceTask/viewer.md) %}

#### managed-greenplum.maintenanceTask.editor {#managed-greenplum-maintenanceTask-editor}

{% include [managed-greenplum.maintenanceTask.editor](../../_roles/managed-greenplum/maintenanceTask/editor.md) %}

#### mdb.auditor {#mdb-auditor}

{% include [mdb-auditor](../../_roles/mdb/auditor.md) %}

#### mdb.viewer {#mdb-viewer}

{% include [mdb-viewer](../../_roles/mdb/viewer.md) %}

#### mdb.admin {#mdb-admin}

{% include [mdb-admin](../../_roles/mdb/admin.md) %}

#### mdb.restorer {#mdb-restorer}

{% include [mdb-restorer](../../_roles/mdb/restorer.md) %}

#### mdb.maintenanceTask.viewer {#mdb-maintenanceTask-viewer}

{% include [mdb.maintenanceTask.viewer](../../_roles/mdb/maintenanceTask/viewer.md) %}

#### mdb.maintenanceTask.editor {#mdb-maintenanceTask-editor}

{% include [mdb.maintenanceTask.editor](../../_roles/mdb/maintenanceTask/editor.md) %}

When you create a {{ mgp-name }} cluster, an admin user with the `mdb_admin` role is created automatically. This role replaces the superuser when working with the database and is not analogous to the `mdb.admin` role in {{ yandex-cloud }}. For more information, see [{#T}](../concepts/cluster-users.md).

#### vpc.publicAdmin {#vpc-public-admin}

{% include [vpc-publicadmin](../../_roles/vpc/publicAdmin.md) %}


### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Required roles {#required-roles}

As a user, you need the [managed-greenplum.editor role or higher](../../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-greenplum.viewer` role only allows you to view the list of clusters.

To create a {{ mgp-name }} cluster, you need the [vpc.user](../../vpc/security/index.md#vpc-user) role and the `managed-greenplum.editor` role or higher.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-greenplum.admin` instead of `managed-greenplum.editor`.

## What's next {#whats-next}

* [How to assign a role](../../iam/operations/roles/grant.md).
* [How to revoke a role](../../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

