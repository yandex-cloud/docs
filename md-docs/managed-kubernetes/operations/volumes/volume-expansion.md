[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с постоянными томами > Увеличение размера тома для подов

# Увеличение размера тома для подов


Увеличить размер [постоянного тома](../../concepts/volume.md) на основе диска или файлового хранилища можно через объект `PersistentVolumeClaim` (PVC), без перезапуска подов. Уменьшить размер тома нельзя.

Для существующего тома:

1. [Проверьте, разрешено ли увеличение размера](#enabling-expansion).
1. [Запросите увеличение](#volume-expansion).
1. [Проверьте под с томом](#checking-pod).

Если у вас еще нет тома, воспользуйтесь [примером с диском](#example) или [создайте общий том на основе файлового хранилища](filesystem-pv.md).

Перед началом работы [установите kubectl](https://kubernetes.io/ru/docs/tasks/tools/install-kubectl/) и [настройте его на работу с созданным кластером Managed Service for Kubernetes](../connect/index.md#kubectl-connect).

## Проверьте возможность увеличения размера тома {#enabling-expansion}

1. Узнайте имя класса хранилищ, который используется для PVC:

   ```bash
   kubectl get pvc <имя_PVC> -o yaml
   ```

   Имя класса указано в поле `spec.storageClassName`.

1. Проверьте описание класса:

   ```bash
   kubectl get storageclass <имя_класса> -o yaml
   ```

   Для увеличения размера должен быть указан параметр `allowVolumeExpansion: true`. В предустановленных классах хранилищ Managed Service for Kubernetes, в том числе `yc-hdd-filesystem` и `yc-ssd-filesystem`, он включен по умолчанию. Если в собственном классе расширение отключено, разрешите его:

   ```bash
   kubectl patch storageclass <имя_класса> -p '{"allowVolumeExpansion":true}'
   ```

   Если вы храните спецификацию класса в файле, также укажите в нем `allowVolumeExpansion: true`.

## Запросите увеличение размера тома {#volume-expansion}

1. Увеличьте значение `spec.resources.requests.storage` в объекте PVC:

   ```bash
   kubectl patch pvc <имя_PVC> \
     -p '{"spec":{"resources":{"requests":{"storage":"<новый_размер>"}}}}'
   ```

   Укажите новый размер с единицей измерения, например `15Gi`. Он должен превышать текущий размер тома. Если вы храните спецификацию PVC в файле, также обновите в нем значение `spec.resources.requests.storage`.

   Например, чтобы увеличить [файловое хранилище из примера совместного доступа](filesystem-pv.md) с 10 до 15 ГиБ:

   ```bash
   kubectl patch pvc fs-pvc -p '{"spec":{"resources":{"requests":{"storage":"15Gi"}}}}'
   ```

1. Подождите несколько минут и проверьте размер тома:

   ```bash
   kubectl get pvc <имя_PVC> -o yaml
   ```

   Убедитесь, что в поле `status.capacity.storage` появился запрошенный объем, например `15Gi`.

   Если размер не меняется, посмотрите события PVC:

   ```bash
   kubectl describe pvc <имя_PVC>
   ```

   Убедитесь, что в `spec.resources.requests.storage` указан новый размер, а в классе хранилищ включен `allowVolumeExpansion`. Если события указывают на нехватку квоты, запросите ее увеличение. Если причина неясна или ошибка повторяется, обратитесь в [техническую поддержку](../../../support/overview.md) и приложите события PVC.

## Проверьте под с томом {#checking-pod}

1. Проверьте, что под продолжает работать:

   ```bash
   kubectl get pod <имя_пода> -o yaml
   ```

   В поле `status.containerStatuses[].restartCount` число перезапусков контейнеров не должно увеличиться из-за изменения размера тома.

1. Для тома в режиме `Filesystem` проверьте доступный размер файловой системы из контейнера:

   ```bash
   kubectl exec <имя_пода> -- df -h <путь_монтирования_тома>
   ```

   Например, для приложения с общим файловым хранилищем:

   ```bash
   kubectl exec deployment/multi-node-shared-pv -- df -h /mnt/data
   ```

Для файлового хранилища расширение выполняется на стороне Compute Cloud. Перезапускать поды или вручную расширять файловую систему на узлах не требуется.

## Пример: подготовьте том на основе диска {#example}

Если у вас еще нет тома, создайте диск размером 1 ГиБ и под для проверки увеличения. Используйте предустановленный класс `yc-network-hdd`, в котором разрешено расширение томов.

### Создайте объект PersistentVolumeClaim {#create-pvc}

1. Сохраните следующую спецификацию для [создания объекта PersistentVolumeClaim](dynamic-create-pv.md) в YAML-файл с названием `pvc-expansion.yaml`.

   Подробнее о спецификации для создания объекта `PersistentVolumeClaim` читайте в [документации Kubernetes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#persistentvolumespec-v1-core).

   ```yaml
   apiVersion: v1
   kind: PersistentVolumeClaim
   metadata:
     name: pvc-expansion
   spec:
     accessModes:
       - ReadWriteOnce
     storageClassName: yc-network-hdd
     resources:
       requests:
         storage: 1Gi
   ```

1. Создайте объект `PersistentVolumeClaim`:

   ```bash
   kubectl create -f pvc-expansion.yaml
   ```

   Результат:

   ```bash
   persistentvolumeclaim/pvc-expansion created
   ```

### Создайте под с динамически подготовленным томом {#create-pod}

1. Сохраните следующую спецификацию для создания [пода](../../concepts/index.md#pod) в YAML-файл с названием `pod.yaml`.

   Подробнее о спецификации для создания пода читайте в [документации Kubernetes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.18/#pod-v1-core).

   ```yaml
   apiVersion: v1
   kind: Pod
   metadata:
     name: pod
   spec:
     containers:
     - name: app
       image: ubuntu
       command: ["/bin/sh"]
       args: ["-c", "while true; do echo $(date -u) >> /data/out.txt; sleep 5; done"]
       volumeMounts:
       - name: persistent-storage
         mountPath: /data
     volumes:
     - name: persistent-storage
       persistentVolumeClaim:
         claimName: pvc-expansion
   ```

1. Создайте под:

   ```bash
   kubectl create -f pod.yaml
   ```

   Результат:

   ```bash
   pod/pod created
   ```

После запуска пода [увеличьте размер](#volume-expansion) PVC `pvc-expansion` с `1Gi` до `2Gi` и [проверьте](#checking-pod) под `pod`. Том смонтирован в каталог `/data`.