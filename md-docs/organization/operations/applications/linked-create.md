[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Приложения-ссылки > Создать приложение

# Создать приложение-ссылку в Yandex Identity Hub

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Чтобы добавить ссылку на корпоративный или иной нужный ресурс в раздел «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md) пользователей вашей организации, создайте [приложение-ссылку](../../concepts/applications/linked.md) и добавьте в него нужных пользователей или группы пользователей.

Управлять приложениями-ссылками может пользователь, которому назначена [роль](../../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

## Создайте приложение {#create-app}

Чтобы создать приложение-ссылку:

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения**.
  1. В правом верхнем углу страницы нажмите ![Circles3Plus](../../../_assets/console-icons/circles-3-plus.svg) **Создать приложение** и в открывшемся окне:

      1. Выберите способ подключения приложения **Приложение-ссылка**.
      1. В поле **Имя** задайте [имя](*name) приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) Yandex Cloud).
      1. (Опционально) В поле **Описание** задайте произвольное описание создаваемого приложения.
      1. В поле **Ссылка на приложение** укажите полный адрес страницы, которая будет открываться у пользователей при переходе в приложение по ссылке из раздела «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md).
      1. (Опционально) В поле **Иконка приложения** нажмите кнопку ![cloud-arrow-up-in](../../../_assets/console-icons/cloud-arrow-up-in.svg) **Выберите файл** и загрузите иконку, которая будет отображаться рядом с приложением в интерфейсе Cloud Center и на портале «Мой аккаунт».
         
         В качестве иконки вы можете выбрать файл с изображением в формате `PNG`, `JPEG` или `WebP` размером до 4 МБ.
         
         Если для приложения не задана собственная иконка, рядом с этим приложением пользователи увидят автоматически сгенерированное для его имени изображение-[Gravatar](https://ru.wikipedia.org/wiki/Gravatar).
      1. (Опционально) Добавьте [метки](../../../resource-manager/concepts/labels.md):

          1. Нажмите **Добавить метку**.
          1. Введите метку в формате `ключ: значение`.
          1. Нажмите **Enter**.
      1. (Опционально) Отключите опцию **Видимость приложения**, чтобы созданное приложение не отображалось у пользователей на портале [Мой аккаунт](../../concepts/my-account.md). Позднее вы сможете в любой момент [изменить](linked-update.md) значение этого параметра.

          По умолчанию опция **Видимость приложения** включена.
      1. (Опционально) В поле **Отображаемое название** задайте название, которое будет отображаться для приложения у пользователей на портале [Мой аккаунт](../../concepts/my-account.md). Опция доступна, если включена видимость приложения.

          Если для приложения не задано отображаемое название, у пользователей на портале «Мой аккаунт» это приложение будет отображаться с названием, которое задано для приложения в поле **Имя**.

      1. Нажмите кнопку **Создать приложение**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application create --help
     ```

  1. Создайте приложение-ссылку:

     ```bash
     yc organization-manager idp application linked application create \
       --organization-id <идентификатор_организации> \
       --name <имя_приложения> \
       --link "https://example.com/portal" \
       --visible-in-my-apps=true \
       --display-name "Корпоративный портал"
     ```

     Где:

     * `--organization-id` — [идентификатор организации](../organization-get-id.md). Обязательный параметр.
     * `--name` — уникальное в организации имя приложения. Обязательный параметр.
     * `--link` — адрес страницы, которая откроется при переходе из приложения-ссылки. Обязательный параметр.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

  1. Опишите в конфигурационном файле приложение-ссылку:

     ```hcl
     resource "yandex_organizationmanager_idp_application_linked_application" "portal" {
       organization_id    = "<идентификатор_организации>"
       name               = "corporate-portal"
       link               = "https://example.com/portal"
       visible_in_my_apps = true
       display_name       = "Корпоративный портал"
     }
     ```

     Где:

     * `organization_id` — [идентификатор организации](../organization-get-id.md).
     * `name` — уникальное в организации имя приложения.
     * `link` — адрес страницы, которую откроет пользователь.
     * `visible_in_my_apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. По умолчанию в Terraform приложение скрыто.
     * `display_name` — название приложения на портале. Необязательный параметр.

     Подробнее о параметрах ресурса читайте в [документации провайдера](../../../terraform/resources/organizationmanager_idp_application_linked_application.md).

  1. Примените конфигурацию:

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

    Воспользуйтесь методом REST API [create](../../idp/application/linked/api-ref/Application/create.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Create](../../idp/application/linked/api-ref/grpc/Application/create.md).

{% endlist %}

## Настройте пользователей и группы {#users-and-groups}

Чтобы созданное приложение-ссылка отображалось у пользователей вашей организации в разделе «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md), добавьте в это приложение нужных пользователей или [группы пользователей](../../concepts/groups.md):

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения** и выберите нужное приложение-ссылку.

      Чтобы быстрее найти нужное приложение, воспользуйтесь фильтром в верхней части экрана.

  1. Перейдите на вкладку **Пользователи и группы**.
  1. Чтобы добавить в приложение пользователя или группу пользователей:

      1. Нажмите кнопку ![person-plus](../../../_assets/console-icons/person-plus.svg) **Добавить пользователей**.
      1. В открывшемся окне выберите нужного пользователя или группу пользователей.
      1. Нажмите кнопку **Добавить**.
  1. Чтобы удалить пользователя или группу пользователей из приложения:

      1. В списке пользователей и групп в строке с нужным пользователем или группой нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Отозвать**.
      1. Подтвердите действие.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Используйте CLI [версии 1.58.0](../../../cli/release-notes.md#v-1-58-0) или выше.

  1. Посмотрите описание команды для добавления пользователя или группы:

     ```bash
     yc organization-manager idp application linked application add-assignments --help
     ```

  1. Чтобы добавить пользователя или группу, выполните команду:

     ```bash
     yc organization-manager idp application linked application add-assignments \
       --id <идентификатор_приложения> \
       --subject-id <идентификатор_пользователя_или_группы>
     ```

     В параметре `--id` укажите [идентификатор приложения-ссылки](linked-get.md), в параметре `--subject-id` — идентификатор пользователя или группы. Чтобы удалить пользователя или группу из приложения, замените `add-assignments` на `remove-assignments`.

  1. Проверьте список пользователей и групп приложения:

     ```bash
     yc organization-manager idp application linked application list-assignments \
       <идентификатор_приложения>
     ```

- API {#api}

    Чтобы получить список пользователей и групп приложения, воспользуйтесь методом REST API [listAssignments](../../idp/application/linked/api-ref/Application/listAssignments.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/ListAssignments](../../idp/application/linked/api-ref/grpc/Application/listAssignments.md).

    Чтобы изменить список, воспользуйтесь методом REST API [updateAssignments](../../idp/application/linked/api-ref/Application/updateAssignments.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/UpdateAssignments](../../idp/application/linked/api-ref/grpc/Application/updateAssignments.md).

{% endlist %}

#### Полезные ссылки {#see-also}

* [Приложения-ссылки](../../concepts/applications/linked.md)
* [Изменить приложение-ссылку в Yandex Identity Hub](linked-update.md)
* [Настроить доступ к приложению-ссылке в Yandex Identity Hub](linked-set-access-bindings.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)
* [Деактивировать и удалить приложение-ссылку в Yandex Identity Hub](linked-deactivate-remove.md)

[*name]: Требования к имени:
         
         * длина — от 3 до 63 символов;
         * может содержать строчные буквы латинского алфавита, цифры и дефисы;
         * первый символ — буква, последний — не дефис.