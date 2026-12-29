[Документация Yandex Cloud](../../../index.md) > [Yandex Identity and Access Management](../../index.md) > [Пошаговые инструкции](../index.md) > [Роли](index.md) > Отзыв роли

# Отзыв роли на ресурс

{% note info %}

Даже если [операция](../../../api-design-guide/concepts/about-async.md) с ресурсами [сервисов](../../../overview/concepts/services.md) Yandex Cloud разрешена [ролью](../../concepts/access-control/roles.md), ее выполнение может быть заблокировано, если для [организации](../../../organization/concepts/organization.md), [облака](../../../resource-manager/concepts/resources-hierarchy.md#cloud) или [каталога](../../../resource-manager/concepts/resources-hierarchy.md#folder) создана [политика авторизации](../../concepts/access-control/access-policies.md), запрещающая эту операцию.

{% endnote %}

Если вы хотите запретить [субъекту](../../concepts/access-control/index.md#subject) доступ к ресурсу, отзовите у него соответствующие роли на этот ресурс и на ресурсы, от которых наследуются права доступа. Подробнее читайте в разделе [Как устроено управление доступом в Yandex Cloud](../../concepts/access-control/index.md).


## Отозвать роль {#revoke-one-role}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * Чтобы отозвать роль в каталоге и его дочерних ресурсах:

        1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите нужный [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
        1. Перейдите на вкладку ![persons-lock](../../../_assets/console-icons/persons-lock.svg) **Права доступа**.
        1. Выберите пользователя в списке и нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Нажмите кнопку ![lock-open](../../../_assets/console-icons/lock-open.svg) **Изменить роли**.
        1. Нажмите значок ![image](../../../_assets/console-icons/xmark.svg) напротив роли, которую хотите отозвать.
        1. Нажмите кнопку **Сохранить**.

    * Чтобы отозвать роль в облаке:

        1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите нужное облако.
        1. Перейдите на вкладку ![persons-lock](../../../_assets/console-icons/persons-lock.svg) **Права доступа**.
        1. Выберите пользователя в списке и нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Нажмите кнопку **Изменить роли**.
        1. Нажмите значок ![image](../../../_assets/console-icons/xmark.svg) напротив роли, которую хотите отозвать.
        1. Нажмите кнопку **Сохранить**.

    * Чтобы отозвать сразу все роли в каталоге или облаке:

        1. В [консоли управления](https://console.yandex.cloud) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите каталог или облако.
        1. Перейдите на вкладку ![persons-lock](../../../_assets/console-icons/persons-lock.svg) **Права доступа**.
        1. Выберите пользователя в списке и нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) напротив имени пользователя.
        1. Если вы хотите отозвать все роли пользователя в облаке — нажмите кнопку **Отозвать доступ** и подтвердите отзыв.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

    Чтобы отозвать роль у субъекта, удалите права доступа для соответствующего ресурса:

    1. Посмотрите, какие роли назначены на ресурс:
       
       ```bash
       yc <имя_сервиса> <категория_ресурса> list-access-bindings <имя_или_идентификатор_ресурса>
       ```
       
       Где:
       
       * `<имя_сервиса>` — имя сервиса, которому принадлежит ресурс, например `resource-manager`.
       * `<категория_ресурса>` — категория ресурса, например `folder`.
       * `<имя_или_идентификатор_ресурса>` — имя или идентификатор ресурса. Вы можете указать ресурс по имени или идентификатору.
       
       Например, посмотрите кому и какие роли назначены на каталог `default`:
       
       ```bash
       yc resource-manager folder list-access-bindings default
       ```
       
       Результат:
       
       ```text
       +---------------------+----------------+----------------------+
       |       ROLE ID       |  SUBJECT TYPE  |      SUBJECT ID      |
       +---------------------+----------------+----------------------+
       | editor              | serviceAccount | ajepg0mjas06******** |
       | viewer              | userAccount    | aje6o61dvog2******** |
       +---------------------+----------------+----------------------+
       ```
    1. Чтобы удалить права доступа, выполните команду:

        ```bash
        yc <имя_сервиса> <категория_ресурса> remove-access-binding \
            --id <идентификатор_ресурса> \
            --role <идентификатор_роли> \
            --subject <тип_субъекта>:<идентификатор_субъекта>
        ```

        Где:
        * `--id` — идентификатор ресурса, с которого отзывается роль.
        * `--role` — идентификатор роли, которую надо отозвать, например `resource-manager.clouds.owner`.
        * `--subject` — обозначение [субъекта](../../concepts/access-control/index.md#subject), у которого отзывается роль.

            {% cut "Обозначения субъектов" %}

            Для обозначения субъекта используется параметр `--subject` со значением в формате `<тип_субъекта>:<идентификатор>`. Для некоторых типов субъектов в [Yandex Cloud CLI](../../../cli/index.md) вместо `--subject` доступны отдельные параметры, в которых достаточно указать имя или идентификатор субъекта без типа. Возможные обозначения субъектов и соответствующие параметры CLI:
            
            #|
            || **Тип субъекта** | **Обозначение субъекта** | **Параметр Yandex Cloud CLI** ||
            || `userAccount`    | `userAccount:<идентификатор_пользователя>` | `--user-account-id` или `--user-yandex-login` ||
            || `serviceAccount` | `serviceAccount:<идентификатор_сервисного_аккаунта>` | `--service-account-id` или `--service-account-name` ||
            || `federatedUser`  | `federatedUser:<идентификатор_пользователя>` | `--user-account-id` ||
            || `group`          | `group:<идентификатор_группы>` | `--group-members` ||
            || `system`         | `system:allAuthenticatedUsers`
            
            (группа `All authenticated users`) | `--all-authenticated-users` ||
            || ^                | `system:allUsers`
            
            (группа `All users`) | — ||
            || ^                | `system:group:organization:<идентификатор_организации>:users`
            
            (группа `All users in organization X`) | `--organization-users` ||
            || ^                | `system:group:federation:<идентификатор_федерации>:users`
            
            (группа `All users in federation N`) | `--federation-users` ||
            || ^                | `system:group:userpool:<идентификатор_пула>:users`
            
            (группа `All users in userpool P`) | — ||
            |#

            {% endcut %}

- Terraform {#tf}

    Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
    
    
    Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

    1. Чтобы отозвать роль у субъекта на ресурс, найдите в конфигурационном файле описание ресурса:

        ```
        resource "yandex_resourcemanager_cloud_iam_binding" "admin" {
            cloud_id    = "<идентификатор_облака>"
            role        = "<роль>"
            members     = ["<тип_субъекта_1>:<идентификатор_субъекта_1>",
                           "<тип_субъекта_2>:<идентификатор_субъекта_2>",
                           ...,
                           "<тип_субъекта_n>:<идентификатор_субъекта_n>"]
        }
        ```

    1. Удалите запись с информацией о субъекте, у которого нужно отозвать права, из перечня [субъектов](../../concepts/access-control/index.md#subject) `members`.

        {% cut "Обозначения субъектов" %}

        Для обозначения субъекта используется комбинация типа и уникального идентификатора — `<тип_субъекта>:<идентификатор>`. Возможные обозначения субъектов:
        
        #|
        || **Тип субъекта** | **Обозначение субъекта** ||
        || `userAccount`    | `userAccount:<идентификатор_пользователя>` ||
        || `serviceAccount` | `serviceAccount:<идентификатор_сервисного_аккаунта>` ||
        || `federatedUser`  | `federatedUser:<идентификатор_пользователя>` ||
        || `group`          | `group:<идентификатор_группы>` ||
        || `system`         | `system:allAuthenticatedUsers`
        
        (группа `All authenticated users`) ||
        || ^                | `system:allUsers`
        
        (группа `All users`) ||
        || ^                | `system:group:organization:<идентификатор_организации>:users`
        
        (группа `All users in organization X`) ||
        || ^                | `system:group:federation:<идентификатор_федерации>:users`
        
        (группа `All users in federation N`) ||
        || ^                | `system:group:userpool:<идентификатор_пула>:users`
        
        (группа `All users in userpool P`) ||
        |#

        {% endcut %}

       Подробнее о параметрах ресурса `yandex_resourcemanager_cloud_iam_binding` читайте в [документации провайдера](../../../terraform/resources/resourcemanager_cloud_iam_binding.md).

    1. Проверьте корректность конфигурационных файлов.

        1. В командной строке перейдите в папку, где вы создали конфигурационный файл.
        1. Выполните проверку с помощью команды:

          ```
          terraform plan
          ```

       Если конфигурация описана верно, в терминале отобразится список создаваемых ресурсов и их параметров. Если в конфигурации есть ошибки, Terraform на них укажет.

    1. Разверните облачные ресурсы.

        1. Если в конфигурации нет ошибок, выполните команду:

           ```
           terraform apply
           ```

        1. Подтвердите создание ресурсов: введите в терминал слово `yes` и нажмите **Enter**.

        После этого в указанном каталоге будут созданы все требуемые ресурсы. Проверить создание ресурса можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../../cli/quickstart.md):

        ```
        yc resource-manager cloud list-access-bindings <имя_или_идентификатор_облака>
        ```

- API {#api}

    Чтобы отозвать роль у субъекта на ресурс, удалите соответствующие права доступа:

    1. Посмотрите, кому и какие роли назначены на ресурс с помощью метода REST API `listAccessBindings`. Например, чтобы посмотреть роли на каталог `b1gvmob95yys********`:
       
       ```bash
       export FOLDER_ID=b1gvmob95yys********
       export IAM_TOKEN=CggaATEVAgA...
       curl \
         --header "Authorization: Bearer ${IAM_TOKEN}" \
         "https://resource-manager.api.cloud.yandex.net/resource-manager/v1/folders/${FOLDER_ID}:listAccessBindings"
       ```
       
       Результат:
       
       ```json
       {
         "accessBindings": [
         {
           "subject": {
             "id": "ajei8n54hmfh********",
             "type": "userAccount"
           },
           "roleId": "editor"
         }
         ]
       }
       ```
    1. Сформируйте тело запроса, например в файле `body.json`. В теле запроса укажите, какие назначенные права доступа необходимо удалить. Например, отзовите у пользователя `ajei8n54hmfh********` роль `editor`:

        **body.json:**
        ```json
        {
            "accessBindingDeltas": [{
                "action": "REMOVE",
                "accessBinding": {
                    "roleId": "editor",
                    "subject": {
                        "id": "ajei8n54hmfh********",
                        "type": "userAccount"
                        }
                    }
                }
            ]
        }
        ```

        Где:

        * `roleId` — назначаемая роль.
        * `subject` — [субъект](../../concepts/access-control/index.md#subject), которому назначается роль.

            {% cut "Обозначения субъектов" %}

            Для обозначения субъекта используется комбинация типа и уникального идентификатора в полях запроса `subject.type` и `subject.id`. Возможные комбинации:
            
            #|
            || **subject.type** | **subject.id** ||
            || `userAccount`    | `<идентификатор_пользователя>` ||
            || `serviceAccount` | `<идентификатор_сервисного_аккаунта>` ||
            || `federatedUser`  | `<идентификатор_пользователя>` ||
            || `group`          | `<идентификатор_группы>` ||
            || `system`         | `allAuthenticatedUsers`
            
            (группа `All authenticated users`) ||
            || ^                | `allUsers`
            
            (группа `All users`) ||
            || ^                | `group:organization:<идентификатор_организации>:users`
            
            (группа `All users in organization X`) ||
            || ^                | `group:federation:<идентификатор_федерации>:users`
            
            (группа `All users in federation N`) ||
            || ^                | `group:userpool:<идентификатор_пула>:users`
            
            (группа `All users in userpool P`) ||
            |#

            {% endcut %}

    1. Отзовите роль, удалив назначенные права доступа:

        ```bash
        export FOLDER_ID=b1gvmob95yys********
        export IAM_TOKEN=CggaAT********
        curl \
          --request POST \
          --header "Content-Type: application/json" \
          --header "Authorization: Bearer ${IAM_TOKEN}" \
          --data '@body.json' \
          "https://resource-manager.api.cloud.yandex.net/resource-manager/v1/folders/${FOLDER_ID}:updateAccessBindings"
        ```

{% endlist %}