---
title: Управление ресурсами Service и Ingress в {{ managed-k8s-full-name }}
description: Из статьи вы узнаете, как в {{ yandex-cloud }} управлять ресурсами Service и Ingress в {{ k8s }} с помощью консоли управления без использования kubectl.
alternate:
  - href: ru/managed-kubernetes/operations/kubernetes-console/network.md
    type: text/markdown
    title: Markdown version
---

# Управление ресурсами Service и Ingress

Ресурсы `Service` и `Ingress` в {{ k8s }} обеспечивают взаимодействие между подами и доступ к приложениям снаружи кластера. Консоль управления позволяет управлять этими ресурсами в {{ k8s }} без использования kubectl.

{% note info %}

Для просмотра ресурсов кластера в разделе {{ ui-key.yacloud.k8s.network.label_ingress }} нужна [роль](../../../application-load-balancer/security/index.md#alb-auditor) `alb.auditor` или выше.

{% endnote %}

## Создание ресурса Service или Ingress {#create-service-ingress}

В консоли управления можно создавать ресурсы `Service` и `Ingress` так же, как с помощью команды `kubectl apply -f <файл_манифеста.yaml> -n <имя_пространства_имен>`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_network }}** и тип ресурса, который нужно создать: ![arrows](../../../_assets/console-icons/arrow-right-arrow-left.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_services }}** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_ingresses }}**.
  1. Нажмите кнопку создания выбранного типа ресурса.
  1. В выпадающем списке выберите **{{ ui-key.yacloud.k8s.cluster.field_namespace }}**, в котором будет создан ресурс.
  1. Заполните файл манифеста в соответствии с документацией {{ k8s }}: [Service](https://kubernetes.io/docs/concepts/services-networking/service/), [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/).
  1. Нажмите кнопку **{{ ui-key.yacloud.k8s.cluster.button_create-resource }}**.

{% endlist %}

## Редактирование ресурса Service или Ingress {#edit-service-ingress}

В консоли управления можно редактировать манифесты ресурсов `Service` и `Ingress` в визуальном редакторе. Такой подход соответствует выполнению команды `kubectl apply -f <файл_манифеста.yaml>` и позволяет обновить конфигурацию ресурса без повторного создания.

Список полей, которые можно редактировать, зависит от типа объекта и доступен в [документации {{ k8s }}](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#service-v1-core).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_network }}** и тип ресурса, который нужно отредактировать: ![arrows](../../../_assets/console-icons/arrow-right-arrow-left.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_services }}** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_ingresses }}**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Внесите изменения в файл манифеста в правой части экрана. Изменения будут выделены цветом.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

Если манифест корректен, изменения применятся. Если обновленный манифест содержит ошибку или изменяет поля, которые нельзя редактировать, появится сообщение об ошибке. Нажмите **{{ ui-key.yacloud.common.more }}**, чтобы узнать подробности.

## Удаление ресурса Service или Ingress {#delete-service-ingress}

Удаление ресурса `Service` или `Ingress` соответствует выполнению команды `kubectl delete -f <файл_манифеста.yaml>`.

Чтобы удалить ресурс `Service` или `Ingress`:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![timestamps](../../../_assets/console-icons/timestamps.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_network }}** и тип ресурса, который нужно удалить: ![arrow](../../../_assets/console-icons/arrow-right-arrow-left.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_services }}** или ![arrow](../../../_assets/console-icons/arrow-right-to-square.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_ingresses }}**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}
