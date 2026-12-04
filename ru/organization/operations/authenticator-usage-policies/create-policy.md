---
title: Как создать политику использования аутентификаторов в {{ org-full-name }}
description: Следуя этой инструкции, вы сможете создать политику использования аутентификаторов в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/create-policy.md
    type: text/markdown
    title: Markdown version
---

# Создать политику использования аутентификаторов

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

[Политики использования аутентификаторов](../../concepts/auth-security/authenticator-usage-policy.md) дополняют политики MFA и политики аутентификации и позволяют задавать дополнительные ограничения в отношении [методов аутентификации](../../concepts/mfa.md#mfa-methods), которые доступны пользователям при регистрации, входе, самостоятельном сбросе пароля и прохождении усиленной проверки (_Step-up_).

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

{% note warning %}

{% include [mfa-related-policies-mutual-exclusion-warn](../../../_includes/organization/mfa-related-policies-mutual-exclusion-warn.md) %}

{% endnote %}

Чтобы создать политику использования [аутентификаторов](*authenticator_definition):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. Нажмите кнопку ![plus](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud_org.organization.security-settings.mfa-policies-create-policy-action }}** и в открывшемся окне:

      1. В поле **Имя** задайте [имя](*name) политики.
      1. (Опционально) В поле **Описание** задайте произвольное описание политики.
      1. (Опционально) Отключите опцию **Политика активна**, чтобы при создании политика была деактивирована.
      
          Позднее вы сможете [активировать](./activate-deactivate.md#reactivate-policy) ее в любой момент.
      1. В поле **Приоритет** задайте [приоритет](../../concepts/auth-security/authenticator-usage-policy.md#priority) политики в формате числа от `0` (минимальный приоритет) до `1000` (максимальный приоритет).

          {% include [auth-usage-policy-priority-unique-notice](../../../_includes/organization/auth-usage-policy-priority-unique-notice.md) %}

      1. В блоке **Разрешённые методы аутентификации** выберите методы аутентификации, которые будет разрешать политика:

          {% include [mfa-standard-list](../../../_includes/organization/mfa-standard-list.md) %}

      1. (Опционально) Если политика разрешает использование метода аутентификации FIDO2, в блоке **Расширенные настройки FIDO2** задайте дополнительные настройки этого метода:

          {% include [auth-usage-policy-fido2-params](../../../_includes/organization/auth-usage-policy-fido2-params.md) %}

  1. Нажмите кнопку **Создать**.

{% endlist %}

{% include [auth-usage-policy-add-users-notice](../../../_includes/organization/auth-usage-policy-add-users-notice.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update-policy.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete-policy.md)

[*name]: {% include [name-format](../../../_popups/name-format-general.md) %}

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}