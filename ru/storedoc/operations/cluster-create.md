---
title: Создание кластера {{ SD }}
description: Следуя данной инструкции, вы сможете создать кластер {{ SD }}.
alternate:
  - href: ru/storedoc/operations/cluster-create.md
    type: text/markdown
    title: Markdown version
---

# Создание кластера {{ SD }}


[Кластер](../../glossary/cluster.md) {{ SD }} — это один или несколько хостов базы данных, между которыми можно настроить [репликацию](../concepts/replication.md). Репликация работает по умолчанию в любом кластере из более чем 1 хоста (первичный хост принимает запросы на запись и асинхронно дублирует изменения на вторичных хостах).


{% note info %}

* Количество хостов, которые можно создать вместе с кластером {{ SD }}, зависит от выбранного [типа диска](../concepts/storage.md#storage-type-selection) и [класса хостов](../concepts/instance-types.md#available-flavors).
* Доступные типы диска [зависят](../concepts/storage.md) от выбранного [класса хостов](../concepts/instance-types.md).

{% endnote %}


{% include [Connection Manager](../../_includes/mdb/connman-cluster-create.md) %}





## Роли для создания кластера {#roles}

Для создания кластера {{ mmg-name }} и работы с ним вашему аккаунту в {{ yandex-cloud }} нужны роли:

* {% include [roles-mmg-editor](../../_includes/mdb/mmg/roles-mmg-editor.md) %}
* {% include [roles-vpc-user](../../_includes/mdb/roles-vpc-user.md) %}
* {% include [roles-mdb-viewer](../../_includes/mdb/roles-mdb-viewer-create-cluster.md) %}

О назначении ролей читайте в [документации {{ iam-full-name }}](../../iam/operations/roles/grant.md).


## Создать кластер {#create-cluster}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы создать кластер {{ mmg-name }}:

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер БД.

  1. [Перейдите]({{ link-console-main }}/link/storedoc) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mongodb }}**.

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.

  1. В блоке **{{ ui-key.yacloud.mdb.forms.section_base }}**:

      * Введите название в поле **{{ ui-key.yacloud.mdb.forms.base_field_name }}**. Имя кластера должно быть уникальным в рамках облака.
      * (Опционально) Введите **{{ ui-key.yacloud.mdb.forms.base_field_description }}** кластера.
      * Выберите окружение, в котором нужно создать кластер (после создания кластера окружение изменить невозможно):

          * `PRODUCTION` — для стабильных версий ваших приложений.
          * `PRESTABLE` — для тестирования. Prestable-окружение аналогично Production-окружению и на него также распространяется SLA, но при этом на нем раньше появляются новые функциональные возможности, улучшения и исправления ошибок. В Prestable-окружении вы можете протестировать совместимость новых версий с вашим приложением.

      * Укажите версию СУБД.
      * Выберите тип шардирования:
          
          * **{{ ui-key.yacloud.mongodb.ClusterForm.sections.option_sharding-type-disabled_3ErMk }}** — кластер будет состоять только из хостов `MONGOD`.
          * **{{ ui-key.yacloud.mongodb.ClusterForm.sections.option_sharding-type-standard_afrPq }}** — кластер будет состоять из хостов `MONGOD` и `MONGOINFRA`.
          * **{{ ui-key.yacloud.mongodb.ClusterForm.sections.option_sharding-type-extended_9NHmb }}** — кластер будет состоять из хостов `MONGOD`, `MONGOS` и `MONGOCFG`.

  
  1. В блоке **{{ ui-key.yacloud.mdb.forms.section_network }}** выберите:

      * [Облачную сеть](../../vpc/concepts/network.md#network) для размещения кластера.
      * Группы безопасности для сетевого трафика кластера. Для подключения к кластеру может потребоваться [настройка групп безопасности](connect/index.md#configuring-security-groups).


  1. Задайте конфигурацию вычислительных ресурсов:

      * для нешардированного кластера — в блоке **Ресурсы**;
      * для кластера со стандартным шардированием — в блоках **{{ ui-key.yacloud.mongodb.ClusterForm.ClusterFormBase.section_mongod-resources_ncXUZ }}** и **{{ ui-key.yacloud.mongodb.ClusterForm.ClusterFormBase.section_mongoinfra-resources_13TPT }}**;
      * для кластера с расширенным шардированием — в блоках **{{ ui-key.yacloud.mongodb.ClusterForm.ClusterFormBase.section_mongod-resources_ncXUZ }}**, **{{ ui-key.yacloud.mongodb.ClusterForm.ClusterFormBase.section_mongos-resources_wBGnr }}** и **{{ ui-key.yacloud.mongodb.ClusterForm.ClusterFormBase.section_mongocfg-resources_1cuU2 }}**.

     Чтобы задать конфигурацию вычислительных ресурсов:

     1. Выберите платформу, тип виртуальной машины и класс хостов — он определяет технические характеристики виртуальных машин, на которых будут развернуты хосты БД. Все доступные варианты перечислены в разделе [Классы хостов](../concepts/instance-types.md). При изменении класса хостов для кластера меняются характеристики всех уже созданных экземпляров.

        {% note info %}

        Тип конфигурации **memory-optimized** недоступен для хостов `MONGOS`.

        {% endnote %}

     
     1. В блоке **{{ ui-key.yacloud.mdb.forms.section_storage }}**:

         * Выберите [тип диска](../concepts/storage.md).

             {% include [storages-step-settings](../../_includes/mdb/settings-storages.md) %}

         * Выберите размер хранилища, который будет использоваться для данных и резервных копий. Подробнее читайте в разделе [Резервные копии](../concepts/backup.md).

         * (Опционально) Выберите опцию **{{ ui-key.yacloud.compute.disk-form.label_disk-encryption }}**, чтобы зашифровать диск [пользовательским ключом KMS](../../kms/concepts/key.md).

             * Чтобы [создать](../../kms/operations/key.md#create) новый ключ, нажмите кнопку **{{ ui-key.yacloud.component.symmetric-key-select.button_create-key-new }}**.

             * Чтобы использовать созданный ранее ключ, выберите его в поле **{{ ui-key.yacloud.compute.disk-form.label_disk-kms-key }}**.

             Подробнее о шифровании дисков читайте в разделе [Хранилище](../concepts/storage.md#disk-encryption).


     1. (Опционально) В блоке **{{ ui-key.yacloud.mdb.cluster.section_disk-scaling }}** укажите желаемые настройки:

         * В поле **{{ ui-key.yacloud.mdb.resources.DiskAutoscalingFieldGroup.field_autoscaling_fsAon }}** задайте условия автоматического увеличения хранилища:

             * процент заполнения хранилища, при котором оно будет увеличено в следующее [окно обслуживания](../concepts/maintenance.md#maintenance-window);
             * процент заполнения хранилища, при котором оно будет увеличено немедленно.

             Если заданы оба условия, то процент в первом условии должен быть меньше, чем процент во втором.

             Подробнее об условиях для увеличения хранилища в [соответствующем разделе](../concepts/storage.md#auto-rescale).

         * В поле **{{ ui-key.yacloud.mdb.resources.DiskAutoscalingFieldGroup.field_disk-size-limit_bK9Ng }}** укажите максимальный размер хранилища, который может быть установлен при автоматическом увеличении размера хранилища.

         {% note info %}

         Если вы включили увеличение хранилища в окно обслуживания, в блоке **{{ ui-key.yacloud.mdb.forms.section_additional }}** задайте время технического обслуживания.

         {% endnote %}

     1. В блоке **{{ ui-key.yacloud.mdb.forms.section_host }}** добавьте хосты БД, создаваемые вместе с кластером:

         
         * Нажмите кнопку **{{ ui-key.yacloud.mdb.forms.button_add-host }}**.
         * Выберите [зону доступности](../../overview/concepts/geo-scope.md). 
         * Выберите [подсеть](../../vpc/concepts/network.md#subnet) в указанной зоне доступности. Если подсети нет, создайте ее.
         * Если хост должен быть доступен снаружи {{ yandex-cloud }}, включите опцию **{{ ui-key.yacloud.mdb.hosts.dialog.field_public_ip }}**.


         * Выберите тип хоста и название шарда, если кластер шардированный.
         * (Опционально) Отметьте хост скрытым, если он должен быть доступен для чтения только для прямых подключений. Например, чтобы делать с него резервные копии без дополнительной нагрузки на кластер. Используется только для хостов `MONGOD`.
         * (Опционально) Задайте отставание реплики от мастера в секундах. Может быть полезно для восстановления данных в случае ошибочных операций. Параметр можно указать только для скрытого хоста.

           {% include [mmg-replica-delay](../../_includes/mdb/mmg/replica-delay-values-console.md) %}

           {% include [delayed-replica-log-size](../../_includes/mdb/mmg/delayed-replica-log-size.md) %}

         * (Опционально) Укажите [приоритет назначения хоста мастером](../concepts/replication.md#master-failover). Используется только для хостов `MONGOD`. Настройка доступна, если хост не отмечен как скрытый.

         * (Опционально) Добавьте теги в формате `ключ: значение`. Используется только для хостов `MONGOD`.

         Чтобы обеспечить отказоустойчивость, для типов диска `local-ssd` и `network-ssd-nonreplicated` необходимо как минимум 3 хоста. Подробнее читайте в разделе [Хранилище](../concepts/storage.md).

         
         По умолчанию хосты создаются в разных зонах доступности. Подробнее об [управлении хостами](hosts.md).


  1. В блоке **{{ ui-key.yacloud.mdb.forms.section_database }}** укажите атрибуты БД:

      * Имя БД.

        {% include [db-name-limits](../../_includes/mdb/mmg/note-info-db-name-limits.md) %}

      * Имя пользователя.

      
      * Пароль пользователя:

        * **{{ ui-key.yacloud.component.password-input.label_button-enter-manually }}** — выберите, чтобы ввести свой пароль. Длина пароля — от 8 до 128 символов.
        * **{{ ui-key.yacloud.component.password-input.label_button-generate }}** — выберите, чтобы сгенерировать пароль с помощью сервиса {{ connection-manager-name }}.

            Чтобы увидеть сгенерированный пароль, после создания кластера выберите вкладку **{{ ui-key.yacloud.postgresql.cluster.switch_users }}** и нажмите **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** в строке нужного пользователя. Откроется страница секрета {{ lockbox-name }}, в котором хранится пароль. Для просмотра паролей требуется роль `lockbox.payloadViewer`.


  1. При необходимости задайте дополнительные настройки кластера:

      {% include [mmg-extra-settings](../../_includes/mdb/mmg-extra-settings.md) %}

  1. При необходимости задайте [настройки СУБД](../concepts/settings-list.md#dbms-cluster-settings).

      {% include [mmg-settings-dependence](../../_includes/mdb/mmg/note-info-settings-dependence.md) %}

  1. Нажмите кнопку **{{ ui-key.yacloud.mdb.clusters.button_create }}**.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы создать кластер {{ mmg-name }}:

  
  1. Проверьте, есть ли в каталоге подсети для хостов кластера:

     ```bash
     yc vpc subnet list
     ```

     Если ни одной подсети в каталоге нет, [создайте нужные подсети](../../vpc/operations/subnet-create.md) в сервисе {{ vpc-short-name }}.


  1. Посмотрите описание команды CLI для создания кластера:

      ```bash
      {{ yc-mdb-mg }} cluster create --help
      ```

  1. Укажите параметры кластера в команде создания (в примере приведены не все параметры):

      {% cut "Для нешардированного кластера" %}

      
      ```bash
      {{ yc-mdb-mg }} cluster create \
        --name <имя_кластера> \
        --environment=<окружение> \
        --network-name <имя_сети> \
        --security-group-ids <идентификаторы_групп_безопасности> \ 
        --host zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети>,`
              `assign-public-ip=<разрешить_публичный_доступ_к_хосту>,`
              `hidden=<скрыть_хост>,`
              `secondary-delay-secs=<отставание_реплики_в_секундах>,`
              `priority=<приоритет_хоста> \
        --mongod-resource-preset <класс_хоста> \
        --user name=<имя_пользователя>,password=<пароль_пользователя> \
        --database name=<имя_БД> \
        --mongod-disk-type <network-hdd|network-ssd|network-ssd-nonreplicated|local-ssd> \
        --mongod-disk-size <размер_хранилища_ГБ> \
        --disk-encryption-key-id <идентификатор_ключа_KMS> \
        --performance-diagnostics=<включить_диагностику> \
        --deletion-protection
      ```


      {% endcut %}

      {% cut "Для кластера со стандартным шардированием" %}

      
      ```bash
      {{ yc-mdb-mg }} cluster create \
        --name <имя_кластера> \
        --environment=<окружение> \
        --mongodb-version <версия_Yandex_StoreDoc> \          
        --network-name <имя_сети> \
        --security-group-ids <идентификаторы_групп_безопасности> \      
        --user name=<имя_пользователя>,password=<пароль_пользователя> \
        --database name=<имя_БД> \
        --mongod-resource-preset <класс_хоста> \
        --mongod-disk-type <network-hdd|network-ssd|network-ssd-nonreplicated|local-ssd> \
        --mongod-disk-size <размер_хранилища_ГБ> \
        --host type=mongod,`
              `zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети>,`
              `hidden=<скрыть_хост>,`
              `secondary-delay-secs=<отставание_реплики_в_секундах>,`
              `priority=<приоритет_хоста> \
        --mongoinfra-resource-preset <класс_хоста> \
        --mongoinfra-disk-type <network-hdd|network-ssd> \
        --mongoinfra-disk-size <размер_хранилища_ГБ> \
        --host type=mongoinfra,`
              `zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети>,`
              `assign-public-ip=<разрешить_публичный_доступ_к_хосту> \
        --disk-encryption-key-id <идентификатор_ключа_KMS> \
        --performance-diagnostics=<включить_диагностику> \
        --deletion-protection
      ```


      {% endcut %}

      {% cut "Для кластера с расширенным шардированием" %}

      
      ```bash
      {{ yc-mdb-mg }} cluster create \
        --name <имя_кластера> \
        --environment=<окружение> \
        --mongodb-version <версия_Yandex_StoreDoc> \          
        --network-name <имя_сети> \
        --security-group-ids <идентификаторы_групп_безопасности> \      
        --user name=<имя_пользователя>,password=<пароль_пользователя> \
        --database name=<имя_БД> \
        --mongod-resource-preset <класс_хоста> \
        --mongod-disk-type <network-hdd|network-ssd|network-ssd-nonreplicated|local-ssd> \
        --mongod-disk-size <размер_хранилища_ГБ> \
        --host type=mongod,`
              `zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети>,`
              `hidden=<скрыть_хост>,`
              `secondary-delay-secs=<отставание_реплики_в_секундах>,`
              `priority=<приоритет_хоста> \
        --mongos-resource-preset <класс_хоста> \
        --mongos-disk-type <network-hdd|network-ssd> \
        --mongos-disk-size <размер_хранилища_ГБ> \
        --host type=mongos,`
              `zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети>,`
              `assign-public-ip=<разрешить_публичный_доступ_к_хосту> \
        --mongocfg-resource-preset <класс_хоста> \
        --mongocfg-disk-type <network-hdd|network-ssd> \
        --mongocfg-disk-size <размер_хранилища_ГБ> \
        --host type=mongocfg,`
              `zone-id=<зона_доступности>,`
              `subnet-id=<идентификатор_подсети> \
        --disk-encryption-key-id <идентификатор_ключа_KMS> \
        --performance-diagnostics=<включить_диагностику> \
        --deletion-protection
      ```


      {% endcut %}

      Где:

      * `--environment` — окружение: `prestable` или `production`.

      
      * `--security-group-ids` — список идентификаторов групп безопасности.
      * `--database name` — имя базы данных.
        
        {% note info %}

        {% include [db-name-limits](../../_includes/mdb/mmg/note-info-db-name-limits.md) %}

        {% endnote %}

      * `--host` — параметры хоста:
        
        * `type` — тип хоста: `mongod`, `mongoinfra`, `mongos` или `mongocfg`. По умолчанию хост имеет тип `mongod`.
        * `zone-id` — [зона доступности](../../overview/concepts/geo-scope.md).

          {% include [list-zones-yc](../../_includes/list-zones-yc.md) %}

        * `subnet-id` — [идентификатор подсети](../../vpc/concepts/network.md#subnet). Указывается, если в выбранной зоне доступности создано больше одной подсети.
        * `assign-public-ip` — доступность хоста из интернета по публичному IP-адресу: `true` или `false`.
        * `hidden` — скрытие хоста: `true` или `false`. Если хост скрыт, он будет доступен для чтения только для прямых подключений (например, чтобы делать с него резервные копии, не добавляя нагрузку на кластер).
        * `secondary-delay-secs` — отставание вторичной реплики от мастера в секундах. Может быть полезно для восстановления данных в случае ошибочных операций. Параметр можно указать только для скрытого хоста.

           {% include [mmg-replica-delay](../../_includes/mdb/mmg/replica-delay-values-console.md) %}

           {% include [delayed-replica-log-size](../../_includes/mdb/mmg/delayed-replica-log-size.md) %}

        * `priority` — [приоритет назначения хоста мастером](../concepts/replication.md#master-failover). Для скрытого хоста параметр не указывается.

          {% note info %}

          Параметры `hidden`, `secondary-delay-secs` и `priority` используются только для хостов `MONGOD`.

          {% endnote %}

      * `--mongod-resource-preset` — класс хостов `MONGOD`.
      * `--mongoinfra-resource-preset`, `--mongos-resource-preset`, `--mongocfg-resource-preset` — классы хостов `MONGOINFRA`, `MONGOS`, `MONGOCFG` соответственно (только для шардированных кластеров).
      * `--mongod-disk-type` — тип диска хостов `MONGOD`.
      * `--mongoinfra-disk-type`, `--mongos-disk-type`, `--mongocfg-disk-type` — типы дисков хостов `MONGOINFRA`, `MONGOS`, `MONGOCFG` соответственно (только для шардированных кластеров).
      * `--disk-encryption-key-id` — шифрование диска [пользовательским ключом KMS](../../kms/concepts/key.md).

         Подробнее о шифровании дисков читайте в разделе [Хранилище](../concepts/storage.md#disk-encryption).


      * `--performance-diagnostics` — включить диагностику производительности кластера: `true` или `false`.
      
      * {% include [Deletion protection](../../_includes/mdb/cli/deletion-protection.md) %}

        {% include [deletion-protection-cluster](../../_includes/mdb/mmg/deletion-protection-cluster.md) %}

        {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

      Чтобы настроить время [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров), передайте нужное значение в параметре `--maintenance-window` при создании кластера:

      ```bash
      {{ yc-mdb-mg }} cluster create \
         ...
         --maintenance-window type=<тип_технического_обслуживания>,`
                             `day=<день_недели>,`
                             `hour=<порядковый_номер_часового_интервала> \
         ...
      ```

      Где `type` — тип технического обслуживания:

      {% include [maintenance-window](../../_includes/mdb/cli/maintenance-window-description.md) %}

      Чтобы настроить [автоматическое увеличение](../concepts/storage.md#auto-rescale) размера хранилища, укажите параметр `--disk-size-autoscaling`:

      ```bash
      {{ yc-mdb-mg }} cluster create \
         ...
         --disk-size-autoscaling <тип_хоста>-planned-usage-threshold=<процент_для_планового_увеличения>,`
                                `<тип_хоста>-emergency-usage-threshold=<процент_для_незамедлительного_увеличения>,`
                                `<тип_хоста>-disk-size-limit=<максимальный_размер_хранилища_в_гигабайтах> \
         ...
      ```

      Где:

      * `<тип_хоста>` — [тип хоста](../concepts/host-roles.md), хранилище которого вы хотите настроить. Доступные значения: `mongod`, `mongocfg`, `mongos`, `mongoinfra`.

      * `<тип_хоста>-planned-usage-threshold` — процент заполнения хранилища, при котором хранилище будет увеличено в следующее [окно обслуживания](../concepts/maintenance.md#maintenance-window).

        Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

        Если вы задали этот параметр, задайте настройки времени технического обслуживания.

      * `<тип_хоста>-emergency-usage-threshold` — процент заполнения хранилища, при котором хранилище будет увеличено немедленно.

        Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

        {% note info %}

        Если заданы оба параметра, процент для планового увеличения должен быть меньше, чем процент для незамедлительного увеличения.

        {% endnote %}

      * `<тип_хоста>-disk-size-limit` — максимальный размер хранилища в гигабайтах после увеличения.

      Чтобы настроить автоматическую перепаковку, передайте параметр `--autocompact` со значением `true` и укажите параметры перепаковки:

      ```bash
      {{ yc-mdb-mg }} cluster create \
        ...
        --autocompact=<разрешить_автоматическую_перепаковку> \
        --autocompact-bloat-percent <минимальный_процент_раздувания_коллекции> \
        --autocompact-target-free-space <минимальный_объем_освобождаемого_дискового_пространства_в_МБ> \
        --autocompact-compaction-type <настройки_перепаковки_хоста-мастера> \
        ...
      ```

      Где:

      {% include [Автоматическая перепаковка](../../_includes/mdb/mmg/autocompact-cli.md) %}
    

- {{ TF }} {#tf}

  {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../_includes/terraform-install.md) %}

  Чтобы создать кластер {{ mmg-name }}:

  1. Опишите в конфигурационном файле параметры ресурсов, которые необходимо создать:

     * Кластер базы данных — описание кластера и его хостов.

     * {% include [Terraform network description](../../_includes/mdb/terraform/network.md) %}

     * {% include [Terraform subnet description](../../_includes/mdb/terraform/subnet.md) %}

     Пример структуры конфигурационного файла:

     {% cut "Для нешардированного кластера" %}

     ```hcl
     resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
       name                = "<имя_кластера>"
       environment         = "<окружение>"
       network_id          = yandex_vpc_network.<имя_сети>.id
       security_group_ids  = [ "<список_идентификаторов_групп_безопасности>" ]
       deletion_protection = <защитить_кластер_от_удаления>

       cluster_config {
         version = "<версия_Yandex_StoreDoc>"
       }

       resources_mongod {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongod"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         assign_public_ip = <разрешить_публичный_доступ_к_хосту>
         host_parameters {
           hidden               = <скрыть_хост>
           secondary_delay_secs = <отставание_реплики_в_секундах>
           priority             = <приоритет_хоста>
         }
       }

       resources_mongoinfra {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongoinfra"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         assign_public_ip = <разрешить_публичный_доступ_к_хосту>
       }
     }

     resource "yandex_mdb_mongodb_database" "<имя_БД>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_БД>"
       deletion_protection = <защитить_БД_от_удаления>
     }

     resource "yandex_mdb_mongodb_user" "<имя_пользователя>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_пользователя>"
       password            = "<пароль>"
       deletion_protection = <защитить_пользователя_от_удаления>
       permission {
         database_name = "<имя_БД>"
         roles         = [ "<список_ролей_пользователя>" ]
       }
       depends_on = [
         yandex_mdb_mongodb_database.<имя_БД>
       ]
     }

     resource "yandex_vpc_network" "<имя_сети>" { name = "<имя_сети>" }

     resource "yandex_vpc_subnet" "<имя_подсети>" {
       name           = "<имя_подсети>"
       zone           = "<зона_доступности>"
       network_id     = yandex_vpc_network.<имя_сети>.id
       v4_cidr_blocks = ["<диапазон>"]
     }
     ```

     {% endcut %}

     {% cut "Для кластера со стандартным шардированием" %}

     ```hcl
     resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
       name                = "<имя_кластера>"
       environment         = "<окружение>"
       network_id          = yandex_vpc_network.<имя_сети>.id
       security_group_ids  = [ "<список_идентификаторов_групп_безопасности>" ]
       deletion_protection = <защитить_кластер_от_удаления>

       cluster_config {
         version = "<версия_Yandex_StoreDoc>"
       }

       resources_mongod {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongod"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         host_parameters {
           hidden               = <скрыть_хост>
           secondary_delay_secs = <отставание_реплики_в_секундах>
           priority             = <приоритет_хоста>
         }
       }

       resources_mongoinfra {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongoinfra"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         assign_public_ip = <разрешить_публичный_доступ_к_хосту>
       }
     }

     resource "yandex_mdb_mongodb_database" "<имя_БД>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_БД>"
       deletion_protection = <защитить_БД_от_удаления>
     }

     resource "yandex_mdb_mongodb_user" "<имя_пользователя>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_пользователя>"
       password            = "<пароль>"
       deletion_protection = <защитить_пользователя_от_удаления>
       permission {
         database_name = "<имя_БД>"
         roles         = [ "<список_ролей_пользователя>" ]
       }
       depends_on = [
         yandex_mdb_mongodb_database.<имя_БД>
       ]
     }

     resource "yandex_vpc_network" "<имя_сети>" { name = "<имя_сети>" }

     resource "yandex_vpc_subnet" "<имя_подсети>" {
       name           = "<имя_подсети>"
       zone           = "<зона_доступности>"
       network_id     = yandex_vpc_network.<имя_сети>.id
       v4_cidr_blocks = ["<диапазон>"]
     }
     ```

     {% endcut %}

     {% cut "Для кластера с расширенным шардированием" %}

     ```hcl
     resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
       name                = "<имя_кластера>"
       environment         = "<окружение>"
       network_id          = yandex_vpc_network.<имя_сети>.id
       security_group_ids  = [ "<список_идентификаторов_групп_безопасности>" ]
       deletion_protection = <защитить_кластер_от_удаления>

       cluster_config {
         version = "<версия_Yandex_StoreDoc>"
       }

       resources_mongod {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongod"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         host_parameters {
           hidden               = <скрыть_хост>
           secondary_delay_secs = <отставание_реплики_в_секундах>
           priority             = <приоритет_хоста>
         }
       }

       resources_mongos {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongos"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
         assign_public_ip = <разрешить_публичный_доступ_к_хосту>
       }

       resources_mongocfg {
         resource_preset_id = "<класс_хоста>"
         disk_type_id       = "<тип_диска>"
         disk_size          = <размер_хранилища_ГБ>
       }

       host {
         type             = "mongocfg"
         zone_id          = "<зона_доступности>"
         subnet_id        = yandex_vpc_subnet.<имя_подсети>.id
       }
     }

     resource "yandex_mdb_mongodb_database" "<имя_БД>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_БД>"
       deletion_protection = <защитить_БД_от_удаления>
     }

     resource "yandex_mdb_mongodb_user" "<имя_пользователя>" {
       cluster_id          = yandex_mdb_mongodb_cluster.<имя_кластера>.id
       name                = "<имя_пользователя>"
       password            = "<пароль>"
       deletion_protection = <защитить_пользователя_от_удаления>
       permission {
         database_name = "<имя_БД>"
         roles         = [ "<список_ролей_пользователя>" ]
       }
       depends_on = [
         yandex_mdb_mongodb_database.<имя_БД>
       ]
     }

     resource "yandex_vpc_network" "<имя_сети>" { name = "<имя_сети>" }

     resource "yandex_vpc_subnet" "<имя_подсети>" {
       name           = "<имя_подсети>"
       zone           = "<зона_доступности>"
       network_id     = yandex_vpc_network.<имя_сети>.id
       v4_cidr_blocks = ["<диапазон>"]
     }
     ```

     {% endcut %}

     Где:

     * `environment` — окружение: `PRESTABLE` или `PRODUCTION`.
     * `host` — параметры хоста:
       
       * `zone_id` — зона доступности.

          {% include [list-zones-yc](../../_includes/list-zones-yc.md) %}

       * `subnet_id` — идентификатор подсети в выбранной зоне доступности.
       * `assign_public_ip` — публичный доступ к хосту: `true` или `false`.
       * `host_parameters` — дополнительные параметры хоста:

         * `hidden` — скрытие хоста: `true` или `false`. Если хост скрыт, он будет доступен для чтения только для прямых подключений (например, чтобы делать с него резервные копии, не добавляя нагрузку на кластер).
         * `secondary_delay_secs` — отставание вторичной реплики от мастера в секундах. Может быть полезно для восстановления данных в случае ошибочных операций. Параметр можно указать только для скрытого хоста.

           {% include [mmg-replica-delay](../../_includes/mdb/mmg/replica-delay-values-console.md) %}

           {% include [delayed-replica-log-size](../../_includes/mdb/mmg/delayed-replica-log-size.md) %}

         * `priority` — [приоритет назначения хоста мастером](../concepts/replication.md#master-failover). Для скрытого хоста параметр не указывается.

        {% note info %}

        Параметры `hidden`, `secondary_delay_secs` и `priority` используются только для хостов `MONGOD`.

        {% endnote %}
     
     * `deletion_protection` — защита кластера от непреднамеренного удаления: `true` или `false`.

        После включения защиты от удаления кластера она также применяется ко всем новым базам данных и пользователям, для которых защита от удаления не задана явно. Если для базы данных или пользователя задано собственное значение настройки защиты от удаления, оно имеет приоритет над значением настройки кластера.

        Настроить защиту от удаления для базы данных можно в ресурсе `yandex_mdb_mongodb_database`, а для пользователя — в ресурсе `yandex_mdb_mongodb_user`.

        {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

     * `version` — версия {{ SD }}: {{ versions.tf.str }}.

     {% include [db-name-limits](../../_includes/mdb/mmg/note-info-db-name-limits.md) %}

     {% include [Maintenance window](../../_includes/mdb/mmg/terraform/maintenance-window.md) %}

     Чтобы зашифровать диск [пользовательским ключом KMS](../../kms/concepts/key.md), добавьте параметр `disk_encryption_key_id`:

       ```hcl
       resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
         ...
         disk_encryption_key_id = <идентификатор_ключа_KMS>
         ...
       }
       ```

       Подробнее о шифровании дисков читайте в разделе [Хранилище](../concepts/storage.md#disk-encryption).

     Чтобы настроить [автоматическое увеличение](../concepts/storage.md#auto-rescale) размера хранилища, добавьте к описанию кластера блок с настройками для нужного типа хостов:
     
     Тип хоста | Название блока
     --- | ---
     `MONGOD` | `disk_size_autoscaling_mongod`
     `MONGOINFRA` | `disk_size_autoscaling_mongoinfra`
     `MONGOS` | `disk_size_autoscaling_mongos`
     `MONGOCFG` | `disk_size_autoscaling_mongocfg`

     Вы можете указать один или несколько блоков.

       Пример:

       ```hcl
       resource "yandex_mdb_mongodb_cluster" "<имя_кластера>" {
         ...
         disk_size_autoscaling_mongod {
           planned_usage_threshold   = "<процент_для_планового_увеличения>"
           emergency_usage_threshold = "<процент_для_незамедлительного_увеличения>"
           disk_size_limit           = "<максимальный_размер_хранилища_в_гигабайтах>"
         }
         ...
       }
       ```

       Где:

       * `planned_usage_threshold` (опционально) — процент заполнения хранилища, при котором хранилище будет увеличено в следующее [окно обслуживания](../concepts/maintenance.md#maintenance-window).

         Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

         Если вы задали этот параметр, задайте настройки времени технического обслуживания.

       * `emergency_usage_threshold` (опционально) — процент заполнения хранилища, при котором хранилище будет увеличено немедленно.

         Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

         {% note info %}

         Если заданы оба параметра, процент для планового увеличения должен быть меньше, чем процент для незамедлительного увеличения.

         {% endnote %}

       * `disk_size_limit` — максимальный размер хранилища в гигабайтах после увеличения.

     Более подробную информацию о ресурсах, которые вы можете создать с помощью {{ TF }}, читайте в [документации провайдера]({{ tf-provider-mmg }}).

  1. Проверьте корректность настроек.

      {% include [terraform-validate](../../_includes/mdb/terraform/validate.md) %}

  1. Создайте кластер.

      {% include [terraform-apply](../../_includes/mdb/terraform/apply.md) %}

      После этого в указанном каталоге будут созданы все требуемые ресурсы, а в терминале отобразятся [FQDN хостов](../concepts/network.md#hostname). Проверить появление ресурсов и их настройки можно в [консоли управления]({{ link-console-main }}).

      {% include [Terraform timeouts](../../_includes/mdb/mmg/terraform/timeouts.md) %}


- REST API {#api}

    1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        {% cut "Для нешардированного кластера" %}

        
        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "networkId": "<идентификатор_сети>",
          "securityGroupIds": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletionProtection": <защитить_кластер_от_удаления>,
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "configSpec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backupWindowStart":  {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },  
            "backupRetainPeriodDays": "<время_хранения_резервных_копий_в_днях>",
            "performanceDiagnostics": {
              "profilingEnabled": <включить_профилировщик>
            },
            "autocompactConfig": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "targetFreeSpace": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloatPercent": <минимальный_процент_раздувания_коллекции>,
              "compactionType": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "databaseSpecs": [
            {
              "name": "<имя_БД>",
              "deletionProtection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "userSpecs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "databaseName": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletionProtection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "hostSpecs": [
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "assignPublicIp": <разрешить_публичный_доступ_к_хосту>,
              "type": "MONGOD",
              "hidden": <скрыть_хост>,
              "secondaryDelaySecs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_2> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        {% cut "Для кластера со стандартным шардированием" %}

        
        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "networkId": "<идентификатор_сети>",
          "securityGroupIds": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletionProtection": <защитить_кластер_от_удаления>,
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "configSpec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongoinfra": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backupWindowStart":  {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },  
            "backupRetainPeriodDays": "<время_хранения_резервных_копий_в_днях>",
            "performanceDiagnostics": {
              "profilingEnabled": <включить_профилировщик>
            },
            "autocompactConfig": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "targetFreeSpace": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloatPercent": <минимальный_процент_раздувания_коллекции>,
              "compactionType": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "databaseSpecs": [
            {
              "name": "<имя_БД>",
              "deletionProtection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "userSpecs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "databaseName": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletionProtection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "hostSpecs": [
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "type": "MONGOD",
              "shardName": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondaryDelaySecs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "type": "MONGOINFRA",
              "assignPublicIp": <разрешить_публичный_доступ_к_хосту>,
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_3> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        {% cut "Для кластера с расширенным шардированием" %}

        
        ```json
        {
          "folderId": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "networkId": "<идентификатор_сети>",
          "securityGroupIds": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletionProtection": <защитить_кластер_от_удаления>,
          "maintenanceWindow": {
            "weeklyMaintenanceWindow": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "configSpec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongos": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongocfg": {
                "resources": {
                  "resourcePresetId": "<класс_хоста>",
                  "diskSize": "<размер_хранилища_в_байтах>",
                  "diskTypeId": "<тип_диска>"
                },
                "diskSizeAutoscaling": {
                  "plannedUsageThreshold": "<процент_для_планового_увеличения>",
                  "emergencyUsageThreshold": "<процент_для_незамедлительного_увеличения>",
                  "diskSizeLimit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backupWindowStart":  {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },  
            "backupRetainPeriodDays": "<время_хранения_резервных_копий_в_днях>",
            "performanceDiagnostics": {
              "profilingEnabled": <включить_профилировщик>
            },
            "autocompactConfig": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "targetFreeSpace": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloatPercent": <минимальный_процент_раздувания_коллекции>,
              "compactionType": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "databaseSpecs": [
            {
              "name": "<имя_БД>",
              "deletionProtection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "userSpecs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "databaseName": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletionProtection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "hostSpecs": [
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "type": "MONGOD",
              "shardName": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondaryDelaySecs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "type": "MONGOS",
              "assignPublicIp": <разрешить_публичный_доступ_к_хосту>,
              "tags": "<метки_хоста>"
            },
            {
              "zoneId": "<зона_доступности>",
              "subnetId": "<идентификатор_подсети>",
              "type": "MONGOCFG",
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_4> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        Где:

        * `folderId` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `environment` — окружение кластера: `PRODUCTION` или `PRESTABLE`.
        * `networkId` — идентификатор [сети](../../vpc/concepts/network.md#network), в которой будет размещен кластер.

        
        * `securityGroupIds` — идентификаторы [групп безопасности](../concepts/network.md#security-groups).


        * `deletionProtection` — защита кластера от непреднамеренного удаления: `true` или `false`.

          {% include [deletion-protection-cluster](../../_includes/mdb/mmg/deletion-protection-cluster.md) %}

          {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `maintenanceWindow` — настройки времени [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). В `maintenanceWindow` передайте один из двух параметров:

          * `anytime` — техническое обслуживание происходит в любое время.
          * `weeklyMaintenanceWindow` — техническое обслуживание происходит раз в неделю, в указанное время:

            * `day` — день недели в формате `DDD`: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
            * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

              > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        * `configSpec` — настройки кластера:

            * `version` — версия {{ SD }}: 5.0, 6.0 или 7.0.
            * `mongod`, `mongoinfra`, `mongos`, `mongocfg` — [типы хостов](../concepts/host-roles.md).

              * `resources` — ресурсы кластера:

                * `resourcePresetId` — [класс хостов](../concepts/instance-types.md).
                * `diskSize` — размер диска в байтах.
                * `diskTypeId` — [тип диска](../concepts/storage.md).

              * `diskSizeAutoscaling` — параметры [автоматического увеличения](../concepts/storage.md#auto-rescale) размера хранилища:

                * `plannedUsageThreshold` — процент заполнения хранилища, при котором хранилище будет увеличено в следующее [окно обслуживания](../concepts/maintenance.md#maintenance-window).

                  Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

                  Если вы задали этот параметр, задайте настройки времени технического обслуживания.

                * `emergencyUsageThreshold` — процент заполнения хранилища, при котором хранилище будет увеличено немедленно.

                  Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

                  {% note info %}

                  Если заданы оба параметра, процент для планового увеличения должен быть меньше, чем процент для незамедлительного увеличения.

                  {% endnote %}

                * `diskSizeLimit` — максимальный размер хранилища в гигабайтах после увеличения.

            * `backupWindowStart` — настройки окна [резервного копирования](../concepts/backup.md).

              В параметре укажите время, когда начинать резервное копирование:

              * `hours` — от `0` до `23` часов.
              * `minutes` — от `0` до `59` минут.
              * `seconds` — от `0` до `59` секунд.
              * `nanos` — от `0` до `999999999` наносекунд.

            * `backupRetainPeriodDays` — время хранения резервных копий в днях.

            * `performanceDiagnostics` — настройки для [сбора статистики](performance-diagnostics.md#activate-stats-collector):
              
              * `profilingEnabled` — включение [профилировщика](tools.md#explore-profiler): `true` или `false`.

            * `autocompactConfig` — настройки автоматической перепаковки:
          
              {% include [Автоматическая перепаковка](../../_includes/mdb/mmg/autocompact-rest.md) %}

        * `databaseSpecs` — настройки баз данных в виде массива элементов. Каждый элемент соответствует отдельной БД и имеет следующую структуру:

          * `name` — имя базы данных.
          
            {% include [db-name-limits](../../_includes/mdb/mmg/note-info-db-name-limits.md) %}
          
          * `deletionProtection` — защита базы данных от непреднамеренного удаления: `true` или `false`. По умолчанию значение не задано, и для базы данных используется значение соответствующей настройки кластера. Если защита включена (`true`), удалить базу данных нельзя.

        * `userSpecs` — настройки пользователей в виде массива элементов. Каждый элемент соответствует отдельному пользователю и имеет следующую структуру:

          * `name` — имя пользователя.
          * `password` — пароль пользователя.
          * `permissions` — настройки разрешений пользователя:

            * `databaseName` — имя базы данных, к которой пользователь получает доступ.
            * `roles` — массив ролей пользователя. Каждая роль представлена в виде отдельной строки в массиве. Список доступных значений приведен в разделе [Пользователи и роли](../concepts/users-and-roles.md).

            Для каждой базы данных добавьте отдельный элемент с настройками разрешений в массив `permissions`.
          
          * `deletionProtection` — защита пользователя от непреднамеренного удаления: `true` или `false`. По умолчанию значение не задано, и для пользователя используется значение соответствующей настройки кластера. Если защита включена (`true`), удалить пользователя нельзя.

        * `hostSpecs` — настройки хостов кластера в виде массива элементов. Каждый элемент соответствует отдельному хосту и имеет следующую структуру:

          
          * `zoneId` — [зона доступности](../../overview/concepts/geo-scope.md).
          * `subnetId` — [идентификатор подсети](../../vpc/concepts/network.md#subnet).
          * `assignPublicIp` — доступность хоста из интернета по публичному IP-адресу: `true` или `false`.
          * `type`— тип хоста в шардированном кластере: `MONGOD`, `MONGOINFRA`, `MONGOS` или `MONGOCFG`.
          * `tags`— метки хоста.
          * `shardName` — имя шарда в шардированном кластере (только для хостов `MONGOD`).
          * `hidden` — скрытие хоста: `true` или `false`. Если хост скрыт, он будет доступен для чтения только для прямых подключений (например, чтобы делать с него резервные копии, не добавляя нагрузку на кластер).
          * `secondaryDelaySecs` — отставание вторичной реплики от мастера в секундах. Может быть полезно для восстановления данных в случае ошибочных операций.

            {% include [mmg-replica-delay](../../_includes/mdb/mmg/replica-delay-values-console.md) %}

            {% include [delayed-replica-log-size](../../_includes/mdb/mmg/delayed-replica-log-size.md) %}

          * `priority` — [приоритет назначения хоста мастером](../concepts/replication.md#master-failover). Для скрытого хоста параметр не указывается.

          {% note info %}

          Параметры `shardName`, `hidden`, `secondaryDelaySecs` и `priority` используются только для хостов `MONGOD`.

          {% endnote %}


  1. Воспользуйтесь методом [Cluster.Create](../api-ref/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.rest.tool }}:

      ```bash
      curl \
          --request POST \
          --header "Authorization: Bearer $IAM_TOKEN" \
          --header "Content-Type: application/json" \
          --url 'https://{{ api-host-mdb }}/managed-mongodb/v1/clusters' \
          --data "@body.json"
      ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/Cluster/create.md#yandex.cloud.operation.Operation).

- gRPC API {#grpc-api}

  1. [Получите IAM-токен для аутентификации в API](../api-ref/authentication.md) и поместите токен в переменную среды окружения:

      {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

  1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}
  1. Создайте файл `body.json` и добавьте в него следующее содержимое:

        {% cut "Для нешардированного кластера" %}

        
        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "network_id": "<идентификатор_сети>",
          "security_group_ids": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletion_protection": <защитить_кластер_от_удаления>,
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "config_spec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backup_window_start": {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },
            "backup_retain_period_days": "<время_хранения_резервных_копий_в_днях>",
            "performance_diagnostics": {
              "profiling_enabled": <включить_профилировщик>
            },
            "autocompact_config": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "target_free_space": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloat_percent": <минимальный_процент_раздувания_коллекции>,
              "compaction_type": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "database_specs": [
            {
              "name": "<имя_БД>",
              "deletion_protection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "user_specs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "database_name": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletion_protection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "host_specs": [
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "assign_public_ip": <разрешить_публичный_доступ_к_хосту>,
              "type": "MONGOD",
              "hidden": <скрыть_хост>,
              "secondary_delay_secs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_2> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        {% cut "Для кластера со стандартным шардированием" %}

        
        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "network_id": "<идентификатор_сети>",
          "security_group_ids": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletion_protection": <защитить_кластер_от_удаления>,
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "config_spec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongoinfra": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backup_window_start": {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },
            "backup_retain_period_days": "<время_хранения_резервных_копий_в_днях>",
            "performance_diagnostics": {
              "profiling_enabled": <включить_профилировщик>
            },
            "autocompact_config": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "target_free_space": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloat_percent": <минимальный_процент_раздувания_коллекции>,
              "compaction_type": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "database_specs": [
            {
              "name": "<имя_БД>",
              "deletion_protection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "user_specs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "database_name": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletion_protection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "host_specs": [
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "type": "MONGOD",
              "shard_name": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondary_delay_secs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "type": "MONGOINFRA",
              "assign_public_ip": <разрешить_публичный_доступ_к_хосту>,
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_3> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        {% cut "Для кластера с расширенным шардированием" %}

        
        ```json
        {
          "folder_id": "<идентификатор_каталога>",
          "name": "<имя_кластера>",
          "environment": "<окружение>",
          "network_id": "<идентификатор_сети>",
          "security_group_ids": [
            "<идентификатор_группы_безопасности_1>",
            "<идентификатор_группы_безопасности_2>",
            ...
            "<идентификатор_группы_безопасности_N>"
          ],
          "deletion_protection": <защитить_кластер_от_удаления>,
          "maintenance_window": {
            "weekly_maintenance_window": {
              "day": "<день_недели>",
              "hour": "<порядковый_номер_часового_интервала>"
            }
          },
          "config_spec": {
            "version": "<версия_Yandex_StoreDoc>",
            "mongodb": {
              "mongod": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongos": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              },
              "mongocfg": {
                "resources": {
                  "resource_preset_id": "<класс_хоста>",
                  "disk_size": "<размер_хранилища_в_байтах>",
                  "disk_type_id": "<тип_диска>"
                },
                "disk_size_autoscaling": {
                  "planned_usage_threshold": "<процент_для_планового_увеличения>",
                  "emergency_usage_threshold": "<процент_для_незамедлительного_увеличения>",
                  "disk_size_limit": "<максимальный_размер_хранилища_в_гигабайтах>"
                }
              }
            },
            "backup_window_start": {
              "hours": "<часы>",
              "minutes": "<минуты>",
              "seconds": "<секунды>",
              "nanos": "<наносекунды>"
            },
            "backup_retain_period_days": "<время_хранения_резервных_копий_в_днях>",
            "performance_diagnostics": {
              "profiling_enabled": <включить_профилировщик>
            },
            "autocompact_config": {
              "enabled": <разрешить_автоматическую_перепаковку>,
              "target_free_space": "<минимальный_объем_освобождаемого_дискового_пространства_в_МБ>",
              "bloat_percent": <минимальный_процент_раздувания_коллекции>,
              "compaction_type": "<настройки_перепаковки_хоста-мастера>"
            }
          },
          "database_specs": [
            {
              "name": "<имя_БД>",
              "deletion_protection": <защитить_БД_от_удаления>
            },
            { <аналогичный_набор_настроек_для_БД_2> },
            { ... },
            { <аналогичный_набор_настроек_для_БД_N> }
          ],
          "user_specs": [
            {
              "name": "<имя_пользователя>",
              "password": "<пароль_пользователя>",
              "permissions": [
                {
                  "database_name": "<имя_БД>",
                  "roles": [
                    "<роль_1>", "<роль_2>", ..., "<роль_N>"
                  ]
                }
              ],
              "deletion_protection": <защитить_пользователя_от_удаления>
            },
            { <аналогичный_набор_настроек_для_пользователя_2> },
            { ... },
            { <аналогичный_набор_настроек_для_пользователя_N> }
          ],
          "host_specs": [
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "type": "MONGOD",
              "shard_name": "<имя_шарда>",
              "hidden": <скрыть_хост>,
              "secondary_delay_secs": "<отставание_реплики_в_секундах>",
              "priority": "<приоритет_хоста>",
              "tags": "<метки_хоста>"
            },
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "type": "MONGOS",
              "assign_public_ip": <разрешить_публичный_доступ_к_хосту>,
              "tags": "<метки_хоста>"
            },
            {
              "zone_id": "<зона_доступности>",
              "subnet_id": "<идентификатор_подсети>",
              "type": "MONGOCFG",
              "tags": "<метки_хоста>"
            },
            { <аналогичный_набор_настроек_для_хоста_4> },
            { ... },
            { <аналогичный_набор_настроек_для_хоста_N> }
          ]
        }
        ```


        {% endcut %}

        Где:

        * `folder_id` — идентификатор каталога. Его можно запросить со [списком каталогов в облаке](../../resource-manager/operations/folder/get-id.md).
        * `name` — имя кластера.
        * `environment` — окружение кластера: `PRODUCTION` или `PRESTABLE`.
        * `network_id` — идентификатор [сети](../../vpc/concepts/network.md#network), в которой будет размещен кластер.

        
        * `security_group_ids` — идентификаторы [групп безопасности](../concepts/network.md#security-groups).


        * `deletion_protection` — защита кластера от непреднамеренного удаления: `true` или `false`.

          {% include [deletion-protection-cluster](../../_includes/mdb/mmg/deletion-protection-cluster.md) %}

          {% include [Ограничения защиты от удаления кластера](../../_includes/mdb/deletion-protection-limits-data.md) %}

        * `maintenance_window` — настройки времени [технического обслуживания](../concepts/maintenance.md) (в т. ч. для выключенных кластеров). В `maintenance_window` передайте один из двух параметров:

          * `anytime` — техническое обслуживание происходит в любое время.
          * `weekly_maintenance_window` — техническое обслуживание происходит раз в неделю, в указанное время:

            * `day` — день недели в формате `DDD`: `MON`, `TUE`, `WED`, `THU`, `FRI`, `SAT` или `SUN`.
            * `hour` — порядковый номер часового интервала по UTC: от `1` до `24`.

              > Например, `1` соответствует интервалу с `00:00` до `01:00`, `5` — с `04:00` до `05:00`.

        * `config_spec` — настройки кластера:

            * `version` — версия {{ SD }}: 5.0, 6.0 или 7.0.
            
            * `mongod`, `mongoinfra`, `mongos`, `mongocfg` — [типы хостов](../concepts/host-roles.md).

              * `resources` — ресурсы кластера:

                * `resource_preset_id` — [класс хостов](../concepts/instance-types.md).
                * `disk_size` — размер диска в байтах.
                * `disk_type_id` — [тип диска](../concepts/storage.md).

              * `disk_size_autoscaling` — параметры [автоматического увеличения](../concepts/storage.md#auto-rescale) размера хранилища:

                * `planned_usage_threshold` — процент заполнения хранилища, при котором хранилище будет увеличено в следующее [окно обслуживания](../concepts/maintenance.md#maintenance-window).

                  Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

                  Если вы задали этот параметр, задайте настройки времени технического обслуживания.

                * `emergency_usage_threshold` — процент заполнения хранилища, при котором хранилище будет увеличено немедленно.

                  Значение задается в процентах от `0` до `100`. По умолчанию — `0` (автоматическое расширение отключено).

                  {% note info %}

                  Если заданы оба параметра, процент для планового увеличения должен быть меньше, чем процент для незамедлительного увеличения.

                  {% endnote %}

                * `disk_size_limit` — максимальный размер хранилища в гигабайтах после увеличения.

            * `backup_window_start` — настройки окна [резервного копирования](../concepts/backup.md).

              В параметре укажите время, когда начинать резервное копирование:

              * `hours` — от `0` до `23` часов.
              * `minutes` — от `0` до `59` минут.
              * `seconds` — от `0` до `59` секунд.
              * `nanos` — от `0` до `999999999` наносекунд.

            * `backup_retain_period_days` — время хранения резервных копий в днях.

            * `performance_diagnostics` — настройки для [сбора статистики](performance-diagnostics.md#activate-stats-collector):
              
              * `profiling_enabled` — включение [профилировщика](tools.md#explore-profiler): `true` или `false`.
            
            * `autocompact_config` — настройки автоматической перепаковки:
          
              {% include [Автоматическая перепаковка](../../_includes/mdb/mmg/autocompact-grpc.md) %}

        * `database_specs` — настройки баз данных в виде массива элементов. Каждый элемент соответствует отдельной БД  и имеет следующую структуру:
          
          * `name` — имя базы данных.

            {% include [db-name-limits](../../_includes/mdb/mmg/note-info-db-name-limits.md) %}

          * `deletion_protection` — защита базы данных от непреднамеренного удаления: `true` или `false`. По умолчанию значение не задано, и для базы данных используется значение соответствующей настройки кластера. Если защита включена (`true`), удалить базу данных нельзя.

        * `user_specs` — настройки пользователей в виде массива элементов. Каждый элемент соответствует отдельному пользователю и имеет следующую структуру:

          * `name` — имя пользователя.
          * `password` — пароль пользователя.
          * `permissions` — настройки разрешений пользователя:

            * `database_name` — имя базы данных, к которой пользователь получает доступ.
            * `roles` — массив ролей пользователя. Каждая роль представлена в виде отдельной строки в массиве. Список доступных значений приведен в разделе [Пользователи и роли](../concepts/users-and-roles.md).

            Для каждой базы данных добавьте отдельный элемент с настройками разрешений в массив `permissions`.
          
          * `deletion_protection` — защита пользователя от непреднамеренного удаления: `true` или `false`. По умолчанию значение не задано, и для пользователя используется значение соответствующей настройки кластера. Если защита включена (`true`), удалить пользователя нельзя.

        * `host_specs` — настройки хостов кластера в виде массива элементов. Каждый элемент соответствует отдельному хосту и имеет следующую структуру:

          
          * `zone_id` — [зона доступности](../../overview/concepts/geo-scope.md).
          * `subnet_id` — [идентификатор подсети](../../vpc/concepts/network.md#subnet).
          * `assign_public_ip` — доступность хоста из интернета по публичному IP-адресу: `true` или `false`.
          * `type`— тип хоста в шардированном кластере: `MONGOD`, `MONGOINFRA`, `MONGOS` или `MONGOCFG`.
          * `tags`— метки хоста.
          * `shard_name` — имя шарда в шардированном кластере.
          * `hidden` — скрытие хоста: `true` или `false`. Если хост скрыт, он будет доступен для чтения только для прямых подключений (например, чтобы делать с него резервные копии, не добавляя нагрузку на кластер).
          * `secondaryDelaySecs` — отставание вторичной реплики от мастера в секундах. Может быть полезно для восстановления данных в случае ошибочных операций.

            {% include [mmg-replica-delay](../../_includes/mdb/mmg/replica-delay-values-console.md) %}

            {% include [delayed-replica-log-size](../../_includes/mdb/mmg/delayed-replica-log-size.md) %}

          * `priority` — [приоритет назначения хоста мастером](../concepts/replication.md#master-failover). Для скрытого хоста параметр не указывается.

          {% note info %}

          Параметры `shard_name`, `hidden`, `secondaryDelaySecs` и `priority` используются только для хостов `MONGOD`.

          {% endnote %}


  1. Воспользуйтесь вызовом [ClusterService.Create](../api-ref/grpc/Cluster/create.md) и выполните запрос, например с помощью {{ api-examples.grpc.tool }}:

      ```bash
      grpcurl \
          -format json \
          -import-path ~/cloudapi/ \
          -import-path ~/cloudapi/third_party/googleapis/ \
          -proto ~/cloudapi/yandex/cloud/mdb/mongodb/v1/cluster_service.proto \
          -rpc-header "Authorization: Bearer $IAM_TOKEN" \
          -d @ \
          {{ api-host-mdb }}:{{ port-https }} \
          yandex.cloud.mdb.mongodb.v1.ClusterService.Create \
          < body.json
      ```

  1. Убедитесь, что запрос был выполнен успешно, изучив [ответ сервера](../api-ref/grpc/Cluster/create.md#yandex.cloud.operation.Operation).

{% endlist %}


{% note warning %}

Если вы указали идентификаторы групп безопасности при создании кластера, то для подключения к нему может потребоваться дополнительная [настройка групп безопасности](connect/index.md#configuring-security-groups).

{% endnote %}



## Создать копию кластера {#duplicate}

Вы можете создать кластер {{ SD }}, который будет обладать настройками созданного ранее кластера. Для этого конфигурация исходного кластера {{ SD }} импортируется в {{ TF }}. В результате вы можете либо создать идентичную копию, либо взять за основу импортированную конфигурацию и внести в нее изменения. Использовать импорт удобно, если исходный кластер {{ SD }} обладает множеством настроек и нужно создать похожий на него кластер.

Чтобы создать копию кластера {{ SD }}:

{% list tabs group=instructions %}

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../../_includes/mdb/terraform/authentication.md) %}
    1. {% include [terraform-setting](../../_includes/mdb/terraform/setting.md) %}
    1. {% include [terraform-configure-provider](../../_includes/mdb/terraform/configure-provider.md) %}

    1. В той же рабочей директории разместите файл с расширением `.tf` и содержимым:

        ```hcl
        resource "yandex_mdb_mongodb_cluster" "old" { }
        ```

    1. Запишите идентификатор первоначального кластера {{ SD }} в переменную окружения:

        ```bash
        export STOREDOC_CLUSTER_ID=<идентификатор_кластера>
        ```

        Идентификатор можно запросить вместе со [списком кластеров в каталоге](../operations/cluster-list.md#list-clusters).

    1. Импортируйте настройки первоначального кластера {{ SD }} в конфигурацию {{ TF }}:

        ```bash
        terraform import yandex_mdb_mongodb_cluster.old ${STOREDOC_CLUSTER_ID}
        ```

    1. Получите импортированную конфигурацию:

        ```bash
        terraform show
        ```

    1. Скопируйте ее из терминала и вставьте в файл с расширением `.tf`.
    1. Расположите файл в новой директории `imported-cluster`.
    1. Измените скопированную конфигурацию так, чтобы из нее можно было создать новый кластер:

        * Укажите новое имя кластера в строке `resource` и параметре `name`.
        * Удалите параметры `created_at`, `health`, `id`, `sharded` и `status`.
        * В блоках `host` удалите параметры `health` и `name`.
        * Если в блоке `maintenance_window` указано значение параметра `type = "ANYTIME"`, удалите параметр `hour`.
        * Если есть блоки `user`, удалите их. Пользователи БД добавляются с помощью отдельного ресурса `yandex_mdb_mongodb_user`.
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

    {% include [Terraform timeouts](../../_includes/mdb/mmg/terraform/timeouts.md) %}

{% endlist %}


## Примеры {#examples}

### Создание кластера с одним хостом {#creating-a-single-host-cluster}

{% list tabs group=instructions %}

- CLI {#cli}

  Создайте кластер {{ mmg-name }} с тестовыми характеристиками:

  
  * С именем `mymg`.
  * В окружении `production`.
  * В сети `{{ network-name }}`.
  * В группе безопасности с идентификатором `{{ security-group }}`.
  * С одним хостом класса `{{ host-class }}` в подсети `b0rcctk2rvtr********`, в зоне доступности `{{ region-id }}-a`.
  * С хранилищем на сетевых SSD-дисках (`{{ disk-type-example }}`) размером 20 ГБ.
  * С одним пользователем, `user1`, с паролем `user1user1`.
  * С одной базой данных, `db1`.
  * С защитой от непреднамеренного удаления.


  Выполните следующую команду:

  
  ```bash
  {{ yc-mdb-mg }} cluster create \
    --name mymg \
    --environment production \
    --network-name {{ network-name }} \
    --security-group-ids {{ security-group }} \
    --mongod-resource-preset {{ host-class }} \
    --host zone-id={{ region-id }}-a,subnet-id=b0rcctk2rvtr******** \
    --mongod-disk-size 20 \
    --mongod-disk-type {{ disk-type-example }} \
    --user name=user1,password=user1user1 \
    --database name=db1 \
    --deletion-protection
  ```



- {{ TF }} {#tf}

  Создайте кластер {{ mmg-name }} и сеть для него с тестовыми характеристиками:

  * Название — `mymg`.
  * Версия — `{{ versions.tf.latest }}`.
  * Окружение — `PRODUCTION`.
  * Идентификатор облака — `{{ tf-cloud-id }}`.
  * Идентификатор каталога — `{{ tf-folder-id }}`.
  * Сеть — `mynet`.
  * Класс хоста — `{{ host-class }}`.
  * Количество блоков `host` — один.
  * Подсеть — `mysubnet`. Сетевые настройки: 

    * Зона доступности — `{{ region-id }}-a`.
    * Диапазон — `10.5.0.0/24`.

  * Группа безопасности — `mymg-sg`. Правила группы разрешают TCP-подключения к кластеру из интернета через порт `{{ port-mmg }}`.
  * Хранилище на сетевых SSD-дисках — `{{ disk-type-example }}`.
  * Размер хранилища — 20 ГБ.
  * Пользователь — `user1`.
  * Пароль — `user1user1`.
  * База данных — `db1`.
  * Защита от непреднамеренного удаления — включена.

  Конфигурационный файл для кластера с одним хостом:

  ```hcl
  resource "yandex_mdb_mongodb_cluster" "mymg" {
    name                = "mymg"
    environment         = "PRODUCTION"
    network_id          = yandex_vpc_network.mynet.id
    security_group_ids  = [ yandex_vpc_security_group.mymg-sg.id ]
    deletion_protection = true

    cluster_config {
      version = "{{ versions.tf.latest }}"
    }

    resources_mongod {
      resource_preset_id = "{{ host-class }}"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 20
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
    }
  }

  resource "yandex_mdb_mongodb_database" "db1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "db1"
  }

  resource "yandex_mdb_mongodb_user" "user1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "user1"
    password   = "user1user1"
    permission {
      database_name = "db1"
    }
    depends_on = [
      yandex_mdb_mongodb_database.db1
    ]
  }

  resource "yandex_vpc_network" "mynet" {
    name = "mynet"
  }

  resource "yandex_vpc_security_group" "mymg-sg" {
    name       = "mymg-sg"
    network_id = yandex_vpc_network.mynet.id

    ingress {
      description    = "{{ SD }}"
      port           = {{ port-mmg }}
      protocol       = "TCP"
      v4_cidr_blocks = [ "0.0.0.0/0" ]
    }
  }

  resource "yandex_vpc_subnet" "mysubnet" {
    name           = "mysubnet"
    zone           = "{{ region-id }}-a"
    network_id     = yandex_vpc_network.mynet.id
    v4_cidr_blocks = ["10.5.0.0/24"]
  }
  ```


{% endlist %}

### Создание шардированного кластера {#creating-a-sharded-cluster}

Кластер {{ mmg-name }} можно создать со [стандартным](#std-sharding) или [расширенным](#adv-sharding) шардированием. Подробнее о видах шардирования читайте в разделе [Особенности управления шардированием](../concepts/sharding.md#shard-management).

##### **Стандартное шардирование** {#std-sharding}

Создайте кластер {{ mmg-name }} и сеть для него с несколькими хостами:

* один хост `MONGOD`;
* три хоста `MONGOINFRA`.

Тестовые характеристики кластера:

* Название — `mymg`.
* Окружение — `PRODUCTION`.
* Защита от непреднамеренного удаления — включена.
* Версия — `{{ versions.tf.latest }}`.
* База данных — `db1`.
* Пользователь — `user1`.
* Пароль — `user1user1`.
* Класс хоста `MONGOD` — `{{ host-class }}`.
* Класс хостов `MONGOINFRA` — `c3-c2-m4`.
* Хранилище на сетевых SSD-дисках — `{{ disk-type-example }}`.
* Размер хранилища — 10 ГБ.

Сетевые характеристики:


* Зона доступности — `{{ region-id }}-a`.
* Сеть — `mynet`.
* Группа безопасности — `mymg-sg` с идентификатором `{{ security-group }}`. В {{ TF }} группа создается с правилом, которое разрешает TCP-подключения к кластеру из интернета через порт `{{ port-mmg }}`.
* Подсеть — `mysubnet`. 
* Диапазон — `10.5.0.0/24` (только для {{ TF }}).


{% list tabs group=instructions %}

- CLI {#cli}

  Выполните команду, чтобы создать кластер {{ mmg-name }} со стандартным шардированием:


  ```bash
  {{ yc-mdb-mg }} cluster create \
     --name mymg \
     --environment production \
     --deletion-protection \
     --mongodb-version {{ versions.cli.latest }} \
     --database name=db1 \
     --user name=user1,password=user1user1 \
     --mongod-resource-preset {{ host-class }} \
     --mongod-disk-type {{ disk-type-example }} \
     --mongod-disk-size 10 \
     --host type=mongod,`
       `zone-id={{ region-id }}-a,`
       `subnet-name=mysubnet \
     --mongoinfra-resource-preset c3-c2-m4 \
     --mongoinfra-disk-type {{ disk-type-example }} \
     --mongoinfra-disk-size 10 \
     --host type=mongoinfra,`
       `zone-id={{ region-id }}-a,`
       `subnet-name=mysubnet \
     --host type=mongoinfra,`
       `zone-id={{ region-id }}-a,`
       `subnet-name=mysubnet \
     --host type=mongoinfra,`
       `zone-id={{ region-id }}-a,`
       `subnet-name=mysubnet \
     --network-name mynet \
     --security-group-ids {{ security-group }}
  ```



- {{ TF }} {#tf}

  Конфигурационный файл для кластера со стандартным шардированием:

  ```hcl
  resource "yandex_mdb_mongodb_cluster" "mymg" {
    name                = "mymg"
    environment         = "PRODUCTION"
    network_id          = yandex_vpc_network.mynet.id
    security_group_ids  = [ yandex_vpc_security_group.mymg-sg.id ]
    deletion_protection = true

    cluster_config {
      version = "{{ versions.tf.latest }}"
    }

    resources_mongod {
      resource_preset_id = "{{ host-class }}"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 10
    }

    resources_mongoinfra {
      resource_preset_id = "c3-c2-m4"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 10
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongod"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongoinfra"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongoinfra"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongoinfra"
    }
  }

  resource "yandex_mdb_mongodb_database" "db1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "db1"
  }

  resource "yandex_mdb_mongodb_user" "user1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "user1"
    password   = "user1user1"
    permission {
      database_name = "db1"
    }
    depends_on = [
      yandex_mdb_mongodb_database.db1
    ]
  }

  resource "yandex_vpc_network" "mynet" {
    name = "mynet"
  }

  resource "yandex_vpc_security_group" "mymg-sg" {
    name       = "mymg-sg"
    network_id = yandex_vpc_network.mynet.id

    ingress {
      description    = "{{ SD }}"
      port           = {{ port-mmg }}
      protocol       = "TCP"
      v4_cidr_blocks = [ "0.0.0.0/0" ]
    }
  }

  resource "yandex_vpc_subnet" "mysubnet" {
    name           = "mysubnet"
    zone           = "{{ region-id }}-a"
    network_id     = yandex_vpc_network.mynet.id
    v4_cidr_blocks = ["10.5.0.0/24"]
  }
  ```


{% endlist %}

##### **Расширенное шардирование** {#adv-sharding}

Создайте кластер {{ mmg-name }} и сеть для него с несколькими хостами:

* один хост `MONGOD`;
* два хоста `MONGOS`;
* три хоста `MONGOCFG`.

Тестовые характеристики кластера:

* Название — `mymg`.
* Окружение — `PRODUCTION`.
* Защита от непреднамеренного удаления — включена.
* Версия — `{{ versions.tf.latest }}`.
* База данных — `db1`.
* Пользователь — `user1`.
* Пароль — `user1user1`.
* Класс хостов — `{{ host-class }}`.
* Хранилище на сетевых SSD-дисках — `{{ disk-type-example }}`.
* Размер хранилища — 10 ГБ.

Сетевые характеристики:


* Зона доступности — `{{ region-id }}-a`.
* Сеть — `mynet`.
* Группа безопасности — `mymg-sg` с идентификатором `{{ security-group }}`. В {{ TF }} группа создается с правилом, которое разрешает TCP-подключения к кластеру из интернета через порт `{{ port-mmg }}`.
* Подсеть — `mysubnet`. 
* Диапазон — `10.5.0.0/24` (только для {{ TF }}).


{% list tabs group=instructions %}

- CLI {#cli}

  Выполните команду, чтобы создать кластер {{ mmg-name }} с расширенным шардированием:


  ```bash
  {{ yc-mdb-mg }} cluster create \
    --name mymg \
    --environment production \
    --deletion-protection \
    --mongodb-version {{ versions.cli.latest }} \
    --database name=db1 \
    --user name=user1,password=user1user1 \
    --mongod-resource-preset {{ host-class }} \
    --mongod-disk-type {{ disk-type-example }} \
    --mongod-disk-size 10 \
    --host type=mongod,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --mongos-resource-preset {{ host-class }} \
    --mongos-disk-type {{ disk-type-example }} \
    --mongos-disk-size 10 \
    --host type=mongos,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --host type=mongos,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --mongocfg-resource-preset {{ host-class }} \
    --mongocfg-disk-type {{ disk-type-example }} \
    --mongocfg-disk-size 10 \
    --host type=mongocfg,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --host type=mongocfg,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --host type=mongocfg,`
      `zone-id={{ region-id }}-a,`
      `subnet-name=mysubnet \
    --network-name mynet \
    --security-group-ids {{ security-group }}
  ```



- {{ TF }} {#tf}

  Конфигурационный файл для кластера с расширенным шардированием:

  ```hcl
  resource "yandex_mdb_mongodb_cluster" "mymg" {
    name                = "mymg"
    environment         = "PRODUCTION"
    network_id          = yandex_vpc_network.mynet.id
    security_group_ids  = [ yandex_vpc_security_group.mymg-sg.id ]
    deletion_protection = true

    cluster_config {
      version = "{{ versions.tf.latest }}"
    }

    resources_mongod {
      resource_preset_id = "{{ host-class }}"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 10
    }

    resources_mongos {
      resource_preset_id = "{{ host-class }}"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 10
    }

    resources_mongocfg {
      resource_preset_id = "{{ host-class }}"
      disk_type_id       = "{{ disk-type-example }}"
      disk_size          = 10
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongod"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongos"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongos"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongocfg"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongocfg"
    }

    host {
      zone_id   = "{{ region-id }}-a"
      subnet_id = yandex_vpc_subnet.mysubnet.id
      type      = "mongocfg"
    }
  }

  resource "yandex_mdb_mongodb_database" "db1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "db1"
  }

  resource "yandex_mdb_mongodb_user" "user1" {
    cluster_id = yandex_mdb_mongodb_cluster.mymg.id
    name       = "user1"
    password   = "user1user1"
    permission {
      database_name = "db1"
    }
    depends_on = [
      yandex_mdb_mongodb_database.db1
    ]
  }

  resource "yandex_vpc_network" "mynet" {
    name = "mynet"
  }

  resource "yandex_vpc_security_group" "mymg-sg" {
    name       = "mymg-sg"
    network_id = yandex_vpc_network.mynet.id

    ingress {
      description    = "{{ SD }}"
      port           = {{ port-mmg }}
      protocol       = "TCP"
      v4_cidr_blocks = [ "0.0.0.0/0" ]
    }
  }

  resource "yandex_vpc_subnet" "mysubnet" {
    name           = "mysubnet"
    zone           = "{{ region-id }}-a"
    network_id     = yandex_vpc_network.mynet.id
    v4_cidr_blocks = ["10.5.0.0/24"]
  }
  ```


{% endlist %}
