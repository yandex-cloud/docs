---
title: Политики MFA в {{ org-full-name }}
description: Политики MFA позволяют настраивать требования многофакторной аутентификации, которые применяются к событиям аутентификации пользователей {{ org-full-name }} в приложениях.
alternate:
  - href: ru/organization/concepts/auth-security/mfa-policy.md
    type: text/markdown
    title: Markdown version
---

# Политики MFA в {{ org-full-name }}

Требования [многофакторной аутентификации](../mfa.md), которые действуют в отношении пользователей, настраиваются в _политиках MFA_ и включают в себя:
* Требования к [методам аутентификации](../mfa.md#mfa-methods), которые разрешено применять пользователю.

    {% note warning %}

    {% include [mfa-related-policies-mutual-exclusion-warn](../../../_includes/organization/mfa-related-policies-mutual-exclusion-warn.md) %}

    {% endnote %}

* Требования к количеству времени после регистрации, в течение которого пользователь должен настроить дополнительный метод аутентификации.

    {% include [mfa-create-policy-step5-ss1](../../../_includes/organization/mfa-create-policy-step5-ss1.md) %}

* Требования к периодичности повторной верификации пользователя с помощью дополнительного метода аутентификации.

    {% include [mfa-create-policy-step6-ss1](../../../_includes/organization/mfa-create-policy-step6-ss1.md) %}

Чтобы локальный пользователь мог зарегистрировать аутентификатор FIDO2 для [беспарольного входа](./passwordless.md), на пользователя должна распространяться активная политика MFA.

Кроме указанных требований, политика MFA также включает в себя настройки [самостоятельного сброса пароля](../sspr.md) пользователями. При этом опция самостоятельного сброса пароля для политик MFA по умолчанию отключена.

[Создать](../../operations/mfa/create-policy.md) политику MFA можно в интерфейсе [{{ org-full-name }}]({{ link-org-cloud-center }}) в {{ cloud-center }}, а также с помощью {{ yandex-cloud }} [CLI](../../../cli/index.yaml), [API](../../../api-design-guide/index.yaml) и [{{ TF }}](../../../terraform/index.yaml).

Чтобы политика MFA применялась к определенным учетным записям пользователей, в целевые группы политики требуется [явно добавить](../../operations/mfa/add-users.md) нужных пользователей или [группы](../groups.md), в которые входят эти пользователи. При необходимости отдельных пользователей или группы можно [исключить из действия политики](../../operations/mfa/excluded-audience.md), не удаляя их из целевых групп.

{% include [mfa-policy-applications-acc-type-notice](../../../_includes/organization/mfa-policy-applications-acc-type-notice.md) %}

Политика MFA может находиться в активном (`Active`) или неактивном (`Inactive`) статусе.

Активную политику можно временно [деактивировать](../../operations/mfa/deactivate-reactivate-policy.md#deactivate-policy), в результате чего она перейдет в статус `Inactive`, а к пользовательским аккаунтам, добавленным в целевые группы политики, перестанут применяться требования этой политики по использованию многофакторной аутентификации. Неактивную политику можно повторно [активировать](../../operations/mfa/deactivate-reactivate-policy.md#reactivate-policy), и ее требования вновь начнут применяться к добавленным пользовательским аккаунтам.

Если пользователь добавлен в целевые группы сразу нескольких политик MFA, к его аккаунту будут применяться наиболее строгие из заданных в этих политиках требований — как по методам аутентификации, так и по срокам и периодичности прохождения проверок дополнительного метода аутентификации.

Управлять политиками MFA может пользователь, которому назначена [роль](../../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

#### Полезные ссылки {#see-also}

* [{#T}](../mfa.md)
* [{#T}](./authenticator-usage-policy.md)
* [{#T}](../authentication-policy.md)
* [{#T}](./passwordless.md)
* [{#T}](../../operations/mfa/create-policy.md)
* [{#T}](../../operations/mfa/add-users.md)
* [{#T}](../../operations/mfa/excluded-audience.md)
* [{#T}](../../operations/mfa/update-policy.md)
* [{#T}](../../operations/mfa/deactivate-reactivate-policy.md)
* [{#T}](../../operations/mfa/delete-policy.md)
* [{#T}](../../operations/mfa/manage-verification.md)
