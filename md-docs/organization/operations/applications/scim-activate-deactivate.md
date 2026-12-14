[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Синхронизация по протоколу SCIM > Активировать, приостановить и деактивировать синхронизацию

# Активировать, приостановить или деактивировать синхронизацию SCIM


{% note info %}

Эта функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md) и предоставляется по запросу в [техническую поддержку](https://center.yandex.cloud/support).

{% endnote %}


Управлять интеграцией SCIM может пользователь, которому назначена [роль](../../security/index.md#organization-manager-oauthApplications-admin) `organization-manager.oauthApplications.admin` (для OIDC-приложений) или [роль](../../security/index.md#organization-manager-samlApplications-admin) `organization-manager.samlApplications.admin` (для SAML-приложений) и выше.

## Активировать синхронизацию {#activate}

После настройки [SCIM-подключения](../../concepts/applications/scim.md) синхронизация неактивна. Чтобы автоматически синхронизировать данные, активируйте синхронизацию.

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. Справа сверху нажмите ![alt](../../../_assets/console-icons/power.svg) **Включить синхронизацию**.

  После активации синхронизация выполняется автоматически каждые 30 минут. Чтобы запустить синхронизацию немедленно, нажмите ![alt](../../../_assets/console-icons/arrows-rotate-right.svg) **Синхронизировать сейчас**.

  Чтобы посмотреть историю синхронизации, нажмите ![alt](../../../_assets/console-icons/clock-arrow-rotate-left.svg) **Журнал синхронизации**.

{% endlist %}

## Приостановить синхронизацию {#pause}

Пока синхронизация приостановлена, [настройки подключения](scim-create.md#update) нельзя редактировать.

Чтобы приостановить синхронизацию:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. Справа сверху нажмите ![alt](../../../_assets/console-icons/layout-split-columns.svg) **Поставить на паузу**.

  Чтобы возобновить синхронизацию, нажмите ![alt](../../../_assets/console-icons/triangle-right.svg) **Возобновить**. При возобновлении запускается [инкрементальная синхронизация](../../concepts/applications/scim.md#sync-types): во внешнее приложение передаются только изменения, которые накопились с момента приостановки. Далее синхронизация выполняется автоматически каждые 30 минут.

{% endlist %}

## Деактивировать синхронизацию {#deactivate}

Деактивация полностью останавливает синхронизацию. При повторной активации запустится [полная синхронизация](../../concepts/applications/scim.md#sync-types) данных.

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. Справа сверху нажмите **Ещё** ![chevron-down](../../../_assets/console-icons/chevron-down.svg) и выберите **Деактивировать синхронизацию**.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Настроить SCIM-подключение](scim-create.md)
* [Настроить синхронизацию SCIM](scim-configure.md)
* [Удалить SCIM-подключение](scim-delete.md)