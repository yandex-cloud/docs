---
title: Техническое обслуживание кластера {{ TR }}
description: Следуя данной инструкции, вы сможете просмотреть информацию о планируемых и проведенных технических обслуживаниях кластера {{ TR }}, а также выбрать время для проведения обслуживания.
alternate:
  - href: ru/managed-trino/operations/cluster-maintenance.md
    type: text/markdown
    title: Markdown version
---

# Техническое обслуживание кластера {{ TR }}

Вы можете управлять [техническим обслуживанием](../concepts/maintenance.md) кластера {{ mtr-full-name }}.

## Получить список обслуживаний {#list-maintenance}

Для сервиса {{ mtr-name }} можно получить список обслуживаний в [облаке](#list-cloud-maintenance), [каталоге](#list-folder-maintenance) или [кластере](#list-cluster-maintenance).

### Получить список обслуживаний в облаке {#list-cloud-maintenance}

{% list tabs group=instructions %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [list](../api-ref/Maintenance/list.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances?cloudId=<идентификатор_облака>'
        ```

        
        О том, как получить идентификатор облака, читайте в [инструкции](../../resource-manager/operations/cloud/get-id.md).


    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "cloud_id": "<идентификатор_облака>"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.List
        ```

        
        О том, как получить идентификатор облака, читайте в [инструкции](../../resource-manager/operations/cloud/get-id.md).


    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}

### Получить список обслуживаний в каталоге {#list-folder-maintenance}

{% list tabs group=instructions %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [list](../api-ref/Maintenance/list.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances?folderId=<идентификатор_каталога>'
        ```

        
        О том, как получить идентификатор каталога, читайте в [инструкции](../../resource-manager/operations/folder/get-id.md).


    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "folder_id": "<идентификатор_каталога>"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.List
        ```

        
        О том, как получить идентификатор каталога, читайте в [инструкции](../../resource-manager/operations/folder/get-id.md).


    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}

### Получить список обслуживаний в кластере {#list-cluster-maintenance}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    Чтобы просмотреть обслуживания с определенным статусом, нажмите кнопку **{{ ui-key.yacloud.mdb.maintenance.label_task-status }}** над списком обслуживаний и в выпадающем меню выберите нужный статус. Чтобы найти конкретное обслуживание, введите его идентификатор или имя задания в поле над списком обслуживаний.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [list](../api-ref/Maintenance/list.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances?resourceId=<идентификатор_кластера>'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters).

        Если в ответе есть `nextPageToken`, передайте его в следующем запросе в параметре `pageToken`, чтобы получить следующую страницу списка.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/List](../api-ref/grpc/Maintenance/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "resource_id": "<идентификатор_кластера>"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.List
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters).

        Если в ответе есть `nextPageToken`, передайте его в следующем запросе в параметре `page_token`, чтобы получить следующую страницу списка.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/list.md#yandex.cloud.maintenance.v2.ListMaintenancesResponse).

{% endlist %}

## Получить информацию об обслуживании {#get-maintenance}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. [Откройте список обслуживаний](#list-cluster-maintenance) нужного кластера.
    1. Нажмите на идентификатор нужного обслуживания.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [get](../api-ref/Maintenance/get.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances/<идентификатор_обслуживания>'
        ```

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/Get](../api-ref/grpc/Maintenance/get.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "maintenance_id": "<идентификатор_обслуживания>"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.Get
        ```

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/get.md#yandex.cloud.maintenance.v2.Maintenance).

{% endlist %}

## Получить логи технического обслуживания кластера {#maintenance-logs}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите на идентификатор нужного обслуживания.
    1. Нажмите ссылку **{{ ui-key.yacloud.mdb.maintenance.label_task-logs }}**.

{% endlist %}

## Перенести запланированное обслуживание {#postpone-planned-maintenance}

Обслуживание в статусе **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}** назначено на определенную дату и время, которые указаны в столбце **{{ ui-key.yacloud.mdb.maintenance.label_task-start-time }}**. При необходимости их можно перенести на новую дату и время.

Чтобы перенести обслуживание на новую дату и время:

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке обслуживания со статусом **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}**.
    1. В выпадающем меню выберите ![image](../../_assets/console-icons/arrow-uturn-cw-right.svg) **{{ ui-key.yacloud.mdb.maintenance.action_change-task-time }}**.
    1. В открывшемся окне:

        * Чтобы перенести обслуживание вперед на следующее окно обслуживания, нажмите **{{ ui-key.yacloud.component.maintenance-alert.value_next-available-window }}** и затем **{{ ui-key.yacloud.component.maintenance-alert.button_reschedule }}**.
        * Чтобы перенести обслуживание вперед или назад на определенную дату и время по UTC, нажмите **{{ ui-key.yacloud.component.maintenance-alert.value_specific-time }}**, затем выберите новую дату и время и нажмите **{{ ui-key.yacloud.component.maintenance-alert.button_reschedule }}**.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [reschedule](../api-ref/Maintenance/reschedule.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
          --data '{
                    "rescheduleType": "<тип_переноса>",
                    "scheduledAt": "<временная_метка>"
                  }'
        ```

        Где `rescheduleType` — тип переноса, принимает одно из двух значений:

        * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно;
        * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

        Временная метка должна иметь формат [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например: `2006-01-02T15:04:05Z`. При выборе типа переноса `NEXT_AVAILABLE_WINDOW` параметр `scheduledAt` указывать не нужно.

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation). Дождитесь завершения [операции](../../api-design-guide/concepts/operation.md) и [получите информацию об обслуживании](#get-maintenance), чтобы проверить новое время.

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "maintenance_id": "<идентификатор_обслуживания>",
                "reschedule_type": "<тип_переноса>",
                "scheduled_at": "<временная_метка>"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.Reschedule
        ```

        Где `reschedule_type` — тип переноса, принимает одно из двух значений:

        * `NEXT_AVAILABLE_WINDOW` — перенести обслуживание на ближайшее окно;
        * `SPECIFIC_TIME` — перенести обслуживание на определенную дату и время.

        Временная метка должна иметь формат [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например: `2006-01-02T15:04:05Z`. При выборе типа переноса `NEXT_AVAILABLE_WINDOW` параметр `scheduled_at` указывать не нужно.

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation). Дождитесь завершения [операции](../../api-design-guide/concepts/operation.md) и [получите информацию об обслуживании](#get-maintenance), чтобы проверить новое время.

{% endlist %}

## Провести запланированное обслуживание немедленно {#exec-planned-maintenance}

Обслуживание со статусом **{{ ui-key.yacloud.mdb.maintenance.label_task-status-planned }}** при необходимости можно провести немедленно, не дожидаясь момента, указанного в столбце **{{ ui-key.yacloud.mdb.maintenance.label_task-start-time }}**.

Чтобы провести запланированное обслуживание кластера немедленно:

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужного обслуживания.
    1. В выпадающем меню выберите ![image](../../_assets/console-icons/triangle-right.svg) **{{ ui-key.yacloud.mdb.maintenance.action_exec-task-now }}**.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [reschedule](../api-ref/Maintenance/reschedule.md) для ресурса [Maintenance](../api-ref/Maintenance/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/maintenances/<идентификатор_обслуживания>:reschedule' \
          --data '{
                    "rescheduleType": "IMMEDIATE"
                  }'
        ```

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Maintenance/reschedule.md#yandex.cloud.operation.Operation). Чтобы проверить состояние задания, [получите информацию об обслуживании](#get-maintenance).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом gRPC API [MaintenanceService/Reschedule](../api-ref/grpc/Maintenance/reschedule.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/maintenance_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "maintenance_id": "<идентификатор_обслуживания>",
                "reschedule_type": "IMMEDIATE"
              }' \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.MaintenanceService.Reschedule
        ```

        Идентификатор обслуживания можно получить со [списком обслуживаний](#list-maintenance) в облаке, каталоге или кластере.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Maintenance/reschedule.md#yandex.cloud.operation.Operation). Чтобы проверить состояние задания, [получите информацию об обслуживании](#get-maintenance).

{% endlist %}

## Настроить окно обслуживания {#set-maintenance-window}

По умолчанию [техническое обслуживание](../concepts/maintenance.md) может быть запланировано на любое время. В консоли управления можно настроить несколько окон обслуживания в течение недели с разной продолжительностью и допустимой временной недоступностью кластера.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.
    1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.
    1. Нажмите кнопку ![image](../../_assets/console-icons/calendar.svg) **{{ ui-key.yacloud.mdb.maintenance.action_maintenance-window-setup }}**.
    1. В открывшемся окне настройте время обслуживания:

        {% include [maintenance-windows](../../_includes/mdb/console/maintenance-windows.md) %}

    1. Нажмите **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы изменить настройки окна обслуживания:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        {{ yc-mdb-tr }} cluster update --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-tr }} cluster update <имя_или_идентификатор_кластера> \
          --maintenance-window type=<тип_технического_обслуживания>,`
                              `day=<день_недели>,`
                              `hour=<порядковый_номер_часового_интервала>
        ```

        Где `type` — тип технического обслуживания:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

        Имя и идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        Инструкция по созданию файла описана в разделе [Создание кластера](cluster-create.md).

    1. Чтобы изменить время технического обслуживания (в т. ч. для выключенных кластеров), добавьте к описанию кластера блок `maintenance_window`:

        {% include [Terraform maintenance window parameters description](../../_includes/managed-trino/terraform/maintenance-window-parameters.md) %}

        Имя кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "updateMask": "maintenanceWindow",
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в строку через запятую.

            В данном случае передается только один параметр.

        * `maintenanceWindow` — настройки времени технического обслуживания (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание происходит в любое время. Передайте пустой объект `{}`.
            * `weeklyMaintenanceWindow` — техническое обслуживание происходит раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                    > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

    1. Воспользуйтесь методом REST API [update](../api-ref/Cluster/update.md) для ресурса [Cluster](../api-ref/Cluster/index.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
          --request PATCH \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/clusters/<идентификатор_кластера>' \
          --data '@body.json'
        ```

        Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "cluster_id": "<идентификатор_кластера>",
          "update_mask": "maintenanceWindow",
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```

        Где:

        * `cluster_id` — идентификатор кластера.

            Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

        * `update_mask` — перечень изменяемых параметров в строку через запятую. В JSON названия параметров указываются в формате `lowerCamelCase`.

            В данном случае передается только один параметр.

        * `maintenance_window` — настройки окна технического обслуживания (в т. ч. для выключенных кластеров). Передайте один из двух параметров:

            * `anytime` — техническое обслуживание происходит в любое время. Передайте пустой объект `{}`.
            * `weekly_maintenance_window` — техническое обслуживание происходит раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                    > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

    1. Воспользуйтесь вызовом gRPC API [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ClusterService.Update \
          < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настроить мораторий на обслуживание {#manage-maintenance-freeze}

Для кластера {{ mtr-name }} можно настроить [мораторий на обслуживание](../concepts/maintenance.md#freeze-maintenances). Мораторий учитывается при планировании новых обслуживаний и не изменяет уже запланированные задания.

Доступны следующие действия:

* [Создать мораторий](#create-maintenance-freeze).
* [Отменить мораторий](#cancel-maintenance-freeze).
* [Досрочно завершить мораторий](#finish-maintenance-freeze).
* [Получить список мораториев в кластере](#list-maintenance-freezes).
* [Получить информацию о моратории](#get-maintenance-freeze).
* [Получить информацию о лимитах моратория для кластера](#get-maintenance-freeze-limits).

### Создать мораторий {#create-maintenance-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    1. Нажмите **Настроить период**.

    1. В поле **Период (UTC)** задайте даты и время начала и окончания моратория по UTC.

    1. Укажите причину моратория.

    1. Чтобы задать несколько мораториев, нажмите **Добавить период** и заполните параметры каждого периода. Учитывайте [ограничения](*freeze-limits) на продолжительность мораториев и интервалы между ними.

    1. Проверьте доступную продолжительность мораториев в блоке **Лимиты использования** и нажмите **Сохранить**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze create --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze create <идентификатор_кластера> \
          --start-at "<время_начала>" \
          --end-at "<время_окончания>" \
          --reason "<причина_моратория>"
        ```

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

    Параметры `--start-at` и `--end-at` обязательны. Укажите время в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2027-01-01T00:00:00Z`. Параметр `--reason` необязателен, максимальная длина причины — 256 символов.


- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры. Инструкция по созданию файла приведена в разделе [Создание кластера](cluster-create.md).

    1. Добавьте отдельный ресурс `yandex_trino_cluster_change_freeze`:

        ```hcl
        resource "yandex_trino_cluster_change_freeze" "maintenance_freeze" {
          resource_id = yandex_trino_cluster.<локальное_имя_кластера>.id
          start_at    = "<время_начала>"
          end_at      = "<время_окончания>"
          reason      = "<причина_моратория>"
        }
        ```

        Параметры `resource_id`, `start_at` и `end_at` обязательны. Укажите время в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2027-01-01T00:00:00Z`. Параметр `reason` необязателен, максимальная длина причины — 256 символов.

        Подробнее о параметрах ресурса в [документации провайдера]({{ tf-provider-resources-link }}/trino_cluster_change_freeze).

    1. Проверьте корректность настроек и планируемые изменения:

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Примените изменения:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "resourceId": "<идентификатор_кластера>",
          "startAt": "<время_начала>",
          "endAt": "<время_окончания>",
          "reason": "<причина_моратория>"
        }
        ```

    1. Воспользуйтесь методом REST API [create](../api-ref/ChangeFreeze/create.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezes' \
          --data '@body.json'
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/ChangeFreeze/create.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    В полях `startAt` и `endAt` укажите время в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2027-01-01T00:00:00Z`. Поле `reason` необязательное, максимальная длина причины — 256 символов.

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "resource_id": "<идентификатор_кластера>",
          "start_at": "<время_начала>",
          "end_at": "<время_окончания>",
          "reason": "<причина_моратория>"
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/Create](../api-ref/grpc/ChangeFreeze/create.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.Create \
          < body.json
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/grpc/ChangeFreeze/create.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    В полях `start_at` и `end_at` укажите время в формате [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt), например `2027-01-01T00:00:00Z`. Поле `reason` необязательное, максимальная длина причины — 256 символов.

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

{% endlist %}

### Отменить мораторий {#cancel-maintenance-freeze}

{% include [freeze-cancel](../../_includes/mdb/freeze-cancel.md) %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    1. Отмените мораторий:

        {% include [freeze-cancel-console](../../_includes/mdb/console/freeze-cancel.md) %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze terminate --help
        ```

    1. Выполните команду, указав идентификатор запланированного моратория:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze terminate <идентификатор_моратория>
        ```

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).


- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

    1. Удалите только блок ресурса `yandex_trino_cluster_change_freeze`, соответствующий запланированному мораторию, который нужно отменить. Сохраните описание кластера и остальных ресурсов.

    1. Проверьте корректность настроек и планируемые изменения:

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Примените изменения:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [terminate](../api-ref/ChangeFreeze/terminate.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezes/<идентификатор_моратория>:terminate'
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "change_freeze_id": "<идентификатор_моратория>"
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/Terminate](../api-ref/grpc/ChangeFreeze/terminate.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.Terminate \
          < body.json
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/grpc/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

{% endlist %}

### Досрочно завершить мораторий {#finish-maintenance-freeze}

{% include [freeze-finish](../../_includes/mdb/freeze-finish.md) %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    1. Завершите мораторий досрочно:

        {% include [freeze-finish-console](../../_includes/mdb/console/freeze-finish.md) %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze terminate --help
        ```

    1. Выполните команду, указав идентификатор действующего моратория:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze terminate <идентификатор_моратория>
        ```

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).


- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

    1. Удалите только блок ресурса `yandex_trino_cluster_change_freeze`, соответствующий действующему мораторию, который нужно завершить досрочно. Сохраните описание кластера и остальных ресурсов.

    1. Проверьте корректность настроек и планируемые изменения:

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Примените изменения:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [terminate](../api-ref/ChangeFreeze/terminate.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezes/<идентификатор_моратория>:terminate'
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "change_freeze_id": "<идентификатор_моратория>"
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/Terminate](../api-ref/grpc/ChangeFreeze/terminate.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.Terminate \
          < body.json
        ```

    1. Убедитесь, что операция завершилась успешно: поле `done` в [ответе сервера](../api-ref/grpc/ChangeFreeze/terminate.md#yandex.cloud.operation.Operation) должно иметь значение `true`, а поле `error` должно отсутствовать.

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

{% endlist %}

### Получить список мораториев в кластере {#list-maintenance-freezes}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    В списке отображаются идентификатор, статус, даты начала и окончания, продолжительность, автор и причина каждого моратория. Чтобы найти мораторий, введите его идентификатор или автора в поле над списком. Чтобы отфильтровать список, выберите нужный статус в поле **Статус**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze list --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze list \
          --resource-path id=<идентификатор_кластера>,type=managed-trino.cluster
        ```

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [list](../api-ref/ChangeFreeze/list.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezes:list' \
          --data '{
            "resourcePath": [
              {
                "id": "<идентификатор_кластера>",
                "type": "managed-trino.cluster"
              }
            ]
          }'
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/ChangeFreeze/list.md).

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "resource_path": [
            {
              "id": "<идентификатор_кластера>",
              "type": "managed-trino.cluster"
            }
          ]
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/List](../api-ref/grpc/ChangeFreeze/list.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.List \
          < body.json
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/grpc/ChangeFreeze/list.md).

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

{% endlist %}

### Получить информацию о моратории {#get-maintenance-freeze}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    1. Найдите мораторий по идентификатору в поле над списком.

    В строке моратория отображаются его статус, даты начала и окончания, продолжительность, автор и причина.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze get --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze get <идентификатор_моратория>
        ```

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [get](../api-ref/ChangeFreeze/get.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezes/<идентификатор_моратория>'
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/ChangeFreeze/get.md).

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "change_freeze_id": "<идентификатор_моратория>"
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/Get](../api-ref/grpc/ChangeFreeze/get.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.Get \
          < body.json
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/grpc/ChangeFreeze/get.md).

    Идентификатор моратория можно получить со [списком мораториев](#list-maintenance-freezes).

{% endlist %}

### Получить информацию о лимитах моратория для кластера {#get-maintenance-freeze-limits}

Можно узнать использованную и оставшуюся продолжительность мораториев в текущем календарном году. Также доступны [ограничения](*freeze-limits) на общую продолжительность, длительность одного периода, интервал между периодами и время до начала моратория. В CLI и API значения продолжительности указываются в секундах.

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.

    1. [Перейдите]({{ link-console-main }}/link/managed-trino) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-trino }}**.

    1. Нажмите на имя нужного кластера и перейдите в раздел **{{ ui-key.yacloud.mdb.maintenance.title_maintenance }}**.

    1. Выберите вкладку **Моратории на обслуживание**.

    1. Нажмите **Настроить период**.

    В блоке **Лимиты использования** отображаются использованная и доступная продолжительность мораториев. [Ограничения](*freeze-limits) на продолжительность одного периода и интервал между периодами приведены в подсказке к полю **Период (UTC)**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    1. Посмотрите описание команды CLI:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze get-limits --help
        ```

    1. Выполните команду:

        ```bash
        {{ yc-mdb-tr }} maintenance change-freeze get-limits <идентификатор_кластера>
        ```

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом REST API [getLimits](../api-ref/ChangeFreeze/getLimits.md) для ресурса [ChangeFreeze](../api-ref/ChangeFreeze/index.md) и выполните запрос:

        ```bash
        curl \
          --request GET \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --url 'https://{{ api-host-trino }}/managed-trino/v1/changeFreezeLimits?resourceId=<идентификатор_кластера>'
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/ChangeFreeze/getLimits.md).

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` со следующим содержимым:

        ```json
        {
          "resource_id": "<идентификатор_кластера>"
        }
        ```

    1. Воспользуйтесь вызовом gRPC API [ChangeFreezeService/GetLimits](../api-ref/grpc/ChangeFreeze/getLimits.md) и выполните запрос:

        ```bash
        grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/trino/v1/change_freeze_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-trino }}:{{ port-https }} \
          yandex.cloud.trino.v1.ChangeFreezeService.GetLimits \
          < body.json
        ```

    1. Проверьте результат в [ответе сервера](../api-ref/grpc/ChangeFreeze/getLimits.md).

    Идентификатор кластера можно получить со [списком кластеров](cluster-list.md#list-clusters) в каталоге.

{% endlist %}

[*freeze-limits]: {% include notitle [freeze-limits](../../_popups/mdb/maintenance-freeze.md#freeze-limits) %}
