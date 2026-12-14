---
alternate:
  - href: ru/resource-manager/operations/cloud/notify.md
    type: text/markdown
    title: Markdown version
---
# Получение уведомлений сервисов в облаке

По умолчанию уведомления в облаке получают его владельцы — все пользователи с ролью `resource-manager.clouds.owner`.

{% note warning %}

Адрес почты, номер телефона и другие каналы для получения уведомлений каждый пользователь должен указать самостоятельно в [настройках аккаунта](../../../console/operations/update.md#notifications).

{% endnote %}

Чтобы пользователь получал уведомления от сервисов, добавьте его в список подписчиков на уведомления:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Откройте страницу [Уведомления сервисов]({{ link-cloud-notifications }}) для выбранного облака. Если необходимо, [переключитесь на другое облако](switch-cloud.md).
  1. Нажмите кнопку ![image](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.iam.cloud.incident-notifications.button_open-add-notification-dialog }}**.
  1. В открывшемся окне **{{ ui-key.yacloud_components.notify-subs.label_subscribers-dialog-header }}** выберите:

     1. Пользователей, которых хотите подписать на уведомления.

        {% note info %}

        Добавлять можно группы пользователей, пользователей с [аккаунтом на Яндексе](../../../iam/concepts/users/accounts.md#passport), [федеративных](../../../iam/concepts/users/accounts.md#saml-federation) и [локальных](../../../iam/concepts/users/accounts.md#local) пользователей. Федеративные и локальные пользователи должны в собственных настройках учетной записи указать адрес электронной почты, номер телефона и другие каналы для получения уведомлений.

        {% endnote %}

     1. Сервисы, от которых пользователи будут получать уведомления.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.

{% endlist %}
