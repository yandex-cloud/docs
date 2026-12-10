[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Приложения-ссылки > Деактивировать и удалить приложение

# Деактивировать и удалить приложение-ссылку в Yandex Identity Hub

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Управлять приложениями-ссылками может пользователь, которому назначена [роль](../../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

## Деактивируйте приложение {#deactivate}

Чтобы деактивировать [приложение-ссылку](../../concepts/applications/linked.md):

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В строке с приложением-ссылкой, которое вы хотите деактивировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **Деактивировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет деактивировано (перейдет в статус `Suspended`) и исчезнет у пользователей из раздела «Приложения» на [портале «Мой аккаунт»](../../concepts/my-account.md).

## Активируйте приложение {#reactivate}

Чтобы активировать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В строке с приложением-ссылкой, которое вы хотите активировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **Активировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет активировано (перейдет в статус `Active`) и появится у добавленных пользователей в разделе «Приложения» на [портале «Мой аккаунт»](../../concepts/my-account.md), если для этого приложения включена опция **Видимость приложения**.

## Удалите приложение {#delete}

Чтобы удалить приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В строке с приложением-ссылкой, которое вы хотите удалить, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате приложение будет деактивировано и исчезнет у пользователей из раздела «Приложения» на [портале «Мой аккаунт»](../../concepts/my-account.md).

#### Полезные ссылки {#see-also}

* [Приложения-ссылки](../../concepts/applications/linked.md)
* [Создать приложение-ссылку в Yandex Identity Hub](linked-create.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](linked-update.md)
* [Настроить доступ к приложению-ссылке в Yandex Identity Hub](linked-set-access-bindings.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)