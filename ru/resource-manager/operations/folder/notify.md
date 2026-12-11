---
alternate:
  - href: ru/resource-manager/operations/folder/notify.md
    type: text/markdown
    title: Markdown version
---
# Получение уведомлений сервисов в каталоге

Уведомления сервисов для определенных каталогов в облаке получают пользователи, указанные в настройках каталога в разделе **Уведомления сервисов**.

Чтобы добавить пользователя в список адресатов уведомлений:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите нужный каталог. Если необходимо, [переключитесь на другое облако](../cloud/switch-cloud.md).
  1. На панели слева выберите ![megaphone](../../../_assets/console-icons/megaphone.svg) **{{ ui-key.yacloud.dashboard.label_notifications_uWDue }}**.
  1. Нажмите кнопку ![image](../../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.iam.cloud.incident-notifications.button_open-add-notification-dialog }}**.
  1. В открывшемся окне **{{ ui-key.yacloud_components.notify-subs.label_subscribers-dialog-header }}** выберите:

     1. Пользователей, которых хотите подписать на уведомления.

        {% note info %}

        Добавлять можно пользователей с [аккаунтом на Яндексе](../../../iam/concepts/users/accounts.md#passport), [федеративных](../../../iam/concepts/users/accounts.md#saml-federation) и [локальных](../../../iam/concepts/users/accounts.md#local) пользователей. Федеративные и локальные пользователи должны в собственных настройках учетной записи указать адрес электронной почты.

        {% endnote %}

     1. Сервисы, от которых пользователи будут получать уведомления.
     1. Способы уведомлений для выбранных пользователей.

        {% note warning %}

        Адрес почты, номер телефона и канал Telegram для получения сообщений указываются в [настройках уведомлений]({{ link-cloud-communications }}).

        {% endnote %}

  1. Нажмите кнопку **{{ ui-key.yacloud.common.add }}**.

  В разделе **{{ ui-key.yacloud.iam.folder.switch_service-notifications }}** каталога вы можете увидеть пользователей, которые были подписаны на уведомления каталога по умолчанию, поскольку они подписаны на уведомления родительского облака. Для этого включите опцию **{{ ui-key.yacloud_components.notify-subs.label_inherited-subscribers }}**.

- API {#api}

  Сейчас нет возможности добавить пользователя в список адресатов уведомлений с помощью API.

{% endlist %}
