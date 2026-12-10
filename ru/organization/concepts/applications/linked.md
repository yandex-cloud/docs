---
title: Приложения-ссылки в {{ org-full-name }}
description: В {{ org-full-name }} вы можете создавать приложения-ссылки и добавлять их для удобства пользователей в раздел Приложения на портале Мой аккаунт.
alternate:
  - href: ru/organization/concepts/applications/linked.md
    type: text/markdown
    title: Markdown version
---

# Приложения-ссылки

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

С помощью _приложений-ссылок_ в {{ org-full-name }} администратор [организации](../organization.md) может добавлять ссылки на важные корпоративные ресурсы в [раздел «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}»]({{ link-my-account }}apps) на портале «Мой аккаунт» пользователей.

Для этого нужные пользователи или [группы пользователей](../groups.md) должны быть явно [добавлены](../../operations/applications/linked-create.md#users-and-groups) в приложение-ссылку, а в настройках приложения должна быть включена опция **Видимость приложения**.

Приложения-ссылки не реализуют [технологии единого входа](../../../glossary/sso.md) (SSO) и нужны, чтобы доступные пользователям ресурсы всегда были у них под рукой на [портале «Мой аккаунт»](../my-account.md).

{% include [linked-app-management-role](../../../_includes/organization/linked-app-management-role.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../operations/applications/linked-create.md)
* [{#T}](../../operations/applications/linked-update.md)
* [{#T}](../../operations/applications/linked-set-access-bindings.md)
* [{#T}](../../operations/applications/linked-get.md)
* [{#T}](../../operations/applications/linked-deactivate-remove.md)