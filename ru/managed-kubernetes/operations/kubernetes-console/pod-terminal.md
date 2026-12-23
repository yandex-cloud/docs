---
title: Подключение к терминалу запущенного контейнера в {{ managed-k8s-full-name }}
description: Из статьи вы узнаете, как в {{ yandex-cloud }} подключиться к терминалу запущенного контейнера в {{ k8s }} с помощью консоли управления без использования kubectl.
alternate:
  - href: ru/managed-kubernetes/operations/kubernetes-console/pod-terminal.md
    type: text/markdown
    title: Markdown version
---

# Подключение к терминалу запущенного контейнера

Из консоли управления {{ managed-k8s-name }} можно подключиться к запущенному в поде контейнеру и выполнять команды без его перезапуска или остановки. Такой подход соответствует выполнению команды `kubectl exec -it <имя_пода> -- <название_оболочки>` и позволяет, например, смотреть логи в ходе отладки, перезапускать службы и менять конфигурацию.

Чтобы подключиться к терминалу:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите]({{ link-console-main }}/link/managed-kubernetes) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_managed-kubernetes }}**.
  1. Выберите кластер {{ managed-k8s-name }}.
  1. На вкладке **{{ ui-key.yacloud.k8s.cluster.switch_k8s-resources }}** выберите раздел ![image](../../../_assets/console-icons/person-worker.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_workloads }}** → ![image](../../../_assets/console-icons/cube.svg) **{{ ui-key.yacloud.k8s.Cluster.K8sManagementNext.menu_pods }}**.
  1. В строке пода нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![Terminal](../../../_assets/console-icons/terminal.svg) **{{ ui-key.yacloud.k8s.WorkloadsActions.pod-exec_jwJ3R }}**.

      В нижней части экрана откроется терминал.
  
  1. (Опционально) Если в поде несколько контейнеров, откроется терминал первого контейнера, указанного в манифесте пода в поле `spec.containers`.
  
      Чтобы перейти в оболочку другого контейнера, в левом верхнем углу терминала в выпадающем списке выберите нужный.

  Запустится командная оболочка, установленная в контейнере по умолчанию.

  {% note warning %}

  При попытке войти в терминал контейнеров, развернутых из [минимальных или distroless-образов](https://docs.docker.com/dhi/core-concepts/distroless/), в которых нет оболочки, возникнет ошибка:
  
  `Ошибка подключения. Оболочка терминала не найдена`
    
  В таких случаях для подключения рекомендуется использовать [эфемерные контейнеры](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/).

  {% endnote %}

{% endlist %}

#### Полезные ссылки {#see-also}

[{#T}](../../concepts/index.md#pod)
