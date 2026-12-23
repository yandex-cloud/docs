---
title: Как активировать и деактивировать политику входа в {{ org-full-name }}
description: Следуя данной инструкции, вы сможете активировать и деактивировать политику входа, которая позволяет настраивать беспарольный вход для локальных пользователей в {{ org-full-name }}.
alternate:
  - href: ru/organization/operations/sign-in-policies/activate-deactivate.md
    type: text/markdown
    title: Markdown version
---

# Активировать и деактивировать политику входа

{% include [note-preview-by-request](../../../_includes/note-preview-by-request.md) %}

{% include [sign-in-policy-management-role](../../../_includes/organization/sign-in-policy-management-role.md) %}

## Активируйте политику {#reactivate-policy}

Чтобы активировать неактивную [политику входа](../../concepts/auth-security/passwordless.md#sign-in-policies):

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная неактивная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **Активировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика входа будет активирована и перейдет в статус `Active`, а к учетным записям пользователей, которые добавлены в политику, начнут применяться ее требования.

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

## Деактивируйте политику {#deactivate-policy}

Чтобы деактивировать активную политику входа:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в сервис [{{ org-full-name }}]({{ link-org-cloud-center }}).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **{{ ui-key.yacloud_org.pages.userpools }}** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная активная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **Деактивировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика входа будет деактивирована и перейдет в статус `Inactive`, а к учетным записям пользователей, которые добавлены в политику, перестанут применяться ее требования.

Если требуется временно вывести из-под действия политики только отдельных пользователей или группы, не деактивируя политику целиком, воспользуйтесь [исключениями политики входа](./excluded-audience.md).

{% include [sign-in-policy-necessary-for-auth-notice](../../../_includes/organization/sign-in-policy-necessary-for-auth-notice.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/auth-security/passwordless.md)
* [{#T}](./create.md)
* [{#T}](./add-users.md)
* [{#T}](./excluded-audience.md)
* [{#T}](./update.md)
* [{#T}](./delete.md)