---
title: Применить политику входа к пользователям в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете добавить пользователей и группы в политику входа в {{ org-full-name }} и удалить их из нее.
alternate:
  - href: ru/organization/operations/sign-in-policies/add-users.md
    type: text/markdown
    title: Markdown version
---

# Применить политику входа к пользователям

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

Чтобы [политика входа](../../concepts/auth-security/passwordless.md#sign-in-policies) применялась к определенным учетным записям пользователей, в нее требуется явно добавить нужных пользователей или группы, в которые входят эти пользователи.

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

Чтобы применить политику входа к пользователям:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная политика входа.
  1. Перейдите на вкладку **Политики входа** и выберите нужную политику. В открывшемся окне:

      1. Перейдите на вкладку **Пользователи и группы**.
      1. Чтобы добавить в политику нового пользователя или группу:

          1. Нажмите кнопку ![person-plus](../../../_assets/console-icons/person-plus.svg) **Добавить пользователей**.
          1. В открывшемся окне выберите нужного пользователя или группу пользователей.
          1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.
      1. Чтобы удалить из политики пользователя или группу:
          1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить из политики**.
          1. Подтвердите удаление.

{% endlist %}


#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./create.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete.md)