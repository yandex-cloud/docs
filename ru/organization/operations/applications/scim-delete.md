---
title: Как удалить SCIM-подключение в {{ org-full-name }}
description: Следуя данной инструкции, вы удалите SCIM-подключение в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/scim-delete.md
    type: text/markdown
    title: Markdown version
---

# Удалить SCIM-подключение


{% include [preview-tp](../../../_includes/preview-tp.md) %}


Перед удалением SCIM-подключения [деактивируйте синхронизацию](./scim-activate-deactivate.md#deactivate). Вместе с подключением удаляются параметры доступа к внешнему SCIM-серверу и настройки синхронизации.

{% include [scim-roles](../../../_includes/organization/scim-roles.md) %}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. Справа сверху нажмите **{{ ui-key.yacloud_org.common.more }}** ![chevron-down](../../../_assets/console-icons/chevron-down.svg) и выберите **{{ ui-key.yacloud_org.organization.apps.scimSync.i18n.ts.action_delete_4L3QL }}**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./scim-create.md)
* [{#T}](./scim-configure.md)
* [{#T}](./scim-activate-deactivate.md)
