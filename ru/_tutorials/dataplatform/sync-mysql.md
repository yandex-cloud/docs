# Синхронизация данных из {{ MY }} с помощью {{ data-transfer-full-name }}


Из описания сценария вы узнаете, как обеспечить периодическую доставку изменений из внешней базы данных в облако при помощи {{ data-transfer-name }}. Для синхронизации данных в вашем облаке нужно создать промежуточное стейджинговое хранилище данных — {{ mmy-name }}, в которое будут реплицироваться таблицы. Данные синхронизируются практически в режиме реального времени. 

Чтобы настроить передачу изменений:

1. [Подготовьте облако к работе](#before-begin).
1. [Создайте ВМ с интернет-магазином](#create-vm-mysql).
1. [Создайте стейджинговое хранилище](#create-staging-dwh).
1. [Настройте параметры трансфера](#create-transfer).
1. [Проследите за переносом изменений в БД в облаке](#start-sync).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Подготовьте облако к работе {#before-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}


### Необходимые платные ресурсы {#paid-resources}

* Виртуальная машина: использование вычислительных ресурсов, хранилища, публичного IP-адреса и операционной системы ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
* Кластер {{ mmy-name }}: выделенные хостам вычислительные ресурсы, объем хранилища и резервных копий ([тарифы {{ mmy-name }}](../../managed-mysql/pricing.md)).
* Публичные IP-адреса, если для хостов кластера включен публичный доступ ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md)).
* Каждый трансфер: использование вычислительных ресурсов и количество переданных строк данных ([тарифы {{ data-transfer-name }}](../../data-transfer/pricing.md)).


## Создайте ВМ с интернет-магазином {#create-vm-mysql}

1. Создайте ВМ с интернет-магазином `web-store-vm` на базе MySQL:

   {% list tabs group=instructions %}

   - CLI {#cli}

      Создайте диск с предварительно настроенным публичным образом виртуальной машины с интернет-магазином:

      ```bash
      yc compute disk create \
         --name web-store-lab-dataplatform \
         --source-image-id fd8lcf21vlpfdhb84m2s \
         --folder-id <your-yc-folder-id>
      ```
      
      Создайте виртуальную машину:

      ```bash
      yc compute instance create \
         --name magento \
         --zone {{ region-id }}-d \
         --network-interface subnet-name=default-{{ region-id }}-d,nat-ip-version=ipv4 \
         --hostname ya-sample-store \
         --use-boot-disk disk-name=web-store-lab-dataplatform \
         --ssh-key ~/.ssh/id_ed25519.pub
      ```

   {% endlist %}

1. В параметрах группы безопасности добавьте разрешение на входящий и исходящий трафик с `80` и `443` порта, а также с порта MySQL `3306`.

1. Подключитесь к ВМ по ssh:
   ```
   ssh yc-user@<публичный_IP-адрес_виртуальной_машины>
   ```   

1. От имени администратора откройте файл `hosts` (C:\Windows\System32\drivers\etc\hosts), добавьте строку:
   ```
   <ip-address-vm> ya-sample-store.local
   ```

1. Подключитесь к интернет-магазину по адресу `http://ya-sample-store.local/`.

1. Схему интернет-магазина можно посмотреть при помощи [DBeaver](https://dbeaver.com/).

## Создайте стейджинговое хранилище {#create-staging-dwh}

Для реплицирования таблиц с информацией о заказах интернет-магазина создайте кластер {{ mmy-name }}:

1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором нужно создать кластер БД. 
1. [Перейдите]({{ link-console-main }}/link/managed-mysql) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-mysql }}** и нажмите **Создать кластер**.
1. В блоке **{{ ui-key.yacloud.mdb.ClusterPresetsCard.title_cluster-preset_2LyvN }}** выберите **{{ ui-key.yacloud.mdb.ClusterPresetsCard.title_custom-config_kvzbk }}**.
1. В блоке **{{ ui-key.yacloud.mdb-core.label_common-section-title_54GvX }}**:

   * **{{ ui-key.yacloud.mdb-core.entities.Name.label_title_sF4Tc }}** — `ya-sample-cloud-mysql`.
   * **{{ ui-key.yacloud.mdb-core.entities.Environment.label_title_mK9nQ }}** — `PRODUCTION`.
   * **{{ ui-key.yacloud.mdb-core.entities.Version.label_title_k4Wm8 }}** — `8.0`.

1. В блоке **{{ ui-key.yacloud.mdb-core.label_network-section-title_skKcG }}** выберите облачную сеть для размещения кластера и группы безопасности для сетевого трафика кластера.
1. В блоке **{{ ui-key.yacloud.mdb-core.label_resource-section-title_rMryC }}**:

   * **{{ ui-key.yacloud.mdb-core.entities.Preset.label_title_x7hK2 }}** — `s2.small` (4 vCPU, 16 ГБ RAM, платформа `Intel Cascade Lake`).
1. В блоке **{{ ui-key.yacloud.mdb-core.label_storage-section-title_izrvk }}**:
      * **{{ ui-key.yacloud.mdb-core.entities.DiskType.label_title_qrfB2 }}** — `network-ssd`.
      * **{{ ui-key.yacloud.mdb-core.entities.DiskSize.label_title_Rs8pQ }}** — `32 ГБ`.
1. В блоке **{{ ui-key.yacloud.mdb-core.label_hosts_74Z2c }}** выберите параметры хостов БД, создаваемых вместе с кластером:

     * [Зона доступности](../../overview/concepts/geo-scope.md) — `{{ region-id }}-d`.
     * Подсеть — `default-{{ region-id }}-d`.

1. В блоке **{{ ui-key.yacloud.mdb-core.label_database-section-title_e6jDp }}**:

   * **{{ ui-key.yacloud.mdb-core.entities.DatabaseName.label_title_k7mN2 }}** — `magento-cloud`.
   * **{{ ui-key.yacloud.mdb-core.entities.UserName.label_title_7mNp4 }}** — `yc-user` и пароль — `12345678`.

1. Нажмите кнопку **Создать кластер**.
Подробнее о создании кластера смотрите в разделе [Как начать работать с {{ mmy-short-name }}](../../managed-mysql/quickstart.md#cluster-create).

## Настройте параметры трансфера {#create-transfer}

Чтобы синхронизировать информацию о заказах из БД MySQL интернет-сайта с промежуточным хранилищем данных, которое находится в облаке, настройте {{ data-transfer-name }}:

1. [Перейдите]({{ link-console-main }}/link/data-transfer) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_data-transfer }}**.
1. На панели слева выберите ![image](../../_assets/console-icons/aperture.svg)**{{ ui-key.yacloud.data-transfer.label_endpoints }}**.
1. Нажмите **{{ ui-key.yacloud.data-transfer.button_create-endpoint }}**.
1. Определите параметры источника данных — виртуальной машины интернет-магазина с запущенным на нем экземпляром MySQL:
   
   * **{{ ui-key.yacloud.data-transfer.forms.label-is_source }}** — `{{ ui-key.yacloud.data-transfer.forms.label_source-type }}`.
   * **Имя** — `magento-source`.
   * **{{ ui-key.yacloud.data-transfer.forms.label-database_type }}** — `MySQL`.
   * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlSource.title }}**:
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.authorization_type.title }}** — `{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.authorization_plain.title }}`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlSource.connection.title }}** — `{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnectionType.on_premise.title }}`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.OnPremiseMysql.host.title }}** — укажите <публичный_IP-адрес_виртуальной_машины>.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.OnPremiseMysql.port.title }}** — `3306`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.database.title }}** — `ya_sample_store`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnection.user.title }}** — `magento-svc`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnection.password.title }}** — пароль пользователя `m@gent0`.

   * В блоке **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlSource.table_filter.title }}**:
      * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlTableFilter.include_tables.title }}** — `^ya_sample_store[.]sales_.*$` для таблиц заказов.
   * Настройте группы безопасности для доступа трансфера к ВМ и нажмите **Создать**.

