[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Синхронизация по протоколу SCIM > Настроить подключение

# Настроить SCIM-подключение


{% note info %}

Эта функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md) и предоставляется по запросу в [техническую поддержку](https://center.yandex.cloud/support).

{% endnote %}


С помощью протокола [SCIM](../../concepts/applications/scim.md) вы можете настроить автоматическую синхронизацию данных пользователей и групп из Yandex Identity Hub с данными на стороне поставщика услуг.

Управлять интеграцией SCIM может пользователь, которому назначена [роль](../../security/index.md#organization-manager-oauthApplications-admin) `organization-manager.oauthApplications.admin` (для OIDC-приложений) или [роль](../../security/index.md#organization-manager-samlApplications-admin) `organization-manager.samlApplications.admin` (для SAML-приложений) и выше.

## Создать подключение {#create}

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. Укажите URL SCIM-сервера и API-ключ (токен) для доступа к нему.
  1. Нажмите **Сохранить**.

  После создания подключения синхронизация неактивна. [Настройте параметры синхронизации](scim-configure.md) и [активируйте синхронизацию](scim-activate-deactivate.md#activate).

{% endlist %}

## Редактировать подключение {#update}

Перед редактированием SCIM-подключения [деактивируйте синхронизацию](scim-activate-deactivate.md#deactivate), если она активна или приостановлена.

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. В блоке **Подключение** нажмите ![pencil](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. В открывшемся окне введите новый URL SCIM-сервера и API-ключ (токен) для доступа к нему.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Настроить синхронизацию SCIM](scim-configure.md)
* [Активировать, приостановить или деактивировать синхронизацию SCIM](scim-activate-deactivate.md)
* [Удалить SCIM-подключение](scim-delete.md)