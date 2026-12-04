---
title: Применить политику использования аутентификаторов к пользователям в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете добавить пользователей и группы в политику использования аутентификаторов в {{ org-full-name }} и удалить их из нее.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/add-users.md
    type: text/markdown
    title: Markdown version
---

# Применить политику использования аутентификаторов к пользователям

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Чтобы [политика использования аутентификаторов](../../concepts/auth-security/authenticator-usage-policy.md) применялась к определенным учетным записям пользователей, в нее требуется явно добавить нужных пользователей или [группы](../../concepts/groups.md), в которые входят эти пользователи.

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

Чтобы применить политику использования [аутентификаторов](*authenticator_definition) к пользователям:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В появившемся списке выберите политику, в которой вы хотите изменить состав пользователей. В открывшемся окне:

      1. Перейдите на вкладку **Пользователи и группы**.
      1. Чтобы добавить в политику нового пользователя или группу:

          1. Нажмите кнопку ![person-plus](../../../_assets/console-icons/person-plus.svg) **Добавить пользователей**.
          1. В открывшемся окне выберите нужного пользователя или группу пользователей.
          1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.
      1. Чтобы удалить из политики пользователя или группу:
          1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить из политики**.
          1. Подтвердите удаление.

{% endlist %}

{% include [auth-usage-policy-acc-type-notice](../../../_includes/organization/auth-usage-policy-acc-type-notice.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./create-policy.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update-policy.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete-policy.md)

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}