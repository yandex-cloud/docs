[Документация Yandex Cloud](../../index.md) > [Yandex MPP Analytics for PostgreSQL](../index.md) > [Пошаговые инструкции](index.md) > Кластеры > Техническое обслуживание

# Техническое обслуживание кластера Yandex MPP Analytics for PostgreSQL

Вы можете управлять [техническим обслуживанием](../concepts/maintenance.md) кластера Yandex MPP Analytics for PostgreSQL, в том числе [настраивать моратории на обслуживание](#manage-maintenance-freeze).


## Получить список обслуживаний {#list-maintenance}

Для сервиса Yandex MPP Analytics for PostgreSQL можно получить список обслуживаний в:

* [облаке](#list-maintenance-cloud);
* [каталоге](#list-maintenance-folder);
* [кластере](#list-maintenance-cluster).


### Получить список обслуживаний в облаке {#list-maintenance-cloud}

{% list tabs group=instructions %}

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     yc managed-greenplum maintenance list \
       --cloud-id <идентификатор_облака> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--cloud-id` — идентификатор облака Yandex Cloud.

     * `--filter` — необязательный фильтр списка обслуживаний. Доступные поля:
     
         * `status` — статус обслуживания. Возможные значения:
     
             * `SCHEDULED` — запланировано;
             * `RUNNING` — выполняется;
             * `SUCCEEDED` — успешно завершено;
             * `CANCELLED` — отменено.
     
             Например: `--filter 'status="CANCELLED"'`.
     
         * `resource_type` — тип ресурса.
         * `resource_id` — идентификатор ресурса. Например: `--filter 'resource_id="<идентификатор_кластера>"'`.
     
     * `--order-by` — необязательный параметр сортировки. Укажите поле и направление сортировки через пробел в кавычках:
     
         * Поле сортировки:
             * `created_at` — дата и время создания обслуживания;
             * `start_scheduled_at` — запланированные дата и время начала обслуживания;
             * `started_at` — дата и время фактического начала обслуживания.
         * Направление сортировки: `asc` — по возрастанию, `desc` — по убыванию.
     
         Например: `--order-by 'created_at asc'`.

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-greenplum.cluster"'`.

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances?cloudId=<идентификатор_облака>'
      ```
    
      
      О том, как получить идентификатор облака, в [соответствующей инструкции](../../resource-manager/operations/cloud/get-id.md).
      
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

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
  
  1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cloud_id": "<идентификатор_облака>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.List
      ```
      
      
      О том, как получить идентификатор облака, в [соответствующей инструкции](../../resource-manager/operations/cloud/get-id.md).
      
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


### Получить список обслуживаний в каталоге {#list-maintenance-folder}

{% list tabs group=instructions %}

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     yc managed-greenplum maintenance list \
       --folder-id <идентификатор_каталога> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--folder-id` — идентификатор каталога, который можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).

     * `--filter` — необязательный фильтр списка обслуживаний. Доступные поля:
     
         * `status` — статус обслуживания. Возможные значения:
     
             * `SCHEDULED` — запланировано;
             * `RUNNING` — выполняется;
             * `SUCCEEDED` — успешно завершено;
             * `CANCELLED` — отменено.
     
             Например: `--filter 'status="CANCELLED"'`.
     
         * `resource_type` — тип ресурса.
         * `resource_id` — идентификатор ресурса. Например: `--filter 'resource_id="<идентификатор_кластера>"'`.
     
     * `--order-by` — необязательный параметр сортировки. Укажите поле и направление сортировки через пробел в кавычках:
     
         * Поле сортировки:
             * `created_at` — дата и время создания обслуживания;
             * `start_scheduled_at` — запланированные дата и время начала обслуживания;
             * `started_at` — дата и время фактического начала обслуживания.
         * Направление сортировки: `asc` — по возрастанию, `desc` — по убыванию.
     
         Например: `--order-by 'created_at asc'`.

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-greenplum.cluster"'`.

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances?folderId=<идентификатор_каталога>'
      ```
    
      
      Идентификатор каталога можно получить со [списком каталогов](../../resource-manager/operations/folder/get-id.md) в облаке.
      
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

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

  1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "folder_id": "<идентификатор_каталога>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.List
      ```

            
      Идентификатор каталога можно получить со [списком каталогов](../../resource-manager/operations/folder/get-id.md) в облаке.
      
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


### Получить список обслуживаний в кластере {#list-maintenance-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите [на страницу каталога](https://console.yandex.cloud).
  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **Обслуживание**.
  1. (Опционально) Выберите статус обслуживания над списком обслуживаний.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     yc managed-greenplum maintenance list \
       --resource-id <идентификатор_кластера> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--resource-id` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters).

     * `--filter` — необязательный фильтр списка обслуживаний. Доступные поля:
     
         * `status` — статус обслуживания. Возможные значения:
     
             * `SCHEDULED` — запланировано;
             * `RUNNING` — выполняется;
             * `SUCCEEDED` — успешно завершено;
             * `CANCELLED` — отменено.
     
             Например: `--filter 'status="CANCELLED"'`.
     
         * `resource_type` — тип ресурса.
         * `resource_id` — идентификатор ресурса. Например: `--filter 'resource_id="<идентификатор_кластера>"'`.
     
     * `--order-by` — необязательный параметр сортировки. Укажите поле и направление сортировки через пробел в кавычках:
     
         * Поле сортировки:
             * `created_at` — дата и время создания обслуживания;
             * `start_scheduled_at` — запланированные дата и время начала обслуживания;
             * `started_at` — дата и время фактического начала обслуживания.
         * Направление сортировки: `asc` — по возрастанию, `desc` — по убыванию.
     
         Например: `--order-by 'created_at asc'`.

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-greenplum.cluster"'`.

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances?resourceId=<идентификатор_кластера>'
      ```
    
      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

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

  1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "resource_id": "<идентификатор_кластера>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.List
      ```

      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


## Получить информацию об обслуживании {#get-maintenance}

{% list tabs group=instructions %}

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance get --help
     ```

  1. Получите информацию об обслуживании:

     ```bash
     yc managed-greenplum maintenance get <идентификатор_обслуживания>
     ```

     Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Maintenance.Get](../api-ref/Maintenance/get.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances/<идентификатор_обслуживания>'
      ```
    
      Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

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
  
  1. Воспользуйтесь вызовом [MaintenanceService.Get](../api-ref/grpc/Maintenance/get.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "maintenance_id": "<идентификатор_обслуживания>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.Get
      ```

      Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

{% endlist %}


## Получить логи технического обслуживания кластера {#maintenance-logs}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите [на страницу каталога](https://console.yandex.cloud).
  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **Обслуживание**.
  1. Выберите нужное обслуживание. Откроется страница обслуживания.
  1. Нажмите ссылку **Логи задания**.

{% endlist %}


## Перенести запланированное обслуживание {#postpone-planned-maintenance}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите [на страницу каталога](https://console.yandex.cloud).
  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **Обслуживание**.
  1. В строке обслуживания со статусом **Запланировано** нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите пункт ![image](../../_assets/console-icons/arrow-uturn-cw-right.svg) **Перенести**.
  1. Выберите тип переноса запланированного обслуживания:
    
      * **На следующее окно** — перенос на следующее окно обслуживания.
      * **Выбрать дату (UTC)** — перенос на конкретную дату и интервал времени по UTC.

        Для этого переноса выберите дату и интервал времени по UTC.

        От первоначально запланированной даты обслуживание можно перенести:
        * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
        * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
        * Не более чем на две недели — для всех остальных видов обслуживания.
  
  1. Нажмите кнопку **Перенести**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Чтобы перенести запланированное обслуживание:
    
  1. Посмотрите описание команды CLI для изменения времени запланированного обслуживания:
    
      ```bash
      yc managed-greenplum cluster reschedule-maintenance --help
      ```
  
  1. Перенесите обслуживание:
    
      ```bash
      yc managed-greenplum cluster reschedule-maintenance <имя_или_идентификатор_кластера> \
        --reschedule-type <тип_переноса>
      ```
    
      Где `--reschedule-type` — тип переноса:
    
      * `next-available-window` — ближайшее доступное окно обслуживания.
      * `specific-time` — конкретная дата и время по UTC.
        
        Для этого значения дополнительно передайте параметр `--delayed-until` — временная метка в одном из следующих форматов:
    
        * [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt);
        * ЧЧ:ММ:СС;
        * относительное время, на которое нужно перенести обслуживание.
    
        > Примеры: `2006-01-02T15:04:05Z`, `15:04:05`, `2h`, `3h30m ago`.

        От первоначально запланированной даты обслуживание можно перенести:
        * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
        * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
        * Не более чем на две недели — для всех остальных видов обслуживания.
    
      Имя и идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

  Чтобы перенести обслуживание по его идентификатору:

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance reschedule --help
     ```

  1. Выполните команду:

     ```bash
     yc managed-greenplum maintenance reschedule <идентификатор_обслуживания> \
       --reschedule-type <тип_переноса> \
       --scheduled-at <временная_метка>
     ```

     Где:

     * `<идентификатор_обслуживания>` — идентификатор, который можно получить со [списком обслуживаний](#list-maintenance).
     * `--reschedule-type` — тип переноса: `next-available-window` для переноса на ближайшее окно или `specific-time` для переноса на определенные дату и время.
     * `--scheduled-at` — временная метка для типа переноса `specific-time`, например `2006-01-02T15:04:05Z` в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt). Для `next-available-window` этот параметр указывать не нужно.

- REST API {#api}
  
  Перенести запланированное обслуживание можно с помощью одного из методов:
  
  * [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md)
  * [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md)
  
  Чтобы перенести запланированное обслуживание с помощью метода `Cluster.RescheduleMaintenance`:

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/clusters/<идентификатор_кластера>:rescheduleMaintenance' \
        --data '{
                  "rescheduleType": "<тип_переноса>"
                }'
      ```

      Где `rescheduleType` — тип переноса:
    
      * `NEXT_AVAILABLE_WINDOW` — ближайшее доступное окно обслуживания.
      * `SPECIFIC_TIME` — конкретная дата и время по UTC.
        
        Для этого значения дополнительно передайте параметр `delayedUntil` — временная метка в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
    
        От первоначально запланированной даты обслуживание можно перенести:
        * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
        * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
        * Не более чем на две недели — для всех остальных видов обслуживания.
    
      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation).

  Чтобы перенести запланированное обслуживание с помощью метода `Maintenance.Reschedule`:
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
      
  1. Воспользуйтесь методом [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
        --data '{
                  "rescheduleType": "<тип_переноса>"
                }'
      ```
    
      Где:
      
      * `<идентификатор_обслуживания>` — идентификатор обслуживания, который можно получить со [списком обслуживаний](#list-maintenance).

      * `rescheduleType` — тип переноса:
        
        * `NEXT_AVAILABLE_WINDOW` — ближайшее доступное окно обслуживания.
        * `SPECIFIC_TIME` — конкретная дата и время по UTC.
        
          Для этого значения дополнительно передайте параметр `scheduledAt` — временная метка в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
    
          От первоначально запланированной даты обслуживание можно перенести:
          * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
          * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
          * Не более чем на две недели — для всех остальных видов обслуживания.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}
  
  Перенести запланированное обслуживание можно с помощью одного из вызовов:
  
  * [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md)
  * [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md)

  Чтобы перенести запланированное обслуживание с помощью вызова `ClusterService.RescheduleMaintenance`:

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```

  1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
     
     ```bash
     cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
     ```
     
     Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

  1. Воспользуйтесь вызовом [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/cluster_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "reschedule_type": "<тип_переноса>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.ClusterService.RescheduleMaintenance
      ```

      Где `reschedule_type` — тип переноса:
    
      * `NEXT_AVAILABLE_WINDOW` — ближайшее доступное окно обслуживания.
      * `SPECIFIC_TIME` — конкретная дата и время по UTC.
        
        Для этого значения дополнительно передайте параметр `delayed_until` — временная метка в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.

        От первоначально запланированной даты обслуживание можно перенести:
        * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
        * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
        * Не более чем на две недели — для всех остальных видов обслуживания.
    
      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation).

  Чтобы перенести запланированное обслуживание с помощью вызова `MaintenanceService.Reschedule`:
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
  
     ```bash
     export IAM_TOKEN="<IAM-токен>"
     ```
  
  1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
     
     ```bash
     cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
     ```
     
     Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.
  
  1. Воспользуйтесь вызовом [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
      
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "maintenance_id": "<идентификатор_обслуживания>",
              "reschedule_type": "<тип_переноса>",
              "scheduled_at": "<временная_метка>"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.Reschedule
      ```
      
      Где:

      * `maintenance_id` — идентификатор обслуживания, который можно получить со [списком обслуживаний](#list-maintenance).
      * `reschedule_type` — тип переноса:
      
        * `NEXT_AVAILABLE_WINDOW` — ближайшее доступное окно обслуживания.
        * `SPECIFIC_TIME` — конкретная дата и время по UTC.
        
          Для этого значения дополнительно передайте параметр `scheduled_at` — временная метка в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.

          От первоначально запланированной даты обслуживание можно перенести:
          * Не более чем на два с половиной месяца — для мажорных обновлений версии Greenplum®, например с 6.28.20 до 6.29.8.
          * Не более чем на один месяц — для обновлений между минорными версиями Greenplum®, например с 6.29.1 до 6.29.2.
          * Не более чем на две недели — для всех остальных видов обслуживания.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

{% endlist %}

## Провести запланированное обслуживание немедленно {#exec-planned-maintenance}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите [на страницу каталога](https://console.yandex.cloud).
  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **Обслуживание**.
  1. В строке нужного обслуживания нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите пункт ![image](../../_assets/console-icons/triangle-right.svg) **Провести сейчас**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Чтобы провести запланированное обслуживание немедленно:
    
  1. Посмотрите описание команды CLI для изменения времени запланированного обслуживания:
    
      ```bash
      yc managed-greenplum cluster reschedule-maintenance --help
      ```
  
  1. Проведите запланированное обслуживание немедленно:
    
      ```bash
      yc managed-greenplum cluster reschedule-maintenance <имя_или_идентификатор_кластера> \
        --reschedule-type immediate
      ```
    
      Имя и идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

  Чтобы провести обслуживание немедленно по его идентификатору:

  1. Посмотрите описание команды CLI:

     ```bash
     yc managed-greenplum maintenance reschedule --help
     ```

  1. Выполните команду:

     ```bash
     yc managed-greenplum maintenance reschedule <идентификатор_обслуживания> \
       --reschedule-type immediate
     ```

     Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).

- REST API {#api}
  
  Провести запланированное обслуживание немедленно можно с помощью одного из методов:
  
  * [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md)
  * [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md)

  Чтобы провести запланированное обслуживание немедленно с помощью метода `Cluster.RescheduleMaintenance`:
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/clusters/<идентификатор_кластера>:rescheduleMaintenance' \
        --data '{
                  "rescheduleType": "IMMEDIATE"
                }'
      ```
    
      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation).

  Чтобы провести запланированное обслуживание немедленно с помощью метода `Maintenance.Reschedule`:
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
      
  1. Воспользуйтесь методом [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
        --data '{
                  "rescheduleType": "IMMEDIATE"
                }'
      ```
    
      Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}
  
  Провести запланированное обслуживание немедленно можно с помощью одного из вызовов:
  
  * [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md)
  * [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md)
  
  Чтобы провести запланированное обслуживание немедленно с помощью вызова `ClusterService.RescheduleMaintenance`:

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```

  1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
     
     ```bash
     cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
     ```
     
     Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

  1. Воспользуйтесь вызовом [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/cluster_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "reschedule_type": "IMMEDIATE"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.ClusterService.RescheduleMaintenance
      ```
    
      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation).

  Чтобы провести запланированное обслуживание немедленно с помощью вызова `MaintenanceService.Reschedule`:

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
  
     ```bash
     export IAM_TOKEN="<IAM-токен>"
     ```
  
  1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
     
     ```bash
     cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
     ```
     
     Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.
  
  1. Воспользуйтесь вызовом [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
      
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "maintenance_id": "<идентификатор_обслуживания>",
              "reschedule_type": "IMMEDIATE"
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.MaintenanceService.Reschedule
      ```
      
      Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настроить окно обслуживания {#set-maintenance-window}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Перейдите [на страницу каталога](https://console.yandex.cloud).
  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Нажмите на имя нужного кластера и выберите вкладку **Обслуживание**.
  1. В правом верхнем углу страницы нажмите кнопку ![image](../../_assets/console-icons/calendar.svg) **Настроить окно обслуживания**.
  1. Выберите окно обслуживания:
    
      * **В любое время** — обслуживание проводится в любое время.
      * **По расписанию** — обслуживание проводится по расписанию, в выбранный день недели и интервал времени по UTC.

        Для этого типа обслуживания выберите начало окна обслуживания: день недели и интервал времени по UTC.

  1. Нажмите кнопку **Сохранить**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  Чтобы настроить окно технического обслуживания:
    
  1. Посмотрите описание команды CLI для изменения настроек кластера:
    
      ```bash
      yc managed-greenplum cluster update --help
      ```
  
  1. Настройте окно технического обслуживания:
    
      ```bash
      yc managed-greenplum cluster update <имя_или_идентификатор_кластера> \
        --maintenance-window type=<тип_технического_обслуживания>,`
                            `day=<день_недели>,`
                            `hour=<порядковый_номер_часового_интервала>
      ```
    
      Где `type` — тип технического обслуживания:

      * `anytime` (по умолчанию) — в любое время.
      * `weekly` — по расписанию. Для этого значения дополнительно укажите:
      
          * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
          * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.
      
            > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.
    
      Имя и идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).


- Terraform {#tf}

  1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

      Как создать такой файл, читайте в разделе [Создание кластера](cluster-create.md).

      Полный список доступных для изменения полей конфигурации кластера Yandex MPP Analytics for PostgreSQL вы найдете в [документации провайдера Terraform](../../terraform/resources/mdb_greenplum_cluster.md).

  1. Чтобы настроить [окно технического обслуживания](../concepts/maintenance.md#maintenance-window), добавьте к описанию кластера блок `maintenance_window`:
  
      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<локальное_имя_кластера>" {
        ...
        maintenance_window {
          type = "<тип_технического_обслуживания>"
          day  = "<день_недели>"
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

      {% note warning "Ограничения по времени" %}
      
      Провайдер Terraform ограничивает время на выполнение всех операций с кластером Yandex MPP Analytics for PostgreSQL 120 минутами.
      
      Операции, длящиеся дольше указанного времени, прерываются.
      
      {% cut "Как изменить эти ограничения?" %}
      
      Добавьте к описанию кластера блок `timeouts`, например:
      
      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<имя кластера>" {
        ...
        timeouts {
          create = "1h30m" # Полтора часа
          update = "2h"    # 2 часа
          delete = "30m"   # 30 минут
        }
      }
      ```
      
      {% endcut %}
      
      {% endnote %}


- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:
      
      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```
  
  1. Воспользуйтесь методом [Cluster.Update](../api-ref/Cluster/update.md) и выполните запрос, например с помощью [cURL](https://curl.se/):
  
      ```bash
      curl \
        --request PATCH \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/clusters/<идентификатор_кластера>' \
        --data '{
                  "updateMask": "maintenanceWindow",
                  "maintenanceWindow": {
                    "weeklyMaintenanceWindow": {
                      "day": "<день_недели>",
                      "hour": "<порядковый_номер_часового_интервала>"
                    }
                  }
                }'
      ```
    
      Где:

      * `updateMask` — перечень изменяемых параметров в строку через запятую.

        В этом примере передается только один параметр `maintenanceWindow`.

        {% note warning %}

        При изменении кластера все параметры изменяемого объекта, которые не были явно переданы в запросе, будут переопределены на значения по умолчанию. Чтобы избежать этого, перечислите настройки, которые вы хотите изменить, в параметре `updateMask`.

        {% endnote %}

      * `maintenanceWindow` — настройки [окна технического обслуживания](../concepts/maintenance.md#maintenance-window). Передайте один из параметров:

        * `anytime` (по умолчанию) — разрешает проводить техническое обслуживание в любое время.
          
          Параметр передается как пустой объект: `"anytime": {}`.
        
        * `weeklyMaintenanceWindow` — техническое обслуживание проводится раз в неделю в указанное время:

          * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
          * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

            > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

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

  1. Воспользуйтесь вызовом [ClusterService.Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/cluster_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "update_mask": {
                "paths": [
                  "maintenance_window"
                ]
              },
              "maintenance_window": {
                "weekly_maintenance_window": {
                  "day": "<день_недели>",
                  "hour": "<порядковый_номер_часового_интервала>"
                }
              }
            }' \
        mdb.api.cloud.yandex.net:443 \
        yandex.cloud.mdb.greenplum.v1.ClusterService.Update
      ```
    
      Где:

      * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

        {% cut "Формат перечисления настроек" %}

        ```yaml
        "update_mask": {
          "paths": [
            "<настройка_1>",
            "<настройка_2>",
            ...
            "<настройка_N>"
          ]
        }
        ```

        {% endcut %}

        В этом примере передается только один параметр `maintenance_window`.

        {% note warning %}

        При изменении кластера все параметры изменяемого объекта, которые не были явно переданы в запросе, будут переопределены на значения по умолчанию. Чтобы избежать этого, перечислите настройки, которые вы хотите изменить, в параметре `update_mask`.

        {% endnote %}

      * `maintenance_window` — настройки [окна технического обслуживания](../concepts/maintenance.md#maintenance-window). Передайте один из параметров:

        * `anytime` (по умолчанию) — разрешает проводить техническое обслуживание в любое время.
          
          Параметр передается как пустой объект: `"anytime": {}`.

        * `weekly_maintenance_window` — техническое обслуживание проводится раз в неделю в указанное время:

          * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
          * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

            > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

      Идентификатор кластера можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настроить мораторий на обслуживание {#manage-maintenance-freeze}

В кластере Yandex MPP Analytics for PostgreSQL можно управлять [мораториями на обслуживание](../concepts/maintenance.md#freeze-maintenances).

Для управления мораториями вы можете:

* [Получить список мораториев для кластера](#list-freezes).
* [Получить информацию о моратории](#get-freeze).
* [Получить информацию о лимитах моратория для кластера](#freeze-limits).
* [Создать мораторий](#create-freeze).
* [Отменить мораторий](#cancel-freeze).

### Получить список мораториев для кластера {#list-freezes}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Выберите кластер и на вкладке **Обслуживание** перейдите к мораториям на обслуживание.
  1. Посмотрите список мораториев. При необходимости отфильтруйте список по статусу или найдите мораторий по идентификатору или автору с помощью поля над списком.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для получения списка мораториев:

      ```bash
      yc managed-greenplum maintenance change-freeze list --help
      ```

  1. Выполните команду:

      ```bash
      yc managed-greenplum maintenance change-freeze list \
         --resource-path id=<идентификатор_кластера>,type=managed-greenplum.cluster
      ```

      Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```

  1. Воспользуйтесь методом [ChangeFreeze.List](../api-ref/ChangeFreeze/list.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

     ```bash
     curl \
       --request GET \
       --header "Authorization: Bearer $IAM_TOKEN" \
       --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/changeFreezes' \
       --data '{
                 "resourcePath": [
                   {
                     "id": "<идентификатор_кластера>",
                     "type": "managed-greenplum.cluster"
                   }
                 ]
               }'
     ```

      Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/list.md#yandex.cloud.maintenance.v2.ListChangeFreezesResponse).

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
    1. Воспользуйтесь вызовом [ChangeFreezeService.List](../api-ref/grpc/ChangeFreeze/list.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/change_freeze_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "resource_path": [
                    {
                      "id": "<идентификатор_кластера>",
                      "type": "managed-greenplum.cluster"
                    }
                  ]
                }' \
            mdb.api.cloud.yandex.net:443 \
            yandex.cloud.mdb.greenplum.v1.ChangeFreezeService.List
        ```

        Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/list.md#yandex.cloud.maintenance.v2.ListChangeFreezesResponse).

{% endlist %}

### Получить информацию о моратории {#get-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Выберите кластер и на вкладке **Обслуживание** перейдите к мораториям на обслуживание.
  1. Найдите нужный мораторий в списке. В строке моратория указаны его идентификатор, статус, даты начала и окончания по UTC, продолжительность, автор и причина.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для получения информации о моратории:

      ```bash
      yc managed-greenplum maintenance change-freeze get --help
      ```

  1. Выполните команду:

      ```bash
      yc managed-greenplum maintenance change-freeze get <идентификатор_моратория>
      ```

      Идентификатор моратория можно [получить со списком мораториев](#list-freezes).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```

  1. Воспользуйтесь методом [ChangeFreeze.Get](../api-ref/ChangeFreeze/get.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

     ```bash
     curl \
       --request GET \
       --header "Authorization: Bearer $IAM_TOKEN" \
       --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/changeFreezes/<идентификатор_моратория>'
     ```

      Идентификатор моратория можно [получить со списком мораториев](#list-freezes).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/get.md#yandex.cloud.maintenance.v2.ChangeFreeze).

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
    1. Воспользуйтесь вызовом [ChangeFreezeService.Get](../api-ref/grpc/ChangeFreeze/get.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/change_freeze_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                   "change_freeze_id": "<идентификатор_моратория>"
                }' \
            mdb.api.cloud.yandex.net:443 \
            yandex.cloud.mdb.greenplum.v1.ChangeFreezeService.Get
        ```

        Идентификатор моратория можно [получить со списком мораториев](#list-freezes).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/get.md#yandex.cloud.maintenance.v2.ChangeFreeze).

{% endlist %}

### Получить информацию о лимитах моратория для кластера {#freeze-limits}

Следующие лимиты применяются для всех мораториев на обслуживание каждого кластера:

* Максимальная продолжительность каждого моратория.
* Минимальный интервал между мораториями.
* Общая продолжительность всех мораториев в течение календарного года.
* Максимальное время до начала моратория при его создании.

Также информация о лимитах включает доступный остаток времени мораториев и время, использованное на моратории в текущем году, для указанного кластера.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Выберите кластер и на вкладке **Обслуживание** перейдите к мораториям на обслуживание.
  1. Нажмите кнопку со значком ![image](../../_assets/console-icons/calendar.svg) над списком мораториев. В открывшемся окне показано использованное и доступное время мораториев.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для получения информации о доступных лимитах мораториев:

      ```bash
      yc managed-greenplum maintenance change-freeze get-limits --help
      ```

  1. Выполните команду:

      ```bash
      yc managed-greenplum maintenance change-freeze get-limits <идентификатор_кластера>
      ```

      Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      ```bash
      export IAM_TOKEN="<IAM-токен>"
      ```

  1. Воспользуйтесь методом [ChangeFreeze.GetLimits](../api-ref/ChangeFreeze/getLimits.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

     ```bash
     curl \
       --request GET \
       --header "Authorization: Bearer $IAM_TOKEN" \
       --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/changeFreezeLimits?resourceId=<идентификатор_кластера>'
     ```

     Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/getLimits.md#yandex.cloud.maintenance.v2.ChangeFreezeLimitsResponse).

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
    1. Воспользуйтесь вызовом [ChangeFreezeService.GetLimits](../api-ref/grpc/ChangeFreeze/getLimits.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/change_freeze_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "resource_id": "<идентификатор_кластера>"
                }' \
            mdb.api.cloud.yandex.net:443 \
            yandex.cloud.mdb.greenplum.v1.ChangeFreezeService.GetLimits
        ```

        Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/getLimits.md#yandex.cloud.maintenance.v2.ChangeFreezeLimitsResponse).

{% endlist %}

### Создать мораторий {#create-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Выберите кластер и на вкладке **Обслуживание** перейдите к мораториям на обслуживание.
  1. Нажмите кнопку со значком ![image](../../_assets/console-icons/calendar.svg) над списком мораториев.
  1. Укажите даты и время начала и окончания периода по UTC. При необходимости укажите причину моратория длиной до 256 символов.
  1. Чтобы создать несколько мораториев, нажмите кнопку **Добавить период** под последним периодом и укажите параметры нового периода.

     Если периодов несколько, вы можете удалить любой из них с помощью значка ![image](../../_assets/console-icons/trash-bin.svg) в блоке периода. В форме должен остаться хотя бы один период.

  1. Нажмите **Сохранить**.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для создания моратория на обслуживание:

      ```bash
      yc managed-greenplum maintenance change-freeze create --help
      ```

  1. Выполните команду:

      ```bash
      yc managed-greenplum maintenance change-freeze create <идентификатор_кластера> \
         --start-at <временная_метка> \
         --end-at <временная_метка> \
         --reason <описание_причины_моратория>
      ```

      Где:

      * `<идентификатор_кластера>` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.
      * `--start-at` — временная метка начала моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
      * `--end-at` — временная метка окончания моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt).
      * `--reason` — описание причины моратория. Максимальная длина — 256 символов.


- Terraform {#tf}

  Чтобы создать мораторий на обслуживание:

  1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

     Инструкцию по созданию такого файла читайте в разделе [Создание кластера](cluster-create.md).

     Полный список доступных для изменения полей конфигурации кластера Yandex MPP Analytics for PostgreSQL вы найдете в [документации провайдера Terraform](../../terraform/resources/mdb_greenplum_cluster.md).

  1. Добавьте к описанию кластера Yandex MPP Analytics for PostgreSQL ресурс `yandex_mdb_greenplum_cluster_change_freeze`.

     ```hcl
     resource "yandex_mdb_greenplum_cluster_change_freeze" "<имя_моратория>" {
       resource_id = "<идентификатор_кластера>"
       start_at    = "<временная_метка>"
       end_at      = "<временная_метка>"
       reason      = "<описание_причины_моратория>"
     }
     ```

     Где:

     * `start_at` — временная метка начала моратория.
     * `end_at` — временная метка окончания моратория.
     * (опционально) `reason` — текстовое описание причины моратория. Максимальная длина — 256 символов.

     Временная метка должна иметь формат [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt). Пример: `2006-01-02T15:04:05Z`.

     Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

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

  1. Воспользуйтесь методом [ChangeFreeze.Create](../api-ref/ChangeFreeze/create.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

     ```bash
     curl \
       --request POST \
       --header "Authorization: Bearer $IAM_TOKEN" \
       --header "Content-Type: application/json" \
       --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/changeFreezes' \
       --data '{
                 "resourceId": "<идентификатор_кластера>",
                 "startAt": "<временная_метка>",
                 "endAt": "<временная_метка>",
                 "reason": "<описание_причины_моратория>"
               }'
     ```

     Где:

     * `startAt` — временная метка начала моратория.
     * `endAt` — временная метка окончания моратория.
     * (опционально) `reason` — текстовое описание причины моратория. Максимальная длина — 256 символов.

      Временная метка должна иметь формат [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt). Пример: `2006-01-02T15:04:05Z`.

      Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/create.md#yandex.cloud.operation.Operation).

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
  1. Воспользуйтесь вызовом [ChangeFreezeService.Create](../api-ref/grpc/ChangeFreeze/create.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

     ```bash
     grpcurl \
       -format json \
       -import-path ~/cloudapi/ \
       -import-path ~/cloudapi/third_party/googleapis/ \
       -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/change_freeze_service.proto \
       -rpc-header "Authorization: Bearer $IAM_TOKEN" \
       -d '{
             "resource_id": "<идентификатор_кластера>",
             "start_at": "<временная_метка>",
             "end_at": "<временная_метка>",
             "reason": "<описание_причины_моратория>"
           }' \
       mdb.api.cloud.yandex.net:443 \
       yandex.cloud.mdb.greenplum.v1.ChangeFreezeService.Create
     ```

     Где:

     * `start_at` — временная метка начала моратория.
     * `end_at` — временная метка окончания моратория.
     * (опционально) `reason` — текстовое описание причины моратория. Максимальная длина — 256 символов.

      Временная метка должна иметь формат [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt). Пример: `2006-01-02T15:04:05Z`.

      Идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/create.md#yandex.cloud.operation.Operation).

{% endlist %}

### Отменить мораторий {#cancel-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
  1. Выберите кластер и на вкладке **Обслуживание** перейдите к мораториям на обслуживание.
  1. В строке нужного моратория нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите действие отмены моратория.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды CLI для отмены моратория на обслуживание:

      ```bash
      yc managed-greenplum maintenance change-freeze terminate --help
      ```

  1. Выполните команду:

      ```bash
      yc managed-greenplum maintenance change-freeze terminate <идентификатор_моратория>
      ```

      Идентификатор моратория можно [получить со списком мораториев](#list-freezes).


- Terraform {#tf}

  Чтобы отменить мораторий на обслуживание:

  1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

     Инструкцию по созданию такого файла читайте в разделе [Создание кластера](cluster-create.md).

  1. Удалите из описания кластера Yandex MPP Analytics for PostgreSQL ресурс `yandex_mdb_greenplum_cluster_change_freeze`, соответствующий отменяемому мораторию.

  1. Проверьте корректность настроек.

     1. В командной строке перейдите в каталог, в котором расположены актуальные конфигурационные файлы Terraform с планом инфраструктуры.
     1. Выполните команду:
     
        ```bash
        terraform validate
        ```
     
        Если в файлах конфигурации есть ошибки, Terraform на них укажет.

  1. Введите слово `yes` и нажмите **Enter**.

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

     {% note warning "Ограничения по времени" %}
     
     Провайдер Terraform ограничивает время на выполнение операций с кластером Managed Service for PostgreSQL:
     
     * создание, в том числе путем восстановления из резервной копии, — 30 минут;
     * изменение — 60 минут;
     * удаление — 15 минут.
     
     Операции, длящиеся дольше указанного времени, прерываются.
     
     {% cut "Как изменить эти ограничения?" %}
     
     Добавьте к описанию кластера блок `timeouts`, например:
     
     ```hcl
     resource "yandex_mdb_postgresql_cluster" "<имя_кластера>" {
       ...
       timeouts {
         create = "1h30m" # Полтора часа
         update = "2h"    # 2 часа
         delete = "30m"   # 30 минут
       }
     }
     ```
     
     {% endcut %}
     
     {% endnote %}


- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

     ```bash
     export IAM_TOKEN="<IAM-токен>"
     ```

  1. Воспользуйтесь методом [ChangeFreeze.Terminate](../api-ref/ChangeFreeze/terminate.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

     ```bash
     curl \
       --request POST \
       --header "Authorization: Bearer $IAM_TOKEN" \
       --header "Content-Type: application/json" \
       --url 'https://mdb.api.cloud.yandex.net/managed-greenplum/v1/changeFreezes/<идентификатор_моратория>:terminate'
     ```

     Идентификатор моратория можно [получить со списком мораториев](#list-freezes).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation).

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
  1. Воспользуйтесь вызовом [ChangeFreezeService.Terminate](../api-ref/grpc/ChangeFreeze/terminate.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

     ```bash
     grpcurl \
       -format json \
       -import-path ~/cloudapi/ \
       -import-path ~/cloudapi/third_party/googleapis/ \
       -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/change_freeze_service.proto \
       -rpc-header "Authorization: Bearer $IAM_TOKEN" \
       -d '{
             "change_freeze_id": "<идентификатор_моратория>"
           }' \
       mdb.api.cloud.yandex.net:443 \
       yandex.cloud.mdb.greenplum.v1.ChangeFreezeService.Terminate
     ```

     Идентификатор моратория можно [получить со списком мораториев](#list-freezes).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation).

{% endlist %}