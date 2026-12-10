[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Приложения-ссылки > Настроить доступ к приложению

# Настроить доступ к приложению-ссылке в Yandex Identity Hub

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Чтобы предоставить доступ к [приложению-ссылке](../../concepts/applications/linked.md), назначьте [роли](../../../iam/concepts/access-control/roles.md) субъектам. [Узнайте](../../security/index.md#roles-list), какие роли действуют в сервисе, чтобы назначить нужные.

Управлять доступом к приложениям-ссылкам может пользователь, которому назначена [роль](../../security/index.md#organization-manager-admin) `organization-manager.admin` или выше.

Чтобы настроить доступ к приложению-ссылке:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева нажмите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения** и выберите нужное приложение.
  
      Чтобы быстрее найти нужное приложение, воспользуйтесь фильтром в верхней части экрана.
  
  1. Перейдите на вкладку **Права доступа**.
  1. Нажмите кнопку **Назначить роли**.
  1. В открывшемся окне выберите группу, пользователя или сервисный аккаунт, которым нужно предоставить доступ к приложению.
  1. Нажмите кнопку ![image](../../../_assets/console-icons/plus.svg) **Добавить роль** и выберите роль. При необходимости добавьте другие роли.
  1. Нажмите кнопку **Сохранить**.

{% endlist %}


#### Полезные ссылки {#see-also}

* [Приложения-ссылки](../../concepts/applications/linked.md)
* [Создать приложение-ссылку в Yandex Identity Hub](linked-create.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](linked-update.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)
* [Деактивировать и удалить приложение-ссылку в Yandex Identity Hub](linked-deactivate-remove.md)