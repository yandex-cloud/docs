[Документация Yandex Cloud](../../../index.md) > [Yandex Identity Hub](../../index.md) > [Пошаговые инструкции](../index.md) > Управление приложениями > Приложения-ссылки > Изменить приложение

# Изменить приложение-ссылку в Yandex Identity Hub

{% note info %}

Функциональность находится на стадии [Preview](../../../overview/concepts/launch-stages.md). Чтобы получить доступ, обратитесь в [техническую поддержку](https://center.yandex.cloud/support) или к вашему аккаунт-менеджеру.

{% endnote %}

Управлять приложениями-ссылками может пользователь, которому назначена [роль](../../security/index.md#organization-manager-editor) `organization-manager.editor` или выше.

## Измените базовые настройки приложения {#update-basic-settings}

Чтобы изменить базовые настройки [приложения-ссылки](../../concepts/applications/linked.md):

{% list tabs group=instructions %}

- Интерфейс Cloud Center {#cloud-center}

  1. Войдите в сервис [Yandex Identity Hub](https://center.yandex.cloud/organization).
  1. На панели слева выберите ![shapes-4](../../../_assets/console-icons/shapes-4.svg) **Приложения** и выберите нужное приложение-ссылку.

      Чтобы быстрее найти нужное приложение, воспользуйтесь фильтром в верхней части экрана.

  1. Справа сверху нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **Редактировать** и в открывшемся окне:

      1. В поле **Имя** измените [имя](*name) приложения ([имя ресурса](../../../api-design-guide/concepts/standard-fields.md) Yandex Cloud).
      1. В поле **Описание** задайте произвольное описание приложения.
      1. В поле **Ссылка на приложение** измените адрес страницы, которая будет открываться у пользователей при переходе в приложение по ссылке из раздела «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md).
      1. В поле **Иконка приложения**:
         
         * Если иконка не была установлена ранее, нажмите кнопку ![cloud-arrow-up-in](../../../_assets/console-icons/cloud-arrow-up-in.svg) **Выберите файл** и загрузите иконку, которая будет отображаться рядом с приложением в интерфейсе Cloud Center и на портале «Мой аккаунт».
         * Чтобы изменить или удалить иконку приложения, которая была установлена ранее, наведите на нее курсор мыши и нажмите, соответственно, кнопку ![pencil](../../../_assets/console-icons/pencil.svg) или ![trash-bin](../../../_assets/console-icons/trash-bin.svg).
         
         В качестве иконки вы можете выбрать файл с изображением в формате `PNG`, `JPEG` или `WebP` размером до 4 МБ.
         
         Если для приложения не задана собственная иконка, рядом с этим приложением пользователи увидят автоматически сгенерированное для его имени изображение-[Gravatar](https://ru.wikipedia.org/wiki/Gravatar).
      1. В поле **Метки** добавьте новые [метки](../../../resource-manager/concepts/labels.md) с помощью кнопки **Добавить метку**. Чтобы удалить существующую метку, используйте значок ![xmark](../../../_assets/console-icons/xmark.svg).
      1. Включите или отключите опцию **Видимость приложения**, чтобы, соответственно, отобразить или скрыть приложение у пользователей на портале «Мой аккаунт».
      1. В поле **Отображаемое название** измените название, которое будет отображаться для приложения у пользователей на портале «Мой аккаунт». Опция доступна, если включена видимость приложения.
         
         Если для приложения не задано отображаемое название, у пользователей на портале «Мой аккаунт» это приложение будет отображаться с названием, которое задано для приложения в поле **Имя**.
      1. Нажмите кнопку **Сохранить**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды:

     ```bash
     yc organization-manager idp application linked application update --help
     ```

  1. Получите список приложений-ссылок и скопируйте идентификатор нужного приложения:

     ```bash
     yc organization-manager idp application linked application list \
       --organization-id <идентификатор_организации>
     ```

     В параметре `--organization-id` укажите [идентификатор организации](../organization-get-id.md).

  1. Измените настройки приложения-ссылки:

     ```bash
     yc organization-manager idp application linked application update \
       --id <идентификатор_приложения> \
       --link "https://example.com/portal" \
       --visible-in-my-apps=true \
       --display-name "Корпоративный портал"
     ```

     Где:

     * `--id` — идентификатор приложения, который вы получили на предыдущем шаге.
     * `--link` — адрес страницы, которая откроется при переходе из приложения-ссылки.
     * `--visible-in-my-apps` — видимость приложения на портале [Мой аккаунт](../../concepts/my-account.md) для добавленных пользователей. Чтобы скрыть приложение, укажите `false`.
     * `--display-name` — название приложения на портале. Необязательный параметр.

     Укажите только те параметры, которые хотите изменить. Чтобы переименовать приложение, используйте `--new-name`.

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

  1. В описании ресурса `yandex_organizationmanager_idp_application_linked_application` измените нужные параметры. Например, чтобы изменить адрес и название приложения на портале [Мой аккаунт](../../concepts/my-account.md) и включить его видимость, задайте значения:

     ```hcl
     link               = "https://example.com/new-portal"
     display_name       = "Новый портал"
     visible_in_my_apps = true
     ```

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

    Воспользуйтесь методом REST API [update](../../idp/application/linked/api-ref/Application/update.md) для ресурса [Application](../../idp/application/linked/api-ref/Application/index.md) или вызовом gRPC API [ApplicationService/Update](../../idp/application/linked/api-ref/grpc/Application/update.md).

{% endlist %}

## Измените список пользователей и групп приложения {#users-and-groups}

Чтобы изменить список пользователей и [групп пользователей](../../concepts/groups.md), у которых приложение-ссылка будет отображаться в разделе «Приложения» на портале [Мой аккаунт](../../concepts/my-account.md):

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
* [Создать приложение-ссылку в Yandex Identity Hub](linked-create.md)
* [Настроить доступ к приложению-ссылке в Yandex Identity Hub](linked-set-access-bindings.md)
* [Получить информацию о приложении-ссылке в Yandex Identity Hub](linked-get.md)
* [Деактивировать и удалить приложение-ссылку в Yandex Identity Hub](linked-deactivate-remove.md)

[*name]: Требования к имени:
         
         * длина — от 3 до 63 символов;
         * может содержать строчные буквы латинского алфавита, цифры и дефисы;
         * первый символ — буква, последний — не дефис.