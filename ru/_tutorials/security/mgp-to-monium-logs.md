# Передача логов кластера {{ mgp-full-name }} в {{ monium-logs-name }}

Вы можете настроить регулярный сбор логов о работе кластера {{ mgp-name }} в {{ monium-logs-name }}. Логи передаются в [проект](../../monium/concepts/data-model.md#telemetry-common) выбранного каталога. Идентификатор проекта имеет вид `folder__<идентификатор_каталога>`.

## Перед началом работы {#before-you-begin}

Подготовьте каталог и сервисный аккаунт для передачи логов:

1. Выберите каталог, в проект которого будут передаваться логи, и сохраните его идентификатор.
1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md#create-sa) или выберите существующий.
1. [Назначьте сервисному аккаунту](../../iam/operations/sa/assign-role-for-sa.md) роль `monium.logs.writer` на выбранный каталог.

При настройке логирования {{ mgp-name }} проверяет, что указанному сервисному аккаунту выдана роль `monium.logs.writer` на каталог, выбранный для передачи логов.

## Настройте передачу логов {#default}

1. Создайте кластер {{ mgp-name }} с включенными настройками логирования и [подготовленным ранее](#before-you-begin) сервисным аккаунтом:

   {% list tabs group=instructions %}

   * Консоль управления {#console}

      1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер.
      1. [Перейдите]({{ link-console-main }}/link/managed-greenplum) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-greenplum }}**.
      1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
      1. Введите имя кластера.
      1. Выберите версию СУБД ({{ GP }} или {{ CB }}). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network }}** выберите:

         * Облачную сеть.
         * Группу безопасности.
         * Зону доступности и подсеть.

      1. В блоке **{{ ui-key.yacloud.mdb.forms.section_user }}** укажите реквизиты пользователя-администратора:

         * **{{ ui-key.yacloud.mdb.forms.database_field_user-login }}** — может содержать латинские буквы, цифры, дефис и подчеркивание, но не может начинаться с дефиса. Длина от 1 до 32 символов.
         * **{{ ui-key.yacloud.mdb.forms.database_field_user-password }}** — длина от 8 до 128 символов.

      1. В блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}**:

         * Выберите **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}**, которому выдана роль `monium.logs.writer` на каталог для передачи логов.
         * Включите опцию **{{ ui-key.yacloud.logging.field_logging }}**.
         * Выберите **{{ ui-key.yacloud.mdb.forms.base_field_folder }}**, на который сервисному аккаунту выдана роль `monium.logs.writer`. Логи будут передаваться в проект этого каталога.
         * Включите опции **{{ ui-key.yacloud.greenplum.LoggingSection.commandCenter_e9fKV }}** и **{{ ui-key.yacloud.greenplum.LoggingSection.greenplum_pN6jU }}**. Уровень логирования можно задать с помощью параметра [Log min messages](../../managed-greenplum/concepts/settings-list.md#setting-log-min-messages) в блоке **{{ ui-key.yacloud.mdb.forms.section_settings }}**.

      1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

   * CLI {#cli}

      ```bash
      yc managed-greenplum cluster create <имя_кластера> \
         --greenplum-version=<версия_СУБД> \
         --environment=PRODUCTION \
         --network-name=<имя_сети_кластера> \
         --user-name=<имя_пользователя_кластера> \
         --user-password=<пароль_пользователя_кластера> \
         --master-config resource-id=s3-c8-m32,`
                        `disk-size=10,`
                        `disk-type=network-hdd \
         --segment-config resource-id=s3-c8-m32,`
                        `disk-size=93,`
                        `disk-type=network-ssd-nonreplicated \
         --zone-id=<идентификатор_зоны_доступности> \
         --subnet-id=<идентификатор_подсети_кластера> \
         --assign-public-ip=true \
         --security-group-ids=<идентификаторы_групп_безопасности_кластера> \
         --service-account <идентификатор_сервисного_аккаунта_кластера> \
         --log-enabled \
         --log-greenplum-enabled \
         --log-command-center-enabled \
         --log-folder-id <идентификатор_каталога>
      ```

      Где:

      * `--greenplum-version` — версия СУБД ({{ GP }} или {{ CB }}). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      * `--service-account` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

      * `--log-enabled` — включает механизм передачи логов. Обязателен для работы других параметров, отвечающих за передачу конкретных логов, например `--log-greenplum-enabled`.

      * `--log-greenplum-enabled` — передача логов СУБД.

          {% include [Database Logs Level](../../_includes/managed-greenplum/greenplum-logs-level.md) %}

      * `--log-command-center-enabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

          {% include [Command Center Logs Level](../../_includes/managed-greenplum/command-center-logs-level.md) %}

      * `--log-folder-id` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

   * {{ TF }} {#tf}

      1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
      1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
      1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
      1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}

      1. В конфигурационном файле с описанием кластера укажите следующие параметры:

          ```hcl
          resource "yandex_mdb_greenplum_cluster" "gp-cluster" {
            name               = "<имя_кластера>"
            environment        = "PRODUCTION"
            network_id         = "<идентификатор_сети>"
            zone               = "<идентификатор_зоны_доступности>"
            subnet_id          = "<идентификатор_подсети_кластера>"
            assign_public_ip   = true
            version            = "<версия_СУБД>"
            master_host_count  = 2
            segment_host_count = 2
            segment_in_host    = 2
            service_account_id = "<идентификатор_сервисного_аккаунта>"

            master_subcluster {
              resources {
                resource_preset_id = "s3-c8-m32" # 8 vCPU, 32 GB RAM
                disk_size          = 10          # GB
                disk_type_id       = "network-hdd"
              }
            }

            segment_subcluster {
              resources {
                resource_preset_id = "s3-c8-m32" # 8 vCPU, 32 GB RAM
                disk_size          = 93          # GB
                disk_type_id       = "network-ssd-nonreplicated"
              }
            }

            user_name          = "<имя_пользователя_кластера>"
            user_password      = "<пароль_пользователя_кластера>"
            security_group_ids = ["<идентификаторы_групп_безопасности_кластера>"]

            logging {
              enabled = true
              greenplum_enabled  = true
              command_center_enabled = true
              folder_id = "<идентификатор_каталога>"
            }
          }
          ```

          Где:

          * `version` — версия СУБД ({{ GP }} или {{ CB }}). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

          * `service_account_id` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

          * `enabled` — управляет механизмом передачи логов. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.

          * `greenplum_enabled` — передача логов СУБД.

              {% include [Database Logs Level](../../_includes/managed-greenplum/greenplum-logs-level.md) %}

          * `command_center_enabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

              {% include [Command Center Logs Level](../../_includes/managed-greenplum/command-center-logs-level.md) %}

          * `folder_id` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

      1. Проверьте корректность файлов конфигурации {{ TF }} с помощью команды:

          ```bash
          terraform validate
          ```

          Если в файлах конфигурации есть ошибки, {{ TF }} на них укажет.

      1. Создайте необходимую инфраструктуру:

          {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

   * API {#api}

      В теле запроса на создание кластера ([Cluster.Create](../../managed-greenplum/api-ref/Cluster/create.md) в REST API или [ClusterService.Create](../../managed-greenplum/api-ref/grpc/Cluster/create.md) в gRPC API) укажите следующие параметры:

      ```json
      {
        ...
        "config": {
          "version": "<версия_СУБД>",
          ...
          },
          ...
        },
        ...
        "serviceAccountId": "<идентификатор_сервисного_аккаунта>",
        "logging": {
          "enabled": "true",
          "greenplumEnabled": "true",
          "commandCenterEnabled": "true",
          "folderId": "<идентификатор_каталога>"
        }
        ...
      }
      ```

      Где:

      * `version` — версия СУБД ({{ GP }} или {{ CB }}). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      * `serviceAccountId` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

      * `enabled` — управляет механизмом передачи логов. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.

      * `greenplumEnabled` — передача логов СУБД.

          {% include [Database Logs Level](../../_includes/managed-greenplum/greenplum-logs-level.md) %}

      * `commandCenterEnabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

          {% include [Command Center Logs Level](../../_includes/managed-greenplum/command-center-logs-level.md) %}

      * `folderId` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

   {% endlist %}

## Проверьте передачу логов {#check-logs}

Чтобы проверить поступление логов в {{ monium-logs-name }}:

1. На главной странице [{{ monium-name }}]({{ link-monium }}) слева выберите ![alt](../../_assets/console-icons/compass.svg) **{{ ui-key.yacloud_monitoring.aside-navigation.all-panel.menu.category.explore }}** → **{{ ui-key.yacloud_monitoring.aside-navigation.menu-item.logs.title }}**.
1. Вверху на шкале времени задайте промежуток поиска данных.
1. В блоке запроса нажмите ![raw](../../_assets/console-icons/code.svg), чтобы переключиться в текстовый режим, и введите запрос:

   ```text
   {project="folder__<идентификатор_каталога>", cluster="<идентификатор_кластера>", service="greenplum"}
   ```

   Укажите значения меток:

   * `project` — проект каталога, выбранного при настройке логирования: `folder__<идентификатор_каталога>`.
   * `cluster` — идентификатор кластера {{ mgp-name }}.
   * `service` — источник логов: `greenplum` для логов СУБД или `yagpcc` для логов командного центра.

1. Нажмите **{{ ui-key.yacloud_monitoring.querystring.action.execute-query }}**.
1. Чтобы просмотреть поля записи, нажмите стрелку слева от записи в таблице под графиком.

Подробнее в разделе [Поиск и анализ логов](../../monium/logs/logs-explorer.md).

### Фильтрация логов {#filter-logs}

Чтобы выбрать логи определенного сегмента или потока командного центра, добавьте фильтр по `meta.stream_name`.

Например, чтобы найти логи хостов-мастеров, используйте запрос:

```text
{project="folder__<идентификатор_каталога>", cluster="<идентификатор_кластера>", service="greenplum", meta.stream_name="*master*"}
```

Шаблон `*master*` выбирает записи, в имени потока которых есть `master`, например `greenplum-logs-master-primary`.

Для фильтрации по конкретному потоку используйте значение `stream_name` из блока `meta` нужной записи. В запросе укажите полное имя поля — `meta.stream_name`.

### Содержимое записи лога {#log-record}

Запись лога СУБД содержит текст события в поле `message` и дополнительные сведения в блоке `meta`. Для поиска и анализа событий можно использовать следующие поля:

* `host` — имя хоста, на котором произошло событие.
* `meta.stream_name` — имя потока логов.
* `meta.gp_host_type`, `meta.gp_preferred_role`, `meta.segment_id` — тип хоста, его предпочтительная роль и идентификатор сегмента.
* `meta.database_name`, `meta.user_name` — имя базы данных и пользователя.
* `meta.event_message`, `meta.event_severity` — сообщение и уровень события СУБД.

Пример записи лога хоста-мастера. Показаны основные метки и часть полей `meta`; поле `message` опущено:

```json
{
  "level": "INFO",
  "time": "2026-11-11 11:05:05.398",
  "project": "folder__b1g5lr6rg38u********",
  "cluster": "c9qih2ui785f********",
  "service": "greenplum",
  "host": "rc1d-qeo7h394********.mdb.yandexcloud.net",
  "meta": {
    "database_name": "postgres",
    "event_message": "2026-11-11 08:05:04:638859 UTC,THD000,NOTICE,\"Feature not supported: unsupported exec location\",\n",
    "event_severity": "LOG",
    "event_time": "2026-11-11 11:05:04.639079 MSK",
    "gp_host_type": "master",
    "gp_preferred_role": "primary",
    "segment_id": "-1",
    "stream_name": "greenplum-logs-master-primary",
    "user_name": "gpadmin"
  }
}
```

В примере уровень записи `level` имеет значение `INFO`, а уровень события СУБД `meta.event_severity` — `LOG`. При фильтрации указывайте поле, по которому хотите отобрать записи.

{% include [greenplum-trademark](../../_includes/mdb/mgp/trademark.md) %}

{% include [cloudberry-trademark](../../_includes/mdb/mgp/trademark-cloudberry.md) %}
