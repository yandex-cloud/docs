---
title: Access management in {{ interconnect-full-name }}
description: Access management in {{ interconnect-name }}. To allow access to {{ interconnect-name }} resources, assign the necessary roles to the user from the list below. Currently, a role can only be assigned for a parent resource (folder or cloud).
alternate:
  - href: en/interconnect/security/index.md
    type: text/markdown
    title: Markdown version
---

# Access management in {{ interconnect-name }}

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

To grant access to {{ interconnect-name }} resources, assign the relevant roles from the list below to a Yandex account, [service account](../../iam/concepts/users/service-accounts.md), [federated](../../iam/concepts/users/accounts.md#saml-federation) or [local](../../iam/concepts/users/accounts.md#local) users, [user group](../../organization/operations/manage-groups.md), [system group](../../iam/concepts/access-control/system-group.md), or [public group](../../iam/concepts/access-control/public-group.md). Currently, a role can be [assigned](../../iam/operations/roles/grant.md) for a parent resource (folder or cloud) or an organization.

To learn more about role inheritance, see [{#T}](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) for {{ resmgr-full-name }}.

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

Roles for a resource can be assigned by users who have one of the following roles for that resource:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

## Assigning roles {#grant-roles}

To assign a role for the cloud:

{% include [grant-role-console](../../_includes/grant-role-console.md) %}

For more information about assigning roles, see [this {{ iam-full-name }} guide](../../iam/operations/roles/grant.md).

## Resources you can assign a role for {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}


## Roles this service has {#roles-list}

The list below shows all the roles used for access control in {{ interconnect-name }}.

{% include [interconnect](../../_mermaid/roles/interconnect.md) %}

### Service roles {#service-roles}

#### cic.auditor {#cic-auditor}

{% include [cic.auditor](../../_roles/cic/auditor.md) %}

#### cic.viewer {#cic-viewer}

{% include [cic.viewer](../../_roles/cic/viewer.md) %}

#### cic.user {#cic-user}

{% include [cic.user](../../_roles/cic/user.md) %}

#### cic.editor {#cic-editor}

{% include [cic.editor](../../_roles/cic/editor.md) %}

#### cic.admin {#cic-admin}

{% include [cic.admin](../../_roles/cic/admin.md) %}

#### cic.secretViewer {#cic-secretviewer}

{% include [cic.secretViewer](../../_roles/cic/secretViewer.md) %}

#### cic.secretEditor {#cic-secreteditor}

{% include [cic.secretEditor](../../_roles/cic/secretEditor.md) %}

### Primitive roles {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}
