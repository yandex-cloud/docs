---
title: Управление резервными копиями {{ SD }}
description: Вы можете создавать резервные копии и восстанавливать кластеры из имеющихся резервных копий {{ SD }}. Технология Point-in-Time Recovery (PITR) позволяет восстановить состояние кластера на любой момент времени, начиная с момента создания резервной копии.
alternate:
  - href: ru/storedoc/operations/cluster-backups.md
    type: text/markdown
    title: Markdown version
---

# Управление резервными копиями в {{ mmg-name }}

Вы можете создавать [резервные копии](../concepts/backup.md) и восстанавливать кластеры из имеющихся резервных копий.

Также {{ mmg-name }} ежедневно создает автоматическую резервную копию. Вы можете [задать время начала резервного копирования и срок хранения](update.md#change-additional-settings) для нее.

## Восстановить кластер из резервной копии {#restore}

{% note warning %}

{% include [deprecated-note](../../_includes/mdb/backups/deprecated-note.md) %}

{% endnote %}


Если резервная копия и новый кластер находятся в одном каталоге, [назначьте](../../iam/operations/roles/grant.md) вашему аккаунту в {{ yandex-cloud }} роли [managed-mongodb.editor](../../iam/roles-reference.md#managed-mongodb-editor) и [vpc.user](../../iam/roles-reference.md#vpc-user) или выше.

Если резервная копия и новый кластер находятся в разных каталогах, назначьте аккаунту роли:

* [managed-mongodb.restorer](../../iam/roles-reference.md#managed-mongodb-restorer) или выше на каталог, в котором находится резервная копия;
* [managed-mongodb.editor](../../iam/roles-reference.md#managed-mongodb-editor) и [vpc.user](../../iam/roles-reference.md#vpc-user) или выше на каталог, в котором находится новый кластер.


{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы восстановить из резервной копии существующий кластер:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.

  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужной резервной копии и выберите **{{ ui-key.yacloud.mdb.cluster.backups.button_restore }}**.

      Чтобы восстановить шардированный кластер, используйте [шардированную резервную копию](../concepts/backup.md#size). Такие копии имеют больший размер.

  1. Задайте настройки нового кластера. В списке **{{ ui-key.yacloud.mdb.forms.base_field_folder }}** можно выбрать каталог для нового кластера.

  1. Чтобы восстановить состояние кластера на требуемый момент времени после создания этой резервной копии, задайте нужное значение настройки **{{ ui-key.yacloud.mdb.forms.field_date }}**. Значение можно ввести вручную или выбрать из выпадающего календаря.

      Если оставить настройку без изменений, кластер будет восстановлен в состояние на момент завершения создания резервной копии.

  1. (Опционально) В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}** включите опцию **{{ ui-key.yacloud.mongodb.ClusterForm.AdditionalSection.field_autocompact-enabled_9Eqw8 }}**, чтобы автоматически выполнять перепаковку для освобождения дискового пространства.
      
      {% include [Автоматическая перепаковка](../../_includes/mdb/mmg/autocompact-console.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.forms.button_restore }}**.

  Чтобы восстановить из резервной копии удаленный ранее кластер:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.

  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  1. Найдите нужную резервную копию по времени создания и идентификатору кластера. В колонке **{{ ui-key.yacloud.common.id }}** содержатся идентификаторы в формате `<идентификатор_кластера>:<идентификатор_резервной_копии>`.

      Если вы хотите восстановить шардированный кластер, найдите [шардированную резервную копию](../concepts/backup.md#size). Такие копии имеют больший размер.

  1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужной резервной копии и выберите **{{ ui-key.yacloud.mdb.cluster.backups.button_restore }}**.

  1. Задайте настройки нового кластера. В списке **{{ ui-key.yacloud.mdb.forms.base_field_folder }}** можно выбрать каталог для нового кластера.

  1. Чтобы восстановить состояние кластера на требуемый момент времени после создания этой резервной копии, задайте нужное значение настройки **{{ ui-key.yacloud.mdb.forms.field_date }}**. Значение можно ввести вручную или выбрать из выпадающего календаря.

      Если оставить настройку без изменений, кластер будет восстановлен в состояние на момент завершения создания резервной копии.

  1. (Опционально) В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}** включите опцию **{{ ui-key.yacloud.mongodb.ClusterForm.AdditionalSection.field_autocompact-enabled_9Eqw8 }}**, чтобы автоматически выполнять перепаковку для освобождения дискового пространства.
      
      {% include [Автоматическая перепаковка](../../_includes/mdb/mmg/autocompact-console.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.forms.button_restore }}**.

  {{ mmg-name }} запустит операцию создания кластера из резервной копии.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы восстановить кластер из резервной копии:

  1. Посмотрите описание команды CLI для восстановления кластера {{ SD }}:

      ```bash
      {{ yc-mdb-mg }} cluster restore --help
      ```

  1. Получите список доступных резервных копий кластеров {{ SD }}:

     ```bash
     {{ yc-mdb-mg }} backup list
     ```

     Результат:

     ```text
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     |            ID            |     CREATED AT      |  SOURCE CLUSTER ID   |     STARTED AT      |  SIZE  |   TYPE    |
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     | c9qlk4v13uq7********:... | 2020-08-10 12:00:00 | c9qlk4v13uq7******** | 2020-08-10 11:55:17 | 3.3 KB | AUTOMATED |
     | ...                                                                                         |                    |
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     ```

     Время завершения создания резервной копии указано в столбце `CREATED AT` списка доступных резервных копий в формате `yyyy-mm-dd hh:mm:ss` (`2020-08-10 12:00:00` в примере выше). Вы можете восстановить состояние кластера на любой момент времени, начиная с момента создания резервной копии.

  1. Выполните команду создания нового кластера из резервной копии (в примерах приведены только некоторые параметры).

      
      Для нешардированного кластера:

      ```bash
      {{ yc-mdb-mg }} cluster restore \
         --backup-id <идентификатор_резервной_копии> \
         --recovery-target-timestamp <момент_времени> \
         --mongodb-version <версия_Yandex_StoreDoc> \
         --name <имя_нового_кластера> \
         --environment <окружение> \
         --network-name <имя_сети> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `hidden=<скрыть_хост>,`
               `secondary-delay-secs=<отставание_реплики_в_секундах>,`
               `priority=<приоритет_хоста> \
         --mongod-resource-preset <класс_хоста> \
         --mongod-disk-size <размер_хранилища_в_ГБ> \
         --mongod-disk-type <тип_диска> \
         --disk-size-autoscaling mongod-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `mongod-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `mongod-emergency-usage-threshold=<процент_для_незамедлительного_увеличения> \
         --maintenance-window type=<тип_технического_обслуживания>,`
                             `day=<день_недели>,`
                             `hour=<порядковый_номер_часового_интервала> \
         --performance-diagnostics=<включить_диагностику> \
         --autocompact=<разрешить_автоматическую_перепаковку> \
         --autocompact-bloat-percent <минимальный_процент_раздувания_коллекции> \
         --autocompact-target-free-space <минимальный_объем_освобождаемого_дискового_пространства_в_МБ> \
         --autocompact-compaction-type <настройки_перепаковки_хоста-мастера>
      ```

      Для шардированного кластера:

      ```bash
      {{ yc-mdb-mg }} cluster restore \
         --backup-id <идентификатор_резервной_копии> \
         --recovery-target-timestamp <момент_времени> \
         --mongodb-version <версия_Yandex_StoreDoc> \
         --name <имя_нового_кластера> \
         --environment <окружение> \
         --network-name <имя_сети> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=mongod,`
               `hidden=<скрыть_хост>,`
               `secondary-delay-secs=<отставание_реплики_в_секундах>,`
               `priority=<приоритет_хоста>,`
               `shard-name=<имя_шарда> \
         --mongod-resource-preset <класс_хоста> \
         --mongod-disk-size <размер_хранилища_в_ГБ> \
         --mongod-disk-type <тип_диска> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=<тип_хоста> \
         ...
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=<тип_хоста> \
         --<тип_хоста>-resource-preset <класс_хоста> \
         --<тип_хоста>-disk-size <размер_хранилища_в_ГБ> \
         --<тип_хоста>-disk-type <тип_диска> \
         --disk-size-autoscaling mongod-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `mongod-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `mongod-emergency-usage-threshold=<процент_для_незамедлительного_увеличения>,`
                                 ...
                                `<тип_хоста>-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `<тип_хоста>-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `<тип_хоста>-emergency-usage-threshold=<процент_для_незамедлительного_увеличения> \
         --maintenance-window type=<тип_технического_обслуживания>,`
                             `day=<день_недели>,`
                             `hour=<порядковый_номер_часового_интервала> \
         --performance-diagnostics=<включить_диагностику> \
         --performance-diagnostics=<включить_диагностику> \
         --autocompact=<разрешить_автоматическую_перепаковку> \
         --autocompact-bloat-percent <минимальный_процент_раздувания_коллекции> \
         --autocompact-target-free-space <минимальный_объем_освобождаемого_дискового_пространства_в_МБ> \
         --autocompact-compaction-type <настройки_перепаковки_хоста-мастера>
      ```


      Где:

      {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-cli.md)%}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        
        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "backupId": "<идентификатор_резервной_копии>",
          "name": "<имя_нового_кластера>",
          "environment": "<окружение>",
          "networkId": "<идентификатор_сети>",
          "recoveryTargetSpec": {
            "timestamp": "<момент_времени>"
          },
          "configSpec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resourcePresetId": "<класс_хостов>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_байтах>"
                }
              },
              ...
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resourcePresetId": "<класс_хостов>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_байтах>"
                }
              }
            },
            "autocompactConfig": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "targetFreeSpace": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloatPercent": <минимальный_процент_раздувания_коллекции>,
              "compactionType": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "hostSpecs": [
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "assignPublicIp": <разрешить_публичный_доступ_к_хосту>,
              "type": "<тип_хоста>",
              "shardName": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondaryDelaySecs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_назначения_хоста_первичной_репликой>",
              "tags": "<метки_хоста>"
            }
          ],
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```


        Где:

        {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-rest.md)%}

    1. Воспользуйтесь методом [Cluster.Restore](../api-ref/Cluster/restore.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters:restore' \
            --data "@body.json"
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/restore.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        
        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "backup_id": "<идентификатор_резервной_копии>",
          "name": "<имя_нового_кластера>",
          "environment": "<окружение>",
          "network_id": "<идентификатор_сети>",
          "recovery_target_spec": {
            "timestamp": "<момент_времени>"
          },
          "config_spec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resource_preset_id": "<класс_хостов>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_байтах>"
                }
              },
              ...
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resource_preset_id": "<класс_хостов>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_байтах>"
                }
              }
            },
            "autocompact_config": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "target_free_space": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloat_percent": <минимальный_процент_раздувания_коллекции>,
              "compaction_type": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "host_specs": [
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "assign_public_ip": <разрешить_публичный_доступ_к_хосту>,
              "type": "<тип_хоста>",
              "shard_name": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondary_delay_secs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_назначения_хоста_первичной_репликой>",
              "tags": "<метки_хоста>"
            }
          ],
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          }
        }
        ```


        Где:

        {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-grpc.md)%}

  1. Воспользуйтесь вызовом [ClusterService.Restore](../api-ref/grpc/Cluster/restore.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.mongodb.v1.ClusterService.Restore \
            < body.json
        ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/restore.md#yandex.cloud.operation.Operation).

{% endlist %}

## Восстановить отдельные базы и коллекции из резервной копии {#restore-database}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы восстановить из резервной копии базы данных и коллекции существующего кластера:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.

  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужной резервной копии и выберите **{{ ui-key.yacloud.mdb.cluster.backups.button_restore }}**.

      Чтобы восстановить шардированный кластер, используйте [шардированную резервную копию](../concepts/backup.md#size). Такие копии имеют больший размер.

  1. Задайте настройки нового кластера. В списке **{{ ui-key.yacloud.mdb.forms.base_field_folder }}** можно выбрать каталог для нового кластера.

  1. Чтобы восстановить состояние кластера на требуемый момент времени после создания этой резервной копии, задайте нужное значение настройки **{{ ui-key.yacloud.mdb.forms.field_date }}**. Значение можно ввести вручную или выбрать из выпадающего календаря.

      Если оставить настройку без изменений, кластер будет восстановлен в состояние на момент завершения создания резервной копии.

  1. Включите опцию **Частичное восстановление** и задайте дополнительные настройки:

      1. Выберите действие **Восстановить** и укажите список восстанавливаемых баз данных или коллекций.
      1. Выберите действие **Исключить** и укажите список баз данных или коллекций, исключаемых из восстановления.

      {% include [partial-recovery](../../_includes/storedoc/partial-recovery.md) %}

  1. Если в восстанавливаемом кластере включено автомасштабирование, задайте в настройке **{{ ui-key.yacloud.mdb.forms.maintenance-window-type }}** время [технического обслуживания](../../storedoc/concepts/maintenance.md) (день недели и порядковый номер часового интервала по UTC).

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.forms.button_restore }}**.

  Чтобы восстановить из резервной копии базы данных и коллекции удаленного ранее кластера:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.

  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  1. Найдите нужную резервную копию по времени создания и идентификатору кластера. В колонке **{{ ui-key.yacloud.common.id }}** содержатся идентификаторы в формате `<идентификатор_кластера>:<идентификатор_резервной_копии>`.

      Если вы хотите восстановить шардированный кластер, найдите [шардированную резервную копию](../concepts/backup.md#size). Такие копии имеют больший размер.

  1. Нажмите на значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужной резервной копии и выберите **{{ ui-key.yacloud.mdb.cluster.backups.button_restore }}**.

  1. Задайте настройки нового кластера. В списке **{{ ui-key.yacloud.mdb.forms.base_field_folder }}** можно выбрать каталог для нового кластера.

  1. Чтобы восстановить состояние кластера на требуемый момент времени после создания этой резервной копии, задайте нужное значение настройки **{{ ui-key.yacloud.mdb.forms.field_date }}**. Значение можно ввести вручную или выбрать из выпадающего календаря.

      Если оставить настройку без изменений, кластер будет восстановлен в состояние на момент завершения создания резервной копии.

  1. Включите опцию **Частичное восстановление** и задайте дополнительные настройки:

      1. Выберите действие **Восстановить** и укажите список восстанавливаемых баз данных или коллекций.
      1. Выберите действие **Исключить** и укажите список баз данных или коллекций, исключаемых из восстановления.

      {% include [partial-recovery](../../_includes/storedoc/partial-recovery.md) %}

  1. Если в восстанавливаемом кластере включено автомасштабирование, задайте в настройке **{{ ui-key.yacloud.mdb.forms.maintenance-window-type }}** время [технического обслуживания](../../storedoc/concepts/maintenance.md) (день недели и порядковый номер часового интервала по UTC).

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.forms.button_restore }}**.

  {{ mmg-name }} запустит операцию создания кластера из резервной копии.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы восстановить отдельные базы и коллекции из резервной копии:

  1. Посмотрите описание команды CLI для восстановления кластера {{ SD }}:

      ```bash
      {{ yc-mdb-mg }} cluster restore --help
      ```

  1. Получите список доступных резервных копий кластеров {{ SD }}:

     ```bash
     {{ yc-mdb-mg }} backup list
     ```

     Результат:

     ```text
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     |            ID            |     CREATED AT      |  SOURCE CLUSTER ID   |     STARTED AT      |  SIZE  |   TYPE    |
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     | c9qlk4v13uq7********:... | 2020-08-10 12:00:00 | c9qlk4v13uq7******** | 2020-08-10 11:55:17 | 3.3 KB | AUTOMATED |
     | ...                                                                                         |                    |
     +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
     ```

     Время завершения создания резервной копии указано в столбце `CREATED AT` списка доступных резервных копий в формате `yyyy-mm-dd hh:mm:ss` (`2020-08-10 12:00:00` в примере выше). Вы можете восстановить состояние кластера на любой момент времени, начиная с момента создания резервной копии.

  1. Выполните команду создания нового кластера из резервной копии, указав в ней восстанавливаемые базы данных и коллекции в параметре `--whitelist` или исключения в параметре `--blacklist`.

      
      Для нешардированного кластера:

      ```bash
      {{ yc-mdb-mg }} cluster restore \
         --backup-id <идентификатор_резервной_копии> \
         --recovery-target-timestamp <момент_времени> \
         --mongodb-version <версия_Yandex_StoreDoc> \
         --name <имя_нового_кластера> \
         --environment <окружение> \
         --network-name <имя_сети> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети> \
         --mongod-resource-preset <класс_хоста> \
         --mongod-disk-size <размер_хранилища_в_ГБ> \
         --mongod-disk-type <тип_диска> \
         --disk-size-autoscaling mongod-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `mongod-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `mongod-emergency-usage-threshold=<процент_для_незамедлительного_увеличения> \
         --maintenance-window type=<тип_технического_обслуживания>,`
                             `day=<день_недели>,`
                             `hour=<порядковый_номер_часового_интервала> \
         --performance-diagnostics=<включить_диагностику> \
         --whitelist <список_баз_и_коллекций_для_восстановления> \
         --blacklist <список_баз_и_коллекций_для_исключения_из_восстановления>
      ```

      Для шардированного кластера:

      ```bash
      {{ yc-mdb-mg }} cluster restore \
         --backup-id <идентификатор_резервной_копии> \
         --recovery-target-timestamp <момент_времени> \
         --mongodb-version <версия_Yandex_StoreDoc> \
         --name <имя_нового_кластера> \
         --environment <окружение> \
         --network-name <имя_сети> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=mongod,`
               `shard-name=<имя_шарда> \
         --mongod-resource-preset <класс_хоста> \
         --mongod-disk-size <размер_хранилища_в_ГБ> \
         --mongod-disk-type <тип_диска> \
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=<тип_хоста> \
         ...
         --host zone-id=<зона_доступности>,`
               `subnet-id=<идентификатор_подсети>,`
               `type=<тип_хоста> \
         --<тип_хоста>-resource-preset <класс_хоста> \
         --<тип_хоста>-disk-size <размер_хранилища_в_ГБ> \
         --<тип_хоста>-disk-type <тип_диска> \
         --disk-size-autoscaling mongod-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `mongod-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `mongod-emergency-usage-threshold=<процент_для_незамедлительного_увеличения>,`
                                 ...
                                `<тип_хоста>-disk-size-limit=<максимальный_размер_хранилища_в_ГБ>,`
                                `<тип_хоста>-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `<тип_хоста>-emergency-usage-threshold=<процент_для_незамедлительного_увеличения> \
         --maintenance-window type=<тип_технического_обслуживания>,`
                             `day=<день_недели>,`
                             `hour=<порядковый_номер_часового_интервала> \
         --performance-diagnostics=<включить_диагностику>
         --whitelist <список_баз_и_коллекций_для_восстановления> \
         --blacklist <список_баз_и_коллекций_для_исключения_из_восстановления>
      ```


      Где:

      {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-cli.md)%}

      * Настройки восстановления отдельных баз и коллекций:

          * `--whitelist` — список баз и коллекций для восстановления. Например: `"db1","db2.collection1"`.
          * `--blacklist` — список баз и коллекций, исключаемых из восстановления. Например: `"db1.collection1"`.

          Если в параметре `--whitelist` указаны базы, то в параметре `--blacklist` можно указать исключения коллекций из этих баз.
          Если параметр `--whitelist` не указан, будут восстановлены все базы и коллекции, кроме указанных в параметре `--blacklist`.

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "backupId": "<идентификатор_резервной_копии>",
          "name": "<имя_нового_кластера>",
          "environment": "<окружение>",
          "networkId": "<идентификатор_сети>",
          "recoveryTargetSpec": {
            "timestamp": "<момент_времени>"
          },
          "configSpec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resourcePresetId": "<класс_хостов>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_байтах>"
                }
              },
              ...
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resourcePresetId": "<класс_хостов>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_байтах>"
                }
              }
            }
          },
          "hostSpecs": [
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "assignPublicIp": <разрешить_публичный_доступ_к_хосту>,
              "type": "<тип_хоста>",
              "shardName": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondaryDelaySecs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_назначения_хоста_первичной_репликой>",
              "tags": "<метки_хоста>"
            }
          ],
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "partialRestoreSpec": {
            "whitelist": [<список_баз_и_коллекций_для_восстановления>],
            "blacklist": [<список_баз_и_коллекций_для_исключения_из_восстановления>]
          }
        }
        ```

        Где:

        {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-rest.md)%}

        * `partialRestoreSpec` — настройки восстановления отдельных баз и коллекций:

            * `whitelist` — список баз и коллекций для восстановления. Например: `["db1", "db2.collection1"]`.
            * `blacklist` — список баз и коллекций, исключаемых из восстановления. Например: `["db1.collection1"]`.

            Если в параметре `whitelist` указаны базы, то в параметре `blacklist` можно указать исключения коллекций из этих баз.
            Если параметр `whitelist` не указан, будут восстановлены все базы и коллекции, кроме указанных в параметре `blacklist`.

    1. Воспользуйтесь методом [Cluster.Restore](../api-ref/Cluster/restore.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters:restore' \
            --data "@body.json"
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/restore.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "backup_id": "<идентификатор_резервной_копии>",
          "name": "<имя_нового_кластера>",
          "environment": "<окружение>",
          "network_id": "<идентификатор_сети>",
          "recovery_target_spec": {
            "timestamp": "<момент_времени>"
          },
          "config_spec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resource_preset_id": "<класс_хостов>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_байтах>"
                }
              },
              ...
              "<тип_хоста_Yandex_StoreDoc>": {
                "resources": {
                  "resource_preset_id": "<класс_хостов>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_байтах>"
                }
              }
            }
          },
          "host_specs": [
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "assign_public_ip": <разрешить_публичный_доступ_к_хосту>,
              "type": "<тип_хоста>",
              "shard_name": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondary_delay_secs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_назначения_хоста_первичной_репликой>",
              "tags": "<метки_хоста>"
            }
          ],
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "partial_restore_spec": {
            "whitelist": [<список_баз_и_коллекций_для_восстановления>],
            "blacklist": [<список_баз_и_коллекций_для_исключения_из_восстановления>]
          }
        }
        ```

        Где:

        {% include [backup-parameters](../../_includes/mdb/mmg/backup-parameters-grpc.md)%}

        * `partial_restore_spec` — настройки восстановления отдельных баз и коллекций:

            * `whitelist` — список баз и коллекций для восстановления. Например: `["db1", "db2.collection1"]`. 
            * `blacklist` — список баз и коллекций, исключаемых из восстановления. Например: `["db1.collection1"]`.

            Если в параметре `whitelist` указаны базы, то в параметре `blacklist` можно указать исключения коллекций из этих баз.
            Если параметр `whitelist` не указан, будут восстановлены все базы и коллекции, кроме указанных в параметре `blacklist`.

  1. Воспользуйтесь вызовом [ClusterService.Restore](../api-ref/grpc/Cluster/restore.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.mongodb.v1.ClusterService.Restore \
            < body.json
        ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/restore.md#yandex.cloud.operation.Operation).

{% endlist %}

## Создать резервную копию {#create-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.cluster.backups.button_create }}**.

  {% include [no-prompt](../../_includes/mdb/backups/no-prompt.md) %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы создать резервную копию кластера:

  1. Посмотрите описание команды CLI для создания резервной копии {{ SD }}:

      ```bash
      {{ yc-mdb-mg }} cluster backup --help
      ```

  1. Запросите создание резервной копии, указав идентификатор или имя кластера:

      ```bash
      {{ yc-mdb-mg }} cluster backup <имя_или_идентификатор_кластера>
      ```

      Идентификатор и имя кластера можно получить со [списком кластеров](cluster-list.md#list-clusters).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [Cluster.Backup](../api-ref/Cluster/backup.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters/<идентификатор_кластера>:backup'
      ```

      Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/backup.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Воспользуйтесь вызовом [ClusterService.Backup](../api-ref/grpc/Cluster/backup.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "cluster_id": "<идентификатор_кластера>"
              }' \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.mongodb.v1.ClusterService.Backup
      ```

      Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/backup.md#yandex.cloud.operation.Operation).

{% endlist %}

{% include [backup-warning](../../_includes/mdb/backups/backup-create-warning.md) %}

## Получить список резервных копий {#list-backups}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы получить список резервных копий кластера:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  Чтобы получить список всех резервных копий в каталоге:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  В этих списках содержится следующая информация:

  * Имя резервной копии.
  * Шард-источник.
  * Размер резервной копии.
  * Тип резервной копии: автоматическая (`Automated`) или ручная (`Manual`).
  * Время начала создания резервной копии по UTC (Coordinated Universal Time).
  * Время окончания создания резервной копии по UTC.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы получить список резервных копий кластеров {{ SD }}, доступных в каталоге по умолчанию, выполните команду:

  ```bash
  {{ yc-mdb-mg }} backup list
  ```

  Результат:

  ```text
  +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
  |            ID            |     CREATED AT      |  SOURCE CLUSTER ID   |     STARTED AT      |  SIZE  |   TYPE    |
  +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
  | c9qlk4v13uq7********:... | 2020-08-10 12:00:00 | c9qlk4v13uq7******** | 2020-08-10 11:55:17 | 3.3 KB | AUTOMATED |
  | c9qpm90p3pcg********:... | 2020-08-09 22:01:04 | c9qpm90p3pcg******** | 2020-08-09 21:30:00 | 30 KB  | MANUAL    |
  +--------------------------+---------------------+----------------------+---------------------+--------+-----------+
  ```

  В выведенной таблице содержится следующая информация:
  
  * Идентификатор резервной копии.
  * Время окончания создания резервной копии по UTC (Coordinated Universal Time).
  * Идентификатор кластера, для которого создавалась эта резервная копия.
  * Время начала создания резервной копии по UTC.
  * Размер резервной копии.
  * Тип резервной копии: автоматическая (`AUTOMATED`) или ручная (`MANUAL`).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

     {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Чтобы получить список резервных копий кластера:

     1. Воспользуйтесь методом [Cluster.ListBackups](../api-ref/Cluster/listBackups.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
           --request GET \
           --header "Authorization: Bearer $IAM_TOKEN" \
           --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters/<идентификатор_кластера>/backups'
        ```

        Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

     1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/listBackups.md#yandex.cloud.mdb.mongodb.v1.ListClusterBackupsResponse).

  1. Чтобы получить список резервных копий всех кластеров в каталоге:

     1. Воспользуйтесь методом [Backup.List](../api-ref/Backup/list.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
           --request GET \
           --header "Authorization: Bearer $IAM_TOKEN" \
           --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/backups' \
           --url-query folderId=<идентификатор_каталога>
        ```

        
        Идентификатор каталога можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).


     1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Backup/list.md#yandex.cloud.mdb.mongodb.v1.ListBackupsResponse).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Чтобы получить список резервных копий кластера:

      1. Воспользуйтесь вызовом [ClusterService.ListBackups](../api-ref/grpc/Cluster/listBackups.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

          ```bash
          grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "cluster_id": "<идентификатор_кластера>"
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.mongodb.v1.ClusterService.ListBackups
          ```

          Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

      1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/listBackups.md#yandex.cloud.mdb.mongodb.v1.ListClusterBackupsResponse).

  1. Чтобы получить список резервных копий всех кластеров в каталоге:

      1. Воспользуйтесь вызовом [BackupService.List](../api-ref/grpc/Backup/list.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

          ```bash
          grpcurl \
              -format json \
              -import-path ~/cloudapi/ \
              -import-path ~/cloudapi/third_party/googleapis/ \
              -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/backup_service.proto \
              -rpc-header "Authorization: Bearer $IAM_TOKEN" \
              -d '{
                    "folder_id": "<идентификатор_каталога>"
                  }' \
              {{ api-host-mdb }}:{{ port-https }} \
              yandex.cloud.mdb.mongodb.v1.BackupService.List
          ```

          
          Идентификатор каталога можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).


      1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Backup/list.md#yandex.cloud.mdb.mongodb.v1.ListBackupsResponse).


{% endlist %}

## Получить информацию о резервной копии {#get-backup}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы получить информацию о резервной копии существующего кластера:
  
  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

  Чтобы получить информацию о резервной копии удаленного ранее кластера:
  
  1. В [консоли управления]({{ link-console-main }}) выберите каталог.
  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.
  1. Нажмите на имя нужного кластера и выберите вкладку **{{ ui-key.yacloud.mongodb.cluster.switch_backups }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы получить данные о резервной копии кластера {{ SD }}, выполните команду:

  ```bash
  {{ yc-mdb-mg }} backup get <идентификатор_резервной_копии>
  ```

  Идентификатор резервной копии можно получить со [списком резервных копий](#list-backups).

- REST API {#api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

     {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. Воспользуйтесь методом [Backup.Get](../api-ref/Backup/get.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

     ```bash
     curl \
        --request GET \
        --header "Authorization: Bearer $IAM_TOKEN" \
        --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/backups/<идентификатор_резервной_копии>'
     ```

     Идентификатор резервной копии можно запросить со [списком резервных копий](#list-backups).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Backup/get.md#yandex.cloud.mdb.mongodb.v1.Backup).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

     {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Воспользуйтесь вызовом [BackupService.Get](../api-ref/grpc/Backup/get.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

     ```bash
     grpcurl \
       -format json \
       -import-path ~/cloudapi/ \
       -import-path ~/cloudapi/third_party/googleapis/ \
       -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/backup_service.proto \
       -rpc-header "Authorization: Bearer $IAM_TOKEN" \
       -d '{
             "backup_id": "<идентификатор_резервной_копии>"
           }' \
       {{ api-host-mdb }}:{{ port-https }} \
       yandex.cloud.mdb.mongodb.v1.BackupService.Get
     ```

     Идентификатор резервной копии можно запросить со [списком резервных копий](#list-backups).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Backup/get.md#yandex.cloud.mdb.mongodb.v1.Backup).

{% endlist %}

## Задать срок хранения автоматических резервных копий {#set-backup-retain}

{% list tabs group=instructions %}

- Консоль управления {#console}

  В [консоли управления]({{ link-console-main }}) задать срок хранения автоматических резервных копий можно при [создании](cluster-create.md) или [изменении кластера](update.md).

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы задать срок хранения автоматических резервных копий, передайте нужное значение в аргументе `--backup-retain-period-days` команды изменения кластера:

    ```bash
    {{ yc-mdb-mg }} cluster update <имя_или_идентификатор_кластера> \
       --backup-retain-period-days=<срок_хранения_в_днях>
    ```

  Допустимые значения: от `7` до `35`. Значение по умолчанию — `7`.

  Идентификатор и имя кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

- {{ TF }} {#tf}

    1. Откройте актуальный конфигурационный файл {{ TF }} с планом инфраструктуры.

        О том, как создать такой файл, читайте в разделе [Создание кластера](cluster-create.md).

        Полный список доступных для изменения полей конфигурации кластера {{ SD }} в [документации провайдера {{ TF }}]({{ tf-provider-mmg }}).

    1. Добавьте к описанию кластера {{ SD }} блок `backup_retain_period_days` в секции `cluster_config`:

        ```hcl
          resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
            ...
            cluster_config {
              ...
              backup_retain_period_days = <срок_хранения_в_днях>
              }
              ...
            }
            ...
        ```

       Где `backup_retain_period_days` — срок хранения автоматических резервных копий. 
       
       Допустимые значения: от `7` до `35`. Значение по умолчанию — `7`.

  1. Проверьте корректность настроек.

        {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Подтвердите изменение ресурсов.

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

        {% include [Terraform timeouts](../../_includes/mdb/mmg/terraform/timeouts.md) %}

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
          --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters/<идентификатор_кластера>' \
          --data '{
                    "updateMask": "configSpec.backupRetainPeriodDays",
                    "configSpec": {
                      "backupRetainPeriodDays": <время_хранения_резервных_копий_в_днях>
                    }
                  }'
      ```

      Где:

      * `updateMask` — перечень изменяемых параметров в одну строку через запятую.

          В данном случае передается только один параметр.

      * `configSpec.backupRetainPeriodDays` — срок хранения автоматических резервных копий в днях.

          Допустимые значения — от `7` до `35`. Значение по умолчанию — `7`.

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
          -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d '{
                "cluster_id": "<идентификатор_кластера>",
                "update_mask": {
                  "paths": [
                    "config_spec.backup_retain_period_days"
                  ]
                },
                "config_spec": {
                  "backup_retain_period_days": <время_хранения_резервных_копий_в_днях>
                }
              }' \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.mongodb.v1.ClusterService.Update
      ```

      Где:

      * `update_mask` — перечень изменяемых параметров в виде массива строк `paths[]`.

          В данном случае передается только один параметр.

      * `config_spec.backup_retain_period_days` — срок хранения автоматических резервных копий в днях.

          Допустимые значения — от `7` до `35`. Значение по умолчанию — `7`.

      Идентификатор кластера можно запросить со [списком кластеров в каталоге](cluster-list.md#list-clusters).

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/update.md#yandex.cloud.mongodb.v1.Cluster).

{% endlist %}         

## Примеры {#examples}

Создайте новый кластер {{ mmg-name }} из резервной копии с тестовыми характеристиками:


* Резервная копия для восстановления: `c9qlk4v13uq7********:...`.
* Момент времени, на который нужно восстановить: `1597060810` (`2020-08-10 12:00:10`).
* Версия: `6.0`.
* Имя нового кластера: `mynewmg`.
* Окружение: `PRODUCTION`.
* Сеть: `{{ network-name }}`.
* Один хост класса `{{ host-class }}` в зоне доступности `{{ region-id }}-a` и в подсети `b0rcctk2rvtr********`.
* Хранилище на сетевых SSD-дисках (`{{ disk-type-example }}`) размером 20 ГБ.     
* С базами данных и пользователями, которые существовали в кластере на момент восстановления.


{% list tabs group=instructions %}

- CLI {#cli}

  Выполните следующую команду:

  
  ```bash
  {{ yc-mdb-mg }} cluster restore \
     --backup-id c9qlk4v13uq7********:... \
     --recovery-target-timestamp 1597060810 \
     --mongodb-version 6.0 \
     --name mynewmg \
     --environment PRODUCTION \
     --network-name {{ network-name }} \
     --host {{ host-net-example }} \
     --mongod-resource-preset {{ host-class }} \
     --mongod-disk-size 20 \
     --mongod-disk-type {{ disk-type-example }}
  ```


{% endlist %}
