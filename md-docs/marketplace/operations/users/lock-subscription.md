[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Marketplace](../../index.md) > Пользователям > Пошаговые инструкции > Управление подпиской > Привязка подписки

# Привязка подписки

Для привязки подписки необходима роль [license-manager.user](../../security/index.md#license-manager-user) на каталог.

{% note warning %}

При первой привязке подписки [взимается плата](../../concepts/users/subscription.md#billing) за первый период, если срок автоматической оплаты еще не наступил. После привязки [отменить покупку](cancel-purchase.md) нельзя, даже если вы отвяжете подписку.

Дата окончания подписки не зависит от даты привязки.

{% endnote %}

{% list tabs group=service %}

- Compute Cloud {#compute}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится [подписка](../../concepts/users/subscription.md).
  1. В верхней части экрана нажмите ![image](../../../_assets/console-icons/shopping-cart.svg) **Marketplace**.
  1. На панели слева выберите ![image](../../../_assets/console-icons/file-ruble.svg) **Подписки**.
  1. В строке с нужной подпиской нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Привязать виртуальную машину**.
  1. Выберите виртуальную машину или [создайте новую](../../../compute/operations/images-with-pre-installed-software/create.md).
  1. Нажмите **Сохранить**.

- Managed Service for Kubernetes {#managed-k8s}

  Подписка привязывается к приложению для Yandex Managed Service for Kubernetes в момент его установки.

- SaaS {#saas}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором находится [подписка](../../concepts/users/subscription.md).
  1. В верхней части экрана нажмите ![image](../../../_assets/console-icons/shopping-cart.svg) **Marketplace**.
  1. На панели слева выберите ![image](../../../_assets/console-icons/file-ruble.svg) **Подписки**.
  1. В строке с нужной подпиской нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Привязать к сервису**.
  1. Вы будете перенаправлены на страницу соответствующего сервиса. Следуйте инструкциям на странице, чтобы аутентифицироваться и зарегистрироваться.
  
{% endlist %}