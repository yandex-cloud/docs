---
title: Управлять исключениями политики входа в {{ org-full-name }}
description: Из этой инструкции вы узнаете, как управлять исключениями политики входа в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/sign-in-policies/excluded-audience.md
    type: text/markdown
    title: Markdown version
---

# Управлять исключениями политики входа

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Вы можете исключать из [политики входа](../../concepts/auth-security/passwordless.md#sign-in-policies) отдельных пользователей или группы, не удаляя их из самой политики.

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

Чтобы управлять исключениями политики входа:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная политика входа.
  1. Перейдите на вкладку **Политики входа** и выберите нужную политику. В открывшемся окне:

      1. Перейдите на вкладку **Исключения**.
      1. Чтобы добавить пользователя или группу пользователей в список исключений:

          1. Нажмите кнопку ![person-plus](../../../_assets/console-icons/person-plus.svg) **Добавить пользователей**.
          1. В открывшемся окне выберите нужного пользователя или группу пользователей.
          1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.
      1. Чтобы удалить пользователя или группу из списка исключений:
          1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить из исключений**.
          1. Подтвердите удаление.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./create.md)
* [{#T}](./add-users.md)
* [{#T}](./update.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete.md)