---
title: Как создать кластер {{ mgp-name }}
description: Следуя данной инструкции, вы сможете создать кластер {{ mgp-full-name }}.
alternate:
  - href: ru/managed-greenplum/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Создание кластера {{ mgp-name }}


[Кластер](../../glossary/cluster.md) {{ mgp-name }} состоит из хостов-мастеров, которые принимают запросы от клиента, и хостов-сегментов, обеспечивающих обработку и хранение данных.

Подробнее читайте в разделе [{#T}](../concepts/index.md).


## Роли для создания кластера {#roles}

Для создания кластера {{ mgp-name }} и работы с ним вашему аккаунту в {{ yandex-cloud }} нужны роли:

* {% include [roles-mgp-editor](../../_includes/mdb/mgp/roles-mgp-editor.md) %}
* {% include [roles-vpc-user](../../_includes/mdb/roles-vpc-user.md) %}
* {% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-create-cluster.md) %}

О назначении ролей читайте в [документации {{ iam-full-name }}](../../iam/operations/roles/grant.md).


## Создать кластер {#create-cluster}

При создании кластера можно зашифровать его диски пользовательским ключом KMS. Для этого выберите тип диска `local-ssd` для хостов-мастеров и для хостов-сегментов. Шифрование может незначительно снизить производительность дисковой подсистемы в некоторых сценариях использования. Подробнее об условиях и необходимых правах в разделе [Шифрование дисков](../concepts/storage.md#disk-encryption).

{% list tabs group=instructions %}

- Консоль управления {#console}

    Чтобы создать кластер {{ mgp-name }}:

    1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер баз данных.
    1. [Перейдите]({{ link-console-main }}/link/managed-greenplum) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-greenplum }}**.
    1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.
    1. Введите имя кластера. Оно должно быть уникальным в рамках каталога.
    1. (Опционально) Введите описание кластера.
    1. Выберите окружение, в котором нужно создать кластер (после создания кластера окружение изменить невозможно):
        * `PRODUCTION` — для стабильных версий ваших приложений.
        * `PRESTABLE` — для тестирования. Prestable-окружение аналогично Production-окружению и на него также распространяется SLA, но при этом на нем раньше появляются новые функциональные возможности, улучшения и исправления ошибок. В Prestable-окружении вы можете протестировать совместимость новых версий с вашим приложением.
    1. Выберите версию СУБД.

    
    1. (Опционально) Чтобы разместить хосты-мастеры или хосты-сегменты на выделенных хостах, выберите группы [выделенных хостов](../../compute/concepts/dedicated-host.md). Можно назначить группы на один из видов хостов {{ mgp-name }} либо сразу на оба.

        Группа выделенных хостов должна быть предварительно [создана](../../compute/operations/dedicated-host/create-host-group.md) в сервисе {{ compute-full-name }}.

        {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}


    1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network }}** выберите:

        * [Облачную сеть](../../vpc/concepts/network.md#network) для размещения кластера.

        * [Группы безопасности](../../vpc/concepts/security-groups.md) для сетевого трафика кластера. Может потребоваться дополнительная [настройка групп безопасности](connect/index.md#configuring-security-groups) для того, чтобы можно было подключаться к кластеру.

        * [Зону доступности](../../overview/concepts/geo-scope.md) и [подсеть](../../vpc/concepts/network.md#subnet) для размещения кластера. Чтобы создать новую подсеть, нажмите **{{ ui-key.yacloud.mdb.forms.label_add-subnetwork }}** в списке подсетей.


           {% include [zone-cannot-be-changed](../../_includes/mdb/mgp/zone-cannot-be-changed.md) %}

        
        * Опцию **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}**, чтобы подключаться к кластеру из интернета.


    1. (Опционально) Включите опцию **{{ ui-key.yacloud.greenplum.section_cloud-storage }}**.

        Она включает [гибридное хранилище](../concepts/hybrid-storage.md). После сохранения настроек кластера гибридное хранилище нельзя отключить.

        {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

    1. Укажите реквизиты пользователя-администратора. Это специальный пользователь, который необходим для управления кластером и не может быть удален. Подробнее читайте в разделе [Пользователи и роли](../concepts/cluster-users.md).

        * **{{ ui-key.yacloud.mdb.forms.database_field_user-login }}** — может содержать латинские буквы, цифры, дефис и подчеркивание, но не может начинаться с дефиса. Длина от 1 до 32 символов.

            {% include [reserved-usernames-note](../../_includes/mdb/mgp/reserved-usernames-note.md) %}

        * **{{ ui-key.yacloud.mdb.forms.database_field_user-password }}** — длина от 8 до 128 символов.

    1. При необходимости задайте дополнительные настройки кластера:

        * {% include [Backup time](../../_includes/mdb/console/backup-time.md) %}
        * **{{ ui-key.yacloud.mdb.forms.maintenance-window-type }}** — настройки времени [технического обслуживания](../concepts/maintenance.md):

            {% include [Maintenance window](../../_includes/mdb/console/maintenance-window-description.md) %}

        
        * **{{ ui-key.yacloud.mdb.forms.base_field_service-account }}** — выберите существующий сервисный аккаунт для доступа к сервисам {{ yandex-cloud }} или создайте новый.
        * **{{ ui-key.yacloud.logging.field_logging }}** — опция включает логирование операций в кластере. За хранение логов взимается плата в соответствии с тарифами {{ cloud-logging-full-name }}. Для записи логов [назначьте](../../iam/operations/sa/assign-role-for-sa.md) выбранному сервисному аккаунту роль `logging.writer`.

          Если вы включили опцию, настройте параметры логирования:

          * Укажите место записи логов:

             * **{{ ui-key.yacloud.common.folder }}** — логи будут записываться в лог-группу по умолчанию выбранного каталога.
             * **{{ ui-key.yacloud.logging.label_group }}** — логи будут записываться в новую или выбранную из списка [лог-группу](../../logging/migration-to-monium.md).

          * Выберите, какие логи записывать:

             * **Логи командного центра** — опция включает запись логов [командного центра](../concepts/command-center.md).
             * **Логи Greenplum** — опция включает запись логов СУБД. Уровень логирования можно задать с помощью параметра [Log min messages](../concepts/settings-list.md#setting-log-min-messages) в блоке **{{ ui-key.yacloud.mdb.forms.section_settings }}**.


        
        * {% include [Datalens access](../../_includes/mdb/console/datalens-access.md) %}
        * {% include [WebSQL access](../../_includes/mdb/console/websql-access.md) %}



        * {% include [Deletion protection](../../_includes/mdb/console/deletion-protection.md) %}

            {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

    1. (Опционально) Задайте режим работы и параметры [менеджера подключений](../concepts/pooling.md) в блоке **{{ ui-key.yacloud.mdb.forms.section_pooler }}**:

        {% include [Pooling mode](../../_includes/mdb/mgp/pooling-mode.md) %}

    1. (Опционально) В блоке **{{ ui-key.yacloud.greenplum.section_background-activities }}** измените параметры [регламентных операций технического обслуживания](../concepts/maintenance.md#regular-ops):

        {% include [background activities](../../_includes/mdb/mgp/background-activities-console.md) %}

    1. Укажите параметры хостов-мастеров на вкладке **{{ ui-key.yacloud.greenplum.section_resource-master }}**. Рекомендуемую конфигурацию вы найдете в разделе [Расчет конфигурации кластера](../concepts/calculate-specs.md#master).

        * [{{ ui-key.yacloud.mdb.forms.section_resource }}](../concepts/instance-types.md) — определяет технические характеристики виртуальных машин, на которых будут развернуты хосты-мастеры кластера.

        * В блоке **{{ ui-key.yacloud.mdb.forms.section_storage }}** выберите [тип диска](../concepts/storage.md) и укажите его размер. Доступные типы диска [зависят](../concepts/storage.md) от выбранного класса хостов.

          {% include [warn-storage-resize](../../_includes/mdb/mgp/warn-storage-resize.md) %}

    1. Укажите параметры хостов-сегментов на вкладке **{{ ui-key.yacloud.greenplum.section_resource-segment }}**. Рекомендуемую конфигурацию вы найдете в разделе [Расчет конфигурации кластера](../concepts/calculate-specs.md#segment).

        * Количество хостов-сегментов.
        * [Количество сегментов на хост](../concepts/index.md). Максимальное значение этого параметра зависит от класса хостов.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * [Класс хоста](../concepts/instance-types.md) — определяет технические характеристики виртуальных машин, на которых будут развернуты хосты-сегменты кластера.
        * В блоке **{{ ui-key.yacloud.mdb.forms.section_storage }}** выберите [тип диска](../concepts/storage.md) и укажите его размер. Доступные типы диска [зависят](../concepts/storage.md) от выбранного класса хостов.

           {% include [warn-storage-resize](../../_includes/mdb/mgp/warn-storage-resize.md) %}

           * Выберите размер хранилища.

    1. При необходимости задайте [настройки СУБД уровня кластера](../concepts/settings-list.md#dbms-cluster-settings).

    1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы создать кластер {{ mgp-name }}:

    
    1. Проверьте, есть ли в каталоге подсети для хостов кластера:

        ```bash
        yc vpc subnet list
        ```

        Если ни одной подсети в каталоге нет, [создайте нужные подсети](../../vpc/operations/subnet-create.md) в сервисе {{ vpc-short-name }}.


    1. Посмотрите описание команды CLI для создания кластера:

        ```bash
        {{ yc-mdb-gp }} cluster create --help
        ```

    1. Укажите параметры кластера в команде создания (в примере приведены не все доступные параметры):

        
        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           --greenplum-version=<версия_СУБД> \
           --environment=<окружение> \
           --network-name=<имя_сети> \
           --user-name=<имя_пользователя> \
           --user-password=<пароль_пользователя> \
           --master-config resource-id=<класс_хоста>,`
                          `disk-size=<объем_хранилища_ГБ>,`
                          `disk-type=<network-ssd|network-ssd-nonreplicated|local-ssd> \
           --segment-config resource-id=<класс_хоста>,`
                          `disk-size=<объем_хранилища_ГБ>,`
                          `disk-type=<network-ssd-nonreplicated|local-ssd> \
           --zone-id=<зона_доступности> \
           --subnet-id=<идентификатор_подсети> \
           --assign-public-ip=<разрешить_публичный_доступ_к_хостам_кластера> \
           --security-group-ids=<список_идентификаторов_групп_безопасности> \
           --cloud-storage-enable=<использовать_гибридное_хранилище> \
           --connection-pooling-discard=<выполнять_discard_запрос> \
           --deletion-protection
        ```

        {% note info %}

        Имя кластера должно быть уникальным в каталоге. Оно может содержать латинские буквы, цифры, дефис и подчеркивание. Максимальная длина имени 63 символа.

        {% endnote %}

        Где:

        * `--greenplum-version` — версия СУБД: {{ versions-gp.cli.str }}, {{ versions-cb.cli.str }}.
        * `--environment` — окружение:
            * `PRODUCTION` — для стабильных версий ваших приложений.
            * `PRESTABLE` — для тестирования. Prestable-окружение аналогично Production-окружению и на него также распространяется SLA, но при этом на нем раньше появляются новые функциональные возможности, улучшения и исправления ошибок. В Prestable-окружении вы можете протестировать совместимость новых версий с вашим приложением.
        * `--network-name` — [имя сети](../../vpc/concepts/network.md#network).
        * `--user-name` — имя пользователя. Может содержать латинские буквы, цифры, дефис и подчеркивание, но должно начинаться с буквы, цифры или подчеркивания. Длина от 1 до 32 символов.
        * `--user-password` — пароль. Длина от 8 до 128 символов.
        * `--master-config` и `--segment-config` — конфигурация хостов-мастеров и хостов-сегментов:
            * `resource-id` — [класс хоста](../concepts/instance-types.md).

                {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

            * `disk-size` — объем хранилища в гигабайтах.
            * `disk-type` — [тип диска](../concepts/storage.md):
                * `network-ssd` (только для хостов-мастеров);
                * `local-ssd`;
                * `network-ssd-nonreplicated`.

        * `--zone-id` — [зона доступности](../../overview/concepts/geo-scope.md).
        * `--subnet-id` — [идентификатор подсети](../../vpc/concepts/network.md#subnet). Необходимо указывать, если в выбранной зоне доступности создано 2 и больше подсетей.
        * `--assign-public-ip` — флаг, который указывается, если для хостов нужен [публичный доступ](../concepts/network.md#public-access-to-a-host): `true` или `false`.
        * `--security-group-ids` — список идентификаторов [групп безопасности](../../vpc/concepts/security-groups.md).
        * `--cloud-storage-enable` — использование [гибридного хранилища](../concepts/hybrid-storage.md). 

          Установите значение `true`, чтобы включить гибридное хранилище. После сохранения настроек кластера гибридное хранилище нельзя отключить.

          {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        * `--connection-pooling-discard` — выполнение [запроса очистки менеджера подключений](../concepts/pooling.md#pool-discard) при возврате соединения в пул: `true` — выполнять запрос, `false` — не выполнять.

        * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}


            {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

    1. Чтобы задать время начала резервного копирования, передайте нужное значение в формате `HH:MM:SS` в параметре `--backup-window-start`:

        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           ...
           --backup-window-start=<время_начала_резервного_копирования>
        ```

    
    1. (Опционально) Чтобы создать кластер, размещенный на группах [выделенных хостов](../../compute/concepts/dedicated-host.md), укажите через запятую их идентификаторы в параметрах `--master-host-group-ids` и `--segment-host-group-ids`:

        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           ...
           --master-host-group-ids=<идентификаторы_групп_выделенных_хостов_для_хостов-мастеров> \
           --segment-host-group-ids=<идентификаторы_групп_выделенных_хостов_для_хостов-сегментов>
        ```

        Вы можете назначить группы на один из видов хостов {{ mgp-name }} либо сразу на оба.

        Группа выделенных хостов должна быть предварительно [создана](../../compute/operations/dedicated-host/create-host-group.md) в сервисе {{ compute-full-name }}.

        {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}


    1. Чтобы настроить время [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), передайте нужное значение в параметре `--maintenance-window` при создании кластера:

        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           ...
           --maintenance-window type=<тип_технического_обслуживания>,`
                               `day=<день_недели>,`
                               `hour=<порядковый_номер_часового_интервала> \
        ```

        Где `type` — тип технического обслуживания:

        {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

    
    1. Чтобы разрешить доступ к кластеру из разных сервисов, передайте значение `true` в соответствующих параметрах при создании кластера:

        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           ...
           --datalens-access=<разрешить_доступ_из_{{ datalens-name }}> \
           --websql-access=<разрешить_доступ_из_{{ websql-name }}>
        ```

        Доступные сервисы:

        * `--datalens-access` — [{{ datalens-full-name }}](../../datalens/concepts/index.md);
        * `--websql-access` — [{{ websql-full-name }}](../../websql/concepts/index.md).



    
    1. Чтобы включить [передачу логов в сервис {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md), укажите параметры при создании кластера:

        ```bash
        {{ yc-mdb-gp }} cluster create <имя_кластера> \
           ...
           --service-account <идентификатор_сервисного_аккаунта> \
           --log-enabled \
           --log-command-center-enabled \
           --log-greenplum-enabled \
           --log-pooler-enabled \
           --log-folder-id <идентификатор_каталога>
        ```

        Где:

        * `--service-account` — идентификатор сервисного аккаунта.
        * `--log-enabled` — включает механизм передачи логов. Обязателен для работы других флагов, отвечающих за передачу конкретных логов, например, `--log-greenplum-enabled`.
        * `--log-command-center-enabled` — передача логов [командного центра](../concepts/command-center.md).
        * `--log-greenplum-enabled` — передача логов СУБД.
        * `--log-pooler-enabled` — передача логов [менеджера подключений](../concepts/pooling.md).
        * `--log-folder-id` — идентификатор каталога, лог-группу которого нужно использовать.
        * `--log-group-id` — идентификатор лог-группы, в которую будут записываться логи.

            Укажите только одну из настроек: `--log-folder-id` либо `--log-group-id`.


- {{ TF }} {#tf}

  
  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}


  Чтобы создать кластер {{ mgp-name }}:

  1. В командной строке перейдите в каталог, в котором будут расположены конфигурационные файлы {{ TF }} с планом инфраструктуры. Если такой директории нет — создайте ее.

  
  1. {% include [terraform-install](../../_includes/terraform-install.md) %}

  1. Создайте конфигурационный файл с описанием [облачной сети](../../vpc/concepts/network.md#network) и [подсетей](../../vpc/concepts/network.md#subnet).

      Кластер размещается в облачной сети. Если подходящая сеть у вас уже есть, описывать ее повторно не нужно.

      Хосты кластера размещаются в подсетях выбранной облачной сети. Если подходящие подсети у вас уже есть, описывать их повторно не нужно.

      Пример структуры конфигурационного файла, в котором описывается облачная сеть с одной подсетью:

      ```hcl
      resource "yandex_vpc_network" "<имя_сети_в_{{ TF }}>" { name = "<имя_сети>" }
      resource "yandex_vpc_subnet" "<имя_подсети_в_{{ TF }}>" {
        name           = "<имя_подсети>"
        zone           = "<зона_доступности>"
        network_id     = yandex_vpc_network.<имя_сети_в_{{ TF }}>.id
        v4_cidr_blocks = ["<подсеть>"]
      }
      ```


  1. Создайте конфигурационный файл с описанием кластера и его хостов.

      Пример структуры конфигурационного файла:

      
      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<имя_кластера_в_{{ TF }}>" {
        name                = "<имя_кластера>"
        environment         = "<окружение>"
        network_id          = yandex_vpc_network.<имя_сети_в_{{ TF }}>.id
        zone                = "<зона_доступности>"
        subnet_id           = yandex_vpc_subnet.<имя_подсети_в_{{ TF }}>.id
        assign_public_ip    = <разрешить_публичный_доступ_к_хостам_кластера>
        deletion_protection = <защитить_кластер_от_удаления>
        version             = "<версия_СУБД>"
        master_host_count   = <количество_хостов_мастеров>
        segment_host_count  = <количество_хостов_сегментов>
        segment_in_host     = <количество_сегментов_на_хост>
        master_subcluster {
          resources {
            resource_preset_id = "<класс_хоста>"
            disk_size          = <объем_хранилища_ГБ>
            disk_type_id       = "<тип_диска>"
          }
        }
        segment_subcluster {
          resources {
            resource_preset_id = "<класс_хоста>"
            disk_size          = <объем_хранилища_ГБ>
            disk_type_id       = "<тип_диска>"
          }
        }

        access {
          data_lens    = <разрешить_доступ_из_{{ datalens-name }}>
        }

        cloud_storage {
          enable = <использовать_гибридное_хранилище>
        }

        pooler_config {
          pool_discard = <выполнять_discard_запрос>
        }

        user_name     = "<имя_пользователя>"
        user_password = "<пароль>"

        security_group_ids = ["<список_идентификаторов_групп_безопасности>"]
      }
     ```




      Где:

      
      * `assign_public_ip` — публичный доступ к хостам кластера: `true` или `false`.


      * `deletion_protection` — защита кластера от непреднамеренного удаления: `true` или `false`.

          {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

      * `pooler_config.pool_discard` — выполнение [запроса очистки менеджера подключений](../concepts/pooling.md#pool-discard) при возврате соединения в пул: `true` — выполнять запрос, `false` — не выполнять.
      * `version` — версия СУБД.
      * `master_host_count` — количество хостов-мастеров: 2.
      * `segment_host_count` — количество хостов-сегментов: от 2 до 32.
      * `segment_in_host` — [количество сегментов на хост](../concepts/index.md). Максимальное значение этого параметра зависит от класса хостов.

          {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

      
      * `access.data_lens` — доступ к кластеру из сервиса [{{ datalens-full-name }}](../../datalens/concepts/index.md): `true` или `false`.



      * `cloud_storage.enable` — использование [гибридного хранилища](../concepts/hybrid-storage.md).

        Установите значение `true`, чтобы включить гибридное хранилище. После сохранения настроек кластера гибридное хранилище нельзя отключить.

        {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

      Более подробную информацию о ресурсах, которые вы можете создать с помощью {{ TF }}, читайте в [документации провайдера]({{ tf-provider-mgp }}).

  
  1. (Опционально) Чтобы разместить хосты-мастеры или хосты-сегменты на выделенных хостах, укажите группы [выделенных хостов](../../compute/concepts/dedicated-host.md):

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<имя_кластера_в_{{ TF }}>" {
        ...
        master_host_group_ids = [<идентификаторы_групп_выделенных_хостов_для_хостов-мастеров>]
        segment_host_group_ids = [<идентификаторы_групп_выделенных_хостов_для_хостов-сегментов>]
        ...
      }
      ```

      Вы можете назначить группы на один из двух видов хостов {{ mgp-name }} либо сразу на оба.

      Группа выделенных хостов должна быть предварительно [создана](../../compute/operations/dedicated-host/create-host-group.md) в сервисе {{ compute-full-name }}.

      {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

  1. Чтобы включить [передачу логов в сервис {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md), укажите параметры:

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<имя_кластера_в_{{ TF }}>" {
        ...
        service_account_id="<идентификатор_сервисного_аккаунта>"
        logging {
          enabled                = <включить_передачу_логов>
          command_center_enabled = <передавать_логи_Yandex_Command_Center>
          greenplum_enabled      = <передавать_логи_СУБД>
          pooler_enabled         = <передавать_логи_менеджера_подключений>
          folder_id              = "<идентификатор_каталога>"
        }
      }
      ```

      Где:

      * `service_account_id` — идентификатор сервисного аккаунта.
      * `logging` — настройки передачи логов:

          * `enabled` — управляет механизмом передачи логов: `true` или `false`. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.
          * `command_center_enabled` — передача логов [командного центра](../concepts/command-center.md): `true` или `false`.
          * `greenplum_enabled` — передача логов СУБД: `true` или `false`.
          * `pooler_enabled` — передача логов [менеджера подключений](../concepts/pooling.md): `true` или `false`.
          * `folder_id` — идентификатор каталога, лог-группу которого нужно использовать.
          * `log_group_id` — идентификатор лог-группы, в которую будут записываться логи.

              Укажите только одну из настроек: `folder_id` либо `log_group_id`.

  1. Чтобы настроить время [технического обслуживания](../concepts/maintenance.md#maintenance-window) (в т. ч. для выключенных кластеров), добавьте к описанию кластера блок `maintenance_window`:

      ```hcl
      resource "yandex_mdb_greenplum_cluster" "<имя_кластера_в_{{ TF }}>" {
        ...
        maintenance_window {
          type = "<тип_технического_обслуживания>"
          day  = "<день_недели>"
          hour = <порядковый_номер_часового_интервала>
        }
        ...
      }
      ```

      Где:

      {% include [terraform-maintenance-window](../../_includes/mdb/mgp/terraform-maintenance-window.md) %}


  1. Проверьте корректность файлов конфигурации {{ TF }}:

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Создайте кластер:

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

      {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        
        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "config": {
            "version": "<версия_СУБД>",
            "access": {
              "dataLens": <разрешить_доступ_из_{{ datalens-name }}>
            },
            "zoneId": "<зона_доступности>",
            "subnetId": "<идентификатор_подсети>",
            "assignPublicIp": <разрешить_публичный_доступ_к_хостам_кластера>
          },
          "masterConfig": {
            "resources": {
              "resourcePresetId": "<класс_хостов>",
              "diskSize": "<размер_хранилища_в_байтах>",
              "diskTypeId": "<тип_диска>"
            }
          },
          "segmentConfig": {
            "resources": {
              "resourcePresetId": "<класс_хостов>",
              "diskSize": "<размер_хранилища_в_байтах>",
              "diskTypeId": "<тип_диска>"
            }
          },
          "masterHostCount": "<количество_хостов-мастеров>",
          "segmentHostCount": "<количество_хостов-сегментов>",
          "segmentInHost": "<количество_сегментов_на_хост>",
          "userName": "<имя_пользователя>",
          "userPassword": "<пароль_пользователя>",
          "networkId": "<идентификатор_сети>",
          "securityGroupIds": [
              "<идентификатор_группы_безопасности_1>",
              "<идентификатор_группы_безопасности_2>",
              ...
              "<идентификатор_группы_безопасности_N>"
          ],
          "deletionProtection": <защитить_кластер_от_удаления>,
          "configSpec": {
            "pool": {
              "mode": "<режим_работы>",
              "size": "<количество_клиентских_соединений>",
              "clientIdleTimeout": "<время_ожидания_клиента>",
              "idleInTransactionTimeout": "<время_ожидания_клиента_в_транзакции>",
              "poolDiscard": <выполнять_discard_запрос>
            }
          },
          "cloudStorage": {
            "enable": <использовать_гибридное_хранилище>
          },
          "masterHostGroupIds": [
            "string"
          ],
          "segmentHostGroupIds": [
            "string"
          ],
          "serviceAccountId": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": "<включить_передачу_логов>",
            "commandCenterEnabled": "<передавать_логи_Yandex_Command_Center>",
            "greenplumEnabled": "<передавать_логи_СУБД>",
            "poolerEnabled": "<передавать_логи_менеджера_подключений>",
            "folderId": "<идентификатор_каталога>"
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

        * `folderId` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `environment` — окружение кластера: `PRODUCTION` или `PRESTABLE`.
        * `config` — настройки кластера:

            * `version` — версия СУБД.

            
            * `access` — настройки доступа к кластеру из `dataLens` — [{{ datalens-full-name }}](../../datalens/index.yaml): `true` или `false`.



            * `zoneId` — [зона доступности](../../overview/concepts/geo-scope.md).
            * `subnetId` — идентификатор [подсети](../../vpc/concepts/network.md#subnet).
            * `assignPublicIp` — публичный доступ к хостам кластера: `true` или `false`.

        * `masterConfig.resources`, `segmentConfig.resources` — конфигурация хостов-мастеров и хостов-сегментов кластера:

            * `resourcePresetId` — [класс хостов](../concepts/instance-types.md);
            * `diskSize` — размер диска в байтах;
            * `diskTypeId` — [тип диска](../concepts/storage.md).

        * `masterHostCount` — количество хостов-мастеров: `1` или `2`.
        * `segmentHostCount` — количество хостов-сегментов: от `2` до `32`.
        * `segmentInHost` — [количество сегментов на хост](../concepts/index.md). Максимальное значение этого параметра зависит от класса хостов.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * `userName` — имя пользователя.
        * `userPassword` — пароль пользователя.
        * `networkId` — идентификатор [сети](../../vpc/concepts/network.md#network), в которой будет размещен кластер.

        
        * `securityGroupIds` — идентификаторы [групп безопасности](../concepts/network.md#security-groups).


        * `deletionProtection` — защита кластера от непреднамеренного удаления: `true` или `false`.

            {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `configSpec.pool` — настройки [менеджера подключений](../concepts/pooling.md):

            * `mode` — режим работы: `SESSION` или `TRANSACTION`.
            * `size` — количество клиентских соединений.
            * `clientIdleTimeout` — время неактивности клиентского соединения в секундах, после которого соединение разрывается.
            * `idleInTransactionTimeout` — время неактивности клиентского соединения с открытой транзакцией в секундах, после которого соединение разрывается.
            * `poolDiscard` — выполнение [запроса очистки менеджера подключений](../concepts/pooling.md#pool-discard) при возврате соединения в пул: `true` — выполнять запрос, `false` — не выполнять.

        * `cloudStorage.enable` — использование [гибридного хранилища](../concepts/hybrid-storage.md).

            Установите значение `true`, чтобы включить гибридное хранилище. После сохранения настроек кластера гибридное хранилище нельзя отключить.

            {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        
        * `masterHostGroupIds` и `segmentHostGroupIds` — (опционально) идентификаторы групп [выделенных хостов](../../compute/concepts/dedicated-host.md) для хостов-мастеров и хостов-сегментов.

            Группа выделенных хостов должна быть предварительно [создана](../../compute/operations/dedicated-host/create-host-group.md) в сервисе {{ compute-full-name }}.

            {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

        * `serviceAccountId` — идентификатор сервисного аккаунта.
        * `logging` — настройки [передачи логов в сервис {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md):

            * `enabled` — управляет механизмом передачи логов: `true` или `false`. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.
            * `commandCenterEnabled` — передача логов [командного центра](../concepts/command-center.md): `true` или `false`.
            * `greenplumEnabled` — передача логов СУБД: `true` или `false`.
            * `poolerEnabled` — передача логов [менеджера подключений](../concepts/pooling.md): `true` или `false`.
            * `folderId` — идентификатор каталога, лог-группу которого нужно использовать.
            * `logGroupId` — идентификатор лог-группы, в которую будут записываться логи.

                Укажите только одну из настроек: `folderId` либо `logGroupId`.


        * `maintenanceWindow` — настройки [окна технического обслуживания](../concepts/maintenance.md#maintenance-window). Передайте один из параметров:

            * `anytime` (по умолчанию) — разрешает проводить техническое обслуживание в любое время.
            * `weeklyMaintenanceWindow` — техническое обслуживание проводится раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

    1. Воспользуйтесь методом [Cluster.Create](../api-ref/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters' \
            --data "@body.json"
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        
        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "config": {
            "version": "<версия_СУБД>",
            "access": {
              "data_lens": <разрешить_доступ_из_{{ datalens-name }}>
            },
            "zone_id": "<зона_доступности>",
            "subnet_id": "<идентификатор_подсети>",
            "assign_public_ip": <разрешить_публичный_доступ_к_хостам_кластера>
          },
          "master_config": {
            "resources": {
              "resource_preset_id": "<класс_хостов>",
              "disk_size": "<размер_хранилища_в_байтах>",
              "disk_type_id": "<тип_диска>"
            }
          },
          "segment_config": {
            "resources": {
              "resource_preset_id": "<класс_хостов>",
              "disk_size": "<размер_хранилища_в_байтах>",
              "disk_type_id": "<тип_диска>"
            }
          },
          "master_host_count": "<количество_хостов-мастеров>",
          "segment_host_count": "<количество_хостов-сегментов>",
          "segment_in_host": "<количество_сегментов_на_хост>",
          "user_name": "<имя_пользователя>",
          "user_password": "<пароль_пользователя>",
          "network_id": "<идентификатор_сети>",
          "security_group_ids": [
              "<идентификатор_группы_безопасности_1>",
              "<идентификатор_группы_безопасности_2>",
              ...
              "<идентификатор_группы_безопасности_N>"
          ],
          "deletion_protection": <защитить_кластер_от_удаления>
          "config_spec": {
            "pool": {
              "mode": "<режим_работы>",
              "size": "<количество_клиентских_соединений>",
              "client_idle_timeout": "<время_ожидания_клиента>",
              "idle_in_transaction_timeout": "<время_ожидания_клиента_в_транзакции>",
              "pool_discard": <выполнять_discard_запрос>
            }
          },
          "cloud_storage": {
            "enable": <использовать_гибридное_хранилище>
          },
          "master_host_group_ids": [
            "string"
          ],
          "segment_host_group_ids": [
            "string"
          ],
          "service_account_id": "<идентификатор_сервисного_аккаунта>",
          "logging": {
            "enabled": "<включить_передачу_логов>",
            "command_center_enabled": "<передавать_логи_Yandex_Command_Center>",
            "greenplum_enabled": "<передавать_логи_СУБД>",
            "pooler_enabled": "<передавать_логи_менеджера_подключений>",
            "folder_id": "<идентификатор_каталога>"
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

        * `folder_id` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `environment` — окружение кластера: `PRODUCTION` или `PRESTABLE`.
        * `config` — настройки кластера:

            * `version` — версия СУБД.

            
            * `access` — настройки доступа кластера к `data_lens` — [{{ datalens-full-name }}](../../datalens/index.yaml): `true` или `false`.



            * `zone_id` — [зона доступности](../../overview/concepts/geo-scope.md).

            
            * `subnet_id` — идентификатор [подсети](../../vpc/concepts/network.md#subnet).
            * `assign_public_ip` — публичный доступ к хостам кластера: `true` или `false`.


        * `master_config.resources`, `segment_config.resources` — конфигурация хостов-мастеров и хостов-сегментов кластера:

            * `resource_preset_id` — [класс хостов](../concepts/instance-types.md);
            * `disk_size` — размер диска в байтах;
            * `disk_type_id` — [тип диска](../concepts/storage.md).

        * `master_host_count` — количество хостов-мастеров: `1` или `2`.
        * `segment_host_count` — количество хостов-сегментов: от `2` до `32`.
        * `segment_in_host` — [количество сегментов на хост](../concepts/index.md). Максимальное значение этого параметра зависит от класса хостов.

            {% include [max-ram-each-process](../../_includes/mdb/mgp/max-ram-each-process.md) %}

        * `user_name` — имя пользователя.
        * `user_password` — пароль пользователя.
        * `network_id` — идентификатор [сети](../../vpc/concepts/network.md#network), в которой будет размещен кластер.

        
        * `security_group_ids` — идентификаторы [групп безопасности](../concepts/network.md#security-groups).


        * `deletion_protection` — защита кластера от непреднамеренного удаления: `true` или `false`.

            {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `config_spec.pool` — настройки [менеджера подключений](../concepts/pooling.md):

            * `mode` — режим работы: `SESSION` или `TRANSACTION`.
            * `size` — количество клиентских соединений.
            * `client_idle_timeout` — время неактивности клиентского соединения в секундах, после которого соединение разрывается.
            * `idle_in_transaction_timeout` — время неактивности клиентского соединения с открытой транзакцией в секундах, после которого соединение разрывается.
            * `pool_discard` — выполнение [запроса очистки менеджера подключений](../concepts/pooling.md#pool-discard) при возврате соединения в пул: `true` — выполнять запрос, `false` — не выполнять.

        * `cloud_storage.enable` — использование [гибридного хранилища](../concepts/hybrid-storage.md).

            Установите значение `true`, чтобы включить гибридное хранилище. После сохранения настроек кластера гибридное хранилище нельзя отключить.

            {% include [hybrid-storage-description](../../_includes/mdb/mgp/hybrid-storage-description.md) %}

        
        * `master_host_group_ids` и `segment_host_group_ids` — (опционально) идентификаторы групп [выделенных хостов](../../compute/concepts/dedicated-host.md) для хостов-мастеров и хостов-сегментов.

            Группа выделенных хостов должна быть предварительно [создана](../../compute/operations/dedicated-host/create-host-group.md) в сервисе {{ compute-full-name }}.

            {% include [Dedicated hosts note](../../_includes/mdb/mgp/note-dedicated-hosts.md) %}

        * `service_account_id` — идентификатор сервисного аккаунта.
        * `logging` — настройки [передачи логов в сервис {{ cloud-logging-full-name }}](mgp-to-cloud-logging.md):

            * `enabled` — управляет механизмом передачи логов: `true` или `false`. Для работы параметров, отвечающих за передачу конкретных логов, передайте значение `true`.
            * `command_center_enabled` — передача логов [командного центра](../concepts/command-center.md): `true` или `false`.
            * `greenplum_enabled` — передача логов СУБД: `true` или `false`.
            * `pooler_enabled` — передача логов [менеджера подключений](../concepts/pooling.md): `true` или `false`.
            * `folder_id` — идентификатор каталога, лог-группу которого нужно использовать.
            * `log_group_id` — идентификатор лог-группы, в которую будут записываться логи.

                Укажите только одну из настроек: `folder_id` либо `log_group_id`.


        * `maintenance_window` — настройки [окна технического обслуживания](../concepts/maintenance.md#maintenance-window). Передайте один из параметров:

            * `anytime` (по умолчанию) — разрешает проводить техническое обслуживание в любое время.
            * `weekly_maintenance_window` — техническое обслуживание проводится раз в неделю в указанное время:

                * `day` — день недели: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
                * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

                  > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

    1. Воспользуйтесь вызовом [ClusterService.Create](../api-ref/grpc/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/cluster_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d @ \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.ClusterService.Create \
            < body.json
        ```

    1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation).

{% endlist %}

## Создать копию кластера {#duplicate}

Вы можете создать кластер {{ mgp-name }}, который будет обладать настройками созданного ранее кластера. Для этого конфигурация исходного кластера {{ mgp-name }} импортируется в {{ TF }}. В результате вы можете либо создать идентичную копию, либо взять за основу импортированную конфигурацию и внести в нее изменения. Использовать импорт удобно, если исходный кластер {{ mgp-name }} обладает множеством настроек и нужно создать похожий на него кластер.

Чтобы создать копию кластера {{ mgp-name }}:

{% list tabs group=instructions %}

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
    1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
    1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}

    1. В той же рабочей директории разместите файл с расширением `.tf` и содержимым:

        ```hcl
        resource "yandex_mdb_greenplum_cluster" "old" { }
        ```

    1. Запишите идентификатор первоначального кластера {{ mgp-name }} в переменную окружения:

        ```bash
        export GREENPLUM_CLUSTER_ID=<идентификатор_кластера>
        ```

        Идентификатор можно запросить вместе со [списком кластеров в каталоге](cluster-list.md#list-clusters).

    1. Импортируйте настройки первоначального кластера {{ mgp-name }} в конфигурацию {{ TF }}:

        ```bash
        terraform import yandex_mdb_greenplum_cluster.old ${GREENPLUM_CLUSTER_ID}
        ```

    1. Получите импортированную конфигурацию:

        ```bash
        terraform show
        ```

    1. Скопируйте ее из терминала и вставьте в файл с расширением `.tf`.
    1. Расположите файл в новой директории `imported-cluster`.
    1. Измените скопированную конфигурацию так, чтобы из нее можно было создать новый кластер:

        * Укажите новое имя кластера в строке `resource` и параметре `name`.
        * Удалите параметры `created_at`, `health`, `id`, `status`, `master_hosts` и `segment_hosts`.
        * Добавьте параметр `user_password`.
        * Если в блоке `maintenance_window` указано значение параметра `type = "ANYTIME"`, удалите параметр `hour`.
        * (Опционально) Внесите дополнительные изменения, если вам нужна не идентичная, а кастомизированная копия.

    1. В директории `imported-cluster` [получите данные для аутентификации](../../tutorials/infrastructure-management/terraform-quickstart.md#get-credentials).

    1. В этой же директории [настройте и инициализируйте провайдер](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). Чтобы не создавать конфигурационный файл с настройками провайдера вручную, [скачайте его](https://github.com/yandex-cloud-examples/yc-terraform-provider-settings/blob/main/provider.tf).

    1. Поместите конфигурационный файл в директорию `imported-cluster` и [укажите значения параметров](../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). Если данные для аутентификации не были добавлены в переменные окружения, укажите их в конфигурационном файле.

    1. Проверьте корректность файлов конфигурации {{ TF }}:

        ```bash
        terraform validate
        ```

        Если в файлах конфигурации есть ошибки, {{ TF }} на них укажет.

    1. Создайте необходимую инфраструктуру:

        {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

        {% include [explore-resources](../../_includes/mdb/terraform/explore-resources.md) %}

{% endlist %}

## Примеры {#examples}

### Создание кластера {#create-example}

{% list tabs group=instructions %}

- CLI {#cli}

    Создайте кластер {{ mgp-name }} с тестовыми характеристиками:

    
    * С именем `gp-cluster`.
    * Версии `{{ versions-gp.cli.latest }}`.
    * В окружении `PRODUCTION`.
    * В сети `{{ network-name }}`.
    * С пользователем `user1`.
    * С паролем `user1user1`.
    * С хостами-мастерами и хостами-сегментами:

        * Класса `s2.medium`.
        * С хранилищем на локальных SSD-дисках (`local-ssd`) объемом 100 ГБ.

    * В зоне доступности `{{ region-id }}-a`, в подсети `{{ subnet-id }}`.
    * С публичным доступом к хостам.
    * В группе безопасности `{{ security-group }}`.
    * С защитой от непреднамеренного удаления.


    Выполните следующую команду:

    
    ```bash
    {{ yc-mdb-gp }} cluster create \
       --name=gp-cluster \
       --greenplum-version={{ versions-gp.cli.latest }} \
       --environment=PRODUCTION \
       --network-name={{ network-name }} \
       --user-name=user1 \
       --user-password=user1user1 \
       --master-config resource-id=s2.medium,`
                      `disk-size=100,`
                      `disk-type=local-ssd \
       --segment-config resource-id=s2.medium,`
                       `disk-size=100,`
                       `disk-type=local-ssd \
       --zone-id={{ region-id }}-a \
       --subnet-id={{ subnet-id }} \
       --assign-public-ip=true \
       --security-group-ids={{ security-group }} \
       --deletion-protection
    ```


{% endlist %}

{% include [greenplum-trademark](../../_includes/mdb/mgp/trademark.md) %}
