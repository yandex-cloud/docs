---
title: Как активировать и деактивировать политику использования аутентификаторов в {{ org-full-name }}
description: Следуя этой инструкции, вы сможете активировать и деактивировать политику использования аутентификаторов в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/authenticator-usage-policies/activate-deactivate.md
    type: text/markdown
    title: Markdown version
---

# Активировать и деактивировать политику использования аутентификаторов

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [auth-usage-policy-management-role](../../../_includes/organization/auth-usage-policy-management-role.md) %}

## Активируйте политику {#reactivate-policy}

Чтобы активировать неактивную [политику использования аутентификаторов](../../concepts/auth-security/authenticator-usage-policy.md):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В открывшемся списке политик использования [аутентификаторов](*authenticator_definition) в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **Активировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика использования аутентификаторов будет активирована и перейдет в статус `Active`, а к учетным записям пользователей, которые добавлены в политику, начнут применяться ее требования.

## Деактивируйте политику {#deactivate-policy}

Чтобы временно деактивировать политику использования аутентификаторов:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![shield](../../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** и перейдите на вкладку **Политики использования аутентификаторов**.
  1. В открывшемся списке политик использования аутентификаторов в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **Деактивировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика использования аутентификаторов будет деактивирована и перейдет в статус `Inactive`, а к учетным записям пользователей, которые добавлены в политику, перестанут применяться ее требования.

Если требуется временно вывести из-под действия политики только отдельных пользователей или группы, не деактивируя политику целиком, воспользуйтесь [исключениями политики использования аутентификаторов](./excluded-audience.md).

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/authenticator-usage-policy.md)
* [{#T}](../../concepts/mfa.md)
* [{#T}](./create-policy.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update-policy.md)
* [{#T}](./delete-policy.md)

[*authenticator_definition]: {% include [authenticator-definition](../../../_popups/identity-hub/authenticator-definition.md) %}