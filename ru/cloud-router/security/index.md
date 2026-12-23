---
title: Управление доступом в {{ cr-full-name }}
description: Управление доступом в сервисе {{ cr-name }}. Чтобы разрешить доступ к ресурсам сервиса {{ cr-name }}, назначьте пользователю нужные роли из приведенного ниже списка. На данный момент роль может быть назначена только на родительский ресурс (каталог или облако).
noIndex: true
alternate:
  - href: ru/cloud-router/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ cr-name }}

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

Чтобы разрешить доступ к ресурсам сервиса {{ cr-name }}, назначьте аккаунту на Яндексе, [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), [федеративным](../../iam/concepts/users/accounts.md#saml-federation) или [локальным](../../iam/concepts/users/accounts.md#local) пользователям, [группе пользователей](../../organization/operations/manage-groups.md), [системной группе](../../iam/concepts/access-control/system-group.md) или [публичной группе](../../iam/concepts/access-control/public-group.md) нужные роли из приведенного ниже списка. На данный момент роль может быть [назначена](../../iam/operations/roles/grant.md) на родительский ресурс (каталог или облако) и на организацию.

{% include [about-access-management](../../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть одна из следующих ролей:

{% include [roles-list](../../_includes/iam/roles-list.md) %}

{% note info %}

Подробнее о наследовании ролей читайте в разделе [{#T}](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) документации сервиса {{ resmgr-full-name }}.

{% endnote %}

## Назначение ролей {#grant-roles}

Чтобы назначить пользователю роль на облако:

{% include [grant-role-console](../../_includes/grant-role-console.md) %}

Подробнее о назначении ролей в документации сервиса [{{ iam-full-name }}](../../iam/operations/roles/grant.md).

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../../_includes/iam/basic-resources-for-access-control.md) %}


## Какие роли действуют в сервисе {#roles-list}

Для управления доступом к ресурсам {{ cr-name }} можно использовать сервисные и примитивные роли.

{% include [cloud-router](../../_mermaid/roles/cloud-router.md) %}

### Сервисные роли {#service-roles}

#### cloud-router.auditor {#cloudrouter-auditor}

{% include [cloud-router.auditor](../../_roles/cloud-router/auditor.md) %}

#### cloud-router.viewer {#cloudrouter-viewer}

{% include [cloud-router.viewer](../../_roles/cloud-router/viewer.md) %}

#### cloud-router.prefixEditor {#cloudrouter-prefixEditor}

{% include [cloud-router.prefixEditor](../../_roles/cloud-router/prefixEditor.md) %}

#### cloud-router.policyEditor {#cloudrouter-policyEditor}

{% include [cloud-router.policyEditor](../../_roles/cloud-router/policyEditor.md) %}

#### cloud-router.editor {#cloudrouter-editor}

{% include [cloud-router.editor](../../_roles/cloud-router/editor.md) %}

#### cloud-router.admin {#cloudrouter-admin}

{% include [cloud-router.admin](../../_roles/cloud-router/admin.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}
