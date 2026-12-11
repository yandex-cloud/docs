---
title: Как скрыть информацию о членах организации {{ org-full-name }}
description: Следуя данной инструкции, вы узнаете, как запретить пользователям организации просматривать информацию о других членах этой организации.
alternate:
  - href: ru/organization/operations/hide-user-info.md
    type: text/markdown
    title: Markdown version
---

# Запретить пользователям просматривать информацию о членах организации

{% note info %}

Вы можете запретить просмотр списка пользователей организации с помощью [политики авторизации](../../iam/concepts/access-control/access-policies.md) `organization.denyUserListing`, назначенной на [организацию](../concepts/organization.md).

{% endnote %}

По умолчанию все пользователи организации {{ org-full-name }} могут просматривать информацию о всех остальных пользователях этой же организации. Вы можете ограничить эту возможность, разрешив просмотр информации только отдельным пользователям. Ограничение видимости пользователей будет работать только внутри {{ yandex-cloud }}. Во внешних сервисах это ограничение действовать не будет.

Прежде чем запрещать доступ к информации о членах организации, [выдайте](./add-role.md) такой доступ тем пользователям, которым он необходим.

{% cut "Роли, позволяющие пользователю просматривать информацию о членах организации:" %}

* `auditor`
* `viewer`
* `editor`
* `admin`
* `organization-manager.users.viewer`
* `organization-manager.groups.memberAdmin`
* `organization-manager.federations.userAdmin`
* `organization-manager.viewer`
* `organization-manager.admin`
* `organization-manager.organizations.owner`

{% endcut %}

{% note alert %}

В целях безопасности при назначении пользователям ролей руководствуйтесь [принципом минимальных привилегий](../../security/domains/iam-checklist.md#resources-and-roles): назначайте роли с минимальным набором разрешений, позволяющим выполнять только необходимые операции.

{% endnote %}


Чтобы запретить пользователям просматривать информацию о других членах организации:

{% list tabs group=instructions %}

- Интерфейс {{ cloud-center }} {#cloud-center}

  1. Войдите в [{{ cloud-center }}]({{ cloud-center-link }}) с учетной записью администратора или владельца организации.

      При необходимости [переключитесь](./manage-organizations.md#switch-to-another-org) на нужную организацию или федерацию.

  1. В верхней части экрана выберите **Security**.

  1. На панели слева выберите ![sliders](../../_assets/console-icons/sliders.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}**.

  1. Перейдите на вкладку **{{ ui-key.yacloud_org.organization.security-settings.SecuritySettingsPageLayout.tab_other_kJgk8 }}**.

  1. В блоке **{{ ui-key.yacloud_org.organization.security-settings.OtherSecuritySettingsForm.title_users-list-visibility_ftTaP }}** включите опцию **{{ ui-key.yacloud_org.organization.security-settings.OtherSecuritySettingsForm.title_hide-users-list_9eW2W }}**.

      Чтобы вернуть пользователям возможность просматривать информацию о других пользователях этой организации, отключите эту опцию.

{% endlist %}
