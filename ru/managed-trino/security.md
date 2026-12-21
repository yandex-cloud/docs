---
title: Управление доступом в {{ mtr-full-name }}
description: Управление доступом в сервисе по созданию и управлению кластерами {{ TR }}. В разделе описано, на какие ресурсы можно назначить роль, какие роли действуют в сервисе, какие роли необходимы для того или иного действия.
alternate:
  - href: ru/managed-trino/security.md
    type: text/markdown
    title: Markdown version
---

# Управление доступом к {{ mtr-name }}


В этом разделе вы узнаете:

* [на какие ресурсы можно назначить роль](#resources);
* [какие роли действуют в сервисе](#roles-list);
* [какие роли необходимы](#required-roles) для того или иного действия.

Для использования сервиса необходимо аутентифицироваться в консоли управления с [аккаунтом на Яндексе](../iam/concepts/users/accounts.md#passport), [федеративным](../iam/concepts/users/accounts.md#saml-federation) или [локальным](../iam/concepts/users/accounts.md#local) аккаунтом.

{% include [about-access-management](../_includes/iam/about-access-management.md) %}

Назначать роли на ресурс могут пользователи, у которых на этот ресурс есть роль `managed-trino.admin` или одна из следующих ролей:

{% include [roles-list](../_includes/iam/roles-list.md) %}

## На какие ресурсы можно назначить роль {#resources}

{% include [basic-resources](../_includes/iam/basic-resources-for-access-control.md) %}

Чтобы разрешить доступ к ресурсам сервиса {{ mtr-name }} (кластеры, учетные записи), назначьте пользователю нужные роли на каталог, облако или организацию, в которых содержатся эти ресурсы.

В [консоли управления]({{ link-console-main }}), через [CLI](../cli/quickstart.md) или [API](./api-ref/authentication.md) роль также можно назначить на отдельный кластер.

## Какие роли действуют в сервисе {#roles-list}

Ниже перечислены все роли, которые учитываются при проверке прав доступа в сервисе.

{% include [roles-managed-trino](../_mermaid/roles/managed-trino.md) %}

### Сервисные роли {#service-roles}

#### managed-trino.auditor {#managed-trino-auditor}

{% include [managed-trino.auditor](../_roles/managed-trino/auditor.md) %}

#### managed-trino.viewer {#managed-trino-viewer}

{% include [managed-trino.viewer](../_roles/managed-trino/viewer.md) %}

#### managed-trino.user {#managed-trino-user}

{% include [managed-trino.user](../_roles/managed-trino/user.md) %}


#### managed-trino.operator {#managed-trino-operator}

{% include [managed-trino.operator](../_roles/managed-trino/operator.md) %}


#### managed-trino.editor {#managed-trino-editor}

{% include [managed-trino.editor](../_roles/managed-trino/editor.md) %}

#### managed-trino.admin {#managed-trino-admin}

{% include [managed-trino.admin](../_roles/managed-trino/admin.md) %}

#### managed-trino.maintenanceTask.viewer {#managed-trino-maintenanceTask-viewer}

{% include [managed-trino.maintenanceTask.viewer](../_roles/managed-trino/maintenanceTask/viewer.md) %}

#### managed-trino.maintenanceTask.editor {#managed-trino-maintenanceTask-editor}

{% include [managed-trino.maintenanceTask.editor](../_roles/managed-trino/maintenanceTask/editor.md) %}

#### managed-trino.integrationProvider {#managed-trino-integrationProvider}

{% include [managed-trino.integrationProvider](../_roles/managed-trino/integrationProvider.md) %}

### Примитивные роли {#primitive-roles}

{% include [roles-primitive](../_includes/roles-primitive.md) %}

{% include [primitive-roles-footnote](../_includes/primitive-roles-footnote.md) %}

## Какие роли необходимы {#required-roles}

Чтобы выполнять запросы к {{ TR }} и использовать его веб-интерфейс, необходима роль [managed-trino.user](#managed-trino-user) на кластер или на каталог, в котором он находится.

Чтобы просматривать информацию о кластерах, назначенных правах доступа, заданиях на техническое обслуживание и квотах сервиса, достаточно роли [managed-trino.viewer](#managed-trino-viewer) на соответствующие ресурсы.

Чтобы [просматривать логи кластера](operations/cluster-logs.md) в {{ monium-name }}, назначьте пользователю роль [monium.logs.reader](../monium/security/index.md#monium-logs-reader) на каталог, в котором находится кластер.

Чтобы создать кластер {{ mtr-name }}, нужна роль [managed-trino.editor](#managed-trino-editor) на каталог, а также роли [{{ roles-vpc-user }}](../vpc/security/index.md#vpc-user) для работы с сетью и [iam.serviceAccounts.user](../iam/security/index.md#iam-serviceAccounts-user) для привязки сервисного аккаунта.

Сервисному аккаунту кластера назначьте роль [managed-trino.integrationProvider](#managed-trino-integrationProvider) на каталог {{ yandex-cloud }}, в котором находится кластер. Она позволяет кластеру отправлять метрики и логи в {{ monium-name }}. Дополнительные роли зависят от [интеграций кластера](concepts/impersonation.md).

Чтобы [создавать](operations/catalog-create.md#roles), [изменять](operations/catalog-update.md) и [удалять](operations/catalog-delete.md) каталоги {{ TR }} в существующем кластере, назначьте пользователю роль [managed-trino.editor](#managed-trino-editor) на кластер или на каталог {{ yandex-cloud }}, в котором он находится.

Вы всегда можете назначить роль, которая дает более широкие разрешения. Например, назначить `managed-trino.admin` вместо `managed-trino.editor`.

## Что дальше {#whats-next}

* [Как назначить роль](../iam/operations/roles/grant.md).
* [Как отозвать роль](../iam/operations/roles/revoke.md).
* [Подробнее об управлении доступом в {{ yandex-cloud }}](../iam/concepts/access-control/index.md).
* [Подробнее о наследовании ролей](../resource-manager/concepts/resources-hierarchy.md#access-rights-inheritance).

