[Документация Yandex Cloud](../../../index.md) > [Yandex Managed Service for Kubernetes](../../index.md) > [Пошаговые инструкции](../index.md) > Работа с объектами Kubernetes из консоли управления > Подключение к терминалу запущенного контейнера

# Подключение к терминалу запущенного контейнера

Из консоли управления Managed Service for Kubernetes можно подключиться к запущенному в поде контейнеру и выполнять команды без его перезапуска или остановки. Такой подход соответствует выполнению команды `kubectl exec -it <имя_пода> -- <название_оболочки>` и позволяет, например, смотреть логи в ходе отладки, перезапускать службы и менять конфигурацию.

Чтобы подключиться к терминалу:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder).
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите кластер Managed Service for Kubernetes.
  1. На вкладке **Ресурсы Kubernetes** выберите раздел ![image](../../../_assets/console-icons/person-worker.svg) **Рабочая нагрузка** → ![image](../../../_assets/console-icons/cube.svg) **Поды**.
  1. В строке пода нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg) и выберите ![Terminal](../../../_assets/console-icons/terminal.svg) **Подключиться**.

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

[Под](../../concepts/index.md#pod)