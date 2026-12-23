[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с объектами Kubernetes из консоли управления > Управление хранилищами

# Управление хранилищами

Хранилища в Kubernetes предоставляют контейнерам в поде общую файловую систему для хранения и обмена данными. Консоль управления позволяет управлять хранением в Kubernetes без использования kubectl.

## Создание ресурса хранилища {#create-storage}

В консоли управления можно создавать ресурсы хранилищ так же, как с помощью команды `kubectl apply -f <файл_манифеста.yaml> -n <имя_пространства_имен>`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![db](../../../_assets/console-icons/database.svg) **Хранилища** и тип ресурса, который нужно создать:

      * ![arrow](../../../_assets/console-icons/arrow-down-to-square.svg) **Persistent Volume Claims**;
      * ![tray](../../../_assets/console-icons/tray.svg) **Persistent Volumes**;
      * ![hard-drive](../../../_assets/console-icons/hard-drive.svg) **Storage Classes**.
  
  1. Нажмите кнопку создания выбранного типа ресурса.
  1. В выпадающем списке выберите **Пространство имён**, в котором будет создан ресурс.
  1. Заполните файл манифеста в соответствии с документацией Kubernetes: [Persistent Volume Claim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims), [Persistent Volume](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), [класс хранилища](https://kubernetes.io/docs/concepts/storage/storage-classes/).
  1. Нажмите кнопку **Создать**.

{% endlist %}

## Редактирование ресурса хранилища {#edit-storage}

В консоли управления можно редактировать манифесты ресурсов хранилищ в визуальном редакторе. Такой подход соответствует выполнению команды `kubectl apply -f <файл_манифеста.yaml>` и позволяет обновить конфигурацию ресурса без повторного создания.

Список полей, которые можно редактировать, зависит от типа объекта и доступен в [документации Kubernetes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#persistentvolumespec-v1-core).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![db](../../../_assets/console-icons/database.svg) **Хранилища** и тип ресурса, который нужно отредактировать:

      * ![arrow](../../../_assets/console-icons/arrow-down-to-square.svg) **Persistent Volume Claims**;
      * ![tray](../../../_assets/console-icons/tray.svg) **Persistent Volumes**;
      * ![hard-drive](../../../_assets/console-icons/hard-drive.svg) **Storage Classes**.
  
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Внесите изменения в файл манифеста в правой части экрана. Изменения будут выделены цветом.
  1. В правом верхнем углу нажмите кнопку **Сохранить**.

{% endlist %}

Если манифест корректен, изменения применятся. Если обновленный манифест содержит ошибку или изменяет поля, которые нельзя редактировать, появится сообщение об ошибке. Нажмите **Подробнее**, чтобы узнать подробности.

## Установить или снять класс хранилища по умолчанию {#default-storage-class}

Класс хранилища по умолчанию используется при создании Persistent Volume Claim, если в его манифесте не указан `spec.storageClassName`. Несколько классов хранилищ можно назначить классами по умолчанию одновременно. В этом случае при создании Persistent Volume Claim используется последний созданный класс хранилища.

Такой подход соответствует выполнению команды `kubectl patch storageclass <имя_класса_хранилища> -p '{"metadata":{"annotations":{"storageclass.kubernetes.io/is-default-class":"<true-или-false>"}}}'`.

Чтобы установить или снять класс хранилища по умолчанию:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![db](../../../_assets/console-icons/database.svg) **Хранилища** → ![hard-drive](../../../_assets/console-icons/hard-drive.svg) **Storage Classes**.
  1. В строке класса хранилища нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/target.svg) **Использовать по умолчанию** или ![image](../../../_assets/console-icons/circle-xmark.svg) **Не использовать по умолчанию**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}

## Удаление ресурса хранилища {#delete-storage}

Удаление ресурса хранилища соответствует выполнению команды `kubectl delete -f <файл_манифеста.yaml>`.

Чтобы удалить ресурс хранилища:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![db](../../../_assets/console-icons/database.svg) **Хранилища** и тип ресурса, который нужно удалить:

      * ![arrow](../../../_assets/console-icons/arrow-down-to-square.svg) **Persistent Volume Claims**;
      * ![tray](../../../_assets/console-icons/tray.svg) **Persistent Volumes**;
      * ![hard-drive](../../../_assets/console-icons/hard-drive.svg) **Storage Classes**.
  
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. Подтвердите действие.

{% endlist %}