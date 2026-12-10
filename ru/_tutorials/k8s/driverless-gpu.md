# Использование групп узлов с GPU без предустановленных драйверов


Вы можете использовать группы узлов {{ managed-k8s-name }} для рабочих нагрузок на видеопроцессорах ([GPU](../../compute/concepts/gpus.md)) без предустановленных драйверов. Приложение [GPU Operator](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/overview.html) позволит вам самостоятельно выбрать подходящую версию драйвера.

Чтобы подготовить кластер и группу узлов {{ managed-k8s-name }} без предустановленных драйверов к запуску рабочих нагрузок:

1. [Установите GPU Operator](#install-gpu-operator).
1. [Проверьте правильность установки драйверов](#check-install).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).


## Необходимые платные ресурсы {#paid-resources}

* Мастер {{ managed-k8s-name }} ([тарифы {{ managed-k8s-name }}](../../managed-kubernetes/pricing.md)).
* Узлы кластера {{ managed-k8s-name }}: использование вычислительных ресурсов и хранилища ([тарифы {{ compute-full-name }}](../../compute/pricing.md)).
* Публичные IP-адреса для мастера и узлов кластера {{ managed-k8s-name }}, если для них включен публичный доступ ([тарифы {{ vpc-full-name }}](../../vpc/pricing.md#prices-public-ip)).


## Перед началом работы {#before-you-begin}

1. {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

1. {% include [configure-sg-manual](../../_includes/managed-kubernetes/security-groups/configure-sg-manual-lvl3.md) %}

    {% include [sg-common-warning](../../_includes/managed-kubernetes/security-groups/sg-common-warning.md) %}

1. [Создайте кластер {{ managed-k8s-name }}](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-create.md) любой подходящей конфигурации. При создании укажите группы безопасности, подготовленные ранее.

1. [Создайте группу узлов {{ managed-k8s-name }}](../../managed-kubernetes/operations/node-group/node-group-create.md) с настройками:
   * **{{ ui-key.yacloud.compute.instances.create.section_platform }}** — перейдите на вкладку **GPU** и выберите подходящую платформу.
   * **{{ ui-key.yacloud.k8s.node-groups.create.field_driverless-gpu }}** — выберите опцию.
   * **{{ ui-key.yacloud.mdb.forms.field_security-group }}** — выберите созданные ранее группы безопасности.
   * **{{ ui-key.yacloud.k8s.node-groups.create.field_node-taints }}** — укажите [taint-политику](../../managed-kubernetes/concepts/index.md#taints-tolerations) `nvidia.com/gpu=true:NoSchedule`.

   {% include [cgroups-v2-platform](../../_includes/managed-kubernetes/cgroups-v2-platform.md) %}

1. {% include [Настройка kubectl](../../_includes/managed-kubernetes/kubectl-install.md) %}

## Требования к версиям компонентов {#version-requirements}

Начиная с версии {{ k8s }} `1.30` для корректной работы группы узлов с GPU без предустановленных драйверов требуются:

* GPU Operator версии `24.9.2`.

* Драйвер NVIDIA версии `550.144.03` или выше.

При использовании компонентов более старых версий могут возникнуть ошибки компиляции драйверов.

## Установите GPU Operator {#install-gpu-operator}

1. {% include [Установка Helm](../../_includes/managed-kubernetes/helm-install.md) %}

1. Установите GPU Operator:

    ```bash
    helm repo add nvidia https://helm.ngc.nvidia.com/nvidia && \
    helm repo update && \
    helm install \
      --namespace gpu-operator \
      --create-namespace \
      --version 24.9.2 \
      --set driver.version=550.144.03 \
      gpu-operator nvidia/gpu-operator
    ```

    В параметре `driver.version` укажите версию драйвера NVIDIA®. В примере используется минимальная рекомендуемая версия `550.144.03`. Если ее не указать, GPU Operator установит версию [по умолчанию](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/platform-support.html#gpu-operator-component-matrix).

    {% note info %}

    Рекомендуемая версия драйверов — [550.144.03](https://docs.nvidia.com/datacenter/tesla/tesla-release-notes-550-144-03/index.html) или выше.

    {% endnote %}

    GPU Operator будет установлен с параметрами по умолчанию. Подробнее о параметрах смотрите в [официальной документации](https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/getting-started.html#common-chart-customization-options).

    {% note tip %}

    Вы можете посмотреть значения параметров в конфигурационном файле `values.yaml` Helm-чарта. Для этого скачайте архив Helm-чарта командой `helm pull --untar nvidia/gpu-operator`.

    {% endnote %}

## Проверьте правильность установки драйверов {#check-install}

Найдите под с драйвером NVIDIA:

```bash
kubectl get pods --namespace gpu-operator
```

В выводе найдите под с именем, начинающимся с `nvidia-driver-daemonset-`, и получите логи его контейнера `nvidia-driver-ctr`. Укажите фактическое имя пода из вывода команды:

```bash
kubectl --namespace gpu-operator logs <имя_пода> --container nvidia-driver-ctr
```

Они должны содержать сообщение об успешной установке драйвера, например:

```text
Defaulted container "nvidia-driver-ctr" out of: nvidia-driver-ctr, k8s-driver-manager (init)
DRIVER_ARCH is x86_64
Creating directory NVIDIA-Linux-x86_64-<версия_драйвера>
Verifying archive integrity... OK
Uncompressing NVIDIA Accelerated Graphics Driver for Linux-x86_64 <версия_драйвера>

...

Loading NVIDIA driver kernel modules...
+ modprobe nvidia
+ modprobe nvidia-uvm
+ modprobe nvidia-modeset

...

Done, now waiting for signal
```

Теперь вы можете запускать рабочие нагрузки с GPU согласно руководству [Запуск рабочих нагрузок с GPU](../../managed-kubernetes/tutorials/running-pod-gpu.md).

## Решение проблем {#troubleshooting}

### Ошибки компиляции драйверов {#compilation-error}

Если при установке драйверов возникают ошибки компиляции:

1. Убедитесь, что установлен GPU Operator версии `24.9.2`:

    ```bash
    helm list -n gpu-operator
    ```

1. Используйте предварительно скомпилированные драйверы:

    ```bash
    helm upgrade gpu-operator nvidia/gpu-operator \
      --namespace gpu-operator \
      --version 24.9.2 \
      --set driver.usePrecompiled=true \
      --set driver.version=550
    ```

## Удалите созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Удалите ресурсы, которые вы больше не будете использовать, во избежание списания средств за них:

1. [Удалите кластер {{ k8s }}](../../managed-kubernetes/operations/kubernetes-cluster/kubernetes-cluster-delete.md).
1. Если вы создавали сервисные аккаунты, [удалите их](../../iam/operations/sa/delete.md).
