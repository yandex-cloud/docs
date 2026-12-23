---
title: Как создать политику входа в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете создать политику входа, которая позволит настроить беспарольный вход для локальных пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/sign-in-policies/create.md
    type: text/markdown
    title: Markdown version
---

# Создать политику входа

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

[Политики входа](../../concepts/auth-security/passwordless.md#sign-in-policies) управляют методами входа, которые доступны локальным пользователям, и позволяют настраивать [беспарольный вход](../../concepts/auth-security/passwordless.md). 

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

Чтобы создать политику входа:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором вы хотите создать политику входа.
  1. Перейдите на вкладку **Политики входа** и нажмите кнопку ![plus](../../../_assets/console-icons/plus.svg) **Создать политику**. В открывшемся окне:

      1. Задайте **{{ ui-key.yacloud.common.name }}** политики.
      1. (Опционально) В поле **{{ ui-key.yacloud.common.description }}** задайте произвольное описание политики.
      1. {% include [sign-in-policy-methods-console-step](../../../_includes/organization/sign-in-policy-methods-console-step.md) %}
      1. {% include [sign-in-policy-priority-console-step](../../../_includes/organization/sign-in-policy-priority-console-step.md) %}
      1. Нажмите кнопку **Создать политику**.

{% endlist %}

{% include [auth-usage-policy-add-users-notice](../../../_includes/organization/sign-in-policy-add-users-notice.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete.md)