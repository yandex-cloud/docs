---
title: Управлять исключениями политики использования аутентификаторов в {{ org-full-name }}
description: Из этой инструкции вы узнаете, как управлять исключениями политики использования аутентификаторов в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/excluded-audience.md
    type: text/markdown
    title: Markdown version
---

# Управлять исключениями политики использования аутентификаторов

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Вы можете исключать из [политики использования аутентификаторов](../../concepts/auth-security/authenticator-usage-policy.md) отдельных пользователей или группы, не удаляя их из самой политики.

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

Чтобы управлять исключениями политики использования [аутентификаторов](*authenticator_definition):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В появившемся списке выберите политику, в которой хотите управлять исключениями. В открывшемся окне:

      1. Перейдите на вкладку **Исключения**.
      1. Чтобы добавить пользователя или группу пользователей в список исключений:

          1. Нажмите кнопку ![person-plus](../../../_assets/console-icons/person-plus.svg) **Добавить исключение**.
          1. В открывшемся окне выберите нужного пользователя или группу пользователей.
          1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.
      1. Чтобы удалить пользователя или группу из списка исключений:
          1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить из исключений**.
          1. Подтвердите удаление.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./create-policy.md)
* [{#T}](./add-users.md)
* [{#T}](./update-policy.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete-policy.md)

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}