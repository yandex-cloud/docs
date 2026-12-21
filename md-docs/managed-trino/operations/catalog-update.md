[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for Trino](../index.md) > [Пошаговые инструкции](index.md) > Каталоги > Изменение каталога

# Изменение каталога Trino

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
    1. [Перейдите](https://console.yandex.cloud/link/managed-trino) в сервис **Managed Service for&nbsp;Trino**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **Каталоги**.
    1. В строке с нужным каталогом Trino нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите пункт **Редактировать**.
    1. Измените параметры каталога Trino и нажмите кнопку **Обновить**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    1. Посмотрите описание команды CLI для изменения каталога Trino:

        ```bash
        yc managed-trino catalog update --help
        ```

    1. Посмотрите описание команды CLI для изменения каталога Trino c конкретным коннектором:

        ```bash
        yc managed-trino catalog update <тип_коннектора> --help
        ```

    1. Чтобы изменить каталог, выполните команду:

        ```bash
        yc managed-trino catalog update <тип_коннектора> <имя_каталога_trino> \
            --cluster-id <идентификатор_кластера> \
            --new-name <новое_имя_каталога_trino>
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters), имя каталога Trino — со [списком каталогов Trino в кластере](catalog-list.md#list-catalogs).

        В команде также можно передать настройки каталога Trino, которые зависят от типа коннектора. [Подробнее о настройках для разных типов коннекторов](catalog-create.md#catalog-settings).

- Terraform {#tf}

    1. Откройте актуальный конфигурационный файл Terraform с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените настройки каталога Trino в блоке `yandex_trino_catalog`:

        ```hcl
        resource "yandex_trino_catalog" "<имя_каталога_trino>" {
          ...
          <тип_коннектора> = {
            <настройки_каталога_trino>
          }
        }
        ```

        [Подробнее о настройках каталога Trino](catalog-create.md#catalog-settings) для разных типов коннекторов.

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

    1. Воспользуйтесь методом REST API [update](../api-ref/Catalog/update.md) для ресурса [Catalog](../api-ref/Catalog/index.md) и выполните запрос, например с помощью [cURL](https://curl.se/):

        {% note warning %}
        
        Метод API переопределит все параметры изменяемого объекта, которые не были явно переданы в запросе, на значения по умолчанию. Чтобы избежать этого, перечислите настройки, которые вы хотите изменить, в параметре `updateMask` (одной строкой через запятую).
        
        {% endnote %}

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://trino.api.cloud.yandex.net/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs/<идентификатор_каталога_trino>' \
            --data '{
                      "updateMask": "catalog.name",
                      "catalog": {
                        "name": "<новое_имя_каталога>"
                      }
                    }'
        ```

        Где `updateMask` — перечень изменяемых параметров в одну строку через запятую.

        В этом примере меняется только имя каталога. Если указать в маске `catalog.connector`, API заменит всю [конфигурацию коннектора](catalog-create.md#catalog-settings).

        Поле `additionalProperties` тоже обновляется целиком. Например, чтобы изменить `tpch.splits-per-node` и сохранить значение `tpch.column-naming`, передайте в параметре `--data` обе настройки коннектора TPC-H.

        ```json
        {
          "updateMask": "catalog.connector.tpch.additionalProperties",
          "catalog": {
            "connector": {
              "tpch": {
                "additionalProperties": {
                  "tpch.splits-per-node": "8",
                  "tpch.column-naming": "STANDARD"
                }
              }
            }
          }
        }
        ```

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters), идентификатор каталога — со [списком каталогов Trino в кластере](catalog-list.md).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Catalog/update.md#yandex.cloud.operation.Operation).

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

    1. Воспользуйтесь вызовом gRPC API [CatalogService/Update](../api-ref/grpc/Catalog/update.md) и выполните запрос, например с помощью [gRPCurl](https://github.com/fullstorydev/grpcurl):

        {% note warning %}
        
        Метод API переопределит все параметры изменяемого объекта, которые не были явно переданы в запросе, на значения по умолчанию. Чтобы избежать этого, перечислите настройки, которые вы хотите изменить, в параметре `update_mask` (в виде массива строк `paths[]`).
        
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
        
        {% endnote %}

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "cluster_id": "<идентификатор_кластера>",
                  "catalog_id": "<идентификатор_каталога>",
                  "update_mask": {
                    "paths": ["catalog.name"]
                  },
                  "catalog": {
                    "name": "<новое_имя_каталога>"
                  }
                }' \
            trino.api.cloud.yandex.net:443 \
            yandex.cloud.trino.v1.CatalogService.Update
        ```

        Где `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

        В этом примере меняется только имя каталога. Если указать в маске `catalog.connector`, API заменит всю [конфигурацию коннектора](catalog-create.md#catalog-settings).

        Поле `additional_properties` тоже обновляется целиком. Например, чтобы изменить `tpch.splits-per-node` и сохранить значение `tpch.column-naming`, передайте в параметре `-d` обе настройки коннектора TPC-H.

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "catalog_id": "<идентификатор_каталога>",
          "update_mask": {"paths": ["catalog.connector.tpch.additional_properties"]},
          "catalog": {
            "connector": {
              "tpch": {
                "additional_properties": {
                  "tpch.splits-per-node": "8",
                  "tpch.column-naming": "STANDARD"
                }
              }
            }
          }
        }
        ```

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters), идентификатор каталога — со [списком каталогов Trino в кластере](catalog-list.md).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Catalog/update.md#yandex.cloud.operation.Operation).

{% endlist %}