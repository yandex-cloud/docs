---
title: Как получить информацию о приложении-ссылке в {{ org-full-name }}
description: Следуя данной инструкции, вы получите информацию о приложении-ссылке в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-get.md
    type: text/markdown
    title: Markdown version
---

# Получить информацию о приложении-ссылке в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Просматривать информацию о [приложениях-ссылках](../../concepts/applications/linked.md) может пользователь, которому назначена [роль](../../security/index.md#organization-manager-viewer) `organization-manager.viewer` или выше.

Чтобы получить информацию о приложении-ссылке:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением-ссылкой, о котором вы хотите получить информацию.

      {% include [find-app-console-filter-tip](../../../_includes/organization/find-app-console-filter-tip.md) %}

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-deactivate-remove.md)