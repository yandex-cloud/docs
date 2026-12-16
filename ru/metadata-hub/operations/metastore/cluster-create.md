---
title: Как создать кластер {{ metastore-full-name }}
description: Следуя данной инструкции, вы сможете создать кластер {{ metastore-full-name }}.
alternate:
  - href: ru/metadata-hub/operations/metastore/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Создание кластера {{ metastore-full-name }}

Подробнее о кластерах {{ metastore-name }} в сервисе {{ metadata-hub-name }} читайте в разделе [{#T}](../../concepts/metastore.md).

## Перед началом работы {#before-you-begin}

1. Для привязки [сервисного аккаунта](../../../iam/concepts/users/service-accounts.md) к кластеру {{ metastore-name }} [убедитесь](../../../iam/operations/roles/get-assigned-roles.md), что вашему аккаунту в {{ yandex-cloud }} назначена роль [iam.serviceAccounts.user](../../../iam/security/index.md#iam-serviceAccounts-user) или выше.
1. [Настройте NAT-шлюз](../../../vpc/operations/create-nat-gateway.md) в подсети, к которой будет подключен кластер. Это необходимо, чтобы кластер мог взаимодействовать с сервисами {{ yandex-cloud }}.

    
    Если вы хотите создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), заранее подготовьте подсети в двух и более [зонах доступности](../../../overview/concepts/geo-scope.md) и настройте NAT-шлюз в каждой из них.


1. [Настройте группу безопасности](configure-security-group.md).
1. [Создайте сервисный аккаунт](../../../iam/operations/sa/create.md).
1. [Назначьте сервисному аккаунту](../../../iam/operations/sa/assign-role-for-sa.md) роль `{{ roles.metastore.integrationProvider }}`. Она позволяет кластеру от имени сервисного аккаунта [взаимодействовать с сервисами](../../concepts/metastore-impersonation.md) {{ yandex-cloud }}, например с {{ cloud-logging-full-name }} и {{ monium-full-name }}.

    Для использования {{ objstorage-name }} дополнительно назначьте сервисному аккаунту кластера [роль](../../../storage/security/index.md#storage-editor) `storage.editor`.

    Вы можете добавить дополнительные роли. Их набор зависит от сценария работы. Сервисные роли приведены в [разделе для {{ metastore-name }}](../../security/metastore-roles.md), все доступные роли — в [справочнике](../../../iam/roles-reference.md).

1. Если вы хотите сохранять логи кластера в пользовательскую лог-группу, [создайте ее](../../../logging/migration-to-monium.md).

    Подробнее в разделе [Передача логов кластера](logging.md).

## Создание кластера {#create-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать сервер.
    1. [Перейдите]({{ link-console-main }}/link/metadata-hub) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_metadata-hub }}**.
    1. В блоке **{{ ui-key.yacloud.metadata-hub.label_manage-metadata }}** выберите **{{ ui-key.yacloud.metastore.label_metastore }}**.
    1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Введите имя кластера. Оно должно быть уникальным в рамках каталога.
    1. (Опционально) Введите описание кластера.
    1. (Опционально) Добавьте [метки {{ yandex-cloud }}](../../../resource-manager/concepts/labels.md) для разделения ресурсов на логические группы.
    1. Укажите сервисный аккаунт, созданный ранее.
    1. Выберите версию {{ metastore-name }}.

        {% include [metastore-version](../../../_includes/metadata-hub/metastore-version-cluster-create.md) %}

    1. В блоке **{{ ui-key.yacloud.metastore.label_section-warehouse }}** укажите параметры бакета для хранения данных таблиц:

        * **{{ ui-key.yacloud.metastore.label_warehouse-bucket }}** — имя бакета {{ objstorage-name }}, который будет использоваться в качестве хранилища данных {{ metastore-name }} (warehouse).
        * **{{ ui-key.yacloud.metastore.label_warehouse-path }}** — путь внутри бакета, который будет использоваться как префикс для данных {{ metastore-name }}. Опциональный параметр.

    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network-settings }}** выберите сеть и одну или несколько подсетей, в которых будет размещен кластер {{ metastore-name }}. Укажите заранее настроенную группу безопасности.

        
        Чтобы создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), выберите несколько подсетей из разных зон доступности. В форме отобразится подсказка: «{{ ui-key.yacloud.metastore.alert_multi-subnet-zones }}».


    1. В блоке **{{ ui-key.yacloud.metastore.label_resource-preset }}** выберите [конфигурацию кластера](../../concepts/metastore.md#presets).
    1. (Опционально) Задайте настройки логирования:

        1. Включите опцию **{{ ui-key.yacloud.logging.field_logging }}**.
        1. Выберите, куда записывать логи кластера:

            * В лог-группу по умолчанию — выберите значение **{{ ui-key.yacloud.common.folder }}** в поле **{{ ui-key.yacloud.logging.label_destination }}** и укажите нужный каталог. Логи будут храниться в лог-группе, которая действует по умолчанию в выбранном каталоге.
            * В пользовательскую лог-группу — выберите значение **{{ ui-key.yacloud.logging.label_loggroup }}** в поле **{{ ui-key.yacloud.logging.label_destination }}** и укажите заранее созданную лог-группу.

        1. Выберите минимальный уровень логирования.

            В журнал выполнения записываются логи указанного уровня и выше. Доступные уровни — `TRACE`, `DEBUG`, `INFO`, `WARN`, `ERROR` и `FATAL`. Уровень по умолчанию — `INFO`.

    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}**:

        1. При необходимости включите защиту кластера от непреднамеренного удаления пользователем.

            {% include [Ограничения защиты от удаления кластера](../../../_includes/mdb/deletion-protection-limits-data.md) %}

        1. Выберите время [технического обслуживания](../../concepts/metastore-maintenance.md) кластера:

            {% include [Maintenance window](../../../_includes/mdb/console/maintenance-windows.md) %}

    1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Чтобы создать кластер {{ metastore-name }}:

  1. Посмотрите описание команды CLI для создания кластера:

      ```bash
      {{ yc-metastore }} cluster create --help
      ```

  1. Укажите параметры кластера в команде создания:

      ```bash
      {{ yc-metastore }} cluster create \
         --name <имя_кластера> \
         --description <описание_кластера> \
         --labels <список_меток> \
         --service-account-id <идентификатор_сервисного_аккаунта> \
         --version <версия_Apache_Hive™_Metastore> \
         --warehouse-bucket <имя_бакета> \
         --warehouse-path <путь_внутри_бакета> \
         --subnet-ids <идентификаторы_подсетей> \
         --security-group-ids <идентификаторы_групп_безопасности> \
         --resource-preset-id <идентификатор_вычислительных_ресурсов> \
         --maintenance-window type=<тип_технического_обслуживания>,`
                              `day=<день_недели>,`
                              `hour=<порядковый_номер_часового_интервала> \
         --deletion-protection \
         --log-enabled \
         --log-folder-id <идентификатор_каталога> \
         --log-min-level <уровень_логирования>
      ```

      Где:

      * `--name` — имя кластера.

      {% include [CLI cluster parameters description, part 1](../../../_includes/metadata-hub/metastore-cluster-parameters-cli-part-1.md) %}

      * `--subnet-ids` — список идентификаторов подсетей. Чтобы создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), укажите подсети из двух и более зон доступности.

      {% include [CLI cluster parameters description, part 2](../../../_includes/metadata-hub/metastore-cluster-parameters-cli-part-2.md) %}


