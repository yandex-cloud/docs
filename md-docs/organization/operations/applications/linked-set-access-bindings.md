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

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Используйте CLI [версии 1.58.0](../../../cli/release-notes.md#v-1-58-0) или выше.

  1. Посмотрите описание команды для назначения роли:

     ```bash
     yc organization-manager idp application linked application add-access-bindings --help
     ```

  1. [Узнайте идентификатор приложения-ссылки](linked-get.md) и посмотрите, какие роли уже назначены на приложение:

     ```bash
     yc organization-manager idp application linked application list-access-bindings \
       <идентификатор_приложения>
     ```

  1. Выберите команду в зависимости от задачи.

     Чтобы назначить роль на приложение-ссылку, выполните команду:

     ```bash
     yc organization-manager idp application linked application add-access-bindings \
       --id <идентификатор_приложения> \
       --role <идентификатор_роли> \
       --subject <тип_субъекта>:<идентификатор_субъекта>
     ```

     Чтобы отозвать роль, укажите роль и субъекта из полученного списка:

     ```bash
     yc organization-manager idp application linked application remove-access-bindings \
       --id <идентификатор_приложения> \
       --role <идентификатор_роли> \
       --subject <тип_субъекта>:<идентификатор_субъекта>
     ```

     В обеих командах:

     * `--id` — [идентификатор приложения-ссылки](linked-get.md).
     * `--role` — идентификатор [роли](../../security/index.md#roles-list).
     * `--subject` — тип и идентификатор субъекта, например `userAccount:<идентификатор_пользователя>`.

  1. Проверьте, что роль назначена или отозвана у нужного субъекта:

     ```bash
     yc organization-manager idp application linked application list-access-bindings \
       <идентификатор_приложения>
     ```

- API {#api}

    Чтобы посмотреть назначенные роли, воспользуйтесь методом REST API [listAccessBindings](../../idp/application/linked/api-ref/Application/listAccessBindings.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/ListAccessBindings](../../idp/application/linked/api-ref/grpc/Application/listAccessBindings.md).

    Чтобы назначить или отозвать роль, воспользуйтесь методом REST API [updateAccessBindings](../../idp/application/linked/api-ref/Application/updateAccessBindings.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/UpdateAccessBindings](../../idp/application/linked/api-ref/grpc/Application/updateAccessBindings.md).

{% endlist %}


#### Полезные ссылки {#see-also}

* [Приложения-ссылки](../../concepts/applications/linked.md)
* [Создать приложение-ссылку в Yandex Identity Hub](linked-create.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](linked-update.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)
* [Деактивировать и удалить приложение-ссылку в Yandex Identity Hub](linked-deactivate-remove.md)