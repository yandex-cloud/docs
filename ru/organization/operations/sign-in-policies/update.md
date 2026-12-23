---
title: Как изменить политику входа в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете изменить политику входа, которая позволяет настраивать беспарольный вход для локальных пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/sign-in-policies/update.md
    type: text/markdown
    title: Markdown version
---

# Изменить политику входа

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

Чтобы изменить [политику входа](../../concepts/auth-security/passwordless.md#sign-in-policies):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная политика входа.
  1. Перейдите на вкладку **Политики входа** и выберите нужную политику.
  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}** и в открывшемся окне:

      1. В поле **{{ ui-key.yacloud.common.name }}** измените имя политики.
      1. В поле **{{ ui-key.yacloud.common.description }}** задайте произвольное описание политики.
      1. {% include [sign-in-policy-methods-console-step](../../../_includes/organization/sign-in-policy-methods-console-step.md) %}
      1. {% include [sign-in-policy-priority-console-step](../../../_includes/organization/sign-in-policy-priority-console-step.md) %}
      1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

{% note info %}

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

{% endnote %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./create.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete.md)