1. Определите параметры приемника данных — управляемой базы данных {{ mmy-name }}, которая находится в облаке:

   * **{{ ui-key.yacloud.data-transfer.forms.label-is_source }}** — `{{ ui-key.yacloud.data-transfer.forms.label_target-type }}`.
   * **Имя** — `magento-report-dest`.
   * **{{ ui-key.yacloud.data-transfer.forms.label-database_type }}** — `MySQL`.
   * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlTarget.title }}**:

     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.authorization_type.title }}** — `{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.authorization_plain.title }}`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlTarget.connection.title }}** — `{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnectionType.mdb_cluster_id.title }}`.
     * **Кластер управляемой БД** — `ya-sample-cloud-mysql`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.database.title }}** — `magento-cloud`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnection.user.title }}** — `yc-user`.
     * **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlConnection.password.title }}** — `12345678`.
   * В строке **{{ ui-key.yc-data-transfer.data-transfer.console.form.mysql.console.form.mysql.MysqlTargetAdvancedSettings.skip_constraint_checks.title }}** поставьте галочку.
   * Нажмите **Создать**.

1. На панели слева выберите ![image](../../_assets/console-icons/arrow-right-arrow-left.svg)**Трансферы** и нажмите **{{ ui-key.yacloud.data-transfer.button_create-transfer }}**. 

