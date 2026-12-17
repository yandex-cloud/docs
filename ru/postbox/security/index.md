---
title: Управление доступом в {{ postbox-full-name }}
description: Управление доступом в сервисе для отправки почтовых сообщений {{ postbox-full-name }}. Чтобы разрешить доступ к ресурсам сервиса {{ postbox-full-name }}, назначьте пользователю нужные роли из приведенного списка.
alternate:
  - href: ru/postbox/security/index.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом в {{ postbox-full-name }}

{% include [operate-via-roles-paragraph](../../_includes/iam/operate-via-roles-paragraph.md) %}

Чтобы разрешить доступ к ресурсам сервиса {{ postbox-name }}, назначьте аккаунту на Яндексе, [сервисному аккаунту](../../iam/concepts/users/service-accounts.md), [федеративным](../../iam/concepts/users/accounts.md#saml-federation) или [локальным](../../iam/concepts/users/accounts.md#local) пользователям, [группе пользователей](../../organization/operations/manage-groups.md), [системной группе](../../iam/concepts/access-control/system-group.md) или [публичной группе](../../iam/concepts/access-control/public-group.md) нужные роли из приведенного ниже списка. На данный момент роль может быть назначена только на родительский ресурс (каталог или облако), роли которого наследуются вложенными ресурсами.

Подробнее о наследовании ролей читайте в разделе [Наследование прав доступа](../../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance) документации сервиса {{ resmgr-name }}.

С помощью [политики авторизации](../../iam/concepts/access-control/access-policies.md#postbox-identities-restrictNetworkAccess) `postbox.identities.restrictNetworkAccess` вы можете разрешить [отправку писем](../operations/send-email.md) только с определенных, заданных явно IP-адресов. Политика авторизации создается на уровне [каталога](*folders), [облака](*clouds) или [организации](*organizations) и запрещает отправку писем с любых IP-адресов, не входящих в заданный список. Подробнее читайте в разделе [{#T}](../../iam/concepts/access-control/access-policies.md).

## Какие роли действуют в сервисе {#roles-list}

Для управления правами доступа в {{ postbox-name }} можно использовать как сервисные, так и примитивные роли.

{% include [postbox](../../_mermaid/roles/postbox.md) %}

### Сервисные роли {#service-roles}

#### postbox.sender {#postbox-sender}

{% include [postbox.sender](../../_roles/postbox/sender.md) %}

#### postbox.auditor {#postbox-auditor}

{% include [postbox.auditor](../../_roles/postbox/auditor.md) %}

#### postbox.viewer {#postbox-viewer}

{% include [postbox.viewer](../../_roles/postbox/viewer.md) %}

#### postbox.editor {#postbox-editor}

{% include [postbox.editor](../../_roles/postbox/editor.md) %}

#### postbox.messages.reader {#postbox-messages-reader}

{% include [postbox.messages.reader](../../_roles/postbox/messages/reader.md) %}

#### postbox.statistics.reader {#postbox-statistics-reader}

{% include [postbox.statistics.reader](../../_roles/postbox/statistics/reader.md) %}

#### postbox.suppressedDestinations.moderator {#postbox-suppressedDestinations-moderator}

{% include [postbox.suppressedDestinations.moderator](../../_roles/postbox/suppressedDestinations/moderator.md) %}

#### postbox.admin {#postbox-admin}

{% include [postbox.admin](../../_roles/postbox/admin.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../../_includes/primitive-roles-footnote.md) %}

## Полезные ссылки {#see-also}

[Структура ресурсов {{ yandex-cloud }}](../../resource-manager/concepts/resources-hierarchy.md)

[*folders]: {% include [folder-definition](../../_popups/resource-manager/folder-definition.md) %}

[*clouds]: {% include [cloud-definition](../../_popups/resource-manager/cloud-definition.md) %}

[*organizations]: {% include [organization-definition](../../_popups/identity-hub/organization-definition.md) %}
