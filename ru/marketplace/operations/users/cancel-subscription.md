---
title: Как отключить автопродление подписки в {{ marketplace-full-name }}
description: В этой статье вы узнаете, как отключить автопродление подписки в {{ marketplace-full-name }}.
alternate:
  - href: ru/marketplace/operations/users/cancel-subscription.md
    type: text/markdown
    title: Markdown version
---

# Отключение автопродления подписки в {{ marketplace-name }}

После отключения автопродления подписка продолжит действовать до конца текущего периода. Плата за первый период [взимается](../../concepts/users/subscription.md#billing), даже если вы не воспользуетесь продуктом.

Если вы купили подписку по ошибке и еще не привязали ее, [отмените покупку](cancel-purchase.md) до взимания платы.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится [подписка](../../concepts/users/subscription.md).
  1. В верхней части экрана нажмите ![image](../../../_assets/console-icons/shopping-cart.svg) **{{ ui-key.yacloud.marketplace-v2.label_service-name }}**.

     ![image](../../../_assets/marketplace/folder-select.png)

  1. На панели слева выберите ![image](../../../_assets/console-icons/file-ruble.svg) **{{ ui-key.yacloud.marketplace-v2.label_licenses }}**.

     ![image](../../../_assets/marketplace/subscriptions.png)

  1. В строке с нужной подпиской нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/ban.svg) **{{ ui-key.yacloud.marketplace-v2.action_disable-autorenewal }}**.

     ![image](../../../_assets/marketplace/subscription-cancel.png)

{% endlist %}