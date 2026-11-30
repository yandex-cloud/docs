---
title: Common {{ sd-full-name }} roles
description: Managing access permissions in {{ sd-full-name }} information security management service. To allow a user access to {{ sd-name }} resources, assign them the roles from the list below.
alternate:
  - href: en/security-deck/security/index.md
    type: text/markdown
    title: Markdown version
---

# Common {{ sd-full-name }} roles

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

To allow access to {{ sd-name }} resources, assign relevant roles from the list below to a Yandex account, [service account](../../iam/concepts/users/service-accounts.md), [federated](../../iam/concepts/users/accounts.md#saml-federation) or [local](../../iam/concepts/users/accounts.md#local) users, [user group](../../organization/operations/manage-groups.md), or [system group](../../iam/concepts/access-control/system-group.md). Currently, a role can only be assigned for a parent resource, i.e., folder or cloud, whose roles are inherited by nested resources.

For more information about role inheritance, see [Inheritance of access permissions](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) in the {{ resmgr-name }} documentation.

## Roles this service has {#roles-list}

{% include [roles-security-deck-general](../../_mermaid/roles/security-deck-general.md) %}

In {{ sd-name }}, you can manage access using both service and primitive roles.

### Service roles {#service-roles}

#### security-deck.worker {#security-deck-worker}

{% include [security-deck.worker](../../_roles/security-deck/worker.md) %}

#### security-deck.auditor {#security-deck-auditor}

{% include [security-deck.auditor](../../_roles/security-deck/auditor.md) %}

#### security-deck.viewer {#security-deck-viewer}

{% include [security-deck.viewer](../../_roles/security-deck/viewer.md) %}

#### security-deck.editor {#security-deck-editor}

{% include [security-deck.editor](../../_roles/security-deck/editor.md) %}

#### security-deck.admin {#security-deck-admin}

{% include [security-deck.admin](../../_roles/security-deck/admin.md) %}

{{ yandex-cloud }} also supports a separate list of roles for each {{ sd-name }} module. For more information, see:

* [Roles for data management ({{ dspm-full-name }})](./dspm-roles.md).
* [Roles for security management with {{ kspm-name }}](./kspm-roles.md).
* [Roles for working with {{ access-analyzer-name }}](./access-analyzer-roles.md).
* [Roles for security management with {{ cspm-name }}](./cspm-roles.md).
* [Roles for using {{ td-full-name }}](./td-roles.md).
* [Roles for using {{ vuln-man-name }}](./vm-roles.md).
* [Roles for {{ atr-name }} data analysis](./access-transparency-roles.md).
* [Roles for managing alerts and alert sinks](./alerts-roles.md).

### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

#### Useful links {#see-also}

[Hierarchy of {{ yandex-cloud }}](../../resource-manager/concepts/resources-hierarchy.md) resources