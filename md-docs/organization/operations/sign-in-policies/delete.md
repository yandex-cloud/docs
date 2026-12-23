[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Аутентификация > Управление беспарольным входом > Удалить политику входа

# Удалить политику входа

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Управлять политиками входа может пользователь, которому назначена [роль](../../security/index.md#organization-manager-userpools-editor) `organization-manager.userpools.editor` или выше.

Чтобы удалить [политику входа](../../concepts/auth-security/passwordless.md#sign-in-policies):

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![userpool](../../../_assets/organization/userpool.svg) **Пулы пользователей** и выберите [пул пользователей](../../concepts/user-pools.md), в котором находится нужная политика входа.
  1. Перейдите на вкладку **Политики входа**.
  1. В открывшемся списке в строке с нужной политикой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}

{% note info %}

Нельзя удалить единственную политику входа в [пуле пользователей](../../concepts/user-pools.md).

Чтобы пользователь пула имел возможность аутентифицироваться, он должен быть добавлен по крайней мере в одну политику входа (непосредственно или через [группу пользователей](../../concepts/groups.md), [системную](../../../iam/concepts/access-control/system-group.md) или [публичную](../../../iam/concepts/access-control/public-group.md) группу).

{% endnote %}

#### Полезные ссылки {#see-also}

* [Беспарольный вход в Yandex Identity Hub](../../concepts/auth-security/passwordless.md)
* [Создать политику входа](create.md)
* [Применить политику входа к пользователям](add-users.md)
* [Управлять исключениями политики входа](excluded-audience.md)
* [Изменить политику входа](update.md)
* [Активировать и деактивировать политику входа](activate-deactivate.md)