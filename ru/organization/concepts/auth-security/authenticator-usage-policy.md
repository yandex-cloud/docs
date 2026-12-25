---
title: Политики использования аутентификаторов в {{ org-full-name }}
description: Политики использования аутентификаторов позволяют запрещать или ограничивать использование определенных методов аутентификации при доступе пользователей {{ org-full-name }} к приложениям.
alternate:
  - href: ru/organization/concepts/auth-security/authenticator-usage-policy.md
    type: text/markdown
    title: Markdown version
---

# Политики использования аутентификаторов в {{ org-full-name }}

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

_Политики использования аутентификаторов_ дополняют [политики MFA](./mfa-policy.md) и [политики аутентификации](../authentication-policy.md) и позволяют задавать дополнительные ограничения в отношении [методов аутентификации](../mfa.md#mfa-methods), которые доступны пользователям.

Для работы политики использования [аутентификаторов](*authenticator_definition) в отношении пользователя необходима активная политика MFA, которая действует в отношении того же пользователя. Политики использования аутентификаторов применяются ко всем сценариям использования [MFA](../mfa.md): регистрация, вход, самостоятельный сброс пароля и прохождение усиленной проверки (_Step-up_).

[Ограничения](#scope), заданные в политиках использования аутентификаторов, применяются к тем методам аутентификации, которые разрешены пользователям настройками политик MFA и политик аутентификации (разные типы политик применяются с логикой `И`). Если политик использования аутентификаторов нет, к сценариям использования MFA применяются требования, которые заданы в политиках MFA и политиках аутентификации.

При [беспарольном входе](./passwordless.md) локальные пользователи могут использовать только те модели аутентификаторов FIDO2, которые разрешены политикой использования аутентификаторов.

{% note warning %}

Будьте внимательны при настройке разных типов политик: сочетание в них взаимоисключающих настроек методов аутентификации может привести к невозможности аутентификации пользователей.

{% endnote %}

[Создать](../../operations/authenticator-usage-policies/create-policy.md) политику использования аутентификаторов можно в интерфейсе [{{ org-full-name }}]({{ link-org-cloud-center }}) в {{ cloud-center }}.

Чтобы политика использования аутентификаторов применялась к определенным учетным записям пользователей, в нее требуется [явно добавить](../../operations/authenticator-usage-policies/add-users.md) нужных пользователей или [группы](../groups.md), в которые входят эти пользователи. При необходимости отдельных пользователей или группы можно [исключить из действия политики](../../operations/authenticator-usage-policies/excluded-audience.md), не удаляя их из самой политики.

{% include [auth-usage-policy-acc-type-notice](../../../_includes/organization/auth-usage-policy-acc-type-notice.md) %}

Политика использования аутентификаторов может находиться в активном (`Active`) или неактивном (`Inactive`) статусе.

Активную политику можно временно [деактивировать](../../operations/authenticator-usage-policies/activate-deactivate.md#deactivate-policy), в результате чего она перейдет в статус `Inactive`, а к пользовательским аккаунтам, которые добавлены в политику, перестанут применяться требования этой политики. Неактивную политику можно повторно [активировать](../../operations/authenticator-usage-policies/activate-deactivate.md#reactivate-policy), и ее требования вновь начнут применяться к добавленным пользовательским аккаунтам.

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

## Область действия политики {#scope}

Политика использования аутентификаторов позволяет устанавливать запрет на использование одного или нескольких из следующих методов аутентификации:

{% include [mfa-standard-list](../../../_includes/organization/mfa-standard-list.md) %}

### Дополнительные требования к аутентификации по методу FIDO2 {#fido2-requirements}

В дополнение к запрету на использование определенных методов аутентификации политика использования аутентификаторов позволяет задавать следующие дополнительные настройки аутентификации по методу FIDO2 (WebAuthn):

{% include [auth-usage-policy-fido2-params](../../../_includes/organization/auth-usage-policy-fido2-params.md) %}

## Приоритет политики {#priority}

Если пользователь добавлен одновременно в несколько политик использования аутентификаторов, к его аккаунту будет применяться политика с наивысшим приоритетом.

Приоритет задается в виде числа от `0` (минимальный приоритет) до `1000` (максимальный приоритет). Создать две политики с одинаковым значением приоритета в пределах одной [организации](../organization.md) невозможно.

#### Полезные ссылки {#see-also}

* [{#T}](../mfa.md)
* [{#T}](./mfa-policy.md)
* [{#T}](../authentication-policy.md)
* [{#T}](./passwordless.md)
* [{#T}](../../operations/authenticator-usage-policies/create-policy.md)
* [{#T}](../../operations/authenticator-usage-policies/add-users.md)
* [{#T}](../../operations/authenticator-usage-policies/excluded-audience.md)
* [{#T}](../../operations/authenticator-usage-policies/update-policy.md)
* [{#T}](../../operations/authenticator-usage-policies/activate-deactivate.md)
* [{#T}](../../operations/authenticator-usage-policies/delete-policy.md)

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}
