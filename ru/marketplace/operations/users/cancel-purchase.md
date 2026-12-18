---
title: Как отменить покупку подписки в {{ marketplace-full-name }}
description: Узнайте, когда можно отменить покупку подписки в {{ marketplace-name }} и как это сделать в консоли управления.
alternate:
  - href: ru/marketplace/operations/users/cancel-purchase.md
    type: text/markdown
    title: Markdown version
---

# Отмена покупки подписки

Вы можете отменить покупку подписки, если выполнены оба условия:

* Вы еще ни разу не привязывали подписку к ресурсу, приложению или сервису.
* [Плата за подписку](../../concepts/users/subscription.md#billing) еще не взималась.

Если вы хотите пользоваться подпиской до конца текущего периода и не продлевать ее, [отключите автопродление](cancel-subscription.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится [подписка](../../concepts/users/subscription.md).
  1. В верхней части экрана нажмите ![image](../../../_assets/console-icons/shopping-cart.svg) **{{ ui-key.yacloud.marketplace-v2.label_service-name }}**.
  1. На панели слева выберите ![image](../../../_assets/console-icons/file-ruble.svg) **{{ ui-key.yacloud.marketplace-v2.label_licenses }}**.
  1. В строке с нужной подпиской нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/ban.svg) **Отменить покупку**.
  1. Подтвердите отмену покупки.

{% endlist %}

Подписка останется в списке со статусом `Покупка отменена`. Вы не сможете воспользоваться подпиской. Плата за нее не взимается.