- {{ TF }} {#tf}

    {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../../_includes/terraform-install.md) %}

    Чтобы создать кластер {{ metastore-name }}:

    1. Опишите в конфигурационном файле создаваемые ресурсы:

        * Кластер {{ metastore-name }} — описание кластера.

        * {% include [Terraform network description](../../../_includes/mdb/terraform/network.md) %}

        * {% include [Terraform subnet description](../../../_includes/mdb/terraform/subnet.md) %}

        Пример структуры конфигурационного файла:

        ```hcl

        resource "yandex_metastore_cluster" "<имя_кластера>" {
          name                = "<имя_кластера>"
          subnet_ids          = [yandex_vpc_subnet.<имя_подсети>.id]
          security_group_ids  = [<список_идентификаторов_групп_безопасности>]
          service_account_id  = "<идентификатор_сервисного_аккаунта>"
          deletion_protection = <защитить_кластер_от_удаления>
          version             = "<версия>"

          cluster_config = {
            resource_preset_id = "<класс_вычислительных_ресурсов>"
            warehouse_config = {
              s3 = {
                bucket = "<имя_бакета>"
                path   = "<путь_внутри_бакета>"
              }
            }
          }

          maintenance_window = {
            type = "<тип_технического_обслуживания>"
            day  = "<день_недели>"
            hour = <порядковый_номер_часового_интервала>
          }

          logging = {
            enabled   = <включить_логирование>
            folder_id = "<идентификатор_каталога>"
            min_level = "<уровень_логирования>"
          }
        }

        resource "yandex_vpc_network" "<имя_сети>" { name = "<имя_сети>" }

        resource "yandex_vpc_subnet" "<имя_подсети>" {
          name           = "<имя_подсети>"
          zone           = "<зона_доступности>"
          network_id     = "<идентификатор_сети>"
          v4_cidr_blocks = ["<диапазон>"]
        }
        ```

        Где:

        * `name` — имя кластера.
        * `subnet_ids` — список идентификаторов подсетей.

           
           Чтобы создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), передайте идентификаторы подсетей из двух и более зон доступности.

           {% cut "Пример конфигурационного файла для высокодоступного кластера в трех зонах доступности:" %}

           ```hcl
           resource "yandex_metastore_cluster" "<имя_кластера>" {
             name               = "<имя_кластера>"
             subnet_ids         = [
               yandex_vpc_subnet.<имя_подсети_a>.id,
               yandex_vpc_subnet.<имя_подсети_b>.id,
               yandex_vpc_subnet.<имя_подсети_d>.id,
             ]
             security_group_ids = [<список_идентификаторов_групп_безопасности>]
             service_account_id = "<идентификатор_сервисного_аккаунта>"
             version            = "<версия>"

             cluster_config = {
               resource_preset_id = "<класс_вычислительных_ресурсов>"
               warehouse_config = {
                 s3 = {
                   bucket = "<имя_бакета>"
                 }
               }
             }
           }

           resource "yandex_vpc_network" "<имя_сети>" { name = "<имя_сети>" }

           resource "yandex_vpc_subnet" "<имя_подсети_a>" {
             name           = "<имя_подсети_a>"
             zone           = "{{ region-id }}-a"
             network_id     = yandex_vpc_network.<имя_сети>.id
             v4_cidr_blocks = ["<диапазон_a>"]
           }

           resource "yandex_vpc_subnet" "<имя_подсети_b>" {
             name           = "<имя_подсети_b>"
             zone           = "{{ region-id }}-b"
             network_id     = yandex_vpc_network.<имя_сети>.id
             v4_cidr_blocks = ["<диапазон_b>"]
           }

           resource "yandex_vpc_subnet" "<имя_подсети_d>" {
             name           = "<имя_подсети_d>"
             zone           = "{{ region-id }}-d"
             network_id     = yandex_vpc_network.<имя_сети>.id
             v4_cidr_blocks = ["<диапазон_d>"]
           }
           ```

           {% endcut %}


        * `security_group_ids` — список идентификаторов [групп безопасности](../../../metadata-hub/operations/metastore/configure-security-group.md).
        * `service_account_id` — идентификатор [сервисного аккаунта](../../../iam/concepts/users/service-accounts.md).
        * `deletion_protection` — позволяет включить защиту кластера от непреднамеренного удаления. Возможные значения: `true` или `false`.
        * `version` — версия {{ metastore-name }}.

            {% include [metastore-version](../../../_includes/metadata-hub/metastore-version-cluster-create.md) %}

        * `cluster_config.resource_preset_id` — [конфигурация вычислительных ресурсов](../../../metadata-hub/concepts/metastore.md#presets).
        * `cluster_config.warehouse_config.s3` — параметры хранилища данных {{ metastore-name }}:
           * `bucket` — имя бакета {{ objstorage-name }}.
           * `path` — путь внутри бакета, который будет использоваться как префикс для данных {{ metastore-name }}.
        * {% include [metastore-maintenance-window-terraform](../../../_includes/metadata-hub/metastore-maintenance-window-terraform.md) %}
        * `logging` — параметры логирования:

            * `enable` — позволяет включить логирование. Логи, сгенерированные компонентами {{ metastore-name }}, будут отправляться в {{ cloud-logging-full-name }}. Возможные значения: `true` или `false`.
            * `folder_id` — идентификатор каталога. Логи будут записываться в [лог-группу](../../../logging/migration-to-monium.md) по умолчанию для этого каталога.
            * `group_id` — идентификатор пользовательской лог-группы. Логи будут записываться в нее.

                Укажите один из двух параметров: `folder_id` либо `group_id`.

            * `min_level` — минимальный уровень логирования. Возможные значения: `TRACE`, `DEBUG`, `INFO` (значение по умолчанию), `WARN`, `ERROR` и `FATAL`.

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

    Подробная информация о ресурсах, которые вы можете создать с помощью {{ TF }}, в [документации провайдера]({{ tf-provider-metastore }}).


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "description": "<описание_кластера>",
          "labels": { "<ключ>": "<значение>" },
          "deletionProtection": <защита_от_удаления>,
          "version": "<версия_Apache_Hive™_Metastore>",
          "configSpec": {
            "resources": {
            "resourcePresetId": "<идентификатор_конфигурации_ресурсов>"
            },
            "warehouse": {
              "s3": {
                "bucket": "<имя_бакета>",
                "path": "<путь_внутри_бакета>"
              }
            }
          },
          "serviceAccountId": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": <использование_логирования>,
            "folderId": "<идентификатор_каталога>",
            "minLevel": "<уровень_логирования>"
          },
          "network": {
            "subnetIds": [ "<список_идентификаторов_подсетей>" ],
            "securityGroupIds": [ "<список_идентификаторов_групп_безопасности>" ]
          },
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
            "day": "<день_недели>",
            "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```
        Где:

        * `folderId` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../../resource-manager/operations/folder/get-id.md).

        {% include [REST cluster parameters description](../../../_includes/metadata-hub/metastore-cluster-parameters-rest.md) %}

        * `network` — сетевые настройки:
          * `subnetIds` — список идентификаторов подсетей. Чтобы создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), укажите подсети из двух и более зон доступности. В ответе метода [Cluster.Get](../../api-ref/Cluster/get.md) такой кластер имеет поле `isHa: true`.
          * `securityGroupIds` — список идентификаторов [групп безопасности](../../../vpc/concepts/security-groups.md).

        * {% include [metastore-maintenance-window-rest](../../../_includes/metadata-hub/metastore-maintenance-window-rest.md) %}

    1. Воспользуйтесь методом [Cluster.Create](../../api-ref/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --url 'https://{{ api-host-metastore }}/managed-metastore/v1/clusters' \
            --data '@body.json'
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../../api-ref/Cluster/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "description": "<описание_кластера>",
          "labels": { "<ключ>": "<значение>" },
          "deletion_protection": <защита_от_удаления>,
          "version": "<версия_Apache_Hive™_Metastore>",
          "config_spec": {
            "resources": {
              "resource_preset_id": "<идентификатор_конфигурации_ресурсов>"
            },
            "warehouse": {
              "s3": {
                "bucket": "<имя_бакета>",
                "path": "<путь_внутри_бакета>"
              }
            }
          },
          "service_account_id": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": <использование_логирования>,
            "folder_id": "<идентификатор_каталога>",
            "min_level": "<уровень_логирования>"
          },
          "network": {
            "subnet_ids": [ "<список_идентификаторов_подсетей>" ],
            "security_group_ids": [ "<список_идентификаторов_групп_безопасности>" ]
          },
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```

        Где:

        * `folder_id` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../../resource-manager/operations/folder/get-id.md).

        {% include [gRPC cluster parameters description](../../../_includes/metadata-hub/metastore-cluster-parameters-grpc.md) %}

        * `network` — сетевые настройки:
            * `subnet_ids` — список идентификаторов подсетей. Чтобы создать [высокодоступный кластер](../../concepts/metastore-ha-cluster.md), укажите подсети из двух и более зон доступности. В ответе вызова [ClusterService.Get](../../api-ref/grpc/Cluster/get.md) такой кластер имеет поле `is_ha: true`.
            * `security_group_ids` — список идентификаторов [групп безопасности](../../../vpc/concepts/security-groups.md).

        * {% include [metastore-maintenance-window-grpc](../../../_includes/metadata-hub/metastore-maintenance-window-grpc.md) %}

    1. Воспользуйтесь вызовом [ClusterService.Create](../../api-ref/grpc/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/metastore/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-metastore }}:{{ port-https }} \
            yandex.cloud.metastore.v1.ClusterService.Create \
            < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation).

{% endlist %}

{% include [metastore-trademark](../../../_includes/metadata-hub/metastore-trademark.md) %}
