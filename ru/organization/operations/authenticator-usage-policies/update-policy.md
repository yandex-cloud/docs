---
title: Как изменить политику использования аутентификаторов в {{ org-full-name }}
description: Следуя этой инструкции, вы сможете изменить политику использования аутентификаторов в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/update-policy.md
    type: text/markdown
    title: Markdown version
---

# Изменить политику использования аутентификаторов

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

{% note warning %}

{% include [mfa-related-policies-mutual-exclusion-warn](../../../_includes/organization/mfa-related-policies-mutual-exclusion-warn.md) %}

{% endnote %}

Чтобы изменить политику использования [аутентификаторов](*authenticator_definition):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В открывшемся списке политик использования аутентификаторов в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**. В открывшемся окне:

      1. (Опционально) В поле **Имя** задайте новое [имя](*name) политики.
      1. (Опционально) В поле **Описание** задайте произвольное описание политики.
      1. (Опционально) Включите или отключите опцию **Политика активна**, чтобы соответственно активировать или деактивировать политику.
      1. (Опционально) В поле **Приоритет** измените [приоритет](../../concepts/auth-security/authenticator-usage-policy.md#priority) политики в формате числа от `0` (минимальный приоритет) до `1000` (максимальный приоритет).

          {% include [auth-usage-policy-priority-unique-notice](../../../_includes/organization/auth-usage-policy-priority-unique-notice.md) %}

      1. (Опционально) В блоке **Разрешённые методы аутентификации** измените методы аутентификации, которые будет разрешать политика:

          {% include [mfa-standard-list](../../../_includes/organization/mfa-standard-list.md) %}

      1. (Опционально) Если политика разрешает использование метода аутентификации FIDO2, в блоке **Расширенные настройки FIDO2** задайте дополнительные настройки этого метода:

          {% include [auth-usage-policy-fido2-params](../../../_includes/organization/auth-usage-policy-fido2-params.md) %}

  1. Нажмите кнопку **Сохранить**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./create-policy.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./activate-deactivate.md)
* [{#T}](./delete-policy.md)

[*name]: {% include [name-format](../../../_popups/name-format-general.md) %}

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}