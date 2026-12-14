---
title: Как создать SCIM-подключение в {{ org-full-name }}
description: Следуя данной инструкции, вы создадите SCIM-подключение в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/scim-create.md
    type: text/markdown
    title: Markdown version
---

# Настроить SCIM-подключение


{% include [preview-tp](../../../_includes/preview-tp.md) %}


С помощью протокола [SCIM](../../concepts/applications/scim.md) вы можете настроить автоматическую синхронизацию данных пользователей и групп из {{ org-full-name }} с данными на стороне поставщика услуг.

{% include [scim-roles](../../../_includes/organization/scim-roles.md) %}

## Создать подключение {#create}

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. Укажите URL SCIM-сервера и API-ключ (токен) для доступа к нему.
  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

  После создания подключения синхронизация неактивна. [Настройте параметры синхронизации](./scim-configure.md) и [активируйте синхронизацию](./scim-activate-deactivate.md#activate).

{% endlist %}

## Редактировать подключение {#update}

Перед редактированием SCIM-подключения [деактивируйте синхронизацию](./scim-activate-deactivate.md#deactivate), если она активна или приостановлена.

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.apps.AppPageLayout.scim }}**.
  1. В блоке **Подключение** нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В открывшемся окне введите новый URL SCIM-сервера и API-ключ (токен) для доступа к нему.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./scim-configure.md)
* [{#T}](./scim-activate-deactivate.md)
* [{#T}](./scim-delete.md)
