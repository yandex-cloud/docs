[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с объектами Kubernetes из консоли управления > Управление ресурсами Service и Ingress

# Управление ресурсами Service и Ingress

Ресурсы `Service` и `Ingress` в Kubernetes обеспечивают взаимодействие между подами и доступ к приложениям снаружи кластера. Консоль управления позволяет управлять этими ресурсами в Kubernetes без использования kubectl.

{% note info %}

Для просмотра ресурсов кластера в разделе Ingresses нужна [роль](../../../application-load-balancer/security/index.md#alb-auditor) `alb.auditor` или выше.

{% endnote %}

## Создание ресурса Service или Ingress {#create-service-ingress}

В консоли управления можно создавать ресурсы `Service` и `Ingress` так же, как с помощью команды `kubectl apply -f <файл_манифеста.yaml> -n <имя_пространства_имен>`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **Сеть** и тип ресурса, который нужно создать: ![arrows](../../../_assets/console-icons/arrow-right-arrow-left.svg) **Services** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **Ingresses**.
  1. Нажмите кнопку создания выбранного типа ресурса.
  1. В выпадающем списке выберите **Пространство имён**, в котором будет создан ресурс.
  1. Заполните файл манифеста в соответствии с документацией Kubernetes: [Service](https://kubernetes.io/docs/concepts/services-networking/service/), [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/).
  1. Нажмите кнопку **Создать**.

{% endlist %}

## Редактирование ресурса Service или Ingress {#edit-service-ingress}

В консоли управления можно редактировать манифесты ресурсов `Service` и `Ingress` в визуальном редакторе. Такой подход соответствует выполнению команды `kubectl apply -f <файл_манифеста.yaml>` и позволяет обновить конфигурацию ресурса без повторного создания.

Список полей, которые можно редактировать, зависит от типа объекта и доступен в [документации Kubernetes](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#service-v1-core).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **Сеть** и тип ресурса, который нужно отредактировать: ![arrows](../../../_assets/console-icons/arrow-right-arrow-left.svg) **Services** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **Ingresses**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Внесите изменения в файл манифеста в правой части экрана. Изменения будут выделены цветом.
  1. Нажмите кнопку **Сохранить**.

{% endlist %}

Если манифест корректен, изменения применятся. Если обновленный манифест содержит ошибку или изменяет поля, которые нельзя редактировать, появится сообщение об ошибке. Нажмите **Подробнее**, чтобы узнать подробности.

## Удаление ресурса Service или Ingress {#delete-service-ingress}

Удаление ресурса `Service` или `Ingress` соответствует выполнению команды `kubectl delete -f <файл_манифеста.yaml>`.

Чтобы удалить ресурс `Service` или `Ingress`:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **Сеть** и тип ресурса, который нужно удалить: ![arrow](../../../_assets/console-icons/arrow-right-arrow-left.svg) **Services** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **Ingresses**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **Удалить**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}