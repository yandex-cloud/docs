---
title: Изменение каталога {{ TR }}
description: Следуя этой инструкции, вы измените параметры каталога в кластере {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/catalog-update.md
    type: text/markdown
    title: Markdown version
---

# Изменение каталога {{ TR }}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера.
    1. Перейдите на вкладку **{{ ui-key.yacloud.trino.title_catalogs }}**.
    1. В строке с нужным каталогом {{ TR }} нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите пункт **{{ ui-key.yacloud.common.edit }}**.
    1. Измените параметры каталога {{ TR }} и нажмите кнопку **{{ ui-key.yacloud.common.update }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI для изменения каталога {{ TR }}:

        ```bash
        {{ yc-mdb-tr }} catalog update --help
        ```

    1. Посмотрите описание команды CLI для изменения каталога {{ TR }} c конкретным коннектором:

        ```bash
        {{ yc-mdb-tr }} catalog update <тип_коннектора> --help
        ```

    1. Чтобы изменить каталог, выполните команду:

        ```bash
        {{ yc-mdb-tr }} catalog update <тип_коннектора> <имя_каталога_trino> \
            --cluster-id <идентификатор_кластера> \
            --new-name <новое_имя_каталога_trino>
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters), имя каталога {{ TR }} — со [списком каталогов {{ TR }} в кластере](catalog-list.md#list-catalogs).

        В команде также можно передать настройки каталога {{ TR }}, которые зависят от типа коннектора. [Подробнее о настройках для разных типов коннекторов](catalog-create.md#catalog-settings).

- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Измените настройки каталога {{ TR }} в блоке `yandex_trino_catalog`:

        ```hcl
        resource "yandex_trino_catalog" "<имя_каталога_trino>" {
          ...
          <тип_коннектора> = {
            <настройки_каталога_trino>
          }
        }
        ```

        [Подробнее о настройках каталога {{ TR }}](catalog-create.md#catalog-settings) для разных типов коннекторов.

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [update](../api-ref/Catalog/update.md) для ресурса [Catalog](../api-ref/Catalog/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        {% include [note-updatemask](../../_includes/note-api-updatemask.md) %}

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs/<идентификатор_каталога_trino>' \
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

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters), идентификатор каталога — со [списком каталогов {{ TR }} в кластере](catalog-list.md).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Catalog/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [CatalogService/Update](../api-ref/grpc/Catalog/update.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        {% include [note-grpc-updatemask](../../_includes/note-grpc-api-updatemask.md) %}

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
            {{ api-host-trino }}:{{ port-https }} \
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

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters), идентификатор каталога — со [списком каталогов {{ TR }} в кластере](catalog-list.md).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Catalog/update.md#yandex.cloud.operation.Operation).

{% endlist %}
