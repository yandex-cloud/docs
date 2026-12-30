---
title: Управление подпиской {{ sd-full-name }}
description: В данном разделе вы узнаете, как в {{ sd-full-name }} можно подписаться на алерты и комментарии к ним.
alternate:
  - href: ru/security-deck/operations/alerts/notification.md
    type: text/markdown
    title: Markdown version
---

# Управлять подпиской

Вы можете подписаться на [алерты](../../concepts/alerts.md) и комментарии к ним.

## Создать подписку {#create-subscription}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}

  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/sliders.svg) **{{ ui-key.yacloud_org.pages.securitySettings }}** → ![alt](../../../_assets/console-icons/envelope-open.svg) **Уведомления**.
  1. В правом верхнем углу нажмите кнопку **{{ ui-key.yacloud_org.security.alerts.AlertsPageLayout.action_subscribe-to-notifications_iBCFo }}**. Откроется окно создания подписки.

  1. В поле **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.GeneralSection.field_name_OrLjl }}** введите название подписки.
  1. Включите опцию **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.GeneralSection.field_enabled_QI5Qd }}**, чтобы получать уведомления, или сделайте это позже. Если подписка не активирована, она сохранится, но уведомления по ней приходить не будут.
  1. Выберите хотя бы один тип события:
      * `{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.EventsSection.event_alert_any_vaam7 }}` — учитываются алерты, соответствующие фильтрам подписки.
      * `{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.EventsSection.event_comment_created_GRr0Q }}` — учитываются комментарии к таким алертам.
  1. В поле **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.SinksSection.field_sinks_yPWre }}**, выберите нужный [приемник алертов](../../concepts/workspace.md#alert-sinks). Вы можете выбрать сразу несколько приемников.
  1. (Опционально) В блоке **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.FiltersSection.filters_title_ytSAH }}** настройте, какие алерты будут попадать в подписку. Если фильтры не добавлены, уведомления будут отправляться по всем алертам.
  1. (Опционально) В блоке **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.sections.RecipientsSection.recipients_title_xxKml }}** нажмите кнопку **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionRecipientAddControl.add_recipient_gdkDP }}**, чтобы добавить пользователей, которые будут получать уведомления. Выберите каналы уведомлений для каждого получателя. Для получения уведомлений пользователю нужно [настроить](../../../console/operations/update.md#notifications) эти каналы в консоли управления самостоятельно.
  1. Нажмите кнопку **{{ ui-key.yacloud_org.security.subscriptions.SubscriptionForm.action_create_12B0I }}**.

{% endlist %}

## Посмотреть подписки {#show-subscriptions}

Чтобы посмотреть свои подписки:

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}
  
  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/sliders.svg) **Настройки безопасноти** → ![alt](../../../_assets/console-icons/envelope-open.svg) **Уведомления**.
  
  На странице отобразятся все подписки, уведомления от которых вы получаете: созданные вами, те, в которые вас добавили, а также [системные подписки](../../concepts/alerts.md#system-subscriptions) **Назначенные на меня алерты** и **Упоминания меня в комментариях**.

{% endlist %}

## Редактировать подписку {#edit-subscription}

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}
  
  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/sliders.svg) **Настройки безопасности** → ![alt](../../../_assets/console-icons/envelope-open.svg) **Уведомления**.
  1. Нажмите ![image](../../../_assets/console-icons/ellipsis.svg) рядом с нужной подпиской и выберите:
     
     {% list tabs %}
     
     - Вы автор подписки

        * ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**, если хотите отредактировать подписку.
        * {% include [alerts-deactivate-activate](../../../_includes/security-deck/alerts-deactivate-activate.md) %}

     - Другой автор

        * {% include [alerts-configure-channels](../../../_includes/security-deck/alerts-configure-channels.md) %}
        * ![image](../../../_assets/console-icons/person-xmark.svg) **{{ ui-key.yacloud_org.security.subscriptions.hooks.action_unsubscribe }}**, чтобы отписаться от рассылки. Подписка пропадет со страницы. Чтобы подписаться на нее снова, обратитесь к ее автору.

     - Системная подписка

        * {% include [alerts-configure-channels](../../../_includes/security-deck/alerts-configure-channels.md) %}
        * {% include [alerts-deactivate-activate](../../../_includes/security-deck/alerts-deactivate-activate.md) %}

        [Системные подписки](../../concepts/alerts.md#system-subscriptions) нельзя изменить. Вы можете их только деактивировать и активировать.

     {% endlist %}

{% endlist %}

## Удалить подписку или отписаться {#delete-subscription}

Вы можете удалить подписку, которую сами создали, или отписаться от нее, если вас в нее добавили.

{% list tabs group=instructions %}

- Интерфейс {{ sd-name }} {#cloud-sd}
  
  1. Перейдите в сервис [{{ sd-full-name }}]({{ link-sd-main }}).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/sliders.svg) **Настройки безопасности** → ![alt](../../../_assets/console-icons/envelope-open.svg) **Уведомления**.
  1. Нажмите ![image](../../../_assets/console-icons/ellipsis.svg) рядом с нужной подпиской и выберите:

     * ![image](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**, чтобы удалить созданную вами подписку.
     * ![image](../../../_assets/console-icons/person-xmark.svg) **{{ ui-key.yacloud_org.security.subscriptions.hooks.action_unsubscribe }}**, чтобы отписаться от рассылки, в которую вас добавили. Подписка пропадет со страницы. Чтобы подписаться на нее снова, обратитесь к ее автору.

{% endlist %}
