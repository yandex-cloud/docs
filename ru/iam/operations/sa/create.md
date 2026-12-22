---
alternate:
  - href: ru/iam/operations/sa/create.md
    type: text/markdown
    title: Markdown version
---
# Создание сервисного аккаунта

{% note warning %}

Создание сервисных аккаунтов может быть запрещено [политиками авторизации](../../concepts/access-control/access-policies.md) на уровне [каталога](../../../resource-manager/concepts/resources-hierarchy.md#folder), [облака](../../../resource-manager/concepts/resources-hierarchy.md#cloud) или [организации](../../../organization/concepts/organization.md).

{% endnote %}

Создайте [сервисный аккаунт](../../concepts/users/service-accounts.md), чтобы управлять ресурсами от имени другой учетной записи.

Если нужно временно остановить работу сервисного аккаунта без удаления, [заблокируйте](suspend-reactivate.md#suspend) его. После блокировки аккаунт нельзя использовать, пока вы его не [разблокируете](suspend-reactivate.md#reactivate).

Чтобы создать сервисный аккаунт, у вас должна быть [роль](../../../iam/security/#iam-serviceAccounts-admin) `iam.serviceAccounts.admin` или выше на [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).

{% note info %}

Сервисный аккаунт создается внутри [каталога](../../../resource-manager/concepts/resources-hierarchy.md#folder). После создания сервисного аккаунта сменить каталог нельзя.

{% include [sa-binding-roles](../../../_includes/iam/sa-binding-roles.md) %}

{% endnote %}

## Создать сервисный аккаунт {#create-sa}

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [create-sa-via-console-without-role](../../../_includes/iam/create-sa-via-console-without-role.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды создания сервисного аккаунта:

      ```bash
      yc iam service-account create --help
      ```

  1. Создайте сервисный аккаунт с [именем](*name) `my-robot`:

      ```bash
      yc iam service-account create --name my-robot
      ```

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Опишите в конфигурационном файле параметры ресурсов, которые необходимо создать:
    
     ```hcl
     resource "yandex_iam_service_account" "sa" {
       name        = "<имя_сервисного_аккаунта>"
       description = "<описание_сервисного_аккаунта>"
       folder_id   = "<идентификатор_каталога>"
     }
     ```

     * `name` — имя сервисного аккаунта. Обязательный параметр.
     * `description` — описание сервисного аккаунта. Необязательный параметр.
     * `folder_id` — [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md). Необязательный параметр. По умолчанию будет использовано значение, указанное в настройках провайдера.

     Подробнее о параметрах ресурса `yandex_iam_service_account` в {{ TF }} читайте в [документации провайдера]({{ tf-provider-resources-link }}/iam_service_account).
    
  1. Проверьте корректность конфигурационных файлов.

     1. В командной строке перейдите в папку, где вы создали конфигурационный файл.
     1. Выполните проверку с помощью команды:

        ```bash
        terraform plan
        ```

     Если конфигурация описана верно, в терминале отобразится информация о сервисном аккаунте. Если в конфигурации есть ошибки, Terraform на них укажет. 

  1. Разверните облачные ресурсы.

     1. Если в конфигурации нет ошибок, выполните команду:

        ```bash
        terraform apply
        ```

     1. Подтвердите создание сервисного аккаунта: введите в терминал слово `yes` и нажмите **Enter**.

        После этого будет создан сервисный аккаунт. Проверить появление сервисного аккаунта можно в [консоли управления]({{ link-console-main }}) или с помощью команды [CLI](../../../cli/quickstart.md):
        
        ```bash
        yc iam service-account list
        ```

- API {#api}

  Чтобы создать сервисный аккаунт, воспользуйтесь методом REST API [create](../../api-ref/ServiceAccount/create.md) для ресурса [ServiceAccount](../../api-ref/ServiceAccount/index.md) или вызовом gRPC API [ServiceAccountService/Create](../../api-ref/grpc/ServiceAccount/create.md).

{% endlist %}


## Примеры {#examples}

### Добавить описание при создании {#add-description}

Создайте сервисный аккаунт с именем и описанием:

{% list tabs group=instructions %}

- CLI {#cli}

  ```bash
  yc iam service-account create --name my-robot \
    --description "this is my favorite service account"
  ```

- {{ TF }} {#tf}

  ```hcl
   resource "yandex_iam_service_account" "sa" {
     name        = "my-robot"
     description = "this is my favorite service account"
   }
  ```

- API {#api}

  ```bash
  curl \
    --request POST \
    --header 'Content-Type: application/json' \
    --header "Authorization: Bearer <IAM-токен>" \
    --data '{
      "folderId": "b1gvmob95yys********",
      "name": "my-robot",
      "description": "this is my favorite service account"
    }' \
    https://iam.{{ api-host }}/iam/v1/serviceAccounts
  ```

{% endlist %}

### Задать срок жизни сервисного аккаунта {#add-expires-at}

Создайте сервисный аккаунт с ограниченным сроком жизни. По истечении срока жизни система автоматически [заблокирует](../../concepts/users/service-accounts.md#sa-suspend) его.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) на панели сверху нажмите ![image](../../../_assets/console-icons/layout-side-content-left.svg) или ![image](../../../_assets/console-icons/chevron-down.svg) и выберите каталог, в котором хотите создать сервисный аккаунт.
  1. [Перейдите]({{ link-console-main }}/link/iam) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_iam }}**.
  1. На панели слева выберите ![FaceRobot](../../../_assets/console-icons/face-robot.svg) **{{ ui-key.yacloud.iam.label_service-accounts }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-accounts.button_add }}**.
  1. Введите [имя](*name) сервисного аккаунта.
  1. При необходимости добавьте описание сервисного аккаунта.
  1. Включите опцию **Автоматическая деактивация**.
  1. В поле **Дата деактивации** укажите срок жизни сервисного аккаунта.
  1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-account.popup-robot_button_add }}**.

- CLI {#cli}

  ```bash
  yc iam service-account create --name my-robot \
    --expires-at 2026-12-02T15:04:05Z
  ```

  Значение параметра `--expires-at` задается в формате [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339).

- API {#api}

  ```bash
  curl \
    --request POST \
    --header 'Content-Type: application/json' \
    --header "Authorization: Bearer <IAM-токен>" \
    --data '{
      "folderId": "<идентификатор_каталога>",
      "name": "<имя_сервисного_аккаунта>",
      "expiresAt": "2026-12-02T15:04:05Z"
    }' \
    https://iam.{{ api-host }}/iam/v1/serviceAccounts
  ```

  Значение поля `expiresAt` задается в формате [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339).

{% endlist %}

[*name]: {% include [name-format](../../../_popups/name-format-general.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](list-get.md)
* [{#T}](assign-role-for-sa.md)
* [{#T}](set-access-bindings.md)
* [{#T}](suspend-reactivate.md)
* [{#T}](../../concepts/users/service-accounts.md#sa-key)
