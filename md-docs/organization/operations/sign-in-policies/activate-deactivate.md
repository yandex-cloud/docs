[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Аутентификация > Управление беспарольным входом > Активировать и деактивировать политику входа

# Активировать и деактивировать политику входа

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Управлять политиками входа может пользователь, которому назначена [роль](../../security/index.md#organization-manager-userpools-editor) `organization-manager.userpools.editor` или выше.

## Активируйте политику {#reactivate-policy}

Чтобы активировать неактивную [политику входа](../../concepts/auth-security/passwordless.md#sign-in-policies):

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **Пулы пользователей** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная неактивная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **Активировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика входа будет активирована и перейдет в статус `Active`, а к учетным записям пользователей, которые добавлены в политику, начнут применяться ее требования.

Чтобы пользователь пула имел возможность аутентифицироваться, он должен быть добавлен по крайней мере в одну политику входа (непосредственно или через [группу пользователей](../../concepts/groups.md), [системную](../../../iam/concepts/access-control/system-group.md) или [публичную](../../../iam/concepts/access-control/public-group.md) группу).

## Деактивируйте политику {#deactivate-policy}

Чтобы деактивировать активную политику входа:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **Пулы пользователей** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная активная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pause](../../../_assets/console-icons/pause.svg) **Деактивировать**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

В результате политика входа будет деактивирована и перейдет в статус `Inactive`, а к учетным записям пользователей, которые добавлены в политику, перестанут применяться ее требования.

Если требуется временно вывести из-под действия политики только отдельных пользователей или группы, не деактивируя политику целиком, воспользуйтесь [исключениями политики входа](excluded-audience.md).

Чтобы пользователь пула имел возможность аутентифицироваться, он должен быть добавлен по крайней мере в одну политику входа (непосредственно или через [группу пользователей](../../concepts/groups.md), [системную](../../../iam/concepts/access-control/system-group.md) или [публичную](../../../iam/concepts/access-control/public-group.md) группу).

#### Полезные ссылки {#see-also}

* [Беспарольный вход в Yandex Identity Hub](../../concepts/auth-security/passwordless.md)
* [Создать политику входа](create.md)
* [Применить политику входа к пользователям](add-users.md)
* [Управлять исключениями политики входа](excluded-audience.md)
* [Изменить политику входа](update.md)
* [Удалить политику входа](delete.md)