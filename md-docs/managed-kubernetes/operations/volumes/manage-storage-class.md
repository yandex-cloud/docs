[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с постоянными томами > Управление классами хранилищ

# Управление классами хранилищ


_Класс хранилищ_ (`StorageClass`) предоставляет администраторам возможность разделить хранилища, которые они предлагают, на классы с определенными параметрами. Классы отличаются типом создаваемого [диска](../../../compute/concepts/disk.md#disks-types) или [файлового хранилища](../../../compute/concepts/filesystem.md#types) и правилами тарификации.

{% note alert %}

Стоимость использования хранилища зависит от его типа и размера. Перед созданием хранилища ознакомьтесь с [правилами тарификации Yandex Compute Cloud](../../../compute/pricing.md).

{% endnote %}

В Managed Service for Kubernetes доступны следующие классы хранилищ на основе [дисков](../../../compute/concepts/disk.md#disks-types) Yandex Compute Cloud:
* `yc-network-hdd` (используется по умолчанию) — хранилище на сетевых HDD-дисках (`network-hdd`).
* `yc-network-ssd` — хранилище на сетевых SSD-дисках (`network-ssd`).
* `yc-network-ssd-nonreplicated` — хранилище на нереплицируемых SSD-дисках с повышенной производительностью (`network-ssd-nonreplicated`).
* `yc-network-ssd-io-m3` — хранилище на сетевых SSD-дисках с повышенной производительностью (`network-ssd-io-m3`).

{% note alert %}

Нереплицируемые диски не имеют резервирования. При выходе диска из строя данные будут утеряны безвозвратно. Подробнее в разделе [Нереплицируемые диски и сверхбыстрые сетевые хранилища с тремя репликами (SSD)](../../../compute/concepts/disk.md#nr-disks).

{% endnote %}

Также доступны классы хранилищ на основе [файловых хранилищ](../../../compute/concepts/filesystem.md) Yandex Compute Cloud:
* `yc-hdd-filesystem` — файловое хранилище на HDD-накопителях (`network-hdd`).
* `yc-ssd-filesystem` — файловое хранилище на SSD-накопителях (`network-ssd`).

Эти классы используют CSI-драйвер `filesystem-csi-driver.mks.ycloud.io` и допускают [увеличение размера тома](volume-expansion.md) через PVC (`allowVolumeExpansion: true`). Для тома с общим доступом с нескольких узлов явно укажите один из этих классов в `storageClassName`: класс по умолчанию `yc-network-hdd` создает том на основе диска.

Предустановленные классы хранилищ используют параметры:
* [Volume Binding Mode](https://kubernetes.io/docs/concepts/storage/storage-classes/#volume-binding-mode) — `WaitForFirstConsumer`.
* [Reclaim Policy](https://kubernetes.io/docs/concepts/storage/storage-classes/#reclaim-policy) — `Delete`.

Классы хранилищ на основе дисков допускают использование объектов `PersistentVolumeClaim` и `PersistentVolume` только в [режиме доступа](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) `ReadWriteOnce`. Классы хранилищ на основе файловых хранилищ также поддерживают режимы доступа `ReadOnlyMany` и `ReadWriteMany` — подробнее в разделе [Режимы доступа к постоянным томам](../../concepts/volume.md#access-modes).

Вы можете [создать свой класс хранилищ](#sc-create), а также [изменить класс хранилищ по умолчанию](#sc-default).

Перед началом работы [установите kubectl](https://kubernetes.io/ru/docs/tasks/tools/install-kubectl/) и [настройте его на работу с созданным кластером Managed Service for Kubernetes](../connect/index.md#kubectl-connect).

{% note info %}

Класс `yc-network-nvme` является устаревшим. Вместо него используйте класс `yc-network-ssd`.

{% endnote %}


## Создайте класс хранилищ {#sc-create}

Выберите ресурс, на основе которого будут создаваться тома: [диск](#sc-disk) или [файловое хранилище](#sc-filesystem). Класс необходимо создать до создания PVC, который будет его использовать.

### Класс хранилищ на основе диска {#sc-disk}

1. Сохраните спецификацию для создания класса хранилищ в YAML-файл `my-sc-hdd.yaml`:

   Подробнее про [формат спецификации для создания класса хранилищ](#sc-spec).

   ```yaml
   kind: StorageClass
   apiVersion: storage.k8s.io/v1
   metadata:
     name: my-sc-hdd
   provisioner: disk-csi-driver.mks.ycloud.io
   volumeBindingMode: WaitForFirstConsumer
   parameters:
     type: network-hdd
     csi.storage.k8s.io/fstype: ext4
   allowVolumeExpansion: false
   reclaimPolicy: Retain
   ```

1. Выполните команду:

   ```bash
   kubectl create -f my-sc-hdd.yaml
   ```

   Результат:

   ```text
   storageclass.storage.k8s.io/my-sc-hdd created
   ```

1. Проверьте, что класс хранилищ создался:

   ```bash
   kubectl get storageclass
   ```

   Результат:

   ```text
   NAME                      PROVISIONER                    AGE
   my-sc-hdd                 disk-csi-driver.mks.ycloud.io  76s
   yc-network-hdd (default)  disk-csi-driver.mks.ycloud.io  16m
   yc-network-ssd            disk-csi-driver.mks.ycloud.io  16m
   ```

#### Формат спецификации класса на основе диска {#sc-spec}

Для класса на основе диска используйте поставщик `disk-csi-driver.mks.ycloud.io` и следующую спецификацию.

Структура YAML-файла:

```yaml
kind: StorageClass
apiVersion: storage.k8s.io/v1
metadata:
  name: <имя_класса_хранилищ> # Используется для обращения к классу хранилищ.
provisioner: <имя_поставщика>
volumeBindingMode: WaitForFirstConsumer
parameters: # Параметры класса хранилищ.
  type: <тип_диска>
  csi.storage.k8s.io/fstype: <тип_файловой_системы>
  blockSize: "<размер_блока_создаваемого_диска>"
allowVolumeExpansion: <включение_механизма_увеличения_размера_тома>
reclaimPolicy: <политика_переиспользования>
```

Допустимые значения параметров:
* `parameters`:
  * `type` — `network-hdd`, `network-ssd`, `network-ssd-nonreplicated` или `network-ssd-io-m3`.
  * `csi.storage.k8s.io/fstype` — `ext2`, `ext3`, `ext4` или `btrfs`.
  * `blockSize` — `4096`, `8192`, `16384`, `32768`, `65536`, `131072`. По умолчанию размер блоков всех создаваемых дисков равен 4096 байт. Подробнее в разделе [создание пустого диска с блоком большого размера](../../../compute/operations/disk-create/empty-disk-blocksize.md).
* `reclaimPolicy` — `Retain` или `Delete`.
* `allowVolumeExpansion` — `true` или `false`.


### Класс хранилищ на основе файлового хранилища {#sc-filesystem}

Перед созданием класса выполните [подготовку к работе с файловым томом](filesystem-pv.md#before-you-begin): проверьте доступность драйвера и квоты. Для приложения из примера также подготовьте три узла в одной зоне доступности.

Чтобы задать размер блока или другие параметры файлового хранилища:

1. Сохраните следующую спецификацию в YAML-файл с названием `sc-fs.yaml`:

   ```yaml
   apiVersion: storage.k8s.io/v1
   kind: StorageClass
   metadata:
     name: yc-big-hdd-filesystem
   provisioner: filesystem-csi-driver.mks.ycloud.io
   reclaimPolicy: Delete
   volumeBindingMode: WaitForFirstConsumer
   allowVolumeExpansion: true
   parameters:
     type: network-hdd
     blockSize: "16384"
   ```

   Где:

   * `type` — [тип файлового хранилища](../../../compute/concepts/filesystem.md#types): `network-hdd` или `network-ssd`. Значение по умолчанию — `network-hdd`.
   * `blockSize` — [размер блока файлового хранилища](../../../compute/concepts/filesystem.md#block-size) в байтах. Необязательный параметр, который передается строкой с целым числом. В примере задан блок размером 16 КиБ. Если у приложения нет требований к размеру блока, не указывайте параметр: Compute Cloud использует значение по умолчанию — `4096` (4 КиБ).
   * `reclaimPolicy` — политика удаления хранилища: `Delete` удаляет файловое хранилище и его данные после удаления PVC, `Retain` сохраняет хранилище. В примере используется `Delete`.
   * `allowVolumeExpansion: true` — разрешает [увеличивать размер тома](volume-expansion.md) через PVC.

   Параметр `blockSize` задает размер блока файлового хранилища и не меняет [режим подключения тома](../../concepts/volume.md#volume-mode): файловые хранилища используют `volumeMode: Filesystem`.

   Тип хранилища и размер блока задаются при его создании. Параметр `csi.storage.k8s.io/fstype`, который используется для томов на основе дисков, здесь не требуется: драйвер подключает готовое файловое хранилище через `virtiofs`.

1. Выполните команду:

   ```bash
   kubectl create -f sc-fs.yaml
   ```

   Результат:

   ```text
   storageclass.storage.k8s.io/yc-big-hdd-filesystem created
   ```

1. [Создайте PVC и приложение с общим томом](filesystem-pv.md#create-pvc). В спецификации PVC укажите `storageClassName: yc-big-hdd-filesystem`. Изменить класс уже созданного PVC нельзя.

## Измените класс хранилищ по умолчанию {#sc-default}

1. Посмотрите, какой класс хранилищ установлен по умолчанию. Рядом с его названием в скобках будет указано `default`.

   ```bash
   kubectl get storageclass
   ```

   Результат:

   ```text
   NAME                      PROVISIONER                    AGE
   my-sc-hdd                 disk-csi-driver.mks.ycloud.io  76s
   yc-network-hdd (default)  disk-csi-driver.mks.ycloud.io  16m
   yc-network-ssd            disk-csi-driver.mks.ycloud.io  16m
   ```

1. Измените параметр `storageclass.kubernetes.io/is-default-class` класса хранилищ по умолчанию на `false`, чтобы он перестал быть классом по умолчанию:

   ```bash
   kubectl patch storageclass yc-network-hdd \
     -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"false"}}}'
   ```

1. Проверьте, что `yc-network-hdd` больше не является классом хранилищ по умолчанию:

   ```bash
   kubectl get storageclass
   ```

   Результат:

   ```text
   NAME            PROVISIONER                    AGE
   my-sc-hdd       disk-csi-driver.mks.ycloud.io  2m36s
   yc-network-hdd  disk-csi-driver.mks.ycloud.io  17m
   yc-network-ssd  disk-csi-driver.mks.ycloud.io  17m
   ```

1. Укажите новый класс хранилищ по умолчанию, например `my-sc-hdd`:

   ```bash
   kubectl patch storageclass my-sc-hdd \
     -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
   ```

1. Проверьте, что `my-sc-hdd` стал классом хранилищ по умолчанию:

   ```bash
   kubectl get storageclass
   ```

   Результат:

   ```text
   NAME                 PROVISIONER                    AGE
   my-sc-hdd (default)  disk-csi-driver.mks.ycloud.io  4m21s
   yc-network-hdd       disk-csi-driver.mks.ycloud.io  19m
   yc-network-ssd       disk-csi-driver.mks.ycloud.io  19m
   ```

#### Полезные ссылки {#see-also}

* [Том](../../concepts/volume.md)
* [Использование зашифрованных дисков для постоянных томов](encrypted-disks.md)
* [Динамическая подготовка тома](dynamic-create-pv.md)
* [Статическая подготовка тома](static-create-pv.md)