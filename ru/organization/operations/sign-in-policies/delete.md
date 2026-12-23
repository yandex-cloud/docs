---
title: Как удалить политику входа в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете удалить политику входа локальных пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/sign-in-policies/delete.md
    type: text/markdown
    title: Markdown version
---

# Удалить политику входа

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

Чтобы удалить [политику входа](../../concepts/auth-security/passwordless.md#sign-in-policies):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud_org.common.delete }}**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}

{% note info %}

Нельзя удалить единственную политику входа в [пуле пользователей](../../concepts/user-pools.md).

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

{% endnote %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./create.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update.md)
* [{#T}](./activate-deactivate.md)