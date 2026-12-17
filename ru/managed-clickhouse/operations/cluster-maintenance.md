---
title: Техническое обслуживание кластера {{ CH }}
description: Следуя данной инструкции, вы сможете просмотреть информацию о планируемых и проведенных технических обслуживаниях кластера {{ CH }}, а также выбрать время для проведения обслуживания.
alternate:
  - href: ru/managed-clickhouse/operations/cluster-maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание кластера {{ CH }}

Вы можете управлять [техническим обслуживанием](../concepts/maintenance.md) кластера {{ mch-full-name }}, в том числе [настраивать моратории на обслуживание](#manage-maintenance-freeze).


## Получить список обслуживаний {#list-maintenance}

Для сервиса {{ mch-name }} можно получить список обслуживаний в:

* [облаке](#list-maintenance-cloud)
* [каталоге](#list-maintenance-folder)
* [кластере](#list-maintenance-cluster)


### Получить список обслуживаний в облаке {#list-maintenance-cloud}

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     {{ yc-mdb-ch }} maintenance list \
       --cloud-id <идентификатор_облака> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--cloud-id` — идентификатор облака {{ yandex-cloud }}.

     {% include [list-maintenance-cli](../../_includes/mdb/api/list-maintenance-cli.md) %}

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-clickhouse.cluster"'`.

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}
  
  1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances?cloudId=<идентификатор_облака>'
      ```

      
      О том, как получить идентификатор облака, читайте в [инструкции](../../resource-manager/operations/cloud/get-id.md).

  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "cloud_id": "<идентификатор_облака>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.MaintenanceService.List
      ```

      
      О том, как получить идентификатор облака, читайте в [инструкции](../../resource-manager/operations/cloud/get-id.md).

  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


### Получить список обслуживаний в каталоге {#list-maintenance-folder}

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     {{ yc-mdb-ch }} maintenance list \
       --folder-id <идентификатор_каталога> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--folder-id` — идентификатор каталога, который можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).

     {% include [list-maintenance-cli](../../_includes/mdb/api/list-maintenance-cli.md) %}

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-clickhouse.cluster"'`.

- REST API {#api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}
  
  1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:
  
      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances?folderId=<идентификатор_каталога>'
      ```

      
      Идентификатор каталога можно получить со [списком каталогов](../../resource-manager/operations/folder/get-id.md) в облаке.

  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "folder_id": "<идентификатор_каталога>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.MaintenanceService.List
      ```

      
      Идентификатор каталога можно получить со [списком каталогов](../../resource-manager/operations/folder/get-id.md) в облаке.

  
  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


### Получить список обслуживаний в кластере {#list-maintenance-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
    1. Нажмите на имя нужного кластера, затем перейдите в раздел **Администрирование** → **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    Чтобы просмотреть обслуживания с определенным статусом, нажмите кнопку **{{ ui-key.yacloud.mdb.maintenance.label_task-status }}** над списком обслуживаний и в выпадающем меню выберите нужный статус. Вы также можете найти обслуживание по его идентификатору или имени задания – используйте поле над списком обслуживаний.

    Чтобы получить информацию о влиянии обслуживания на доступность кластера, нажмите на идентификатор нужного обслуживания. В блоке **{{ ui-key.yacloud.mdb.maintenance.title_task-details }}** отображается информация о влиянии обслуживания на пользователей.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance list --help
     ```

  1. Получите список обслуживаний:

     ```bash
     {{ yc-mdb-ch }} maintenance list \
       --resource-id <идентификатор_кластера> \
       --filter '<выражение_фильтрации>' \
       --order-by '<поле_сортировки> <направление_сортировки>'
     ```

     Где:

     * `--resource-id` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters).

     {% include [list-maintenance-cli](../../_includes/mdb/api/list-maintenance-cli.md) %}

     Для фильтрации обслуживаний кластеров по типу ресурса укажите `--filter 'resource_type="managed-clickhouse.cluster"'`.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом [Maintenance.List](../api-ref/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances?resourceId=<идентификатор_кластера>'
        ```

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

       {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
    1. Воспользуйтесь вызовом [MaintenanceService.List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "resource_id": "<идентификатор_кластера>"
              }' \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.clickhouse.v1.MaintenanceService.List
        ```

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}


## Получить информацию об обслуживании {#get-maintenance}

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance get --help
     ```

  1. Получите информацию об обслуживании:

     ```bash
     {{ yc-mdb-ch }} maintenance get <идентификатор_обслуживания>
     ```

     Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом [Maintenance.Get](../api-ref/Maintenance/get.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances/<идентификатор_обслуживания>'
        ```

        Идентификатор обслуживания можно запросить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
    1. Воспользуйтесь вызовом [MaintenanceService.Get](../api-ref/grpc/Maintenance/get.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "maintenance_id": "<идентификатор_обслуживания>"
              }' \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.clickhouse.v1.MaintenanceService.Get
        ```

        Идентификатор обслуживания можно запросить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

{% endlist %}


## Получить логи кластера, относящиеся к техническому обслуживанию {#maintenance-logs}

1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
1. Нажмите на имя нужного кластера, затем перейдите в раздел **Администрирование** → **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
1. Нажмите на идентификатор нужного обслуживания.
1. Нажмите ссылку **{{ ui-key.yacloud.mdb.maintenance.label_task-logs }}**.

## Перенести запланированное обслуживание {#postpone-planned-maintenance}

Обслуживания, имеющие статус **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}**, назначены на определенную дату и время, которые указаны в столбце **{{ ui-key.yacloud.mdb.maintenance.label_task-start-time }}**. При необходимости их можно перенести на новую дату и время.

{% list tabs group=instructions %}

- Консоль управления {#console}

    Чтобы перенести обслуживание на новую дату и время:

    1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
    1. Нажмите на имя нужного кластера, затем перейдите в раздел **Администрирование** → **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) справа в строке обслуживания со статусом **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}**.
    1. В выпадающем меню выберите ![image](../../_assets/console-icons/arrow-uturn-cw-right.svg) **{{ ui-key.yacloud.mdb.maintenance.action_change-task-time }}**.
    1. В открывшемся окне:
        * Чтобы перенести обслуживание вперед на следующее окно обслуживания, нажмите **{{ ui-key.yacloud.component.maintenance-alert.value_next-available-window }}** и затем **{{ ui-key.yacloud.component.maintenance-alert.button_reschedule }}**.
        * Чтобы перенести обслуживание вперед или назад на определенную дату и время по UTC, нажмите **{{ ui-key.yacloud.component.maintenance-alert.value_specific-time }}**, затем выберите новую дату и интервал времени и нажмите **{{ ui-key.yacloud.component.maintenance-alert.button_reschedule }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы перенести обслуживание на новую дату и время:

    1. Посмотрите описание команды CLI для переноса обслуживания:

        ```bash
        {{ yc-mdb-ch }} cluster reschedule-maintenance --help
        ```

    1. Чтобы перенести обслуживание на ближайшее окно, выполните команду, указав тип переноса `next-available-window`. Чтобы перенести обслуживание на определенную дату и время, укажите тип переноса `specific-time`:

        ```bash
        {{ yc-mdb-ch }} cluster reschedule-maintenance <имя_или_идентификатор_кластера> \
           --reschedule-type <тип_переноса> \
           --delayed-until <временная_метка>
        ```

        Временная метка должна иметь один из следующих форматов:
        * [RFC-3339](https://www.ietf.org/rfc/rfc3339.txt)
        * `ЧЧ:ММ:СС`
        * количество часов и минут, на которые нужно сдвинуть обслуживание.

        Например: `2006-01-02T15:04:05Z`, `15:04:05`, `2h` или `3h30m ago`. При выборе типа переноса `next-available-window` параметр `--delayed-until` указывать не нужно.

        Имя и идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  Чтобы перенести обслуживание по его идентификатору:

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance reschedule --help
     ```

  1. Выполните команду:

     ```bash
     {{ yc-mdb-ch }} maintenance reschedule <идентификатор_обслуживания> \
       --reschedule-type <тип_переноса> \
       --scheduled-at <временная_метка>
     ```

     Где:

     * `<идентификатор_обслуживания>` — идентификатор, который можно получить со [списком обслуживаний](#list-maintenance).
     * `--reschedule-type` — тип переноса: `next-available-window` для переноса на ближайшее окно или `specific-time` для переноса на определенные дату и время.
     * `--scheduled-at` — временная метка для типа переноса `specific-time`, например `{{ sample-rfc3339-timestamp }}` в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt). Для `next-available-window` этот параметр указывать не нужно.

- REST API {#api}

    Чтобы перенести обслуживание на новую дату и время:

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Перенесите обслуживание одним из двух способов:

        * Воспользуйтесь методом [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

            ```bash
            curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters/<идентификатор_кластера>:rescheduleMaintenance' \
            --data '{
                        "rescheduleType": <тип_переноса>,
                        "delayedUntil": <временная_метка>
                    }'
            ```

            Где:

            * `<идентификатор_кластера>` — идентификатор кластера, который можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
            * `rescheduleType` — тип переноса. Возможные значения:

              * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно.
              * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

            * `delayedUntil` — временная метка для типа переноса `SPECIFIC_TIME` в формате [RFC-3339](https://www.ietf.org/rfc/rfc3339.txt).

              > Пример: `2006-01-02T15:04:05Z`.

        * Воспользуйтесь методом [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

            ```bash
            curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
            --data '{
                        "rescheduleType": <тип_переноса>,
                        "scheduledAt": <временная_метка>
                    }'
            ```

            Где:

            * `<идентификатор_обслуживания>` — идентификатор обслуживания, который можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.
            * `rescheduleType` — тип переноса. Возможные значения:

              * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно.
              * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

            * `scheduledAt` — временная метка для типа переноса `SPECIFIC_TIME` в формате [RFC-3339](https://www.ietf.org/rfc/rfc3339.txt).

              > Пример: `2006-01-02T15:04:05Z`.

    1. Убедитесь, что запрос был выполнен успешно, изучив ответ сервера для метода [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation) или [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Перенесите обслуживание одним из двух способов:

        * Воспользуйтесь вызовом [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "cluster_id": "<идентификатор_кластера>",
                    "reschedule_type": <тип_переноса>,
                    "delayed_until": <временная_метка>
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.ClusterService.RescheduleMaintenance
            ```

            Где:

            * `cluster_id` — идентификатор кластера, который можно получить со [списком кластеров в каталоге](cluster-list.md#list-clusters).
            * `reschedule_type` — тип переноса. Возможные значения:

              * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно;
              * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

            * `delayed_until` — временная метка для типа переноса `SPECIFIC_TIME` в формате [RFC-3339](https://www.ietf.org/rfc/rfc3339.txt).

              > Пример: `2006-01-02T15:04:05Z`.

        * Воспользуйтесь вызовом [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "maintenance_id": "<идентификатор_обслуживания>",
                    "reschedule_type": <тип_переноса>,
                    "scheduled_at": <временная_метка>
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.MaintenanceService.Reschedule
            ```

            Где:

            * `maintenance_id` — идентификатор обслуживания, который можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.
            * `reschedule_type` — тип переноса. Возможные значения:

              * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно;
              * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

            * `scheduled_at` — временная метка для типа переноса `SPECIFIC_TIME` в формате [RFC-3339](https://www.ietf.org/rfc/rfc3339.txt).

              > Пример: `2006-01-02T15:04:05Z`.

    1. Убедитесь, что запрос был выполнен успешно, изучив ответ сервера для вызова [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation) или [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

{% endlist %}

## Провести запланированное обслуживание немедленно {#exec-planned-maintenance}

Обслуживания со статусом **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}** при необходимости можно провести немедленно, не дожидаясь момента, указанного в столбце **{{ ui-key.yacloud.mdb.maintenance.label_task-start-time }}**.

{% list tabs group=instructions %}

- Консоль управления {#console}

    Чтобы провести запланированное обслуживание кластера немедленно:

    1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
    1. Нажмите на имя нужного кластера, затем перейдите в раздел **Администрирование** → **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) справа в строке обслуживания.
    1. В выпадающем меню выберите ![image](../../_assets/console-icons/triangle-right.svg) **{{ ui-key.yacloud.mdb.maintenance.action_exec-task-now }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы провести запланированное обслуживание кластера немедленно:

    1. Посмотрите описание команды CLI для переноса обслуживания:

        ```bash
        {{ yc-mdb-ch }} cluster reschedule-maintenance --help
        ```

    1. Выполните команду, указав тип переноса `immediate`:

        ```bash
        {{ yc-mdb-ch }} cluster reschedule-maintenance <имя_или_идентификатор_кластера> \
           --reschedule-type immediate
        ```

        Имя и идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).

  Чтобы провести обслуживание немедленно по его идентификатору:

  1. Посмотрите описание команды CLI:

     ```bash
     {{ yc-mdb-ch }} maintenance reschedule --help
     ```

  1. Выполните команду:

     ```bash
     {{ yc-mdb-ch }} maintenance reschedule <идентификатор_обслуживания> \
       --reschedule-type immediate
     ```

     Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance).

- REST API {#api}

    Чтобы провести запланированное обслуживание кластера немедленно:

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Проведите обслуживание одним из двух способов:

        * Воспользуйтесь методом [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

            ```bash
            curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters/<идентификатор_кластера>:rescheduleMaintenance' \
            --data '{
                        "rescheduleType": "IMMEDIATE"
                    }'
            ```

            Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

        * Воспользуйтесь методом [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

            ```bash
            curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
            --data '{
                        "rescheduleType": "IMMEDIATE"
                    }'
            ```

            Идентификатор обслуживания можно запросить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив ответ сервера для метода [Cluster.RescheduleMaintenance](../api-ref/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation) или [Maintenance.Reschedule](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

       {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Проведите обслуживание одним из двух способов:

        * Воспользуйтесь вызовом [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "cluster_id": "<идентификатор_кластера>",
                    "reschedule_type": "IMMEDIATE"
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.ClusterService.RescheduleMaintenance
            ```

            Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

        * Воспользуйтесь вызовом [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

            ```bash
            grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/maintenance_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "maintenance_id": "<идентификатор_обслуживания>",
                    "reschedule_type": "IMMEDIATE"
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.clickhouse.v1.MaintenanceService.Reschedule
            ```

            Идентификатор обслуживания можно запросить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив ответ сервера для вызова [ClusterService.RescheduleMaintenance](../api-ref/grpc/Cluster/rescheduleMaintenance.md#yandex.cloud.operation.Operation) или [MaintenanceService.Reschedule](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настроить окно обслуживания {#set-maintenance-window}

По умолчанию техническое обслуживание может быть запланировано на любое время. Вы можете выбрать определенный день недели и часовой интервал, на который будет планироваться начало технического обслуживания. Например, можно указать интервал, когда кластер наименее загружен.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
    1. Нажмите на имя нужного кластера, затем перейдите в раздел **Администрирование** → **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите кнопку ![image](../../_assets/console-icons/calendar.svg) **{{ ui-key.yacloud.mdb.maintenance.action_maintenance-window-setup }}**.
    1. В открывшемся окне:
        * Чтобы разрешить проведение технического обслуживания в любое время, выберите пункт **{{ ui-key.yacloud.mdb.forms.value_maintenance-type-anytime }}** (по умолчанию).
        * Чтобы разрешить проведение технического обслуживания раз в неделю в определенное время суток, выберите пункт **{{ ui-key.yacloud.mdb.forms.value_maintenance-type-weekly }}** и укажите день недели и интервал времени по UTC.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI для изменения окна обслуживания:

        ```bash
        {{ yc-mdb-ch }} cluster update --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-ch }} cluster update <имя_или_идентификатор_кластера> \
           --maintenance-window type=<тип_технического_обслуживания>,`
                               `day=<день_недели>,`
                               `hour=<порядковый_номер_часового_интервала>
        ```

        Где `type` — тип технического обслуживания:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

        Имя и идентификатор кластера можно [получить со списком кластеров в каталоге](cluster-list.md#list-clusters).


- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        Как создать такой файл, описано в разделе [Создание кластера](cluster-create.md).

        Полный список доступных для изменения полей конфигурации кластера {{ mch-name }} в [документации провайдера {{ TF }}]({{ tf-provider-mch }}).

    1. {% include [Maintenance window](../../_includes/mdb/mch/terraform/maintenance-window.md) %}

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

        {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом [Cluster.Update](../api-ref/Cluster/update.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        {% include [note-updatemask](../../_includes/note-api-updatemask.md) %}

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/clusters/<идентификатор_кластера>' \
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

        * `updateMask` — перечень изменяемых параметров в одну строку через запятую.

            В данном случае передается только один параметр.

        * `maintenanceWindow` — настройки времени [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). В `maintenanceWindow` передайте один из двух параметров:

            * `anytime` — техническое обслуживание может быть запланировано на любое время.
            * `weeklyMaintenanceWindow` — техническое обслуживание может быть запланировано только на выбранный день недели и часовой интервал:

                * `day` — день недели в формате `DDD`: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`;
                * `hour` — порядковый номер часового интервала по UTC. Допустимые значения: от `1` до `24`.

                   > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
    1. Воспользуйтесь вызовом [ClusterService.Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

       {% include [note-grpc-updatemask](../../_includes/note-grpc-api-updatemask.md) %}

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "cluster_id": "<идентификатор_кластера>",
                "update_mask": {
                  "paths": ["maintenance_window"]
                },
                "maintenance_window": {
                  "weekly_maintenance_window": {
                    "day": "<день_недели>",
                    "hour": "<порядковый_номер_часового_интервала>"
                  }
                }
              }' \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.clickhouse.v1.ClusterService.Update
        ```

        Где:

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            В данном случае передается только один параметр.

        * `maintenance_window` — настройки времени [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). В `maintenance_window` передайте один из двух параметров:

            * `anytime` — техническое обслуживание может быть запланировано на любое время.
            * `weekly_maintenance_window` — техническое обслуживание может быть запланировано только на выбранный день недели и часовой интервал:

                * `day` — день недели в формате `DDD`: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`;
                * `hour` — порядковый номер часового интервала по UTC. Допустимые значения: от `1` до `24`.

                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.mdb.clickhouse.v1.Cluster).

{% endlist %}


## Настроить мораторий на обслуживание {#manage-maintenance-freeze}

В кластере {{ mch-name }} можно управлять [мораториями на обслуживание](../concepts/maintenance.md#freeze-maintenances).

Для управления мораториями вы можете:

* [получить список мораториев в кластере](#list-maintenance-freezes);
* [получить информацию о моратории](#get-maintenance-freeze);
* [получить информацию о лимитах моратория для кластера](#get-maintenance-freeze-limits);
* [создать мораторий](#create-maintenance-freeze);
* [отменить мораторий](#terminate-maintenance-freeze).


### Получить список мораториев в кластере {#list-maintenance-freezes}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Выберите кластер и на вкладке **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}** перейдите к мораториям на обслуживание.
  1. Посмотрите список мораториев. При необходимости отфильтруйте список по статусу или найдите мораторий по идентификатору или автору с помощью поля над списком.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы получить список мораториев, выполните команду:

  ```bash
  {{ yc-mdb-ch }} maintenance change-freeze list \
     --resource-path id=<идентификатор_кластера>,type=managed-clickhouse.cluster
  ```

  Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [ChangeFreeze.List](../api-ref/ChangeFreeze/list.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl
        --request GET 
        --header "Authorization: Bearer $IAM_TOKEN" 
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/changeFreezes' 
        --data '{
                  \"resourcePath\": [
                    {
                      \"id\": \"<идентификатор_кластера>\",
                      \"type\": \"managed-clickhouse.cluster\"
                    }
                  ]
                }'
      ```

      Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/list.md#yandex.cloud.maintenance.v2.ListChangeFreezesResponse).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [ChangeFreezeService.List](../api-ref/grpc/ChangeFreeze/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/change_freeze_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "resource_path": [
                {
                  "id": "<идентификатор_кластера>",
                  "type": "managed-clickhouse.cluster"
                }
              ]
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.ChangeFreezeService.List
      ```

      Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/list.md#yandex.cloud.maintenance.v2.ListChangeFreezesResponse).

{% endlist %}


### Получить информацию о моратории {#get-maintenance-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Выберите кластер и на вкладке **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}** перейдите к мораториям на обслуживание.
  1. Найдите нужный мораторий в списке. В строке моратория указаны его идентификатор, статус, даты начала и окончания по UTC, продолжительность, автор и причина.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы получить информацию о моратории, выполните команду:

  ```bash
  {{ yc-mdb-ch }} maintenance change-freeze get <идентификатор_моратория>
  ```

  Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [ChangeFreeze.Get](../api-ref/ChangeFreeze/get.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/changeFreezes/<идентификатор_моратория>'
      ```

      Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/get.md#yandex.cloud.maintenance.v2.ChangeFreeze).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [ChangeFreezeService.Get](../api-ref/grpc/ChangeFreeze/get.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/change_freeze_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "change_freeze_id": "<идентификатор_моратория>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.ChangeFreezeService.Get
      ```

      Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/get.md#yandex.cloud.maintenance.v2.ChangeFreeze).

{% endlist %}


### Получить информацию о лимитах моратория для кластера {#get-maintenance-freeze-limits}

Вы можете получить информацию об использованной и оставшейся продолжительности мораториев для кластера в текущем календарном году, а также значения лимитов мораториев:

* максимальная суммарная продолжительность всех мораториев для кластера в течение календарного года;
* максимальная продолжительность одного моратория;
* минимальный интервал между мораториями;
* максимальное время до начала моратория при его создании.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Выберите кластер и на вкладке **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}** перейдите к мораториям на обслуживание.
  1. Нажмите кнопку со значком ![image](../../_assets/console-icons/calendar.svg) над списком мораториев. В открывшемся окне показано использованное и доступное время мораториев.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы получить информацию о лимитах моратория для кластера, выполните команду:

  ```bash
  {{ yc-mdb-ch }} maintenance change-freeze get-limits <идентификатор_кластера>
  ```

  Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  Результат:

  ```text
  constraints:
    yearly_limit_seconds: "3888000"
    max_period_seconds: "1209600"
    min_gap_seconds: "604800"
    max_advance_seconds: "63072000"
  used_seconds_this_year: "1123200"
  remaining_seconds_this_year: "2764800"
  ```

  Где:

  * `yearly_limit_seconds` — максимальная суммарная продолжительность всех мораториев для кластера в течение календарного года в секундах.
  * `max_period_seconds` — максимальная продолжительность одного моратория в секундах.
  * `min_gap_seconds` — минимальный интервал между мораториями в секундах.
  * `max_advance_seconds` — максимальное время до начала моратория при его создании в секундах.
  * `used_seconds_this_year` — использованная продолжительность мораториев для кластера в текущем календарном году в секундах.
  * `remaining_seconds_this_year` — оставшаяся продолжительность мораториев для кластера в текущем календарном году в секундах.

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [ChangeFreeze.GetLimits](../api-ref/ChangeFreeze/getLimits.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/changeFreezeLimits?resourceId=<идентификатор_кластера>'
      ```

      Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/getLimits.md#yandex.cloud.maintenance.v2.ChangeFreezeLimitsResponse).

- gRPC API {#grpc-api}
  
  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [ChangeFreezeService.GetLimits](../api-ref/grpc/ChangeFreeze/getLimits.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/change_freeze_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "resource_id": "<идентификатор_кластера>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.ChangeFreezeService.GetLimits
      ```

      Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/getLimits.md#yandex.cloud.maintenance.v2.ChangeFreezeLimitsResponse).

{% endlist %}


### Создать мораторий {#create-maintenance-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Выберите кластер и на вкладке **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}** перейдите к мораториям на обслуживание.
  1. Нажмите кнопку со значком ![image](../../_assets/console-icons/calendar.svg) над списком мораториев.
  1. Укажите даты и время начала и окончания периода по UTC. При необходимости укажите причину моратория длиной до 256 символов.
  1. Чтобы создать несколько мораториев, нажмите кнопку **Добавить период** под последним периодом и укажите параметры нового периода.

     Если периодов несколько, вы можете удалить любой из них с помощью значка ![image](../../_assets/console-icons/trash-bin.svg) в блоке периода. В форме должен остаться хотя бы один период.

  1. Нажмите **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы создать мораторий:

  1. Посмотрите описание команды CLI:

      ```bash
      {{ yc-mdb-ch }} maintenance change-freeze create --help
      ```

  1. Создайте мораторий, выполнив команду:

      ```bash
      {{ yc-mdb-ch }} maintenance change-freeze create <идентификатор_кластера> \
         --start-at <временная_метка> \
         --end-at <временная_метка> \
         --reason "<описание>"
      ```

      Где:

      * `<идентификатор_кластера>` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.
      * `--start-at` — временная метка начала моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
      * `--end-at` — временная метка окончания моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt).
      * `--reason` — описание причины моратория. Максимальная длина — 256 символов.


- {{ TF }} {#tf}

  1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

      О том, как создать такой файл, в разделе [{#T}](cluster-create.md).

  1. Добавьте в конфигурационный файл описание ресурса моратория:

      ```hcl
      resource "yandex_mdb_clickhouse_cluster_change_freeze" "<локальное_имя_моратория>" {
        resource_id = yandex_mdb_clickhouse_cluster_v2.<локальное_имя_кластера>.id
        start_at    = "<временная_метка>"
        end_at      = "<временная_метка>"
        reason      = "<описание>"
      }
      ```

      Где:

      * `start_at` — временная метка начала моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
      * `end_at` — временная метка окончания моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt).
      * `reason` — описание причины моратория. Максимальная длина — 256 символов.

      Подробнее о ресурсе в [документации провайдера {{ TF }}]({{ tf-provider-resources-link }}/mdb_clickhouse_cluster_change_freeze).

  1. Проверьте корректность настроек.

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Подтвердите изменение ресурсов.

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

      {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}


- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [ChangeFreeze.Create](../api-ref/ChangeFreeze/create.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --header "Content-Type: application/json" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/changeFreezes' \
        --data '{
                  "resourceId": "<идентификатор_кластера>",
                  "startAt": "<временная_метка>",
                  "endAt": "<временная_метка>",
                  "reason": "<описание>"
                }'
      ```

      Где:

      * `resourceId` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.
      * `startAt` — временная метка начала моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
      * `endAt` — временная метка окончания моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt).
      * `reason` — описание причины моратория. Максимальная длина — 256 символов.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [ChangeFreezeService.Create](../api-ref/grpc/ChangeFreeze/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/change_freeze_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "resource_id": "<идентификатор_кластера>",
              "start_at": "<временная_метка>",
              "end_at": "<временная_метка>",
              "reason": "<описание>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.ChangeFreezeService.Create
      ```

      Где:

      * `resource_id` — идентификатор кластера, который можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.
      * `start_at` — временная метка начала моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2006-01-02T15:04:05Z`.
      * `end_at` — временная метка окончания моратория в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt).
      * `reason` — описание причины моратория. Максимальная длина — 256 символов.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/create.md#yandex.cloud.operation.Operation).

{% endlist %}


### Отменить мораторий {#terminate-maintenance-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. [Перейдите]({{ link-console-main }}/link/managed-clickhouse) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-clickhouse }}**.
  1. Выберите кластер и на вкладке **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}** перейдите к мораториям на обслуживание.
  1. В строке нужного моратория нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) и выберите действие отмены моратория.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы отменить мораторий, выполните команду:

  ```bash
  {{ yc-mdb-ch }} maintenance change-freeze terminate <идентификатор_моратория>
  ```

  Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.


- {{ TF }} {#tf}

  1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

      О том, как создать такой файл, в разделе [{#T}](cluster-create.md).

  1. Удалите ресурс `yandex_mdb_clickhouse_cluster_change_freeze`, в котором описан отменяемый мораторий.
  1. Проверьте корректность настроек.

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Подтвердите изменение ресурсов.

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

      {% include [Terraform timeouts](../../_includes/mdb/mch/terraform/timeouts.md) %}


- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [ChangeFreeze.Terminate](../api-ref/ChangeFreeze/terminate.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
        --request POST \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-clickhouse/v1/changeFreezes/<идентификатор_моратория>:terminate'
      ```

      Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

  1. Воспользуйтесь вызовом [ChangeFreezeService.Terminate](../api-ref/grpc/ChangeFreeze/terminate.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:
  
      ```bash
      grpcurl \
        -format json \
        -import-path ~/cloudapi/ \
        -import-path ~/cloudapi/third_party/googleapis/ \
        -proto ~/cloudapi/yandex/cloud/mdb/clickhouse/v1/change_freeze_service.proto \
        -rpc-header "Authorization: Bearer $IAM_TOKEN" \
        -d '{
              "change_freeze_id": "<идентификатор_моратория>"
            }' \
        {{ api-host-mdb }}:{{ port-https }} \
        yandex.cloud.mdb.clickhouse.v1.ChangeFreezeService.Terminate
      ```

      Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes) в кластере.

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation).

{% endlist %}

{% include [clickhouse-disclaimer](../../_includes/clickhouse-disclaimer.md) %}
