---
title: Совместный доступ к тому на основе файлового хранилища в {{ managed-k8s-full-name }}
description: Создайте общий том на основе файлового хранилища в {{ managed-k8s-name }} и проверьте одновременную запись из подов на разных узлах.
alternate:
  - href: ru/managed-kubernetes/operations/volumes/filesystem-pv.md
    type: text/markdown
    title: Markdown version
---

# Совместный доступ к тому на основе файлового хранилища

В {{ managed-k8s-name }} можно создавать [тома](../../concepts/volume.md) не только на основе [дисков](../../../compute/concepts/disk.md), но и на основе [файловых хранилищ](../../../compute/concepts/filesystem.md) {{ compute-full-name }}. Том на основе файлового хранилища поддерживает [режим доступа](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) `ReadWriteMany`: несколько [подов](../../concepts/index.md#pod), в том числе размещенных на разных [узлах](../../concepts/index.md#node-group), могут одновременно читать и записывать данные в одном томе.

В этой инструкции вы создадите новое файловое хранилище. Если приложение уже использует том на основе диска, для перехода на файловое хранилище потребуется отдельный PVC и перенос данных. Создание нового PVC не переносит данные из существующего тома.

Файловое хранилище автоматически создается в каталоге кластера и подключается к узлам с помощью CSI-драйвера `filesystem-csi-driver.mks.ycloud.io`. Вручную создавать хранилище и подключать его к виртуальным машинам узлов не требуется.

В этом примере три пода на разных узлах используют одно файловое хранилище в одной зоне доступности. Подробнее о возможностях и ограничениях читайте в разделе [Тома на основе файловых хранилищ](../../concepts/volume.md#filesystem-volumes).

Чтобы создать приложение с общим томом на основе файлового хранилища:

1. [Выберите класс хранилищ](#custom-storage-class).
1. [Создайте PersistentVolumeClaim](#create-pvc).
1. [Создайте приложение, использующее том](#create-deployment).

## Перед началом работы {#before-you-begin}

{% include [Перед началом установите kubectl](../../../_includes/managed-kubernetes/kubectl-before-you-begin.md) %}

1. Убедитесь, что в кластере доступны драйвер и классы хранилищ для работы с файловыми хранилищами:

   ```bash
   kubectl get csidriver filesystem-csi-driver.mks.ycloud.io
   kubectl get storageclass yc-hdd-filesystem yc-ssd-filesystem
   kubectl -n kube-system get daemonset yc-filesystem-csi-node
   ```

   В столбце `READY` для DaemonSet должно быть указано число узлов, на которых драйвер готов к работе. Если драйвер или классы хранилищ отсутствуют, обратитесь в [техническую поддержку](../../../support/overview.md).

1. Проверьте [квоты на файловые хранилища](../../../compute/concepts/filesystem.md). По умолчанию они равны нулю — запросите увеличение квот до создания тома.
1. Выберите зону доступности, в которой есть не менее трех узлов в состоянии `Ready`, доступных для размещения приложения. Чтобы посмотреть зоны узлов, выполните команду:

   ```bash
   kubectl get nodes -L topology.kubernetes.io/zone
   ```

   Укажите выбранную зону в параметре `nodeSelector` спецификации приложения. Правило `podAntiAffinity` в примере требует размещать каждую реплику на отдельном узле.

## Выберите класс хранилищ {#custom-storage-class}

Для примера используйте один из предустановленных [классов хранилищ](manage-storage-class.md):

* `yc-hdd-filesystem` — файловое хранилище на HDD-накопителях.
* `yc-ssd-filesystem` — файловое хранилище на SSD-накопителях.

Если нужен собственный размер блока или другая политика удаления хранилища, [создайте свой класс](manage-storage-class.md#sc-filesystem) до создания PVC. Затем укажите выбранный класс в параметре `storageClassName` спецификации PVC. Изменить класс уже созданного PVC нельзя.

## Создайте PersistentVolumeClaim {#create-pvc}

1. Укажите в `storageClassName` имя [выбранного класса](#custom-storage-class) и сохраните спецификацию в YAML-файл с названием `pvc-fs.yaml`:

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: fs-pvc
   spec:
     volumeMode: Filesystem
     accessModes:
       - ReadWriteMany
     resources:
       requests:
         storage: 10Gi
     storageClassName: yc-hdd-filesystem
   ```

1. Выполните команду:

   ```bash
   kubectl create -f pvc-fs.yaml
   ```

   Результат:

   ```text
   persistentvolumeclaim/fs-pvc created
   ```

   Класс хранилищ использует `volumeBindingMode: WaitForFirstConsumer`, поэтому PVC остается в статусе `Pending` до создания пода, который использует этот том. Файловое хранилище будет создано в зоне первого пода-потребителя.

## Создайте приложение, использующее том {#create-deployment}

Чтобы проверить одновременную запись в том из нескольких подов, создайте объект `Deployment` с несколькими репликами на разных узлах:

1. Сохраните следующую спецификацию в YAML-файл с названием `deployment-fs.yaml`:

   ```yaml
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: multi-node-shared-pv
     labels:
       app: shared-pv
   spec:
     replicas: 3
     selector:
       matchLabels:
         app: shared-pv
     template:
       metadata:
         labels:
           app: shared-pv
       spec:
         nodeSelector:
           topology.kubernetes.io/zone: <зона_доступности>
         affinity:
           podAntiAffinity:
             requiredDuringSchedulingIgnoredDuringExecution:
               - labelSelector:
                   matchExpressions:
                     - key: app
                       operator: In
                       values:
                         - shared-pv
                 topologyKey: kubernetes.io/hostname
         containers:
           - name: app-container
             image: ubuntu
             command: ["/bin/sh"]
             args:
               [
                 "-c",
                 "while true; do echo $HOSTNAME $(date -u) >> /mnt/data/out.txt; sleep 5; done",
               ]
             volumeMounts:
               - name: filestorage
                 mountPath: /mnt/data
         volumes:
           - name: filestorage
             persistentVolumeClaim:
               claimName: fs-pvc
   ```

   Замените `<зона_доступности>` на выбранную [при подготовке](#before-you-begin) зону. Параметр `nodeSelector` ограничивает размещение подов этой зоной, а правило `podAntiAffinity` размещает реплики на разных узлах. Каждая реплика раз в пять секунд дописывает строку в общий файл `/mnt/data/out.txt`.

1. Выполните команду:

   ```bash
   kubectl create -f deployment-fs.yaml
   ```

   Результат:

   ```text
   deployment.apps/multi-node-shared-pv created
   ```

   После создания подов в каталоге кластера появится новое файловое хранилище. Его можно найти в [консоли управления]({{ link-console-main }}) в сервисе **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**, в разделе ![image](../../../_assets/console-icons/nodes-right.svg) **{{ ui-key.yacloud.compute.file-storages_pNPw1 }}**.

1. Дождитесь готовности всех реплик и проверьте состояние PVC и размещение подов:

   ```bash
   kubectl rollout status deployment/multi-node-shared-pv --timeout=5m
   kubectl get pvc fs-pvc
   kubectl get pods -l app=shared-pv -o wide
   ```

   PVC должен перейти в статус `Bound`, а три пода — в статус `Running`. В столбце `NODE` должны быть указаны разные узлы из выбранной зоны.

   Если реплики не готовы, проверьте события PVC и подов:

   ```bash
   kubectl describe pvc fs-pvc
   kubectl describe pods -l app=shared-pv
   ```

   По событиям определите дальнейшие действия:

   #|
   || **Ситуация** | **Что делать** ||
   || PVC в статусе `Pending`, приложение еще не создано | Создайте приложение: класс с режимом `WaitForFirstConsumer` ожидает под, который будет использовать том. ||
   || Поды в статусе `Pending`, события указывают на ограничения размещения | Проверьте значение `nodeSelector` и наличие трех доступных узлов в выбранной зоне. Правило `podAntiAffinity` требует отдельный узел для каждой реплики. ||
   || События PVC указывают на нехватку квоты | Проверьте [квоты файловых хранилищ](../../../compute/concepts/filesystem.md) и запросите увеличение нужной квоты. ||
   || События указывают на недоступность CSI-драйвера или ошибки подключения хранилища | Повторите [проверку драйвера](#before-you-begin). Если ошибка сохраняется, обратитесь в [техническую поддержку](../../../support/overview.md) и приложите события PVC и подов. ||
   |#

1. Через несколько секунд убедитесь, что все реплики записывают данные в общий файл:

   ```bash
   for pod in $(kubectl get pods -l app=shared-pv -o name); do
     echo "$pod"
     kubectl exec "$pod" -- tail /mnt/data/out.txt
   done
   ```

   Из каждого пода должен быть доступен общий файл со строками от всех трех реплик. Пример содержимого файла:

   ```text
   multi-node-shared-pv-5f9b8c7d6-abcde Mon Sep 14 12:00:00 UTC 2026
   multi-node-shared-pv-5f9b8c7d6-fghij Mon Sep 14 12:00:02 UTC 2026
   multi-node-shared-pv-5f9b8c7d6-klmno Mon Sep 14 12:00:04 UTC 2026
   ```

## Удалите созданные ресурсы {#delete-volume}

{% note warning %}

В примере используется политика `reclaimPolicy: Delete`. Удаление PVC `fs-pvc` приведет к удалению объекта `PersistentVolume`, файлового хранилища {{ compute-name }} и всех его данных.

Чтобы удалить только приложение и продолжить хранить данные, выполните первый шаг и не удаляйте PVC.

{% endnote %}

Чтобы удалить приложение и его том:

1. Удалите приложение, использующее том:

   ```bash
   kubectl delete deployment multi-node-shared-pv
   ```

1. Удалите объект `PersistentVolumeClaim`:

   ```bash
   kubectl delete pvc fs-pvc
   ```

Если вы создали том с политикой `Retain`, после удаления PVC файловое хранилище продолжит существовать. При необходимости [удалите его отдельно](../../../compute/operations/filesystem/delete.md).

#### Полезные ссылки {#see-also}

* [{#T}](../../concepts/volume.md)
* [{#T}](../../../compute/concepts/filesystem.md)
* [{#T}](./manage-storage-class.md)
* [{#T}](./dynamic-create-pv.md)
* [{#T}](./volume-expansion.md)
