[Документация Yandex Cloud](../../../index.md) > [Yandex Application Load Balancer](../../index.md) > [Инструменты для Managed Service for Kubernetes](../index.md) > [Gwin](index.md) > Обновление Gwin

# Обновление контроллера Gwin

Чтобы обновить контроллер [Yandex Cloud Gwin](../../../managed-kubernetes/alb-ref/gwin-index.md) до новой версии, выполните следующие шаги:

1. [Сделайте резервную копию ресурсов Gwin](#backup).
1. [Обновите контроллер](#update-controller).

## Перед началом работы {#before-you-begin}

Выберите версию Gwin, до которой хотите обновить контроллер. Актуальная версия Helm-чарта указана в разделе **Состав продукта** в [карточке продукта Yandex Cloud Gwin](https://yandex.cloud/ru/marketplace/products/yc/gwin) в Cloud Marketplace. При обновлении с помощью Helm можно указать другую опубликованную версию чарта.

Чтобы узнать текущую версию Gwin в кластере, выполните команду:

```bash
helm list --all-namespaces
```

Версия приложения указана в поле `APP VERSION`, версия Helm-чарта — в поле `CHART` после имени `gwin-chart`. Выберите версию новее установленной и выполните следующие шаги для обновления.

{% note warning %}

Автоматическое обновление CRD может потребовать предварительной миграции ресурсов. Например, при обновлении до Gwin `v1.11.0` задание обновления завершится ошибкой, если:

* В кластере установлены CRD Gateway API версии `v1.2.1` или ниже и существуют ресурсы `BackendLBPolicy`.
* В кластере существуют ресурсы `GRPCRoute` или `ReferenceGrant`, созданные для соответствующих CRD Gateway API версии `v0.6.2` или ниже.

В этих случаях до обновления согласуйте порядок миграции ресурсов с технической поддержкой.

{% endnote %}

## Сделайте резервную копию ресурсов Gwin {#backup}

Перед обновлением сохраните текущую конфигурацию ресурсов Gwin и связанных с ним ресурсов [Ingress](../../../managed-kubernetes/alb-ref/ingress.md) и [Gateway API](../k8s-gateway-api/index.md):

```bash
kubectl get all,ingress,gateway,httproute,yccertificate \
  -n <пространство_имен> \
  -o yaml > gwin-backup.yaml
```

Где `<пространство_имен>` — пространство имен Kubernetes, в котором установлен контроллер Gwin.

{% cut "Как узнать пространство имен" %}

{% list tabs group=instructions %}

- Консоль управления {#marketplace-namespace}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите [кластер Managed Service for Kubernetes](../../../managed-kubernetes/concepts/index.md#kubernetes-cluster) и перейдите на вкладку **Marketplace**.
  1. В разделе **Установленные приложения** откройте карточку приложения Yandex Cloud Gwin.
  1. На вкладке **Основное**, в разделе **Настройки приложения**, найдите значение поля **Пространство имён**.

- Helm {#helm-namespace}

  Выполните команду, чтобы вывести релизы во всех пространствах имен:

  ```bash
  helm list --all-namespaces
  ```

  Найдите строку, в которой значение поля `CHART` начинается с `gwin-chart`. Пространство имен указано в поле `NAMESPACE`, имя релиза — в поле `NAME`.

{% endlist %}

{% endcut %}

## Обновите контроллер {#update-controller}

При обновлении контроллера Helm-чарт автоматически обновляет [CRD (Custom Resource Definitions)](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/) с помощью задания Kubernetes (Job), которое запускается перед обновлением контроллера. За это отвечает параметр `crdsAutoUpgrade.enabled`, который по умолчанию имеет значение `true`. Если вы отключали автоматическое обновление CRD, включите его перед обновлением контроллера. В команде Helm ниже параметр задан явно.

В зависимости от того, как вы установили Gwin, обновите контроллер с помощью Helm или консоли управления:

{% list tabs group=instructions %}

- Helm {#helm}

  Для приведенной ниже команды требуется Helm версии `3.14.0` или выше.

  Проверьте, что выбранная версия чарта доступна в реестре:

  ```bash
  helm show chart oci://cr.yandex/yc-marketplace/yandex-cloud/gwin/charts/gwin-chart \
    --version <новая_версия_gwin>
  ```

  Где `<новая_версия_gwin>` — выбранная версия Helm-чарта, например `v1.11.0`. В результате команды поле `version` содержит версию чарта, а `appVersion` — версию приложения.

  Если вы ранее явно задавали имена или теги образов в параметрах `controller.image`, `crdsAutoUpgrade.image` или `nodecheck.image`, эти настройки также сохранятся. Перед обновлением сопоставьте их со значениями выбранного чарта, которые можно получить командой `helm show values oci://cr.yandex/yc-marketplace/yandex-cloud/gwin/charts/gwin-chart --version <новая_версия_gwin>`, и при необходимости переопределите параметры с помощью `--set`.

  Выполните команду `helm upgrade`. [Параметр --reset-then-reuse-values](https://helm.sh/docs/helm/helm_upgrade/) использует значения по умолчанию из нового чарта и применяет поверх них пользовательские настройки установленного релиза:

  ```bash
  helm upgrade <имя_релиза_gwin> oci://cr.yandex/yc-marketplace/yandex-cloud/gwin/charts/gwin-chart \
    --version <новая_версия_gwin> \
    --namespace <пространство_имен> \
    --reset-then-reuse-values \
    --set crdsAutoUpgrade.enabled=true
  ```

  Где:
  * `<имя_релиза_gwin>` — имя, заданное при установке Gwin. Указано в поле `NAME` в выводе `helm list -n <пространство_имен>`.
  * `<новая_версия_gwin>` — версия Helm-чарта, которую вы проверили командой `helm show chart`.
  * `<пространство_имен>` — пространство имен Kubernetes, в котором установлен контроллер Gwin.
  * `--set crdsAutoUpgrade.enabled=true` — включает автоматическое обновление CRD, в том числе если оно было отключено в сохраненных параметрах релиза.

  Результат:

  ```text
  Release "gwin" has been upgraded. Happy Helming!
  NAME: gwin
  LAST DEPLOYED: Mon Aug 10 13:59:45 2026
  NAMESPACE: gwin-space
  STATUS: deployed
  REVISION: 2
  DESCRIPTION: Upgrade complete
  ```

- Консоль управления {#marketplace}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог.
  1. [Перейдите](https://console.yandex.cloud/link/managed-kubernetes) в сервис **Managed Service for&nbsp;Kubernetes**.
  1. Выберите [кластер Managed Service for Kubernetes](../../../managed-kubernetes/concepts/index.md#kubernetes-cluster) и перейдите на вкладку **Marketplace**.
  1. В разделе **Установленные приложения** найдите установленное приложение Yandex Cloud Gwin. Если доступна новая версия Gwin, отобразится сообщение **Доступна новая версия приложения**.
  1. Нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) в строке приложения Yandex Cloud Gwin и выберите ![image](../../../_assets/console-icons/pencil.svg) **Редактировать**.
  1. Выберите новую версию Gwin и нажмите кнопку **Сохранить**.

{% endlist %}

## Проверьте результат {#check-result}

1. Проверьте версию Gwin. Версия приложения указана в поле `APP VERSION`, версия Helm-чарта — в поле `CHART` в выводе команды:

   ```bash
   helm list --all-namespaces
   ```

1. Убедитесь, что [под](../../../managed-kubernetes/concepts/index.md#pod) контроллера Gwin перешел в состояние `Running`:

   ```bash
   kubectl get pods -n <пространство_имен>
   ```

   Где `<пространство_имен>` — пространство имен Kubernetes, в котором установлен контроллер Gwin.

   Результат:

   ```text
   NAME                    READY   STATUS    RESTARTS   AGE
   gwin-5f58847bdc-tzfnw   1/1     Running   0          12m
   nodecheck-4sgb4         1/1     Running   0          12m
   nodecheck-bbh57         1/1     Running   0          12m
   nodecheck-rzvtc         1/1     Running   0          12m
   ```

1. Убедитесь, что ресурсы Ingress или Gateway API продолжают обрабатываться и балансировщик Application Load Balancer доступен.

   {% list tabs group=instructions %}

   - Gateway API {#gw}

     Выполните команду:

     ```bash
     kubectl get gateway,httproute -n <пространство_имен>
     ```

     Где `<пространство_имен>` — пространство имен Kubernetes, в котором установлен контроллер Gwin.

     Результат:

     ```text
     NAME                                                   CLASS          ADDRESS      PROGRAMMED   AGE
     gateway.gateway.networking.k8s.io/example-gateway      gwin-default   <IP-адрес>                32h

     NAME                                                             HOSTNAMES         AGE
     httproute.gateway.networking.k8s.io/example-httproute            ["example.com"]   32h
     httproute.gateway.networking.k8s.io/example-redirect-httproute   ["example.com"]   6m56s
     ```

   - Ingress {#ingress}

     Выполните команду:

     ```bash
     kubectl get ingress -n <пространство_имен>
     ```

     Результат:

     ```text
     NAME              CLASS          HOSTS         ADDRESS      PORTS     AGE
     example-ingress   gwin-default   example.com   <IP-адрес>   80, 443   31h
     ```

   {% endlist %}

   В поле `ADDRESS` должен быть указан IP-адрес балансировщика Application Load Balancer.