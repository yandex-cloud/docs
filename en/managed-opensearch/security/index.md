---
title: Access management in {{ mos-full-name }}
description: Access management in the {{ OS }} database creation and management service. This section describes the resources for which you can assign a role, the roles existing in this service, and the roles required for specific actions.
alternate:
  - href: en/managed-opensearch/security/index.md
    type: text/markdown
    title: Markdown version
---

# Managing access to {{ mos-name }}


In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles this service has](#roles-list).
* [Roles required for specific actions](#required-roles).

To use the service, log in to the management console with your [Yandex account](../../iam/concepts/users/accounts.md#passport), [federated account](../../iam/concepts/users/accounts.md#saml-federation), or [local account](../../iam/concepts/users/accounts.md#local).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `mdb.admin` role, `managed-opensearch.admin` role, or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

To allow access to {{ mos-name }} resources (clusters and hosts, cluster backups, and accounts), assign the user the appropriate roles for a folder, cloud, or organization containing these resources.

You can also assign a role for an individual cluster in the [management console]({{ link-console-main }}), via the [CLI](../../cli), or [API](../api-ref/authentication.md).

## Roles this service has {#roles-list}

The diagram below shows available service roles and their permission inheritance hierarchy. For example, `editor` inherits all `viewer` permissions. You can find role descriptions below the diagram.

{% include [roles-managed-opensearch](../../_mermaid/roles/managed-opensearch.md) %}

### Service roles {#service-roles}

#### managed-opensearch.auditor {#managed-opensearch-auditor}

{% include [opensearch.auditor](../../_roles/managed-opensearch/auditor.md) %}

#### managed-opensearch.viewer {#managed-opensearch-viewer}

{% include [opensearch.viewer](../../_roles/managed-opensearch/viewer.md) %}

#### managed-opensearch.restorer {#managed-opensearch-restorer}

{% include [opensearch.restorer](../../_roles/managed-opensearch/restorer.md) %}

#### managed-opensearch.user {#managed-opensearch-user}

{% include [managed-opensearch.user](../../_roles/managed-opensearch/user.md) %}

#### managed-opensearch.operator {#managed-opensearch-operator}

{% include [managed-opensearch.operator](../../_roles/managed-opensearch/operator.md) %}

#### managed-opensearch.editor {#managed-opensearch-editor}

{% include [opensearch.editor](../../_roles/managed-opensearch/editor.md) %}

#### managed-opensearch.admin {#managed-opensearch-admin}

{% include [opensearch.admin](../../_roles/managed-opensearch/admin.md) %}

#### managed-opensearch.maintenanceTask.viewer {#managed-opensearch-maintenanceTask-viewer}

{% include [managed-opensearch.maintenanceTask.viewer](../../_roles/managed-opensearch/maintenanceTask/viewer.md) %}

#### managed-opensearch.maintenanceTask.editor {#managed-opensearch-maintenanceTask-editor}

{% include [managed-opensearch.maintenanceTask.editor](../../_roles/managed-opensearch/maintenanceTask/editor.md) %}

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

#### vpc.publicAdmin {#vpc-public-admin}

{% include [vpc-publicadmin](../../_roles/vpc/publicAdmin.md) %}


### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Required roles {#required-roles}

As a user, you need the [managed-opensearch.editor role or higher](../../iam/concepts/access-control/roles.md) for the folder that will contain the new cluster. The `managed-opensearch.viewer` role only allows you to view the list of clusters.

To create a {{ mos-name }} cluster, you need the [vpc.user](../../vpc/security/index.md#vpc-user) role and the `managed-opensearch.editor` role or higher.

{% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-access-control.md) %}

You can always assign a role with more permissions, e.g., `managed-opensearch.admin` instead of `managed-opensearch.editor`.

## What's next {#whats-next}

* [How to assign a role](../../iam/operations/roles/grant.md).
* [How to revoke a role](../../iam/operations/roles/revoke.md).
* [Learn more about access management in {{ yandex-cloud }}](../../iam/concepts/access-control/index.md).
* [Learn more about role inheritance](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