1. Определите параметры трансфера: 

   * **Имя** — `sales-order-sync`.
   * **{{ ui-key.yacloud.data-transfer.label_source }}** — `magento-source`.
   * **{{ ui-key.yacloud.data-transfer.label_target }}** — `magento-report-dest`.
   * **{{ ui-key.yc-data-transfer.data-transfer.console.form.transfer.console.form.transfer.Transfer.type.title }}** — _{{ dt-type-copy-repl }}_.

   * Нажмите кнопку **Создать**.
   * Нажмите на ![horizontal-ellipsis](../../_assets/console-icons/ellipsis.svg) в строке с описанием трансфера и выберите **Активировать**. 
      
   Будет выполнена первоначальная синхронизация схем данных и другой информации, а в дальнейшем, данные будут автоматически синхронизироваться при появлении изменений в базе данных источника. Статус синхронизации и сообщения об ошибках можно найти в разделе **Логи**.

1. Проверьте, что схемы базы данных появились в стейджинговом хранилище:

   * Перейдите в раздел **SQL** стейджингового хранилища `ya-sample-cloud-mysql`.
   * Введите имя пользователя — `yc-user` и пароль — `12345678`.
   * Выберите БД — `magento-cloud`.
   * Нажмите **Подключиться**. 
      
   В окне появится схема БД интернет-магазина.

## Проследите за переносом изменений в {{ yandex-cloud }} {#start-sync}

1. Создайте заказ в интернет-магазине по адресу `http://ya-sample-store.local/`.
1. Выполните запрос к БД в облаке:

   ``` sql
   SELECT so.*, soi.* FROM sales_order_grid so
   INNER JOIN sales_order_item soi ON so.entity_id = soi.order_id
   ORDER BY so.entity_id DESC 
   LIMIT 10;
   ```

1. Убедитесь, что данные вашего заказа появились в БД.

## Удалите созданные ресурсы {#clear-out}

Чтобы снизить потребление ресурсов, которые вам не нужны, удалите их:

1. Деактивируйте и [удалите трансфер](../../data-transfer/operations/transfer.md#delete), затем удалите его эндпоинты, если они больше не используются.
1. [Удалите ВМ](../../compute/operations/vm-control/vm-delete.md) `magento`.
1. [Удалите кластер](../../managed-mysql/operations/cluster-delete.md) `ya-sample-cloud-mysql`.
1. Если вы зарезервировали публичный статический IP-адрес, [удалите его](../../vpc/operations/address-delete.md).
