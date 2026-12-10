---
title: Как деактивировать или удалить приложение-ссылку в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете деактивировать, повторно активировать и удалить приложение-ссылку в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/applications/linked-deactivate-remove.md
    type: text/markdown
    title: Markdown version
---

# Деактивировать и удалить приложение-ссылку в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [linked-app-management-role](../../../_includes/organization/linked-app-management-role.md) %}

## Деактивируйте приложение {#deactivate}

Чтобы деактивировать [приложение-ссылку](../../concepts/applications/linked.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите деактивировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **{{ ui-key.yacloud_org.action.applications.components.action_deactivate }}**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет деактивировано (перейдет в статус `Suspended`) и исчезнет у пользователей из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на [портале «Мой аккаунт»](../../concepts/my-account.md).

## Активируйте приложение {#reactivate}

Чтобы активировать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите активировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **{{ ui-key.yacloud_org.action.applications.components.action_activate }}**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет активировано (перейдет в статус `Active`) и появится у добавленных пользователей в разделе «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на [портале «Мой аккаунт»](../../concepts/my-account.md), если для этого приложения включена опция **Видимость приложения**.

## Удалите приложение {#delete}

Чтобы удалить приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **{{ ui-key.yacloud_org.pages.apps }}**.
  1. В строке с приложением-ссылкой, которое вы хотите удалить, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет деактивировано и исчезнет у пользователей из раздела «{{ ui-key.yacloud_org.center-layout.MyAccountLayout.apps_kv3qN }}» на [портале «Мой аккаунт»](../../concepts/my-account.md).

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/applications/linked.md)
* [{#T}](./linked-create.md)
* [{#T}](./linked-update.md)
* [{#T}](./linked-set-access-bindings.md)
* [{#T}](./linked-get.md)