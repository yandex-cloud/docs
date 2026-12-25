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

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application suspend --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Деактивируйте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application suspend <идентификатор_приложения>
     ```

- API {#api}

    Воспользуйтесь методом REST API [suspend](../../idp/application/linked/api-ref/Application/suspend.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Suspend](../../idp/application/linked/api-ref/grpc/Application/suspend.md).

{% endlist %}

В результате приложение будет деактивировано (перейдет в статус `Suspended`) и исчезнет у пользователей из раздела «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md).

## Активируйте приложение {#reactivate}

Чтобы активировать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В строке с приложением-ссылкой, которое вы хотите активировать, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![arrows-rotate-right](../../../_assets/console-icons/arrows-rotate-right.svg) **Активировать**.
  1. В открывшемся окне подтвердите действие.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application reactivate --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Активируйте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application reactivate <идентификатор_приложения>
     ```

- API {#api}

    Воспользуйтесь методом REST API [reactivate](../../idp/application/linked/api-ref/Application/reactivate.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Reactivate](../../idp/application/linked/api-ref/grpc/Application/reactivate.md).

{% endlist %}

В результате приложение будет активировано (перейдет в статус `Active`) и появится у добавленных пользователей в разделе «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md), если для этого приложения включена опция **Видимость приложения**.

## Удалите приложение {#delete}

Чтобы удалить приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В строке с приложением-ссылкой, которое вы хотите удалить, нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите действие.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application delete --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Удалите приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application delete <идентификатор_приложения>
     ```

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

  1. Удалите из конфигурационного файла блок ресурса `yandex_organizationmanager_idp_application_linked_application`, который описывает нужное приложение-ссылку. Удалите ссылки на этот ресурс из других блоков.
  1. Проверьте, что план изменений предусматривает удаление только нужного приложения, и примените конфигурацию:

     1. В терминале перейдите в директорию с конфигурационным файлом.
     1. Проверьте корректность конфигурации с помощью команды:
     
        ```bash
        terraform validate
        ```
     
        Если конфигурация является корректной, появится сообщение:
     
        ```bash
        Success! The configuration is valid.
        ```
     
     1. Выполните команду:
     
        ```bash
        terraform plan
        ```
     
        В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
     1. Примените изменения конфигурации:
     
        ```bash
        terraform apply
        ```
     
     1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

- API {#api}

    Воспользуйтесь методом REST API [delete](../../idp/application/linked/api-ref/Application/delete.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Delete](../../idp/application/linked/api-ref/grpc/Application/delete.md).

{% endlist %}

В результате приложение будет удалено и исчезнет у пользователей из раздела «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md).

#### Полезные ссылки {#see-also}

* [Приложения-ссылки](../../concepts/applications/linked.md)
* [Создать приложение-ссылку в Yandex Identity Hub](linked-create.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](linked-update.md)
* [Настроить доступ к приложению-ссылке в Yandex Identity Hub](linked-set-access-bindings.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)