[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Trino](../index.md) > [Пошаговые инструкции](index.md) > Кластеры > Изменение кластера

# Изменение кластера Trino

После создания кластера вы можете изменить его настройки:

* [имя и описание кластера](#change-basic-settings);
* [сервисный аккаунт](#change-sa);
* [подсеть](#change-subnet);
* [группы безопасности](#change-sg);
* [параметры отказоустойчивого выполнения запросов](#change-retry-policy);
* [настройки выполнения запросов](#change-query-params);
* [конфигурацию координатора и воркеров](#change-configuration);
* [дополнительные настройки кластера](#change-additional-settings).

Подробнее о других изменениях кластера:

* [обновление версии Trino](cluster-version-update.md);
* [настройка технического обслуживания](cluster-maintenance.md);
* [настройка правил доступа к объектам кластера](access-control.md);
* [настройка ресурсных групп](manage-resource-groups.md).

## Изменить имя и описание кластера {#change-basic-settings}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. В блоке **Базовые параметры** измените имя и описание кластера.
    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить имя и описание кластера:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    2. Измените имя и описание кластера, выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --new-name <имя_кластера> \
          --description <описание_кластера>
        ```

        Где:

        * `--new-name` — новое имя кластера. Оно должно быть уникальным в рамках каталога.
        * `--description` — описание кластера.

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    {% note alert %}

    Не изменяйте имя кластера с помощью Terraform. Это приведет к удалению существующего кластера и созданию нового.

    {% endnote %}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените в описании кластера значение параметра `description`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          description = "<описание_кластера>"
          ...
        }
        ```

        Где `description` — описание кластера.

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "<список_изменяемых_параметров>",
          "name": "<имя_кластера>",
          "description": "<описание_кластера>"
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `name` — новое имя кластера. Оно должно быть уникальным в рамках каталога.
        * `description` — описание кластера.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "<путь_к_изменяемому_параметру_1>",
              "<путь_к_изменяемому_параметру_2>"
            ]
          },
          "name": "<имя_кластера>",
          "description": "<описание_кластера>"
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `name` — новое имя кластера. Оно должно быть уникальным в рамках каталога.
        * `description` — описание кластера.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить сервисный аккаунт {#change-sa}

Чтобы привязать новый сервисный аккаунт, вам нужна роль [iam.serviceAccounts.user](../../iam/security/index.md#iam-serviceAccounts-user) на этот аккаунт. Убедитесь, что у нового сервисного аккаунта есть роль [managed-trino.integrationProvider](../security.md#managed-trino-integrationProvider) на каталог Yandex Cloud, в котором находится кластер, и [права для используемых интеграций](../concepts/impersonation.md).

{% note warning %}

Если для доступа к объектам из Object Storage в кластере уже используется сервисный аккаунт, то его смена может привести к недоступности этих объектов и нарушению работы кластера. Перед изменением настроек сервисного аккаунта убедитесь, что кластер не использует соответствующие объекты.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. В блоке **Базовые параметры** выберите сервисный аккаунт или [создайте новый](../../iam/operations/sa/create.md#create-sa).
    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить сервисный аккаунт:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    1. Измените сервисный аккаунт, выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --service-account-id <идентификатор_сервисного_аккаунта>
        ```

        Где `--service-account-id` — идентификатор сервисного аккаунта.

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените в описании кластера значение параметра `service_account_id`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          service_account_id  = "<идентификатор_сервисного_аккаунта>"
          ...
        }
        ```

        Где `service_account_id` — идентификатор сервисного аккаунта.

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "serviceAccountId",
          "serviceAccountId": "<идентификатор_сервисного_аккаунта>"
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `serviceAccountId` — идентификатор сервисного аккаунта.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
            --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "service_account_id"
            ]
          },
          "service_account_id": "<идентификатор_сервисного_аккаунта>"
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `service_account_id` — идентификатор сервисного аккаунта.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить подсеть {#change-subnet}

Вы можете изменить подсеть кластера даже если он был [остановлен](cluster-stop.md#stop-cluster).

Вы можете выбрать для кластера другую подсеть в текущей [облачной сети](../../vpc/concepts/network.md#network). Если новая подсеть находится в другой [зоне доступности](../../overview/concepts/geo-scope.md), кластер будет перенесен в эту зону.

Перед изменением подсети убедитесь, что новая подсеть соответствует [требованиям](../concepts/network.md#subnet-requirements). При необходимости [настройте NAT-шлюз](../../vpc/operations/create-nat-gateway.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. В блоке **Сетевые настройки** выберите другую подсеть.
    1. Нажмите кнопку **Сохранить изменения**.

{% endlist %}

Если вы изменили подсеть остановленного кластера, [запустите его](cluster-stop.md#start-cluster).

## Изменить группы безопасности {#change-sg}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. В блоке **Сетевые настройки** выберите группы безопасности для кластера.
    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить группы безопасности:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    2. Измените группы безопасности, выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --security-group-ids <список_идентификаторов_групп_безопасности>
        ```

        Где `--security-group-ids` — список идентификаторов групп безопасности.

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените в описании кластера значение параметра `security_group_ids`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          security_group_ids  = [<список_идентификаторов_групп_безопасности>]
          ...
        }
        ```

        Где `security_group_ids` — список идентификаторов групп безопасности.

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "networkSpec.securityGroupIds",
          "networkSpec": {
            "securityGroupIds": [
              "<идентификатор_группы_безопасности_1>",
              "<идентификатор_группы_безопасности_2>"
            ]
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `networkSpec` — сетевые настройки:

            * `securityGroupIds` — список идентификаторов групп безопасности.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "network_spec.security_group_ids"
            ]
          },
          "network_spec": {
            "security_group_ids": [
              "<идентификатор_группы_безопасности_1>",
              "<идентификатор_группы_безопасности_2>"
            ]
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `network_spec` — сетевые настройки:

            * `security_group_ids` — список идентификаторов групп безопасности.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить параметры отказоустойчивого выполнения запросов {#change-retry-policy}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. В блоке **Политика перезапросов** измените параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md):

        * Измените **Тип объекта для перезапроса**.

        * Добавьте или удалите в поле **Параметры перезапросов** дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

        * Добавьте или удалите в поле **Параметры хранилища** дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

        * Измените **Тип хранилища** для Exchange Manager:

            * `serviceS3` — служебный бакет на стороне Managed Service for Trino.
            * `s3` — пользовательский [бакет Object Storage](../../storage/concepts/bucket.md). В поле **Имя бакета** укажите имя бакета. [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

            Подробнее о типах хранилища в разделе [Типы хранилища для Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage).

    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md):

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    2. Измените параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md), выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --retry-policy-enabled \
          --retry-policy <тип_объекта_для_перезапроса> \
          --retry-policy-additional-properties <список_дополнительных_параметров> \
          --retry-policy-exchange-manager-service-s3 \
          --retry-policy-exchange-manager-additional-properties <список_дополнительных_параметров>
        ```

        Где:

        * `--retry-policy-enabled` — включает политику перезапросов.

        * `--retry-policy` — способ повторного выполнения запросов. Возможные значения:

            * `query` — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.
            * `task` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.

        * `--retry-policy-additional-properties` — дополнительные параметры перезапросов в формате `<ключ>=<значение>`. [Подробнее о параметрах в документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

        * Параметры хранилища для Exchange Manager. Укажите один из двух параметров.

            * `--retry-policy-exchange-manager-service-s3` — использовать служебный бакет. Этот параметр указан в примере.
            * `--retry-policy-exchange-manager-s3-bucket <имя_пользовательского_бакета>` — использовать [свой бакет Object Storage](../../storage/concepts/bucket.md). [Назначьте](../../iam/operations/roles/grant.md) сервисному аккаунту кластера роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

            Подробнее о типах хранилища в разделе [Типы хранилища для Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage).

        * `--retry-policy-exchange-manager-additional-properties` — дополнительные параметры хранилища Exchange Manager в формате `<ключ>=<значение>`. [Подробнее о параметрах в документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Чтобы включить политику [отказоустойчивого выполнения запросов](../concepts/retry-policy.md), добавьте к описанию кластера блок `retry_policy`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          retry_policy = {
            policy = "<тип_объекта_для_перезапроса>"
            additional_properties = {
              <список_дополнительных_параметров_политики_перезапросов>
            }
            exchange_manager = {
              additional_properties = {
                <список_дополнительных_параметров_хранилища>
              }
              # Укажите один из двух блоков: service_s3 или s3.
              service_s3 = {}
              s3 = {
                bucket = "<имя_пользовательского_бакета>"
              }
            }
          }
          ...
        }
        ```
        
        Где:
        
        * `policy` — способ повторного выполнения запросов. Возможные значения:
        
            * `TASK` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
            * `QUERY` — повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.
        
        * `additional_properties` — дополнительные параметры повторного выполнения запросов в формате `"<ключ>" = "<значение>"`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).
        
        * `exchange_manager` — параметры хранилища Exchange Manager:
        
            * `additional_properties` — дополнительные параметры хранилища Exchange Manager в формате `"<ключ>" = "<значение>"`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).
            * Тип хранилища. Укажите один из двух блоков:
        
                * `service_s3` — использовать служебный бакет на стороне Managed Service for Trino. Оставьте блок пустым: `service_s3 = {}`.
                * `s3` — использовать пользовательский [бакет Object Storage](../../storage/concepts/bucket.md):
        
                    * `bucket` — имя бакета. [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.
        
                Подробнее о типах хранилища в разделе [Типы хранилища для Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage).

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "<список_изменяемых_параметров>",
          "trino": {
            "retryPolicy": {
              "policy": "<тип_объекта_для_перезапроса>",
              "exchangeManager": {
                "storage": {
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additionalProperties": {}
              },
              "additionalProperties": {}
            }
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `trino.retryPolicy` — параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md).

            * `policy` – способ повторного выполнения запросов. Возможные значения:

                * `TASK` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
                * `QUERY` – повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

            * `exchangeManager.storage` — тип бакета в качестве хранилища Exchange Manager. Укажите один из двух параметров:

                * `serviceS3` — использовать служебный бакет на стороне Managed Service for Trino. Оставьте объект пустым: `"serviceS3": {}`.
                * `s3.bucket` — имя пользовательского [бакета Object Storage](../../storage/concepts/bucket.md). [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

                Подробнее о типах хранилища в разделе [Типы хранилища для Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage).

            * `exchangeManager.additionalProperties` – дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

            * `additionalProperties` — дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "<путь_к_изменяемому_параметру_1>",
              "<путь_к_изменяемому_параметру_2>"
            ]
          },
          "trino": {
            "retry_policy": {
              "policy": "<тип_объекта_для_перезапроса>",
              "exchange_manager": {
                "storage": {
                  "s3": {
                    "bucket": "<имя_пользовательского_бакета>"
                  }
                },
                "additional_properties": {}
              },
              "additional_properties": {}
            }
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `trino.retry_policy` – параметры [отказоустойчивого выполнения запросов](../concepts/retry-policy.md).

            * `policy` – способ повторного выполнения запросов. Возможные значения:

                * `TASK` — в рамках запроса повторно выполняется промежуточное задание, вызвавшее сбой воркера.
                * `QUERY` – повторно выполняются все [этапы запроса](../concepts/index.md#query-execution), в котором произошел сбой воркера.

            * `exchange_manager.storage` — тип бакета в качестве хранилища Exchange Manager. Укажите один из двух параметров:

                * `service_s3` — использовать служебный бакет на стороне Managed Service for Trino. Оставьте значение пустым: `"service_s3": ""`.
                * `s3.bucket` — имя пользовательского [бакета Object Storage](../../storage/concepts/bucket.md). [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера должна быть назначена роль [storage.editor](../../storage/security/index.md#storage-editor) на этот бакет.

                Подробнее о типах хранилища в разделе [Типы хранилища для Exchange Manager](../concepts/retry-policy.md#exchange-manager-storage).

            * `exchange_manager.additional_properties` – дополнительные параметры хранилища Exchange Manager в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#id1).

            * `additional_properties` – дополнительные параметры в формате `ключ: значение`. Подробнее о параметрах в [документации Trino](https://trino.io/docs/current/admin/fault-tolerant-execution.html#advanced-configuration).

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить настройки выполнения запросов {#change-query-params}

{% list tabs group=instructions %}

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить настройки выполнения запросов и выделения ресурсов кластера для запросов:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    2. Измените настройки выполнения запросов и выделения ресурсов кластера для запросов, выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --query-properties <список_настроек>
        ```

        Где:

        * `--query-properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `<ключ>=<значение>`.

          {% note warning %}

          Все настройки, которые не были явно переданы в списке, будут переопределены на значения по умолчанию. Чтобы избежать этого, перечислите как измененные, так и сохраняемые настройки.

          {% endnote %}

          Подробнее о [настройках выделения ресурсов кластера для запросов](https://trino.io/docs/current/admin/properties-resource-management.html) и о [настройках выполнения запросов](https://trino.io/docs/current/admin/properties-query-management.html).

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените настройки выполнения запросов и выделения ресурсов кластера для запросов в блоке `query_properties`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          query_properties = {
            <список_настроек_выполнения_запросов>
            <список_настроек_выделения_ресурсов_кластера_для_запросов>
          }
          ...
        }
        ```
        
        Где:
        
        * `query_properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `"<ключ>" = "<значение>"`.
        
            Подробнее о [настройках выделения ресурсов кластера для запросов](https://trino.io/docs/current/admin/properties-resource-management.html) и о [настройках выполнения запросов](https://trino.io/docs/current/admin/properties-query-management.html).

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "trino.resourceManagement.query.properties",
          "trino": {
            "resourceManagement": {
              "query": {
                "properties": {
                  "<настройка_выполнения_запросов>": "<значение_1>",
                  "<настройка_выделения_ресурсов>": "<значение_2>"
                }
              }
            }
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую. В данном случае указан только один параметр, содержащий все настройки.

        * `resourceManagement.query.properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `ключ: значение`.

          {% note warning %}

          Все настройки, которые не были явно переданы в объекте, будут переопределены на значения по умолчанию. Чтобы избежать этого, перечислите как измененные, так и сохраняемые настройки.

          {% endnote %}

          Подробнее о [настройках выделения ресурсов кластера для запросов](https://trino.io/docs/current/admin/properties-resource-management.html) и о [настройках выполнения запросов](https://trino.io/docs/current/admin/properties-query-management.html).

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "trino.resource_management.query.properties"
            ]
          },
          "trino": {
            "resource_management": {
              "query": {
                "properties": {
                  "<настройка_выполнения_запросов>": "<значение_1>",
                  "<настройка_выделения_ресурсов>": "<значение_2>"
                }
              }
            }
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`. В данном случае указан только один параметр, содержащий все настройки.

        * `resource_management.query.properties` — настройки выполнения запросов и выделения ресурсов кластера для запросов в формате `ключ: значение`.

          {% note warning %}

          Все настройки, которые не были явно переданы в объекте, будут переопределены на значения по умолчанию. Чтобы избежать этого, перечислите как измененные, так и сохраняемые настройки.

          {% endnote %}

          Подробнее о [настройках выделения ресурсов кластера для запросов](https://trino.io/docs/current/admin/properties-resource-management.html) и о [настройках выполнения запросов](https://trino.io/docs/current/admin/properties-query-management.html).

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить конфигурацию координатора и воркеров {#change-configuration}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. Измените конфигурацию [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers).
    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить конфигурацию [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers):

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    1. Выполните одну из команд в зависимости от способа масштабирования воркеров:

        * Чтобы задать фиксированное количество воркеров:

            ```bash
            yc managed-trino cluster update <имя_или_идентификатор_кластера> \
              --coordinator resource-preset-id=<класс_хостов> \
              --worker resource-preset-id=<класс_хостов>,count=<количество_экземпляров>
            ```

        * Чтобы настроить автоматическое масштабирование воркеров:

            ```bash
            yc managed-trino cluster update <имя_или_идентификатор_кластера> \
              --coordinator resource-preset-id=<класс_хостов> \
              --worker resource-preset-id=<класс_хостов>,min-count=<минимальное_количество_экземпляров>,max-count=<максимальное_количество_экземпляров>
            ```

        Где:

        * `--coordinator` — конфигурация [координатора](../concepts/index.md#coordinator). В параметре `resource-preset-id` укажите [класс хостов](../concepts/instance-types.md) координатора.
        * `--worker` — конфигурация [воркеров](../concepts/index.md#workers):

            * `resource-preset-id` — [класс хостов](../concepts/instance-types.md) воркера.
            * `count` — фиксированное количество воркеров.
            * `min-count` — минимальное количество воркеров при автоматическом масштабировании.
            * `max-count` — максимальное количество воркеров при автоматическом масштабировании.

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените конфигурацию [координатора](../concepts/index.md#coordinator) и [воркеров](../concepts/index.md#workers) в блоках `coordinator` и `worker`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          coordinator = {
            resource_preset_id = "<класс_вычислительных_ресурсов>"
          }

          worker = {
            fixed_scale = {
              count = <количество_экземпляров>
            }
            resource_preset_id = "<класс_вычислительных_ресурсов>"
          }
          ...
        }
        ```

        Для автоматического масштабирования в блоке `worker` замените `fixed_scale` на `auto_scale`:

        ```hcl
        auto_scale = {
          min_count = <минимальное_количество_экземпляров>
          max_count = <максимальное_количество_экземпляров>
        }
        ```

        Где:

        * `coordinator` — конфигурация [координатора](../concepts/index.md#coordinator):

            * `resource_preset_id` — [класс хостов](../concepts/instance-types.md) координатора.

        * `worker` — конфигурация [воркера](../concepts/index.md#workers):

            * `resource_preset_id` — [класс хостов](../concepts/instance-types.md) воркера.

            * `fixed_scale` — фиксированное количество воркеров.

                * `count` — количество воркеров.

            * `auto_scale` — автоматическое масштабирование количества воркеров.

                * `min_count` — минимальное количество воркеров.
                * `max_count` — максимальное количество воркеров.

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "<список_изменяемых_параметров>",
          "trino": {
            "coordinatorConfig": {
              "resources": {
                "resourcePresetId": "<класс_хостов>"
              }
            },
            "workerConfig": {
              "resources": {
                "resourcePresetId": "<класс_хостов>"
              },
              "scalePolicy": {
                "fixedScale": {
                  "count": "<количество_экземпляров>"
                }
              }
            }
          }
        }
        ```

        Для автоматического масштабирования замените значение поля `trino.workerConfig.scalePolicy` следующим объектом:

        ```json
        {
          "autoScale": {
            "minCount": "<минимальное_количество_экземпляров>",
            "maxCount": "<максимальное_количество_экземпляров>"
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `trino.coordinatorConfig` — конфигурация [координатора](../concepts/index.md#coordinator):

            * `resources.resourcePresetId` — [класс хостов](../concepts/instance-types.md) координатора.

        * `trino.workerConfig` — конфигурация [воркера](../concepts/index.md#workers):

            * `resources.resourcePresetId` — [класс хостов](../concepts/instance-types.md) воркера.

            * `scalePolicy.fixedScale` — фиксированное количество воркеров.

                * `count` — количество воркеров.

            * `scalePolicy.autoScale` — автоматическое масштабирование количества воркеров.

                * `minCount` — минимальное количество воркеров.
                * `maxCount` — максимальное количество воркеров.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "<путь_к_изменяемому_параметру_1>",
              "<путь_к_изменяемому_параметру_2>"
            ]
          },
          "trino": {
            "coordinator_config": {
              "resources": {
                "resource_preset_id": "<класс_хостов>"
              }
            },
            "worker_config": {
              "resources": {
                "resource_preset_id": "<класс_хостов>"
              },
              "scale_policy": {
                "fixed_scale": {
                  "count": "<количество_экземпляров>"
                }
              }
            }
          }
        }
        ```

        Для автоматического масштабирования замените значение поля `trino.worker_config.scale_policy` следующим объектом:

        ```json
        {
          "auto_scale": {
            "min_count": "<минимальное_количество_экземпляров>",
            "max_count": "<максимальное_количество_экземпляров>"
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `trino.coordinator_config` — конфигурация [координатора](../concepts/index.md#coordinator):

            * `resources.resource_preset_id` — [класс хостов](../concepts/instance-types.md) координатора.

        * `trino.worker_config` — конфигурация [воркера](../concepts/index.md#workers):

            * `resources.resource_preset_id` — [класс хостов](../concepts/instance-types.md) воркера.

            * `scale_policy.fixed_scale` — фиксированное количество воркеров.

                * `count` — количество воркеров.

            * `scale_policy.auto_scale` — автоматическое масштабирование количества воркеров.

                * `min_count` — минимальное количество воркеров.
                * `max_count` — максимальное количество воркеров.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Изменить дополнительные настройки кластера {#change-additional-settings}

Если вы включаете отправку логов в Monium, проверьте, что сервисному аккаунту кластера назначена роль [managed-trino.integrationProvider](../security.md#managed-trino-integrationProvider) на каталог Yandex Cloud, в котором находится кластер.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Выберите кластер и нажмите кнопку **Редактировать** на панели сверху.
    1. Измените дополнительные настройки кластера:

        * **Защита от удаления** — защита кластера от непреднамеренного удаления пользователем.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * **Обслуживание** — настройки окна [технического обслуживания](../concepts/maintenance.md).

            * Чтобы разрешить проведение технического обслуживания в любое время, выберите **В любое время**.
            * Чтобы настроить параметры расписания, выберите **По расписанию**:
            
                1. Выберите один или несколько дней недели для окна обслуживания.
                1. В полях **С** и **До** задайте время начала и окончания окна по [UTC](https://ru.wikipedia.org/wiki/Всемирное_координированное_время). Продолжительность окна должна составлять от 1 до 24 часов с точностью до минуты.
                1. Если в этом окне допустима временная недоступность кластера, включите **Разрешить временную недоступность**. Эта настройка должна быть включена хотя бы для одного окна в расписании.
                1. Чтобы добавить еще одно окно, нажмите **Добавить окно** и задайте его параметры. Окна могут переходить через полночь и границу недели, но не должны пересекаться.
                1. Проверьте итоговое **Расписание по дням**. Задавать окна на каждый день недели необязательно.
            
                Чтобы удалить лишнее окно, нажмите ![image](../../_assets/console-icons/trash-bin.svg) рядом с ним. Кнопка удаления отображается, когда в расписании есть два или более окна; единственное окно удалить нельзя.

        * Для настройки отправки логов в Monium воспользуйтесь вкладкой Terraform, REST API или gRPC API.

    1. Измените параметры [TLS](../../glossary/tls.md). Можно изменить, добавить или удалить сертификаты.

    1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы изменить дополнительные настройки кластера:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        yc managed-trino cluster update --help
        ```

    1. Измените дополнительные настройки кластера, выполнив команду:

        ```bash
        yc managed-trino cluster update <имя_или_идентификатор_кластера> \
          --deletion-protection \
          --maintenance-window type=weekly,day=<день_недели>,hour=<порядковый_номер_часового_интервала> \
          --trusted-certs-from-files <список_путей_к_файлам_с_сертификатами>
        ```

        Где:

        * `--deletion-protection` — включает защиту кластера от непреднамеренного удаления.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `--maintenance-window` — настройки окна [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), где `type` — тип технического обслуживания:

            * `anytime` (по умолчанию) — в любое время.
            * `weekly` — по расписанию. Для этого значения дополнительно укажите:
            
                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.
            
                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        * `--trusted-certs-from-files` — список путей к файлам с доверенными сертификатами.

          Если вы хотите удалить все сертификаты, передайте параметр `--remove-trusted-certs`.

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Чтобы включить защиту кластера от непреднамеренного удаления, добавьте параметр `deletion_protection = true`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          deletion_protection = true
          ...
        }
        ```

        Где `deletion_protection` — защита кластера от непреднамеренного удаления: `true` или `false`.

        Защита кластера от удаления не распространяется на данные в подключенных источниках.

    1. Чтобы изменить время технического обслуживания (в т. ч. для выключенных кластеров), добавьте к описанию кластера блок `maintenance_window`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          ...
          maintenance_window = {
            type = <тип_технического_обслуживания>
            day  = <день_недели>
            hour = <порядковый_номер_часового_интервала>
          }
          ...
        }
        ```
        
        Где: 
        
        * `type` — тип технического обслуживания. Принимает значения:
        
            * `ANYTIME` (по умолчанию) — в любое время.
            * `WEEKLY` — по расписанию.
        
        * `day` — день недели для типа `WEEKLY`: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
        * `hour` — порядковый номер часового интервала по UTC для типа `WEEKLY`: от `1` до `24`.
        
          > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

    1. Чтобы включить отправку логов Trino в Monium, добавьте к описанию кластера блок `logging`:

        ```hcl
        resource "yandex_trino_cluster" "<имя_кластера>" {
          # Остальные настройки кластера.
        
          logging = {
            monium = {}
          }
        }
        ```
        
        Где:
        
        * `monium` — пустой блок для отправки логов в кластер Monium по умолчанию. Чтобы отключить отправку логов, удалите блок `logging` из конфигурации.
        * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.

        {% note info %}
        
        Чтобы пользователь мог читать логи кластера в Monium, [назначьте](../../iam/operations/roles/grant.md) ему роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог, в котором находится кластер.
        
        {% endnote %}

    1. Чтобы изменить параметры [TLS](../../glossary/tls.md):

       ```hcl
       resource "yandex_trino_cluster" "<имя_кластера>" {
         ...
         tls = {
           trusted_certificates = [<список_сертификатов>]
         }
         ...
       }
       ```
       
       Где:
       
       * `tls` — параметры TLS.
       
           ## Параметры TLS {#tls}
           
           Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
           
           ## TLS для PG и CH {#tls-pg-ch}
           
           {% note info %}
           
           Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
           
           {% endnote %}
           
           ## Список сертификатов {#cert-list}
           
           Передайте один или несколько пользовательских сертификатов в PEM-формате:
           
           * самоподписанный сертификат;
           * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.
       
           * `trusted_certificates` — список сертификатов, разделенных запятой.
       
             ## Параметры TLS {#tls}
             
             Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
             
             ## TLS для PG и CH {#tls-pg-ch}
             
             {% note info %}
             
             Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
             
             {% endnote %}
             
             ## Список сертификатов {#cert-list}
             
             Передайте один или несколько пользовательских сертификатов в PEM-формате:
             
             * самоподписанный сертификат;
             * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.
       
           ## Параметры TLS {#tls}
           
           Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
           
           ## TLS для PG и CH {#tls-pg-ch}
           
           {% note info %}
           
           Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
           
           {% endnote %}
           
           ## Список сертификатов {#cert-list}
           
           Передайте один или несколько пользовательских сертификатов в PEM-формате:
           
           * самоподписанный сертификат;
           * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

    1. Проверьте корректность настроек.

        1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
        1. Выполните команду:
        
           ```bash
           terraform validate
           ```
        
           Если в файлах конфигурации есть ошибки, Terraform на них укажет.

    1. Подтвердите изменение ресурсов.

        1. Выполните команду для просмотра планируемых изменений:
        
           ```bash
           terraform plan
           ```
        
           Если конфигурации ресурсов описаны верно, в терминале отобразится список изменяемых ресурсов и их параметров. Это проверочный этап: ресурсы не будут изменены.
        
        1. Если вас устраивают планируемые изменения, внесите их:
        
           1. Выполните команду:
        
              ```bash
              terraform apply
              ```
        
           1. Подтвердите изменение ресурсов.
           1. Дождитесь завершения операции.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "<список_изменяемых_параметров>",
          "deletionProtection": "<защита_от_удаления>",
          "logging": {
            "monium": {},
            "minLevel": "<уровень_логирования>"
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "trino": {
            "tls": {
              "trustedCertificates": ["<сертификат_pem>"]
            }
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            {% note warning %}

            В `updateMask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `updateMask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `deletionProtection` — защита кластера от непреднамеренного удаления. Укажите `true` или `false` без кавычек.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `logging` — параметры отправки логов в Monium. Чтобы отключить отправку, передайте путь `logging` в маске обновления и опустите блок `logging` в теле запроса.

            * `monium` — для отправки логов в кластер Monium по умолчанию укажите пустой объект `{}`.
            * `minLevel` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.

            {% note info %}
            
            Чтобы пользователь мог читать логи кластера в Monium, [назначьте](../../iam/operations/roles/grant.md) ему роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог, в котором находится кластер.
            
            {% endnote %}

        * `maintenanceWindow` — настройки окна [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание происходит в любое время.
            * `weeklyMaintenanceWindow` — техническое обслуживание происходит раз в неделю в указанное время:

              * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
              * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        * `trino.tls` — параметры [TLS](../../glossary/tls.md).

           ## Параметры TLS {#tls}
           
           Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
           
           ## TLS для PG и CH {#tls-pg-ch}
           
           {% note info %}
           
           Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
           
           {% endnote %}
           
           ## Список сертификатов {#cert-list}
           
           Передайте один или несколько пользовательских сертификатов в PEM-формате:
           
           * самоподписанный сертификат;
           * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

           * `trustedCertificates` — массив строк с сертификатами в формате PEM.

              ## Параметры TLS {#tls}
              
              Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
              
              ## TLS для PG и CH {#tls-pg-ch}
              
              {% note info %}
              
              Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
              
              {% endnote %}
              
              ## Список сертификатов {#cert-list}
              
              Передайте один или несколько пользовательских сертификатов в PEM-формате:
              
              * самоподписанный сертификат;
              * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

           ## Параметры TLS {#tls}
           
           Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
           
           ## TLS для PG и CH {#tls-pg-ch}
           
           {% note info %}
           
           Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
           
           {% endnote %}
           
           ## Список сертификатов {#cert-list}
           
           Передайте один или несколько пользовательских сертификатов в PEM-формате:
           
           * самоподписанный сертификат;
           * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        ```bash
        export IAM_TOKEN="<IAM-токен>"
        ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": {
            "paths": [
              "<путь_к_изменяемому_параметру_1>",
              "<путь_к_изменяемому_параметру_2>"
            ]
          },
          "deletion_protection": "<защита_от_удаления>",
          "logging": {
            "monium": {},
            "min_level": "<уровень_логирования>"
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "trino": {
            "tls": {
              "trusted_certificates": ["<сертификат_pem>"]
            }
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            {% cut "Формат перечисления настроек" %}

            ```yaml
            "update_mask": {
              "paths": [
                "<настройка_1>",
                "<настройка_2>",
                ...
                "<настройка_n>"
              ]
            }
            ```

            {% endcut %}

            {% note warning %}

            В `update_mask` укажите только те параметры, которые хотите изменить. Если не передать значение указанного параметра, он примет значение по умолчанию. Без `update_mask` это произойдет со всеми параметрами, которых нет в запросе.

            {% endnote %}

        * `deletion_protection` — защита кластера от непреднамеренного удаления. Укажите `true` или `false` без кавычек.

            Защита кластера от удаления не распространяется на данные в подключенных источниках.

        * `logging` — параметры отправки логов в Monium. Чтобы отключить отправку, передайте путь `logging` в маске обновления и опустите блок `logging` в теле запроса.

            * `monium` — для отправки логов в кластер Monium по умолчанию укажите пустой объект `{}`.
            * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.

            {% note info %}
            
            Чтобы пользователь мог читать логи кластера в Monium, [назначьте](../../iam/operations/roles/grant.md) ему роль [monium.logs.reader](../../monium/security/index.md#monium-logs-reader) на каталог, в котором находится кластер.
            
            {% endnote %}

        * `maintenance_window` — настройки окна [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание происходит в любое время.
            * `weekly_maintenance_window` — техническое обслуживание происходит раз в неделю в указанное время:

              * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
              * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        * `trino.tls` — параметры [TLS](../../glossary/tls.md).

          ## Параметры TLS {#tls}
          
          Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
          
          ## TLS для PG и CH {#tls-pg-ch}
          
          {% note info %}
          
          Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
          
          {% endnote %}
          
          ## Список сертификатов {#cert-list}
          
          Передайте один или несколько пользовательских сертификатов в PEM-формате:
          
          * самоподписанный сертификат;
          * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

          * `trusted_certificates` — массив строк с сертификатами в формате PEM.

            ## Параметры TLS {#tls}
            
            Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
            
            ## TLS для PG и CH {#tls-pg-ch}
            
            {% note info %}
            
            Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
            
            {% endnote %}
            
            ## Список сертификатов {#cert-list}
            
            Передайте один или несколько пользовательских сертификатов в PEM-формате:
            
            * самоподписанный сертификат;
            * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

          ## Параметры TLS {#tls}
          
          Managed Service for Trino будет использовать указанные сертификаты для подключения к пользовательским инсталляциям баз данных. Для управляемых баз данных TLS-сертификат добавляется в параметры подключения автоматически.
          
          ## TLS для PG и CH {#tls-pg-ch}
          
          {% note info %}
          
          Чтобы настроить TLS для коннекторов ClickHouse®, PostgreSQL или MySQL®, [создайте подключение](../../metadata-hub/operations/create-connection.md#on-premise-connection) к пользовательской инсталляции в Connection Manager. В настройках подключения включите использование TLS.
          
          {% endnote %}
          
          ## Список сертификатов {#cert-list}
          
          Передайте один или несколько пользовательских сертификатов в PEM-формате:
          
          * самоподписанный сертификат;
          * сертификат, выпущенный в стороннем центре сертификации с цепочкой промежуточных сертификатов.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          trino.api.cloud.yandex.net:443 \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}