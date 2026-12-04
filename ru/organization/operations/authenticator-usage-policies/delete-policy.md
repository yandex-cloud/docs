---
title: Как удалить политику использования аутентификаторов в {{ org-full-name }}
description: Следуя этой инструкции, вы сможете удалить политику использования аутентификаторов в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/delete-policy.md
    type: text/markdown
    title: Markdown version
---

# Удалить политику использования аутентификаторов

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

Чтобы удалить [политику использования аутентификаторов](../../concepts/auth-security/authenticator-usage-policy.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В открывшемся списке политик использования [аутентификаторов](*authenticator_definition) в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud_org.common.delete }}**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./create-policy.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update-policy.md)
* [{#T}](./activate-deactivate.md)

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}