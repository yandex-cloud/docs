[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с объектами Kubernetes из консоли управления > Управление ресурсами ConfigMap и Secret

# Управление ресурсами ConfigMap и Secret

Ресурсы `ConfigMap` и `Secret` в Kubernetes позволяют хранить и передавать данные для настройки подов. Консоль управления позволяет управлять этими ресурсами в Managed Service for Kubernetes без использования kubectl.

## Создание ресурса ConfigMap или Secret {#create-configmap-secret}

В консоли управления можно создавать ресурсы `ConfigMap` и `Secret` так же, как с помощью команды `kubectl apply -f <файл_манифеста.yaml> -n <имя_пространства_имен>`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **Конфигурация** и тип ресурса, который нужно создать: ![file-text](../../../_assets/console-icons/file-text.svg) **Config Maps** или ![lock](../../../_assets/console-icons/lock.svg) **Secrets**.
  1. Нажмите кнопку создания для выбранного типа ресурса.
  1. В выпадающем списке выберите **Пространство имён**, в котором будет создан ресурс.
  1. Заполните файл манифеста в соответствии с документацией Kubernetes: [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/), [Secret](https://kubernetes.io/docs/concepts/configuration/secret/).
  1. Нажмите кнопку **Создать**.

{% endlist %}

## Редактирование ресурса ConfigMap или Secret {#edit-configmap-secret}

В консоли управления можно редактировать манифесты ресурсов `ConfigMap` и `Secret` в визуальном редакторе. Такой подход соответствует выполнению команды `kubectl apply -f <файл_манифеста.yaml>` и позволяет обновить конфигурацию ресурса без повторного создания.

Список полей, которые можно редактировать, зависит от типа объекта и доступен в [документации Kubernetes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#persistentvolumespec-v1-core).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes. 
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **Конфигурация** и тип ресурса, который нужно отредактировать: ![file-text](../../../_assets/console-icons/file-text.svg) **Config Maps** или ![lock](../../../_assets/console-icons/lock.svg) **Secrets**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Внесите изменения в файл манифеста в правой части экрана. Изменения будут выделены цветом.
  1. Нажмите кнопку **Сохранить**.

{% endlist %}

Если манифест корректен, изменения применятся. Если обновленный манифест содержит ошибку или изменяет поля, которые нельзя редактировать, появится сообщение об ошибке. Нажмите **Подробнее**, чтобы узнать подробности.

## Удаление ресурса ConfigMap или Secret {#delete-configmap-secret}

Удаление ресурса `ConfigMap` или `Secret` соответствует выполнению команды `kubectl delete -f <файл_манифеста.yaml>`.

Чтобы удалить ресурс `ConfigMap` или `Secret`:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **Конфигурация** и тип ресурса, который нужно удалить: ![file-text](../../../_assets/console-icons/file-text.svg) **Config Maps** или ![lock](../../../_assets/console-icons/lock.svg) **Secrets**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}