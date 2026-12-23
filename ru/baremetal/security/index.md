---
alternate:
  - href: ru/baremetal/security/index.md
    type: text/markdown
    title: Markdown version
---
# Управление доступом в {{ baremetal-full-name }}

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

Чтобы разрешить доступ к ресурсам сервиса {{ baremetal-name }}, назначьте аккаунту на Яндексе, [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), [федеративным](../../iam/concepts/users/accounts.md#saml-federation) или [локальным](../../iam/concepts/users/accounts.md#local) пользователям, [группе пользователей](../../organization/operations/manage-groups.md), [системной группе](../../iam/concepts/access-control/system-group.md) или [публичной группе](../../iam/concepts/access-control/public-group.md) нужные роли из приведенного ниже списка. На данный момент роль может быть назначена только на родительский ресурс (каталог или облако), роли которого наследуются вложенными ресурсами.

Подробнее о наследовании ролей читайте в разделе [Наследование прав доступа](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) документации сервиса {{ resmgr-name }}.

## Какие роли действуют в сервисе {#roles-list}

Для управления правами доступа в {{ baremetal-name }} можно использовать как сервисные, так и примитивные роли.

{% include [baremetal](../../_mermaid/roles/baremetal.md) %}

### Сервисные роли {#service-roles}

#### baremetal.auditor {#baremetal-auditor}

{% include [baremetal-auditor](../../_roles/baremetal/auditor.md) %}

#### baremetal.viewer {#baremetal-viewer}

{% include [baremetal-viewer](../../_roles/baremetal/viewer.md) %}

#### baremetal.user {#baremetal-user}

{% include [baremetal-user](../../_roles/baremetal/user.md) %}

#### baremetal.operator {#baremetal-operator}

{% include [baremetal-operator](../../_roles/baremetal/operator.md) %}

#### baremetal.editor {#baremetal-editor}

{% include [baremetal-editor](../../_roles/baremetal/editor.md) %}

{% note info %}

Роль `baremetal.editor` включает разрешения роли [backup.user](../../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [{{ backup-full-name }}](../../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

#### baremetal.admin {#baremetal-admin}

{% include [baremetal-admin](../../_roles/baremetal/admin.md) %}

{% note info %}

Роль `baremetal.admin` включает разрешения роли [backup.user](../../backup/security/index.md#backup-user), позволяющие подключать серверы к сервису [{{ backup-full-name }}](../../backup/index.yaml), а также привязывать и отвязывать их от [политик резервного копирования](../../backup/concepts/policy.md).

{% include [denyActivation-iam-policy-pre-notice](../../_includes/backup/denyActivation-iam-policy-pre-notice.md) %}

{% endnote %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Полезные ссылки {#see-also}

[Структура ресурсов {{ yandex-cloud }}](../../resource-manager/concepts/resources-hierarchy.md)
