---
title: Access management in {{ cloud-registry-full-name }}
description: Access management in {{ cloud-registry-full-name }}, a secure storage service for software artifacts. To allow a user access to {{ cloud-registry-name }} resources, assign them the roles from the list below.
alternate:
  - href: en/cloud-registry/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ cloud-registry-full-name }}

{{ cloud-registry-name }} uses [roles](../../iam/concepts/access-control/roles.md) to manage access permissions.

In this section, you will learn about:

* [Resources you can assign a role for](#resources).
* [Roles available in this service](#roles-list).

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

To assign a role for a resource, you need the `cloud-registry.admin` role or one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}

{% note info %}

For more information about role inheritance, see [Inheritance of access permissions](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) in the {{ resmgr-name }} documentation.

{% endnote %}

You can also assign a role for [{{ cloud-registry-name }} registries](../concepts/registry.md) as well as directories inside them.

## Roles available in the service {#roles-list}

In {{ cloud-registry-name }}, you can manage access using both service and primitive roles.

{% include [cloud-registry](../../_mermaid/roles/cloud-registry.md) %}

### Service roles {#service-roles}

#### cloud-registry.auditor {#cloud-registry-auditor}

{% include [cloud-registry-auditor](../../_roles/cloud-registry/auditor.md) %}

#### cloud-registry.viewer {#cloud-registry-viewer}

{% include [cloud-registry-viewer](../../_roles/cloud-registry/viewer.md) %}

#### cloud-registry.editor {#cloud-registry-editor}

{% include [cloud-registry-editor](../../_roles/cloud-registry/editor.md) %}

#### cloud-registry.admin {#cloud-registry-admin}

{% include [cloud-registry-admin](../../_roles/cloud-registry/admin.md) %}

#### cloud-registry.artifacts.puller {#cloud-registry-artifacts-puller}

{% include [cloud-registry-artifacts-puller](../../_roles/cloud-registry/artifacts/puller.md) %}

#### cloud-registry.artifacts.pusher {#cloud-registry-artifacts-pusher}

{% include [cloud-registry-artifacts-pusher](../../_roles/cloud-registry/artifacts/pusher.md) %}

#### cloud-registry.artifacts.scanner {#cloud-registry-artifacts-scanner}

{% include [cloud-registry-artifacts-scanner](../../_roles/cloud-registry/artifacts/scanner.md) %}

#### cloud-registry.registries.migrationViewer {#cloud-registry-registries-migrationViewer}

{% include [cloud-registry-registries-migrationViewer](../../_roles/cloud-registry/registries/migrationViewer.md) %}

#### cloud-registry.registries.migrationRunner {#cloud-registry-registries-migrationRunner}

{% include [cloud-registry-registries-migrationRunner](../../_roles/cloud-registry/registries/migrationRunner.md) %}

### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Useful links {#see-also}

[Hierarchy of {{ yandex-cloud }} resources](../../resource-manager/concepts/resources-hierarchy.md)
