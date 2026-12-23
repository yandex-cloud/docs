---
title: Управление ресурсами ConfigMap и Secret в {{ managed-k8s-full-name }}
description: Из статьи вы узнаете, как в {{ yandex-cloud }} управлять ресурсами ConfigMap и Secret в {{ k8s }} с помощью консоли управления без использования kubectl.
alternate:
  - href: ru/managed-kubernetes/operations/kubernetes-console/configuration.md
    type: text/markdown
    title: Markdown version
---

# Управление ресурсами ConfigMap и Secret

Ресурсы `ConfigMap` и `Secret` в {{ k8s }} позволяют хранить и передавать данные для настройки подов. Консоль управления позволяет управлять этими ресурсами в {{ managed-k8s-name }} без использования kubectl.

## Создание ресурса ConfigMap или Secret {#create-configmap-secret}

В консоли управления можно создавать ресурсы `ConfigMap` и `Secret` так же, как с помощью команды `kubectl apply -f <файл_манифеста.yaml> -n <имя_пространства_имен>`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_configuration }}** и тип ресурса, который нужно создать: ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_config-maps }}** или ![lock](../../../_assets/console-icons/lock.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_secrets }}**.
  1. Нажмите кнопку создания для выбранного типа ресурса.
  1. В выпадающем списке выберите **{{ ui-key.yacloud.k8s.cluster.field_namespace }}**, в котором будет создан ресурс.
  1. Заполните файл манифеста в соответствии с документацией {{ k8s }}: [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/), [Secret](https://kubernetes.io/docs/concepts/configuration/secret/).
  1. Нажмите кнопку **{{ ui-key.yacloud.k8s.cluster.button_create-resource }}**.

{% endlist %}

## Редактирование ресурса ConfigMap или Secret {#edit-configmap-secret}

В консоли управления можно редактировать манифесты ресурсов `ConfigMap` и `Secret` в визуальном редакторе. Такой подход соответствует выполнению команды `kubectl apply -f <файл_манифеста.yaml>` и позволяет обновить конфигурацию ресурса без повторного создания.

Список полей, которые можно редактировать, зависит от типа объекта и доступен в [документации {{ k8s }}](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#persistentvolumespec-v1-core).

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}. 
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_configuration }}** и тип ресурса, который нужно отредактировать: ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_config-maps }}** или ![lock](../../../_assets/console-icons/lock.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_secrets }}**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. Внесите изменения в файл манифеста в правой части экрана. Изменения будут выделены цветом.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

{% endlist %}

Если манифест корректен, изменения применятся. Если обновленный манифест содержит ошибку или изменяет поля, которые нельзя редактировать, появится сообщение об ошибке. Нажмите **{{ ui-key.yacloud.common.more }}**, чтобы узнать подробности.

## Удаление ресурса ConfigMap или Secret {#delete-configmap-secret}

Удаление ресурса `ConfigMap` или `Secret` соответствует выполнению команды `kubectl delete -f <файл_манифеста.yaml>`.

Чтобы удалить ресурс `ConfigMap` или `Secret`:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![wrench](../../../_assets/console-icons/wrench.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_configuration }}** и тип ресурса, который нужно удалить: ![file-text](../../../_assets/console-icons/file-text.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_config-maps }}** или ![lock](../../../_assets/console-icons/lock.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_secrets }}**.
  1. В строке ресурса нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![trash-bin](../../../_assets/console-icons/trash-bin.svg) **{{ ui-key.yacloud.common.delete }}**.
  1. В открывшемся окне подтвердите действие.

{% endlist %}
