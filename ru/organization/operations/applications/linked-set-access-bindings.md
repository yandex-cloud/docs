---
title: Как предоставить доступ к приложению-ссылке в {{ org-full-name }}
description: Из этой статьи вы узнаете, как настроить доступ к приложению-ссылке в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-set-access-bindings.md
    type: text/markdown
    title: Markdown version
---

# Настроить доступ к приложению-ссылке в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Чтобы предоставить доступ к [приложению-ссылке](../../concepts/applications/linked.md), назначьте [роли](../../../iam/concepts/access-control/roles.md) субъектам. [Узнайте](../../security/index.md#roles-list), какие роли действуют в сервисе, чтобы назначить нужные.

Управлять доступом к приложениям-ссылкам может пользователь, которому назначена [роль](../../security/index.md#organization-manager-admin) `organization-manager.admin` или выше.

Чтобы настроить доступ к приложению-ссылке:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  {% include [app-set-access-bindings-ui](../../../_includes/organization/app-set-access-bindings-ui.md) %}

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-get.md)
* [{#T}](./linked-deactivate-remove.md)