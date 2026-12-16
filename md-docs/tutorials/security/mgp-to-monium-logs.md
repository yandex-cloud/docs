[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Безопасность](index.md) > Передача логов кластера Yandex MPP Analytics for PostgreSQL в Monium Logs

# Передача логов кластера Yandex MPP Analytics for PostgreSQL в Monium Logs

# Передача логов кластера Yandex MPP Analytics for PostgreSQL в Monium Logs

Вы можете настроить регулярный сбор логов о работе кластера Yandex MPP Analytics for PostgreSQL в Monium Logs. Логи передаются в [проект](../../monium/concepts/data-model.md#telemetry-common) выбранного каталога. Идентификатор проекта имеет вид `folder__<идентификатор_каталога>`.

## Перед началом работы {#before-you-begin}

Подготовьте каталог и сервисный аккаунт для передачи логов:

1. Выберите каталог, в проект которого будут передаваться логи, и сохраните его идентификатор.
1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md#create-sa) или выберите существующий.
1. [Назначьте сервисному аккаунту](../../iam/operations/sa/assign-role-for-sa.md) роль `monium.logs.writer` на выбранный каталог.

При настройке логирования Yandex MPP Analytics for PostgreSQL проверяет, что указанному сервисному аккаунту выдана роль `monium.logs.writer` на каталог, выбранный для передачи логов.

## Настройте передачу логов {#default}

1. Создайте кластер Yandex MPP Analytics for PostgreSQL с включенными настройками логирования и [подготовленным ранее](#before-you-begin) сервисным аккаунтом:

   {% list tabs group=instructions %}

   * Консоль управления {#console}

      1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором нужно создать кластер.
      1. [Перейдите](https://console.yandex.cloud/link/managed-greenplum) в сервис **Yandex MPP Analytics for&nbsp;PostgreSQL**.
      1. Нажмите кнопку **Создать кластер**.
      1. Введите имя кластера.
      1. Выберите версию СУБД (Greenplum® или Apache Cloudberry™). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      1. В блоке **Сетевые настройки** выберите:

         * Облачную сеть.
         * Группу безопасности.
         * Зону доступности и подсеть.

      1. В блоке **Пользователь** укажите реквизиты пользователя-администратора:

         * **Имя пользователя** — может содержать латинские буквы, цифры, дефис и подчеркивание, но не может начинаться с дефиса. Длина от 1 до 32 символов.
         * **Пароль** — длина от 8 до 128 символов.

      1. В блоке **Дополнительные настройки**:

         * Выберите **Сервисный аккаунт**, которому выдана роль `monium.logs.writer` на каталог для передачи логов.
         * Включите опцию **Запись логов**.
         * Выберите **Каталог**, на который сервисному аккаунту выдана роль `monium.logs.writer`. Логи будут передаваться в проект этого каталога.
         * Включите опции **Логи командного центра** и **Логи Yandex MPP Analytics for PostgreSQL**. Уровень логирования можно задать с помощью параметра [Log min messages](../../managed-greenplum/concepts/settings-list.md#setting-log-min-messages) в блоке **Настройки СУБД**.

      1. Нажмите кнопку **Создать**.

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

      * `--greenplum-version` — версия СУБД (Greenplum® или Apache Cloudberry™). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      * `--service-account` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

      * `--log-enabled` — включает механизм передачи логов. Обязателен для работы других параметров, отвечающих за передачу конкретных логов, например `--log-greenplum-enabled`.

      * `--log-greenplum-enabled` — передача логов СУБД.

          Вы можете [задать](../../managed-greenplum/operations/update.md#change-gp-settings) уровень логирования СУБД в [параметре](../../managed-greenplum/concepts/settings-list.md#setting-log-min-messages) `Log min messages`.

      * `--log-command-center-enabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

          Логи командного центра передаются полностью, изменить уровень логирования нельзя.

      * `--log-folder-id` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

   * Terraform {#tf}

      1. Если у вас еще нет Terraform, [установите его](../infrastructure-management/terraform-quickstart.md#install-terraform).
      1. [Получите данные для аутентификации](../infrastructure-management/terraform-quickstart.md#get-credentials). Вы можете добавить их в переменные окружения или указать далее в файле с настройками провайдера.
      1. [Настройте и инициализируйте провайдер](../infrastructure-management/terraform-quickstart.md#configure-provider). Чтобы не создавать конфигурационный файл с настройками провайдера вручную, [скачайте его](https://github.com/yandex-cloud-examples/yc-terraform-provider-settings/blob/main/provider.tf).
      1. Поместите конфигурационный файл в отдельную рабочую директорию и [укажите значения параметров](../infrastructure-management/terraform-quickstart.md#configure-provider). Если данные для аутентификации не были добавлены в переменные окружения, укажите их в конфигурационном файле.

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

          * `version` — версия СУБД (Greenplum® или Apache Cloudberry™). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

          * `service_account_id` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

          * `enabled` — управляет механизмом передачи логов. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.

          * `greenplum_enabled` — передача логов СУБД.

              Вы можете [задать](../../managed-greenplum/operations/update.md#change-gp-settings) уровень логирования СУБД в [параметре](../../managed-greenplum/concepts/settings-list.md#setting-log-min-messages) `Log min messages`.

          * `command_center_enabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

              Логи командного центра передаются полностью, изменить уровень логирования нельзя.

          * `folder_id` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

      1. Проверьте корректность файлов конфигурации Terraform с помощью команды:

          ```bash
          terraform validate
          ```

          Если в файлах конфигурации есть ошибки, Terraform на них укажет.

      1. Создайте необходимую инфраструктуру:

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

      * `version` — версия СУБД (Greenplum® или Apache Cloudberry™). Подробнее о [доступных версиях СУБД](../../managed-greenplum/concepts/overview.md).

      * `serviceAccountId` — идентификатор [подготовленного ранее](#before-you-begin) сервисного аккаунта.

      * `enabled` — управляет механизмом передачи логов. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.

      * `greenplumEnabled` — передача логов СУБД.

          Вы можете [задать](../../managed-greenplum/operations/update.md#change-gp-settings) уровень логирования СУБД в [параметре](../../managed-greenplum/concepts/settings-list.md#setting-log-min-messages) `Log min messages`.

      * `commandCenterEnabled` — передача логов [командного центра](../../managed-greenplum/concepts/command-center.md).

          Логи командного центра передаются полностью, изменить уровень логирования нельзя.

      * `folderId` — идентификатор каталога, выбранного для передачи логов. Сервисному аккаунту кластера должна быть выдана роль `monium.logs.writer` на этот каталог.

   {% endlist %}

## Проверьте передачу логов {#check-logs}

Чтобы проверить поступление логов в Monium Logs:

1. На главной странице [Monium](https://monium.yandex.cloud) слева выберите ![alt](../../_assets/console-icons/compass.svg) **Обзор** → **Логи**.
1. Вверху на шкале времени задайте промежуток поиска данных.
1. В блоке запроса нажмите ![raw](../../_assets/console-icons/code.svg), чтобы переключиться в текстовый режим, и введите запрос:

   ```text
   {project="folder__<идентификатор_каталога>", cluster="<идентификатор_кластера>", service="greenplum"}
   ```

   Укажите значения меток:

   * `project` — проект каталога, выбранного при настройке логирования: `folder__<идентификатор_каталога>`.
   * `cluster` — идентификатор кластера Yandex MPP Analytics for PostgreSQL.
   * `service` — источник логов: `greenplum` для логов СУБД или `yagpcc` для логов командного центра.

1. Нажмите **Выполнить запрос**.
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

_Greenplum® и Greenplum Database® являются зарегистрированными товарными знаками или товарными знаками Broadcom Inc в США и/или других странах._

_Apache® и Apache Cloudberry™ являются зарегистрированными товарными знаками или товарными знаками Apache Software Foundation в США и/или других странах._