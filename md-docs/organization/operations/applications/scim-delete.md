[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Синхронизация по протоколу SCIM > Удалить подключение

# Удалить SCIM-подключение


{% note info %}

Эта функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md) и предоставляется по запросу в [техническую поддержку](https://center.yandex.cloud/support).

{% endnote %}


Перед удалением SCIM-подключения [деактивируйте синхронизацию](scim-activate-deactivate.md#deactivate). Вместе с подключением удаляются параметры доступа к внешнему SCIM-серверу и настройки синхронизации.

Управлять интеграцией SCIM может пользователь, которому назначена [роль](../../security/index.md#organization-manager-oauthApplications-admin) `organization-manager.oauthApplications.admin` (для OIDC-приложений) или [роль](../../security/index.md#organization-manager-samlApplications-admin) `organization-manager.samlApplications.admin` (для SAML-приложений) и выше.

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![alt](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. Нажмите на строку с приложением.
  1. Перейдите на вкладку **SCIM**.
  1. Справа сверху нажмите **Ещё** ![chevron-down](../../../_assets/console-icons/chevron-down.svg) и выберите **Удалить SCIM-подключение**.
  1. В открывшемся окне подтвердите удаление.

{% endlist %}

#### Полезные ссылки {#see-also}

* [Настроить SCIM-подключение](scim-create.md)
* [Настроить синхронизацию SCIM](scim-configure.md)
* [Активировать, приостановить или деактивировать синхронизацию SCIM](scim-activate-deactivate.md)