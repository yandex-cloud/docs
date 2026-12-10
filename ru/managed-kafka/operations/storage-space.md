---
title: Управление дисковым пространством в кластере {{ mkf-name }}
description: Вы можете отслеживать степень заполнения хранилища и увеличивать его размер вручную или автоматически.
alternate:
  - href: ru/managed-kafka/operations/storage-space.md
    type: text/markdown
    title: Markdown version
---

# Управление дисковым пространством в кластере {{ mkf-name }}

Когда [хранилище](../concepts/storage.md) заполнено на 97% или больше, хост автоматически переходит в режим read-only. Чтобы избежать проблем с операциями записи в топик, воспользуйтесь одним из способов:


* [Настройте алерты в {{ monium-full-name }}](#set-alert), чтобы отслеживать степень заполнения хранилища.


* [Увеличьте размер хранилища](#change-disk-size), чтобы снять режим read-only автоматически.
* [Настройте автоматическое увеличение размера хранилища](#disk-size-autoscale), чтобы предотвратить ситуации, когда место на диске заканчивается и хост переходит в режим read-only.


## Настроить алерты в {{ monium-name }} {#set-alert}

В примере алерт отслеживает свободное место на дисках хостов-брокеров размером 100 ГБ. Порог **Warning** соответствует 20% свободного места, **Alarm** — 10%. Для другого размера диска пересчитайте пороги в байтах.

1. Откройте [{{ monium-name }}]({{ link-monium }}).
1. На панели сверху выберите [проект каталога](*monium-folder-project), в котором находится кластер.
1. [Создайте канал уведомлений](../../monium/operations/alert/create-channel.md).
1. [Создайте алерт](../../monium/operations/alert/create-alert.md) и укажите его название.
1. В блоке **Настройки алерта** добавьте запрос и задайте метки:

   * `project = folder__<идентификатор_каталога>`.
   * `cluster = default`.
   * `service = __managed-kafka__`.
   * `resource_type = cluster`.
   * `resource_id = <идентификатор_кластера>`. Идентификатор можно [получить со списком кластеров](cluster-list.md#list-clusters).
   * `subcluster_name = kafka_subcluster`.
   * `name = disk.free_bytes`.

1. В блоке **Условия срабатывания** выберите запрос для проверки и задайте параметры:

   * **Функция агрегации** — **{{ ui-key.yacloud_monitoring.alert-template.threshold-type.min }}**: минимальное значение за окно вычисления.
   * **Функция сравнения** — **{{ ui-key.yacloud_monitoring.alert.title_comparison-lte }}**.
   * **Warning** — `21474836480` байт (20% от размера диска).
   * **Alarm** — `10737418240` байт (10% от размера диска).
   * **Окно вычисления** — интервал, за который рассчитывается функция агрегации.
   * **Задержка вычисления** — сдвиг окна назад. Используйте задержку, если метрики поступают с опозданием. Подробнее в разделе [Задержка вычисления](../../monium/concepts/alerting/alert.md#evaluation-delay).

1. В настройках уведомлений добавьте созданный канал.
1. Нажмите **{{ ui-key.yacloud_monitoring.monitoring-alerts.action.calculate-alert }}** и проверьте график, значения запросов и статус алерта.
1. Нажмите **{{ ui-key.yacloud_monitoring.actions.common.create }}**.


## Изменить тип диска и увеличить размер хранилища {#change-disk-size}

{% include [note-increase-disk-size](../../_includes/mdb/note-increase-disk-size.md) %}

{% list tabs group=instructions %}

* Консоль управления {#console}

   {% note warning %}
   
   Изменить тип диска для хостов-брокеров можно только через CLI, {{ TF }} или API.
   
   {% endnote %}
   

    Чтобы увеличить размер хранилища для кластера:

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-kafka) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kafka }}**.
    1. В строке с нужным кластером нажмите ![image](../../_assets/console-icons/ellipsis.svg), затем выберите ![pencil](../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.mdb.clusters.button_action-edit }}**.
    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_storage }}** укажите нужный размер диска.
    1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

* CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

     Чтобы изменить тип диска и увеличить размер хранилища для хостов:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        {{ yc-mdb-kf }} cluster update --help
        ```

    1. Чтобы изменить [тип диска](../concepts/storage.md) и размер хранилища хостов-брокеров, выполните команду (размер хранилища должен быть не меньше, чем значение `disk_size` в свойствах кластера):

        ```bash
        {{ yc-mdb-kf }} cluster update <имя_или_идентификатор_кластера> \
           --disk-type <тип_диска> \
           --disk-size <размер_хранилища>
        ```

        Если не указаны единицы размера, то используются гигабайты.

        {% include [update-disk-type](../../_includes/mdb/mkf/update-disk-type.md) %}

    1. Чтобы изменить размер хранилища хостов {{ ZK }}, выполните команду (размер хранилища должен быть не меньше, чем значение `disk_size` в свойствах кластера):

        ```bash
        {{ yc-mdb-kf }} cluster update <имя_или_идентификатор_кластера> \
           --zookeeper-disk-size <размер_диска>
        ```

        Если не указаны единицы размера, то используются гигабайты.

        Тип диска для хостов {{ ZK }} нельзя изменить после создания.

* {{ TF }} {#tf}

  Чтобы изменить тип диска и увеличить размер хранилища для кластера:

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        Как создать такой файл, описано в разделе [{#T}](cluster-create.md).

    1. Измените в описании кластера {{ mkf-name }} значения параметров:
       * `disk_size` и `disk_type_id` в блоке `kafka.resources` для хостов-брокеров {{ KF }}.
          
          {% include [update-disk-type](../../_includes/mdb/mkf/update-disk-type.md) %}

       * `disk_size` в блоке `zookeeper.resources` для хостов {{ ZK }}.

        ```hcl
        resource "yandex_mdb_kafka_cluster" "<имя_кластера>" {
          ...
          kafka {
            resources {
              disk_type_id = "<тип_диска>"
              disk_size = <размер_хранилища_ГБ>
              ...
            }
            ...
          }
          zookeeper {
            resources {
              disk_size = <размер_хранилища_ГБ>
              ...
            }
          }
        }
        ```

    1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

    1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

    Подробнее в [документации провайдера {{ TF }}]({{ tf-provider-resources-link }}/mdb_kafka_cluster).

    {% include [Terraform timeouts](../../_includes/mdb/mkf/terraform/cluster-timeouts.md) %}

* REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом [Cluster.update](../api-ref/Cluster/update.md) и выполните запрос, например, с помощью {{ api-examples.rest.tool }}:

        {% include [note-updatemask](../../_includes/note-api-updatemask.md) %}

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-kafka/v1/clusters/<идентификатор_кластера>' \
            --data '{
                      "updateMask": "configSpec.kafka.resources.diskTypeId,configSpec.kafka.resources.diskSize,configSpec.zookeeper.resources.diskSize",
                      "configSpec": {
                        "kafka": {
                          "resources": {
                            "diskTypeId": "<тип_диска>",
                            "diskSize": "<размер_хранилища_байт>"
                          }
                        },
                        "zookeeper": {
                          "resources": {
                            "diskSize": "<размер_хранилища_байт>"
                          }
                        }
                      }
                    }'
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в одну строку через запятую.

            Укажите нужные параметры:
            * `configSpec.kafka.resources.diskTypeId` — если нужно изменить тип диска хостов-брокеров.
               
               {% include [update-disk-type](../../_includes/mdb/mkf/update-disk-type.md) %}
               
            * `configSpec.kafka.resources.diskSize` — если нужно изменить размер хранилища хостов-брокеров.
            * `configSpec.zookeeper.resources.diskSize` — если нужно изменить размер хранилища хостов {{ ZK }}. Применяется только для кластеров с версией {{ KF }} 3.5.
        * `configSpec.kafka.resources.diskSize` – размер хранилища хостов-брокеров в байтах.
        * `configSpec.zookeeper.resources.diskSize` — размер хранилища хостов {{ ZK }} в байтах. Применяется только для кластеров с версией {{ KF }} 3.5.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](./cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#responses).

* gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например, с помощью {{ api-examples.grpc.tool }}:

        {% include [note-grpc-updatemask](../../_includes/note-grpc-api-updatemask.md) %}

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/kafka/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "cluster_id": "<идентификатор_кластера>",
                  "update_mask": {
                    "paths": [
                      "config_spec.kafka.resources.disk_type_id",
                      "config_spec.kafka.resources.disk_size",
                      "config_spec.zookeeper.resources.disk_size"
                    ]
                  },
                  "config_spec": {
                    "kafka": {
                      "resources": {
                        "disk_type_id": "<тип_диска>",
                        "disk_size": "<размер_хранилища_байт>"
                      }
                    },
                    "zookeeper": {
                      "resources": {
                        "disk_size": "<размер_хранилища_байт>"
                      }
                    }
                  }
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.kafka.v1.ClusterService.Update
        ```

        Где:

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            Укажите нужные параметры:
            * `config_spec.kafka.resources.disk_type_id` — если нужно изменить тип диска хостов-брокеров.

               {% include [update-disk-type](../../_includes/mdb/mkf/update-disk-type.md) %}

            * `config_spec.kafka.resources.disk_size` — если нужно изменить размер хранилища хостов-брокеров.
            * `config_spec.brokers_count` — если нужно изменить размер хранилища хостов {{ ZK }}. Применяется только для кластеров с версией {{ KF }} 3.5.
        * `config_spec.kafka.resources.disk_size` — размер хранилища хостов-брокеров в байтах.
        * `config_spec.zookeeper.resources.disk_size` — размер хранилища хостов {{ ZK }} в байтах. Применяется только для кластеров с версией {{ KF }} 3.5.

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](./cluster-list.md#list-clusters). Список доступных классов хостов с их идентификаторами был получен ранее.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

## Настроить автоматическое увеличение размера хранилища {#disk-size-autoscale}

Чтобы место на диске кластера не заканчивалось и хосты не переходили в режим read-only, настройте [автоматическое увеличение размера хранилища](../concepts/storage.md#auto-rescale).

{% include [note-increase-disk-size](../../_includes/mdb/note-increase-disk-size.md) %}


{% include [warn-storage-resize](../../_includes/mdb/mpg/warn-storage-resize.md) %}


{% list tabs group=instructions %}

* Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) выберите каталог.
    1. [Перейдите]({{ link-console-main }}/link/managed-kafka) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kafka }}**.
    1. В строке с нужным кластером нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg), затем выберите **{{ ui-key.yacloud.mdb.clusters.button_action-edit }}**.
    1. В блоке **{{ ui-key.yacloud.mdb.cluster.section_disk-scaling }}** задайте [пороги заполненности](../concepts/storage.md#auto-rescale) хранилища, при достижении которых его размер будет увеличиваться:

        {% include [autoscale-settings](../../_includes/mdb/mkf/autoscale-settings.md) %}

    1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

* CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы настроить автоматическое увеличение размера хранилища:

    1. Посмотрите описание команды CLI для изменения кластера:

        ```bash
        {{ yc-mdb-kf }} cluster update --help
        ```

    1. Укажите максимальный размер хранилища и условия для его увеличения в команде изменения кластера:

        ```bash
        {{ yc-mdb-kf }} cluster update <идентификатор_или_имя_кластера> \
           --disk-size-autoscaling planned-usage-threshold=<процент_для_планового_увеличения>,`
                                  `emergency-usage-threshold=<процент_для_незамедлительного_увеличения>,`
                                  `disk-size-limit=<максимальный_размер_хранилища_в_байтах>
        ```

        {% include [description-of-parameters](../../_includes/mdb/mkf/disk-auto-scaling.md) %}

* REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Воспользуйтесь методом [Cluster.update](../api-ref/Cluster/update.md) и выполните запрос, например, с помощью {{ api-examples.rest.tool }}:

        {% include [note-updatemask](../../_includes/note-api-updatemask.md) %}

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-kafka/v1/clusters/<идентификатор_кластера>' \
            --data '{
                      "updateMask": "configSpec.diskSizeAutoscaling.plannedUsageThreshold,configSpec.diskSizeAutoscaling.plannedUsageThreshold,configSpec.diskSizeAutoscaling.plannedUsageThreshold",
                      "configSpec": {
                        "diskSizeAutoscaling": {
                          "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                          "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                          "diskSizeLimit": "<максимальный_размер_хранилища_в_байтах>"
                        }
                      }
                    }'
        ```

        Где:

        * `updateMask` — перечень изменяемых параметров в одну строку через запятую.

            Укажите нужные параметры:
            * `configSpec.diskSizeAutoscaling.plannedUsageThreshold` — если нужно изменить процент заполнения хранилища для его планового увеличения.
            * `configSpec.diskSizeAutoscaling.emergencyUsageThreshold` — если нужно изменить процент заполнения хранилища для его внепланового увеличения.
            * `configSpec.diskSizeAutoscaling.diskSizeLimit` — если нужно изменить максимальный размер хранилища при его автоматическом расширении.

        {% include [autoscale-settings](../../_includes/mdb/mkf/api/rest-autoscale-settings.md) %}

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](./cluster-list.md#list-clusters).

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/update.md#responses).

* gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Воспользуйтесь вызовом [ClusterService/Update](../api-ref/grpc/Cluster/update.md) и выполните запрос, например, с помощью {{ api-examples.grpc.tool }}:

        {% include [note-grpc-updatemask](../../_includes/note-grpc-api-updatemask.md) %}

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/kafka/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                  "cluster_id": "<идентификатор_кластера>",
                  "update_mask": {
                    "paths": [
                      "config_spec.disk_size_autoscaling.planned_usage_threshold",
                      "config_spec.disk_size_autoscaling.emergency_usage_threshold",
                      "config_spec.disk_size_autoscaling.disk_size_limit"
                    ]
                  },
                  "config_spec": {
                    "disk_size_autoscaling": {
                        "planned_usage_threshold": "<процент_для_планового_увеличения>",
                        "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                        "disk_size_limit": "<максимальный_размер_хранилища_в_байтах>"
                    }
                  }
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.kafka.v1.ClusterService.Update
        ```

        Где:

        * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

            Укажите нужные параметры:
            * `config_spec.disk_size_autoscaling.planned_usage_threshold` — если нужно изменить процент заполнения хранилища для его планового увеличения.
            * `config_spec.disk_size_autoscaling.emergency_usage_threshold` — если нужно изменить процент заполнения хранилища для его внепланового увеличения.
            * `config_spec.disk_size_autoscaling.disk_size_limit` — если нужно изменить максимальный размер хранилища при его автоматическом расширении.

        {% include [autoscale-settings](../../_includes/mdb/mkf/api/grpc-autoscale-settings.md) %}

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](./cluster-list.md#list-clusters). Список доступных классов хостов с их идентификаторами был получен ранее.

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.operation.Operation).

{% endlist %}

{% include [storage-resize-steps](../../_includes/mdb/mkf/storage-resize-steps.md) %}


{% include [warn-storage-resize](../../_includes/mdb/mpg/warn-storage-resize.md) %}


[*monium-folder-project]: {% include notitle [folder-project](../../_popups/monium/folder-project.md) %}
