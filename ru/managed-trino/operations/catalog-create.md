---
title: Создание каталога {{ TR }}
description: Следуя этой инструкции, вы создадите каталог в кластере {{ mtr-name }}.
alternate:
  - href: ru/managed-trino/operations/catalog-create.md
    type: text/markdown
    title: Markdown version
---

# Создание каталога {{ TR }}

## Роли для создания каталога {{ TR }} {#roles}

Чтобы создать каталог {{ TR }} в существующем кластере, вам нужна роль [managed-trino.editor](../security.md#managed-trino-editor) на этот кластер или на каталог {{ yandex-cloud }}, в котором он находится.

Если вы создаете [каталог {{ TR }}](../concepts/index.md#catalog) с подключением из [{{ connection-manager-name }}](../../metadata-hub/concepts/connection-manager.md), проверьте дополнительные роли.

* Вашему аккаунту нужна роль [{{ roles-connection-manager-user }}](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user) на подключение.
* [Сервисному аккаунту](../../iam/concepts/users/service-accounts.md) кластера нужны роли [{{ roles-connection-manager-user }}](../../metadata-hub/security/connection-manager-roles.md#connection-manager-user) на подключение и [{{ roles-lockbox-payloadviewer }}](../../lockbox/security/index.md#lockbox-payloadViewer) на секрет этого подключения. Подробнее в разделе [Имперсонация](../concepts/impersonation.md).

О назначении ролей читайте в [документации {{ iam-full-name }}](../../iam/operations/roles/grant.md).

## Создать каталог {{ TR }} {#create-catalog}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
  1. Нажмите на имя нужного кластера.
  1. Перейдите на вкладку **{{ ui-key.yacloud.trino.title_catalogs }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.trino.catalogs.create_action }}**.
  1. В поле **{{ ui-key.yacloud.trino.catalogs.field_catalog-name }}** задайте имя каталога {{ TR }}.
  1. В поле **{{ ui-key.yacloud.trino.catalogs.field_catalog-type }}** выберите тип [коннектора](../concepts/index.md#connector).
  1. Задайте [настройки каталога {{ TR }}](#catalog-settings).
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI для создания каталога {{ TR }}:

        ```bash
        {{ yc-mdb-tr }} catalog create --help
        ```

    1. Посмотрите описание команды CLI для создания каталога {{ TR }} c конкретным коннектором:

        ```bash
        {{ yc-mdb-tr }} catalog create <тип_коннектора> --help
        ```

    1. Чтобы создать каталог {{ TR }}, выполните команду:

        ```bash
        {{ yc-mdb-tr }} catalog create <тип_коннектора> <имя_каталога_trino>
        ```

        В команде также нужно передать настройки каталога {{ TR }}, которые зависят от типа коннектора. [Подробнее о настройках для разных типов коннекторов](#catalog-settings).

- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Добавьте ресурс `yandex_trino_catalog`:

        ```hcl
        resource "yandex_trino_catalog" "<имя_каталога_trino>" {
          name        = "<имя_каталога_trino>"
          cluster_id  = yandex_trino_cluster.<имя_кластера>.id
          <тип_коннектора> = {
            <настройки_каталога_trino>
          }
        }
        ```

        [Подробнее о настройках каталога {{ TR }}](#catalog-settings) для разных типов коннекторов.

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [create](../api-ref/Catalog/create.md) для ресурса [Catalog](../api-ref/Catalog/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
            --data '{
                      "catalog": {
                        "name": "<имя_каталога_trino>",
                        "connector": {
                          "<тип_коннектора>": {
                            <настройки_каталога_trino>
                          }
                        }
                      }
                    }'
        ```

        [Подробнее о настройках каталога {{ TR }}](#catalog-settings) для разных типов коннекторов.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Catalog/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [CatalogService/Create](../api-ref/grpc/Catalog/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "cluster_id": "<идентификатор_кластера>",
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "<тип_коннектора>": {
                            <настройки_каталога_trino>
                      }
                    }
                  }
                }' \
            {{ api-host-trino }}:{{ port-https }} \
            yandex.cloud.trino.v1.CatalogService.Create
        ```

        [Подробнее о настройках каталога {{ TR }}](#catalog-settings) для разных типов коннекторов.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Catalog/create.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настройки каталога {{ TR }} {#catalog-settings}

Выберите коннектор для вашего источника данных:

* [{{ CH }}](#ch)
* [Delta Lake](#delta-lake)
* [{{ GP }}/Cloudberry](#gp-clouberry)
* [Hive](#hive)
* [Hudi](#hudi)
* [Iceberg](#iceberg)
* [Oracle](#oracle)
* [{{ PG }}](#pg)
* [{{ MY }}](#mysql)
* [MS SQL Server](#ms-sql)
* [TPC-DS](#tpc-ds)
* [TPC-H](#tpc-h)

{% note info %}

Коннекторы с пометкой {{ preview-stage }} находятся на стадии предварительного тестирования. Стабильность работы не гарантируется.

{% endnote %}

### Коннектор {{ CH }} {#ch}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### Подключение {{ connection-manager-name }} {#ch-connection-manager}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Идентификатор подключения** — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ CH }}.

        Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * **База данных** — имя БД в кластере {{ CH }}.
    * **Параметры клиента** — параметры клиента {{ CH }} в формате `ключ: значение`.

        {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create clickhouse <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --connection-manager-connection-id <идентификатор_подключения> \
      --connection-manager-database <имя_бд> \
      --connection-manager-connection-properties <список_параметров_клиента_{{ CH }}> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ CH }}.

      Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * `--connection-manager-database` — имя БД в кластере {{ CH }}.
    * `--connection-manager-connection-properties` — параметры клиента {{ CH }} в формате `ключ=значение`.

        {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      clickhouse = {
        connection_manager = {
          connection_id = "<идентификатор_подключения>"
          database      = "<имя_бд>"
          connection_properties = {
            <список_настроек_клиента_{{ CH }}>
          }
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ CH }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ CH }}.
        * `connection_properties` — список настроек клиента {{ CH }} в формате `"ключ" = "значение"`.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "clickhouse": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<идентификатор_подключения>",
                            "database": "<имя_бд>",
                            "connectionProperties": {
                              <список_настроек_клиента_{{ CH }}>
                            }
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `connectionManager` — настройки {{ connection-manager-name }}:

        * `connectionId` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ CH }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ CH }}.
        * `connectionProperties` — список настроек клиента {{ CH }} в формате `"ключ": "значение"`.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "clickhouse": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<идентификатор_подключения>",
                        "database": "<имя_бд>",
                        "connection_properties": {
                          <список_настроек_клиента_{{ CH }}>
                        }
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ CH }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ CH }}.
        * `connection_properties` — список настроек клиента {{ CH }} в формате `"ключ": "значение"`.

            {% include [client-parameters-ch](../../_includes/managed-trino/client-parameters-ch.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

#### Ручная настройка {#ch-on-premise}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **URL** — URL для подключения к БД {{ CH }} в формате `jdbc:clickhouse://<адрес_хоста>:<порт>/<имя_бд>`.
    * **Имя пользователя** — имя пользователя для подключения к БД {{ CH }}.
    * **Пароль** — пароль пользователя для подключения к БД {{ CH }}.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create clickhouse <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --on-premise-connection-url <url_для_подключения> \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к БД {{ CH }} в формате `jdbc:clickhouse://<адрес_хоста>:<порт>/<имя_бд>`
    * `--on-premise-user-name` — имя пользователя для подключения к БД {{ CH }}.
    * `--on-premise-password` — пароль пользователя для подключения к БД {{ CH }}.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      clickhouse = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ CH }} в формате `jdbc:clickhouse://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ CH }}.
        * `password` — пароль пользователя для подключения к БД {{ CH }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "clickhouse": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к БД {{ CH }} в формате `jdbc:clickhouse://<адрес_хоста>:<порт>/<имя_бд>`.
        * `userName` — имя пользователя для подключения к БД {{ CH }}.
        * `password` — пароль пользователя для подключения к БД {{ CH }}.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "clickhouse": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ CH }} в формате `jdbc:clickhouse://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ CH }}.
        * `password` — пароль пользователя для подключения к БД {{ CH }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/clickhouse.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор Delta Lake {#delta-lake}

{% list tabs group=instructions %}

- Консоль управления {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/delta-lake.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create delta-lake <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --metastore-hive-uri <uri_для_подключения> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <идентификатор_ключа_доступа> \
      --filesystem-external-s3-aws-secret-key <секретный_ключ> \
      --filesystem-external-s3-aws-endpoint <эндпоинт> \
      --filesystem-external-s3-aws-region <регион> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/delta-lake.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      delta_lake = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<uri_для_подключения>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/delta-lake.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "deltaLake": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<uri_для_подключения>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/delta-lake.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "delta_lake": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<uri_для_подключения>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/delta-lake.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор {{ GP }}/Cloudberry {#gp-clouberry}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

Для использования [параллельного чтения данных](../concepts/greenplum-connector.md#parallel-reading) назначьте пользователю {{ GP }}, от имени которого будет происходить подключение, привилегии на чтение таблицы `pg_catalog.gp_segment_configuration`:

```sql
GRANT SELECT ON pg_catalog.gp_segment_configuration TO <имя_пользователя_greenplum>;
```

Для использования [чтения данных напрямую с сегментов](../concepts/greenplum-connector.md#gpfdist-reading) по протоколу GPFDIST назначьте пользователю {{ GP }} права на создание внешних таблиц:

```sql
ALTER ROLE <имя_пользователя_greenplum> CREATEEXTTABLE (type='writable');
```

{% note warning %}

Для безопасного подключения по GPFDIST обязательно [включите доступ из {{ TR }}](../../managed-greenplum/operations/gpfdist/trino-access.md) в настройках кластера {{ mgp-name }}. Данные между сегментами {{ GP }} и воркерами {{ TR }} передаются с шифрованием. Также [настройте группы безопасности кластеров](connect.md#security-groups-for-greenplum).

{% endnote %}

Подробнее о работе коннектора читайте в разделе [Коннектор {{ GP }}/Cloudberry](../concepts/greenplum-connector.md).

#### Подключение {{ connection-manager-name }} {#gp-clouberry-connection-manager}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Идентификатор подключения** — идентификатор подключения к кластеру {{ GP }} в {{ connection-manager-name }}.

        {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

    * **База данных** — имя БД в кластере {{ GP }}.
    * **Дополнительные настройки** — в формате `ключ:значение`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create greenplum <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера_trino> \
      --connection-manager-connection-id <идентификатор_подключения> \
      --connection-manager-database <имя_бд> \
      --connection-manager-connection-properties <список_настроек_клиента_greenplum> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id` — идентификатор подключения к кластеру {{ GP }} в {{ connection-manager-name }}.

        {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

    * `--connection-manager-database` — имя БД в кластере {{ GP }}.
    * `--connection-manager-connection-properties` — список настроек клиента {{ GP }} в формате `ключ=значение`.

        {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      greenplum = {
        connection_manager = {
          connection_id = "<идентификатор_подключения>"
          database      = "<имя_бд>"
          connection_properties = {
            <список_настроек_клиента_greenplum>
          }
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения к кластеру {{ GP }} в {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database` — имя БД в кластере {{ GP }}.
        * `connection_properties` — список настроек клиента {{ GP }} в формате `"ключ" = "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера_trino>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "greenplum": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<идентификатор_подключения>",
                            "database": "<имя_бд>",
                            "connectionProperties": {
                              <список_настроек_клиента_greenplum>
                            }
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `connectionManager` — настройки {{ connection-manager-name }}:

        * `connectionId` — идентификатор подключения к кластеру {{ GP }} в {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database` — имя БД в кластере {{ GP }}.
        * `connectionProperties` — список настроек клиента {{ GP }} в формате `"ключ": "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

    Идентификатор кластера {{ TR }} можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера_trino>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "greenplum": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<идентификатор_подключения>",
                        "database": "<имя_бд>",
                        "connection_properties": {
                          <список_настроек_клиента_greenplum>
                        }
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения к кластеру {{ GP }} в {{ connection-manager-name }}.

            {% include [get-connection-id](../../_includes/managed-trino/get-connection-id.md) %}

        * `database` — имя БД в кластере {{ GP }}.
        * `connection_properties` — список настроек клиента {{ GP }} в формате `"ключ": "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

    Идентификатор кластера {{ TR }} можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

#### Ручная настройка {#gp-cloudberry-on-premise}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **URL** — URL для подключения к БД {{ GP }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
    * **Имя пользователя** — имя пользователя для подключения к БД {{ GP }}.
    * **Пароль** — пароль пользователя для подключения к БД {{ GP }}.
    * **Дополнительные настройки** — в формате `ключ:значение`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create greenplum <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера_trino> \
      --on-premise-connection-url <url_для_подключения> \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к БД {{ GP }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
    * `--on-premise-user-name` — имя пользователя для подключения к БД {{ GP }}.
    * `--on-premise-password` — пароль пользователя для подключения к БД {{ GP }}.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      greenplum = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ GP }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ GP }}.
        * `password` — пароль пользователя для подключения к БД {{ GP }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера_trino>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "greenplum": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к БД {{ GP }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `userName` — имя пользователя для подключения к БД {{ GP }}.
        * `password` — пароль пользователя для подключения к БД {{ GP }}.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

    Идентификатор кластера {{ TR }} можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера_trino>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "greenplum": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ GP }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ GP }}.
        * `password` — пароль пользователя для подключения к БД {{ GP }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек представлен в разделе [Коннектор {{ GP }}](../concepts/greenplum-connector.md#settings).

    Идентификатор кластера {{ TR }} можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор Hive {#hive}

{% note info %}

В каталогах с Hive-коннектором {{ mtr-name }} переопределяет значение параметра [`hive.hive-views.run-as-invoker`]({{ tr.docs }}/connector/hive.html#hive-views) по умолчанию с `false` на `true`. При таком значении авторизация доступа к данным Hive-представлений (`VIEW`) выполняется от имени пользователя, выполняющего запрос, а не от имени пользователя, который создал представление. Это позволяет корректно применять правила [управления доступом](../concepts/access-control.md) с учетом IAM-групп пользователя, выполняющего запрос.

Если в дополнительных настройках каталога значение параметра `hive.hive-views.run-as-invoker` задано явно, оно не переопределяется.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create hive <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --metastore-hive-uri <uri_для_подключения> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <идентификатор_ключа_доступа> \
      --filesystem-external-s3-aws-secret-key <секретный_ключ> \
      --filesystem-external-s3-aws-endpoint <эндпоинт> \
      --filesystem-external-s3-aws-region <регион> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      hive = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<uri_для_подключения>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "hive": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<uri_для_подключения>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "hive": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<uri_для_подключения>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор Hudi {{ preview-stage }} {#hudi}

{% list tabs group=instructions %}

- Консоль управления {#console}

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hudi.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create hudi <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --metastore-hive-uri <uri_для_подключения> \
      --filesystem-native-s3 \
      --filesystem-external-s3-aws-access-key <идентификатор_ключа_доступа> \
      --filesystem-external-s3-aws-secret-key <секретный_ключ> \
      --filesystem-external-s3-aws-endpoint <эндпоинт> \
      --filesystem-external-s3-aws-region <регион> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hudi.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      hudi = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<uri_для_подключения>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hive.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "hudi": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<uri_для_подключения>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hudi.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "hudi": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<uri_для_подключения>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/hudi.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор Iceberg {#iceberg}

Выберите тип хранилища метаданных:

* [{{ metastore-name }}](#iceberg-hive-metastore).
* [REST Metastore](#iceberg-rest-metastore).

#### {{ metastore-name }} {#iceberg-hive-metastore}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Тип Metastore** — `Hive Metastore`.

    {% include [connector-settings](../../_includes/managed-trino/connector-settings.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create iceberg <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --metastore-hive-uri <uri_для_подключения> \
      --filesystem-native-s3 \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    {% include [cli-connector-settings](../../_includes/managed-trino/cli-connector-settings.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      iceberg = {
        file_system = {
          s3 = {}
        }
        metastore = {
          uri = "<uri_для_подключения>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    {% include [connector-settings-terraform](../../_includes/managed-trino/terraform/connector-settings.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "iceberg": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "hive": {
                            "uri": "<uri_для_подключения>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    {% include [connector-settings-rest-api](../../_includes/managed-trino/api/connector-settings-rest.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "iceberg": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "hive": {
                        "uri": "<uri_для_подключения>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    {% include [connector-settings-grpc-api](../../_includes/managed-trino/api/connector-settings-grpc.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

#### REST Metastore {#iceberg-rest-metastore}

В примерах используется REST Catalog без аутентификации.

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Тип Metastore** — `REST Metastore`.
    * **URI** — URL для подключения к REST Catalog, например `https://<адрес_rest_catalog>`.
    * **Файловое хранилище** — тип файлового хранилища. Доступные варианты: [{{ objstorage-full-name }}](../../storage/quickstart/overview.md) и внешнее хранилище.

        Для взаимодействия с {{ objstorage-name }} назначьте [роль](../../storage/security/index.md#storage-editor) `storage.editor` сервисному аккаунту кластера {{ mtr-name }}.

        Для внешнего хранилища необходимо указать:

        * **Идентификатор ключа доступа** — идентификатор AWS-совместимого статического ключа доступа.
        * **Секретный ключ** — секретный ключ AWS-совместимого статического ключа доступа.
        * **Эндпоинт** — эндпоинт файлового хранилища, например `https://storage.yandexcloud.net`.
        * **Регион** — регион файлового хранилища, например `ru-central1`.

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create iceberg <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --metastore-rest-uri https://<адрес_rest_catalog> \
      --filesystem-native-s3 \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--metastore-rest-uri` — URL для подключения к REST Catalog.
    * `--filesystem-native-s3` — хранилище [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

      Для взаимодействия с {{ objstorage-name }} назначьте [роль](../../storage/security/index.md#storage-editor) `storage.editor` сервисному аккаунту кластера {{ mtr-name }}.

    * `--filesystem-external-s3-aws-access-key` — идентификатор AWS-совместимого статического ключа доступа.
    * `--filesystem-external-s3-aws-secret-key` — секретный ключ AWS-совместимого статического ключа доступа.
    * `--filesystem-external-s3-aws-endpoint` — эндпоинт файлового хранилища, например `https://storage.yandexcloud.net`.
    * `--filesystem-external-s3-aws-region` — регион файлового хранилища, например `ru-central1`.

      {% note info %}

      Укажите либо параметр `--filesystem-native-s3`, чтобы использовать хранилище {{ objstorage-name }}, либо параметры группы `--filesystem-external-s3-aws`, чтобы использовать внешнее хранилище.

      {% endnote %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      iceberg = {
        file_system = {
          s3 = {}
        }
        metastore = {
          rest_uri = "https://<адрес_rest_catalog>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `file_system` — тип файлового хранилища. Доступные варианты:

        * `s3` — хранилище [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            Для взаимодействия с {{ objstorage-name }} назначьте [роль](../../storage/security/index.md#storage-editor) `storage.editor` сервисному аккаунту кластера {{ mtr-name }}.

        * `external_s3` — внешнее хранилище. Для него необходимо указать дополнительные параметры:

            * `aws_access_key` — идентификатор AWS-совместимого статического ключа доступа.
            * `aws_secret_key` — секретный ключ AWS-совместимого статического ключа доступа.
            * `aws_endpoint` — эндпоинт файлового хранилища, например `https://storage.yandexcloud.net`.
            * `aws_region` — регион файлового хранилища, например `ru-central1`.

    * `metastore.rest_uri` — URL для подключения к REST Catalog.
    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "iceberg": {
                        "filesystem": {
                          "s3": {}
                        },
                        "metastore": {
                          "rest": {
                            "uri": "https://<адрес_rest_catalog>",
                            "authorization": {
                              "none": {}
                            }
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `filesystem` — тип файлового хранилища. Доступные варианты:

        * `s3` — хранилище [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            Для взаимодействия с {{ objstorage-name }} назначьте [роль](../../storage/security/index.md#storage-editor) `storage.editor` сервисному аккаунту кластера {{ mtr-name }}.

        * `externalS3` — внешнее хранилище. Для него необходимо указать дополнительные параметры:

            * `awsAccessKey` — идентификатор AWS-совместимого статического ключа доступа.
            * `awsSecretKey` — секретный ключ AWS-совместимого статического ключа доступа.
            * `awsEndpoint` — эндпоинт файлового хранилища, например `https://storage.yandexcloud.net`.
            * `awsRegion` — регион файлового хранилища, например `ru-central1`.

    * `metastore.rest.uri` — URL для подключения к REST Catalog.
    * `metastore.rest.authorization.none` — подключение к REST Catalog без аутентификации.
    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "iceberg": {
                    "filesystem": {
                      "s3": {}
                    },
                    "metastore": {
                      "rest": {
                        "uri": "https://<адрес_rest_catalog>",
                        "authorization": {
                          "none": {}
                        }
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `filesystem` — тип файлового хранилища. Доступные варианты:

        * `s3` — хранилище [{{ objstorage-full-name }}](../../storage/quickstart/overview.md).

            Для взаимодействия с {{ objstorage-name }} назначьте [роль](../../storage/security/index.md#storage-editor) `storage.editor` сервисному аккаунту кластера {{ mtr-name }}.

        * `external_s3` — внешнее хранилище. Для него необходимо указать дополнительные параметры:

            * `aws_access_key` — идентификатор AWS-совместимого статического ключа доступа.
            * `aws_secret_key` — секретный ключ AWS-совместимого статического ключа доступа.
            * `aws_endpoint` — эндпоинт файлового хранилища, например `https://storage.yandexcloud.net`.
            * `aws_region` — регион файлового хранилища, например `ru-central1`.

    * `metastore.rest.uri` — URL для подключения к REST Catalog.
    * `metastore.rest.authorization.none` — подключение к REST Catalog без аутентификации.
    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/iceberg.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор Oracle {{ preview-stage }} {#oracle}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Тип подключения** — Ручная настройка.
    * **URL** — URL для подключения к БД Oracle в формате `jdbc:oracle:thin:@<адрес_хоста>:<порт>:<SID>`. `SID` — системный идентификатор Oracle.
    * **Имя пользователя** — имя пользователя для подключения к БД Oracle.
    * **Пароль** — пароль пользователя для подключения к БД Oracle.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/oracle.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create oracle <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --on-premise-connection-url <url_для_подключения> \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к БД Oracle в формате `jdbc:oracle:thin:@<адрес_хоста>:<порт>:<SID>`. `SID` — системный идентификатор Oracle.
    * `--on-premise-user-name` — имя пользователя для подключения к БД Oracle.
    * `--on-premise-password` — пароль пользователя для подключения к БД Oracle.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/oracle.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      oracle = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД Oracle в формате `jdbc:oracle:thin:@<адрес_хоста>:<порт>:<SID>`. `SID` — системный идентификатор Oracle.
        * `user_name` — имя пользователя для подключения к БД Oracle.
        * `password` — пароль пользователя для подключения к БД Oracle.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/oracle.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "oracle": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к БД Oracle в формате `jdbc:oracle:thin:@<адрес_хоста>:<порт>:<SID>`. `SID` — системный идентификатор Oracle.
        * `userName` — имя пользователя для подключения к БД Oracle.
        * `password` — пароль пользователя для подключения к БД Oracle.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/oracle.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "oracle": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД Oracle в формате `jdbc:oracle:thin:@<адрес_хоста>:<порт>:<SID>`. `SID` — системный идентификатор Oracle.
        * `user_name` — имя пользователя для подключения к БД Oracle.
        * `password` — пароль пользователя для подключения к БД Oracle.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/oracle.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор {{ PG }} {#pg}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### Подключение {{ connection-manager-name }} {#pg-connection-manager}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Идентификатор подключения** — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ PG }}.

        Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * **База данных** — имя БД в кластере {{ PG }}.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create postgresql <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --connection-manager-connection-id <идентификатор_подключения> \
      --connection-manager-database <имя_бд> \
      --connection-manager-connection-properties <список_параметров_клиента_{{ PG }}> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ PG }}.

        Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * `--connection-manager-database` — имя БД в кластере {{ PG }}.
    * `--connection-manager-connection-properties` — список настроек клиента {{ PG }} в формате `ключ=значение`.

        {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      postgresql = {
        connection_manager = {
          connection_id = "<идентификатор_подключения>"
          database      = "<имя_бд>"
          connection_properties = {
            <список_настроек_клиента_{{ PG }}>
          }
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ PG }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ PG }}.
        * `connection_properties` — список настроек клиента {{ PG }} в формате `"ключ" = "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "postgresql": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<идентификатор_подключения>",
                            "database": "<имя_бд>",
                            "connectionProperties": {
                              <список_настроек_клиента_{{ PG }}>
                            }
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `connectionManager` — настройки {{ connection-manager-name }}:

        * `connectionId` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ PG }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ PG }}.
        * `connectionProperties` — список настроек клиента {{ PG }} в формате `"ключ": "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "postgresql": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<идентификатор_подключения>",
                        "database": "<имя_бд>",
                        "connection_properties": {
                          <список_настроек_клиента_{{ PG }}>
                        }
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ PG }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `database` — имя БД в кластере {{ PG }}.
        * `connection_properties` — список настроек клиента {{ PG }} в формате `"ключ": "значение"`.

            {% include [client-parameters-pg](../../_includes/managed-trino/client-parameters-pg.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

#### Ручная настройка {#pg-on-premise}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **URL** — URL для подключения к БД {{ PG }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
    * **Имя пользователя** — имя пользователя для подключения к БД {{ PG }}.
    * **Пароль** — пароль пользователя для подключения к БД {{ PG }}.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create postgresql <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --on-premise-connection-url <url_для_подключения> \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к БД {{ PG }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
    * `--on-premise-user-name` — имя пользователя для подключения к БД {{ PG }}.
    * `--on-premise-password` — пароль пользователя для подключения к БД {{ PG }}.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      postgresql = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ PG }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ PG }}.
        * `password` — пароль пользователя для подключения к БД {{ PG }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "postgresql": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к БД {{ PG }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `userName` — имя пользователя для подключения к БД {{ PG }}.
        * `password` — пароль пользователя для подключения к БД {{ PG }}.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "postgresql": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД {{ PG }} в формате `jdbc:postgresql://<адрес_хоста>:<порт>/<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД {{ PG }}.
        * `password` — пароль пользователя для подключения к БД {{ PG }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/postgresql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор {{ MY }} {{ preview-stage }} {#mysql}

{% include [connection-type](../../_includes/managed-trino/connection-type.md) %}

#### Подключение {{ connection-manager-name }} {#mysql-connection-manager}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Идентификатор подключения** — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ MY }}.

        Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-mysql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * **Свойства подключения** — параметры подключения {{ MY }} в формате `ключ: значение`.

        {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create mysql <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --connection-manager-connection-id <идентификатор_подключения> \
      --connection-manager-connection-properties <список_настроек_подключения_{{ MY }}> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--connection-manager-connection-id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ MY }}.

        Чтобы узнать идентификатор подключения:

        1. В [консоли управления]({{ link-console-main }}) выберите каталог.
        1. [Перейдите]({{ link-console-main }}/link/managed-postgresql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-postgresql }}**.
        1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

    * `--connection-manager-connection-properties` — список настроек подключения {{ MY }} в формате `ключ=значение`.

       {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      mysql = {
        connection_manager = {
          connection_id = "<идентификатор_подключения>"
          connection_properties = {
            <список_настроек_подключения_{{ MY }}>
          }
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ MY }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-mysql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `connection_properties` — список настроек подключения {{ MY }} в формате `"ключ" = "значение"`.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "mysql": {
                        "connection": {
                          "connectionManager": {
                            "connectionId": "<идентификатор_подключения>",
                            "connectionProperties": {
                              <список_настроек_подключения_{{ MY }}>
                            }
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `connectionManager` — настройки {{ connection-manager-name }}:

        * `connectionId` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ MY }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-mysql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `connectionProperties` — список настроек подключения {{ MY }} в формате `"ключ": "значение"`.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "mysql": {
                    "connection": {
                      "connection_manager": {
                        "connection_id": "<идентификатор_подключения>",
                        "connection_properties": {
                          <список_настроек_подключения_{{ MY }}>
                        }
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `connection_manager` — настройки {{ connection-manager-name }}:

        * `connection_id` — идентификатор подключения в {{ connection-manager-name }} для подключения к кластеру {{ MY }}.

            Чтобы узнать идентификатор подключения:

            1. В [консоли управления]({{ link-console-main }}) выберите каталог.
            1. [Перейдите]({{ link-console-main }}/link/managed-mysql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}**.
            1. Нажмите на имя нужного кластера и перейдите на вкладку **{{ ui-key.yacloud.connection-manager.label_connections }}**.

        * `connection_properties` — список настроек подключения {{ MY }} в формате `"ключ": "значение"`.

           {% include [client-parameters-mysql](../../_includes/managed-trino/client-parameters-mysql.md) %}

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

#### Ручная настройка {#mysql-on-premise}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **URL** — URL для подключения к серверу {{ MY }} в формате `jdbc:mysql://<адрес_хоста>:<порт>/`. Имя базы данных указывать не нужно — {{ TR }} автоматически обнаружит все доступные базы данных.
    * **Имя пользователя** — имя пользователя для подключения к серверу {{ MY }}.
    * **Пароль** — пароль пользователя для подключения к серверу {{ MY }}.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create mysql <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --on-premise-connection-url <url_для_подключения> \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к серверу {{ MY }} в формате `jdbc:mysql://<адрес_хоста>:<порт>/`. Имя базы данных указывать не нужно — {{ TR }} автоматически обнаружит все доступные базы данных.
    * `--on-premise-user-name` — имя пользователя для подключения к серверу {{ MY }}.
    * `--on-premise-password` — пароль пользователя для подключения к серверу {{ MY }}.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      mysql = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к серверу {{ MY }} в формате `jdbc:mysql://<адрес_хоста>:<порт>/`. Имя базы данных указывать не нужно — {{ TR }} автоматически обнаружит все доступные базы данных.
        * `user_name` — имя пользователя для подключения к серверу {{ MY }}.
        * `password` — пароль пользователя для подключения к серверу {{ MY }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "mysql": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к серверу {{ MY }} в формате `jdbc:mysql://<адрес_хоста>:<порт>/`. Имя базы данных указывать не нужно — {{ TR }} автоматически обнаружит все доступные базы данных.
        * `userName` — имя пользователя для подключения к серверу {{ MY }}.
        * `password` — пароль пользователя для подключения к серверу {{ MY }}.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "mysql": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к серверу {{ MY }} в формате `jdbc:mysql://<адрес_хоста>:<порт>/`. Имя базы данных указывать не нужно — {{ TR }} автоматически обнаружит все доступные базы данных.
        * `user_name` — имя пользователя для подключения к серверу {{ MY }}.
        * `password` — пароль пользователя для подключения к серверу {{ MY }}.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/mysql.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор MS SQL Server {{ preview-stage }} {#ms-sql}

{% list tabs group=instructions %}

- Консоль управления {#console}

    * **Тип подключения** — Ручная настройка.
    * **URL** — URL для подключения к БД Microsoft SQL Server в формате `jdbc:sqlserver://<адрес_хоста>:<порт>;databaseName=<имя_бд>`.
    * **Имя пользователя** — имя пользователя для подключения к БД Microsoft SQL Server.
    * **Пароль** — пароль пользователя для подключения к БД Microsoft SQL Server.
    * **Дополнительные настройки** — в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/sqlserver.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create sqlserver <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --on-premise-connection-url '<url_для_подключения>' \
      --on-premise-user-name <имя_пользователя> \
      --on-premise-password <пароль_пользователя> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--on-premise-connection-url` — URL для подключения к БД Microsoft SQL Server в формате `jdbc:sqlserver://<адрес_хоста>:<порт>;databaseName=<имя_бд>`.
    * `--on-premise-user-name` — имя пользователя для подключения к БД Microsoft SQL Server.
    * `--on-premise-password` — пароль пользователя для подключения к БД Microsoft SQL Server.
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/sqlserver.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      sqlserver = {
        on_premise = {
          connection_url = "<url_для_подключения>"
          user_name      = "<имя_пользователя>"
          password       = "<пароль_пользователя>"
        }
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД Microsoft SQL Server в формате `jdbc:sqlserver://<адрес_хоста>:<порт>;databaseName=<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД Microsoft SQL Server.
        * `password` — пароль пользователя для подключения к БД Microsoft SQL Server.

    * `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/sqlserver.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "sqlserver": {
                        "connection": {
                          "onPremise": {
                            "connectionUrl": "<url_для_подключения>",
                            "userName": "<имя_пользователя>",
                            "password": "<пароль_пользователя>"
                          }
                        },
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где:

    * `onPremise` — настройки для подключения к пользовательской инсталляции:

        * `connectionUrl` — URL для подключения к БД Microsoft SQL Server в формате `jdbc:sqlserver://<адрес_хоста>:<порт>;databaseName=<имя_бд>`.
        * `userName` — имя пользователя для подключения к БД Microsoft SQL Server.
        * `password` — пароль пользователя для подключения к БД Microsoft SQL Server.

    * `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/sqlserver.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "sqlserver": {
                    "connection": {
                      "on_premise": {
                        "connection_url": "<url_для_подключения>",
                        "user_name": "<имя_пользователя>",
                        "password": "<пароль_пользователя>"
                      }
                    },
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где:

    * `on_premise` — настройки для подключения к пользовательской инсталляции:

        * `connection_url` — URL для подключения к БД Microsoft SQL Server в формате `jdbc:sqlserver://<адрес_хоста>:<порт>;databaseName=<имя_бд>`.
        * `user_name` — имя пользователя для подключения к БД Microsoft SQL Server.
        * `password` — пароль пользователя для подключения к БД Microsoft SQL Server.

    * `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/sqlserver.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор TPC-DS {#tpc-ds}

Коннектор TPC-DS не требует обязательных настроек. Опционально можно задать дополнительные настройки.

{% list tabs group=instructions %}

- Консоль управления {#console}

    Вы можете задать дополнительные настройки в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpcds.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create tpcds <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpcds.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      tpcds = {
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpcds.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "tpcds": {
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpcds.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "tpcds": {
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpcds.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

### Коннектор TPC-H {#tpc-h}

Коннектор TPC-H не требует обязательных настроек. Опционально можно задать дополнительные настройки.

{% list tabs group=instructions %}

- Консоль управления {#console}

    Вы можете задать дополнительные настройки в формате `ключ: значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpch.html).

- CLI {#cli}

    Пример команды:

    ```bash
    {{ yc-mdb-tr }} catalog create tpch <имя_каталога_trino> \
      --cluster-id <идентификатор_кластера> \
      --additional-properties <список_дополнительных_настроек>
    ```

    Где:

    * `--cluster-id` — идентификатор кластера, в котором создается каталог {{ TR }}. Идентификатор кластера можно запросить со [списком кластеров](cluster-list.md#list-clusters).
    * `--additional-properties` — дополнительные настройки в формате `ключ=значение`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpch.html).

- {{ TF }} {#tf}

    Пример конфигурации:

    ```hcl
    resource "yandex_trino_catalog" "<имя_каталога_trino>" {
      ...
      tpch = {
        additional_properties = {
          <список_дополнительных_настроек>
        }
      }
    }
    ```

    Где `additional_properties` — список дополнительных настроек в формате `"ключ" = "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpch.html).

- REST API {#api}

    Пример команды:

    ```bash
    curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>/catalogs' \
        --data '{
                  "catalog": {
                    "name": "<имя_каталога_trino>",
                    "connector": {
                      "tpch": {
                        "additionalProperties": {
                          <список_дополнительных_настроек>
                        }
                      }
                    }
                  }
                }'
    ```

    Где `additionalProperties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpch.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- gRPC API {#grpc-api}

    Пример команды:

    ```bash
    grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/trino/v1/catalog_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cluster_id": "<идентификатор_кластера>",
              "catalog": {
                "name": "<имя_каталога_trino>",
                "connector": {
                  "tpch": {
                    "additional_properties": {
                      <список_дополнительных_настроек>
                    }
                  }
                }
              }
            }' \
        {{ api-host-trino }}:{{ port-https }} \
        yandex.cloud.trino.v1.CatalogService.Create
    ```

    Где `additional_properties` — список дополнительных настроек в формате `"ключ": "значение"`. Список доступных настроек в [официальной документации]({{ tr.docs }}/connector/tpch.html).

    Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

{% endlist %}

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
