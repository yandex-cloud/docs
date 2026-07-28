---
title: Создание группы узлов
description: Следуя данной инструкции, вы сможете создать группы узлов.
alternate:
  - href: ru/managed-kubernetes/operations/node-group/node-group-create.md
    type: text/markdown
    title: Markdown version
---

# Создание группы узлов


Эта инструкция описывает создание [облачной группы узлов](../../concepts/index.md#node-group) — группы виртуальных машин с одинаковой конфигурацией в [кластере {{ managed-k8s-name }}](../../concepts/index.md#kubernetes-cluster), на которых запускаются пользовательские контейнеры.

Чтобы использовать физические серверы, [создайте группу узлов на серверах {{ baremetal-name }}](../baremetal-group/create-baremetal.md) или [подключите внешние узлы](../external-nodes-connect.md).

## Перед началом работы {#before-you-begin}

1. [Создайте кластер](../kubernetes-cluster/kubernetes-cluster-create.md) {{ managed-k8s-name }}.
1. Убедитесь, что в [облаке](../../../resource-manager/concepts/resources-hierarchy.md#cloud) достаточно [свободных ресурсов](../../concepts/limits.md) для создания группы узлов.

## Создать группу узлов {#create-node-group}

{% list tabs group=instructions %}

- Консоль управления {#console}

  {% include [node-group-create](../../../_includes/managed-kubernetes/node-group-create.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания группы узлов {{ managed-k8s-name }}:

     ```bash
     {{ yc-k8s }} node-group create --help
     ```

  1. Укажите параметры группы узлов {{ managed-k8s-name }} в команде создания (в примере приведены не все доступные параметры):

     ```bash
     {{ yc-k8s }} node-group create \
       --allowed-unsafe-sysctls <имена_небезопасных_параметров_ядра> \
       --cluster-name <имя_кластера> \
       --cores <количество_vCPU> \
       --core-fraction <гарантированная_доля_vCPU> \
       --daily-maintenance-window <настройки_окна_обновлений> \
       --disk-size <размер_хранилища_ГБ> \
       --disk-type <тип_хранилища> \
       --fixed-size <фиксированное_количество_узлов_в_группе> \
       --max-expansion <расширение_размера_группы_при_обновлении> \
       --max-unavailable <количество_недоступных_узлов_при_обновлении> \
       --location zone=[<зона_доступности>],subnet-id=[<идентификатор_подсети>] \
       --memory <количество_ГБ_RAM> \
       --name <имя_группы_узлов> \
       --network-acceleration-type <тип_ускорения_сети> \
       --network-interface security-group-ids=[<идентификаторы_групп_безопасности>],ipv4-address=<способ_назначения_IP-адреса> \
       --platform-id <идентификатор_платформы> \
       --container-runtime containerd \
       --preemptible \
       --public-ip \
       --template-labels <ключ_облачной_метки=значение_облачной_метки> \
       --node-labels <ключ_k8s-метки=значение_k8s-метки> \
       --version <версия_{{ k8s }}_на_узлах_группы> \
       --node-name <шаблон_имени_узлов> \
       --node-taints <taint-политики> \
       --container-network-settings pod-mtu=<значение_MTU_для_подов_группы> \
       --max-expansion <предел_расширения_группы_узлов> \
       --max-unavailable <предел_недоступных_узлов> \
       --reserved-instance-pool-id <идентификатор_пула_резервов>
     ```

     Где:
     * `--allowed-unsafe-sysctls` — разрешение на использование узлами группы {{ managed-k8s-name }} [небезопасных параметров ядра](../../concepts/index.md#node-group), через запятую.
     * `--cluster-name` — имя [кластера {{ managed-k8s-name }}](../../concepts/index.md#kubernetes-cluster), в котором будет создана группа узлов.
     * `--cores` — количество vCPU для узлов {{ managed-k8s-name }}.
     * `--core-fraction` — [гарантированная доля vCPU](../../../compute/concepts/performance-levels.md) для узлов {{ managed-k8s-name }}.
     * `--daily-maintenance-window` — начало и длительность интервала времени в UTC, в течение которого запустится [обновление](../../concepts/release-channels-and-updates.md#updates). Параметр не связан с длительностью самого обновления и временем его окончания.
     * `--disk-size` — [размер диска](../../../compute/concepts/disk.md#maximum-disk-size) узла {{ managed-k8s-name }}.
     * `--disk-type` — [тип диска](../../../compute/concepts/disk.md#disks-types) узла {{ managed-k8s-name }}: `network-nvme` или `network-hdd`.
     * Тип масштабирования:

       * `--fixed-size` — фиксированное количество узлов в группе узлов {{ managed-k8s-name }}.
       * `--auto-scale` — настройки [автоматического масштабирования кластера {{ managed-k8s-name }}](../../concepts/node-group/cluster-autoscaler.md):

         * `min` — минимальное количество узлов в группе.
         * `max` — максимальное количество узлов в группе.
         * `initial` — начальное количество узлов в группе.

         {% include [scale-from-zero](../../../_includes/managed-kubernetes/scale-from-zero.md) %}

       Тип масштабирования нельзя изменить после создания группы узлов.

     * `--max-expansion` — максимальное количество узлов, на которое можно увеличить размер группы при ее обновлении.

       {% include [note-expansion-group-vm](../../../_includes/managed-kubernetes/note-expansion-group-vm.md) %}

     * `--max-unavailable` — максимальное количество недоступных узлов группы при ее обновлении.
     * `--location` — [зона доступности](../../../overview/concepts/geo-scope.md) и [подсеть](../../../vpc/concepts/network.md#subnet), в которых будут расположены узлы {{ managed-k8s-name }}. Можно указать несколько вариантов, но нельзя указывать несколько подсетей для одной зоны. Для каждой зоны доступности следует использовать отдельный параметр `--location`.

       {% include [autoscaled-node-group-restriction](../../../_includes/managed-kubernetes/autoscaled-node-group-restriction.md) %}

       Если в одной команде передать параметры `--location`, `--network-interface` и `--public-ip`, [возникнет ошибка](../../qa/troubleshooting.md#conflicting-flags). Расположение группы узлов {{ managed-k8s-name }} достаточно указать в `--location` или `--network-interface`.

       {% include [assign-public-ip-addresses](../../../_includes/managed-kubernetes/assign-public-ip-addresses.md) %}

       {% include [note-vpc-resources](../../../_includes/managed-kubernetes/note-vpc-resources.md) %}

     * `--memory` — количество памяти для узлов {{ managed-k8s-name }}.
     * `--name` — имя группы узлов {{ managed-k8s-name }}.
     * `--network-acceleration-type` — выбор типа [ускорения сети](../../../compute/concepts/software-accelerated-network.md):
       * `standard` — без ускорения.
       * `software-accelerated` — программно ускоренная сеть.

       {% include [note-software-accelerated-network](../../../_includes/managed-kubernetes/note-software-accelerated-network.md) %}

     * `--network-interface` — настройки сети:

       {% include [network-interface](../../../_includes/managed-kubernetes/cli-network-interface.md) %}

     * `--platform-id` — [платформа](../../../compute/concepts/vm-platforms.md) для узлов {{ managed-k8s-name }}.
     * `--container-runtime` — среда запуска контейнеров [containerd](https://containerd.io/).
     * `--preemptible` — флаг, который указывается, если виртуальные машины должны быть [прерываемыми](../../../compute/concepts/preemptible-vm.md).

        
        {% include [preemtible-vm](../../../_includes/managed-kubernetes/note-preemtible-vm.md) %}


     * `--public-ip` — флаг, который указывается, если группе узлов {{ managed-k8s-name }} требуется [публичный IP-адрес](../../../vpc/concepts/address.md#public-addresses).
     * `--template-labels` — [облачные метки](../../concepts/labels.md#cloud-labels-node) ВМ группы узлов. Можно указать несколько меток через запятую.
     * `--node-labels` — [{{ k8s }}-метки](../../concepts/labels.md#k8s-labels) группы узлов.
     * `--version` — версия {{ k8s }} на узлах группы {{ managed-k8s-name }}.
     * `--node-name` — шаблон имени узлов {{ managed-k8s-name }}. Для уникальности имени шаблон должен содержать хотя бы одну переменную:

       {% include [node-name](../../../_includes/managed-kubernetes/node-name.md) %}

     * `--node-taints` — [taint-политики](../../concepts/index.md#taints-tolerations) {{ k8s }}. Можно указать несколько политик.
     * `--container-network-settings` — значение [MTU](https://ru.wikipedia.org/wiki/Maximum_transmission_unit) для сетевых соединений с подами группы. Настройка не применима для кластеров с контроллерами сетевых политик Calico или Cilium.
     * `--reserved-instance-pool-id` — [идентификатор](../../../compute/cli-ref/reserved-instance-pool/list.md) пула резервов ВМ. Подробнее читайте на странице [{#T}](./node-group-create-in-instance-pool.md).
     * Параметры [политики развертывания](../../concepts/node-group/deploy-policy.md) (deploy policy):

        {% include [deploy-policy-parameters-cli](../../../_includes/managed-kubernetes/deploy-policy/parameters-cli.md) %}

     Результат:

     ```text
     done (1m17s)
     id: catpl8c44kii********
     cluster_id: catcsqidoos7********
     ...
         start_time:
           hours: 22
         duration: 36000s
     ```

  1. Чтобы добавить метаданные для узлов, используйте параметр `--metadata` или `--metadata-from-file`.

        {% include [connect-metadata-list](../../../_includes/managed-kubernetes/connect-metadata-list.md) %}

        {% note warning %}

        {% include [node-group-metadata-warning](../../../_includes/managed-kubernetes/node-group-metadata-warning.md) %}

        {% endnote %}

        Добавьте метаданные одним из способов:

        * С помощью `--metadata`: укажите одну или несколько пар `ключ=значение`, разделенных запятыми.

            {% include [metadata-key-explicit](../../../_includes/managed-kubernetes/metadata-key-explicit.md) %}

        * С помощью `--metadata-from-file`: укажите одну или несколько пар `ключ=путь_к_файлу_со_значением`, разделенных запятыми.

            {% include [metadata-key-from-file](../../../_includes/managed-kubernetes/metadata-key-from-file.md) %}

        {% include [node-group-metadata-postponed-update-note](../../../_includes/managed-kubernetes/node-group-metadata-postponed-update-note.md) %}

  1. Чтобы указать [группу размещения](../../../compute/concepts/placement-groups.md) для узлов {{ managed-k8s-name }}:
     1. Получите список групп размещения с помощью команды `yc compute placement-group list`.
     1. Передайте имя или идентификатор группы размещения в параметре `--placement-group` при создании группы узлов {{ managed-k8s-name }}:

        ```bash
        {{ yc-k8s }} node-group create \
        ...
          --placement-group <имя_или_идентификатор_группы_размещения>
        ```

      {% include [placement-groups](../../../_includes/managed-kubernetes/placement-groups.md) %}

- {{ TF }} {#tf}

  Чтобы создать [группу узлов {{ managed-k8s-name }}](../../concepts/index.md#node-group):

  1. В каталоге с [файлом описания кластера](../kubernetes-cluster/kubernetes-cluster-create.md#kubernetes-cluster-create) создайте конфигурационный файл, содержащий параметры новой группы узлов {{ managed-k8s-name }}.

     Пример структуры конфигурационного файла:

     ```hcl
     resource "yandex_kubernetes_node_group" "<имя_группы_узлов>" {
       cluster_id = yandex_kubernetes_cluster.<имя_кластера>.id
       name       = "<имя_группы_узлов>"
       ...
       instance_template {
         name       = "<шаблон_имени_узлов>"
         platform_id = "<платформа_для_узлов>"
         placement_policy {
           placement_group_id = "<группа_размещения>"
         }
         network_acceleration_type = "<тип_ускорения_сети>"
         container_runtime {
           type = "containerd"
         }
         network_interface {
           nat = <назначить_публичные_IP-адреса>
         }
         labels {
           "<имя_облачной_метки>"="<значение_облачной_метки>"
         }
         node_labels {
           "<имя_{{ k8s }}-метки>"="<значение_{{ k8s }}-метки>"
         }
         ...
       }
       ...
       scale_policy {
         <настройки_масштабирования_группы_узлов>
       }
       deploy_policy {
         max_expansion   = <расширение_размера_группы_при_обновлении>
         max_unavailable = <количество_недоступных_узлов_при_обновлении>
       }
       ...
       allocation_policy {
         location {
           zone = "<зона_доступности>"
         }
       }
     }
     ```

     Где:
     * `cluster_id` — идентификатор [кластера {{ managed-k8s-name }}](../../concepts/index.md#kubernetes-cluster).
     * `name` — имя группы узлов {{ managed-k8s-name }}.
     * `instance_template` — параметры узлов {{ managed-k8s-name }}:
       * `name` — шаблон имени узлов {{ managed-k8s-name }}. Для уникальности имени шаблон должен содержать хотя бы одну переменную:

         {% include [node-name](../../../_includes/managed-kubernetes/node-name.md) %}

       * `platform_id` — [платформа](../../../compute/concepts/vm-platforms.md) для узлов {{ managed-k8s-name }}.
       * `placement_group_id` — [группа размещения](../../../compute/concepts/placement-groups.md) для узлов {{ managed-k8s-name }}.

          {% include [placement-groups](../../../_includes/managed-kubernetes/placement-groups.md) %}

       * `network_acceleration_type` — тип [ускорения сети](../../../compute/concepts/software-accelerated-network.md):
         * `standard` — без ускорения.
         * `software-accelerated` — программно ускоренная сеть.

         {% include [note-software-accelerated-network](../../../_includes/managed-kubernetes/note-software-accelerated-network.md) %}

       * `container_runtime`, `type` — среда запуска контейнеров [containerd](https://containerd.io/).
       * `network_interface.nat` — назначение узлам случайных публичных [IP-адресов](../../../vpc/concepts/address.md) из пула адресов {{ yandex-cloud }}: `true` или `false`.

         {% include [public-ip](../../../_includes/managed-kubernetes/public-ip.md) %}

       * `labels` в блоке `instance_template` — [облачные метки](../../concepts/labels.md#cloud-labels-node) ВМ группы узлов. Метки самой группы узлов задаются в параметре `labels` вне блока `instance_template`.
       * `node_labels` — [{{ k8s }}-метки](../../concepts/labels.md#k8s-labels) группы узлов.
       * `reserved_instance_pool_id` — [идентификатор](../../../compute/cli-ref/reserved-instance-pool/list.md) пула резервов ВМ. Подробнее читайте на странице [{#T}](./node-group-create-in-instance-pool.md).
       * `scale_policy` — настройки масштабирования.

         Тип масштабирования нельзя изменить после создания группы узлов.

       * `deploy_policy` — настройки развертывания группы:
         * `max_expansion` — максимальное количество узлов, на которое можно увеличить размер группы при ее обновлении.

           {% include [note-expansion-group-vm](../../../_includes/managed-kubernetes/note-expansion-group-vm.md) %}

         * `max_unavailable` — максимальное количество недоступных узлов группы при ее обновлении.

       * `allocation_policy` — настройки размещения. Содержат блок `location` с параметром `zone` — [зона доступности](../../../overview/concepts/geo-scope.md), в которой вы хотите разместить узлы группы. Вы можете разместить узлы группы с фиксированным типом масштабирования в нескольких зонах доступности, для этого укажите каждую зону доступности в отдельном блоке `location`.

         {% include [autoscaled-node-group-restriction](../../../_includes/managed-kubernetes/autoscaled-node-group-restriction.md) %}

         {% include [note-vpc-resources](../../../_includes/managed-kubernetes/note-vpc-resources.md) %}

     * Чтобы создать группу с фиксированным количеством узлов, добавьте блок `fixed_scale`:

       ```hcl
       resource "yandex_kubernetes_node_group" "<имя_группы_узлов>" {
         ...
         scale_policy {
           fixed_scale {
             size = <количество_узлов_в_группе>
           }
         }
       }
       ```

     * Чтобы создать группу узлов {{ managed-k8s-name }} с [автомасштабированием](../../concepts/node-group/cluster-autoscaler.md), добавьте блок `auto_scale`:

       ```hcl
       resource "yandex_kubernetes_node_group" "<имя_группы_узлов>" {
         ...
         scale_policy {
           auto_scale {
             min     = <минимальное_количество_узлов_в_группе_узлов>
             max     = <максимальное_количество_узлов_в_группе_узлов>
             initial = <начальное_количество_узлов_в_группе_узлов>
           }
         }
       }
       ```

       {% include [scale-from-zero](../../../_includes/managed-kubernetes/scale-from-zero.md) %}

     * Чтобы создать группу узлов {{ managed-k8s-name }} с [прерываемыми ВМ](../../../compute/concepts/preemptible-vm.md), добавьте блок `scheduling_policy`:

       ```hcl
       resource "yandex_kubernetes_node_group" "<имя_группы_узлов>" {
         ...
         instance_template {
           scheduling_policy {
             preemptible = true
           }
         }
       }
       ```

       
       {% include [preemtible-vm](../../../_includes/managed-kubernetes/note-preemtible-vm.md) %}


     * Чтобы добавить метаданные для узлов, передайте их в параметре `instance_template.metadata`.

        {% include [connect-metadata-list](../../../_includes/managed-kubernetes/connect-metadata-list.md) %}

        {% note warning %}

        {% include [node-group-metadata-warning](../../../_includes/managed-kubernetes/node-group-metadata-warning.md) %}

        {% endnote %}

        Добавьте метаданные одним из способов:

        * Укажите одну или несколько пар `ключ=значение`.

            {% include [metadata-key-explicit](../../../_includes/managed-kubernetes/metadata-key-explicit.md) %}

        * Укажите одну или несколько пар `ключ=file(путь_к_файлу_со_значением)`.

            {% include [metadata-key-from-file](../../../_includes/managed-kubernetes/metadata-key-from-file.md) %}

        ```hcl
        resource "yandex_kubernetes_node_group" "<имя_группы_узлов>" {
          ...
          instance_template {
            metadata = {
              "ключ_1" = "значение"
              "ключ_2" = file("<путь_к_файлу_со_значением>")
              ...
            }
            ...
          }
          ...
        }
        ```

        {% include [node-group-metadata-postponed-update-note](../../../_includes/managed-kubernetes/node-group-metadata-postponed-update-note.md) %}

     * Чтобы добавить [DNS-записи](../../../dns/concepts/resource-record.md):

       {% include [node-name](../../../_includes/managed-kubernetes/tf-node-name.md) %}

     Подробнее в [документации провайдера {{ TF }}]({{ tf-provider-k8s-nodegroup }}).
  1. Проверьте корректность конфигурационных файлов.

     {% include [terraform-create-cluster-step-2](../../../_includes/mdb/terraform-create-cluster-step-2.md) %}

  1. Создайте группу узлов {{ managed-k8s-name }}.

     {% include [terraform-create-cluster-step-3](../../../_includes/mdb/terraform-create-cluster-step-3.md) %}

     {% include [Terraform timeouts](../../../_includes/managed-kubernetes/terraform-timeout-nodes.md) %}

- API {#api}

  {% include [api-parameters-case](../../../_includes/managed-kubernetes/api-parameters-case.md) %}

  Воспользуйтесь методом REST API [create](../../managed-kubernetes/api-ref/NodeGroup/create.md) для ресурса [NodeGroup](../../managed-kubernetes/api-ref/NodeGroup/index.md) или вызовом gRPC API [NodeGroupService/Create](../../managed-kubernetes/api-ref/grpc/NodeGroup/create.md) и передайте в запросе:
  * Идентификатор [кластера {{ managed-k8s-name }}](../../concepts/index.md#kubernetes-cluster) в параметре `clusterId`. Его можно получить со [списком кластеров {{ managed-k8s-name }} в каталоге](../kubernetes-cluster/kubernetes-cluster-list.md#list).
  * [Конфигурацию группы узлов {{ managed-k8s-name }}](../../concepts/index.md#config) в параметре `nodeTemplate`.
  * Тип [ускорения сети](../../../compute/concepts/software-accelerated-network.md) в параметре `nodeTemplate.networkSettings.type`.

    {% include [note-software-accelerated-network](../../../_includes/managed-kubernetes/note-software-accelerated-network.md) %}

  * Среду запуска контейнеров [containerd](https://containerd.io/) в параметре `nodeTemplate.containerRuntimeSettings.type`.
  * [Облачные метки](../../concepts/labels.md#cloud-labels-node) ВМ группы узлов в параметре `nodeTemplate.labels`. Метки самой группы узлов задаются в параметре `labels`.
  * [{{ k8s }}-метки](../../concepts/labels.md#k8s-labels) группы узлов в параметре `nodeLabels`.
  * Идентификатор [пула резервов виртуальных машин](../../../compute/concepts/reserved-pools.md) в параметре `nodeTemplate.reservedInstancePoolId`. Подробнее читайте на странице [{#T}](./node-group-create-in-instance-pool.md).
  * [Настройки масштабирования](../../concepts/autoscale.md#ca) в параметре `scalePolicy`.
  
    Тип масштабирования нельзя изменить после создания группы узлов.

    {% include [scale-from-zero](../../../_includes/managed-kubernetes/scale-from-zero.md) %}

  * Настройки развертывания группы узлов в параметре `deployPolicy`:
    * `maxExpansion` — максимальное количество узлов, на которое можно увеличить размер группы при ее обновлении.

      {% include [note-expansion-group-vm](../../../_includes/managed-kubernetes/note-expansion-group-vm.md) %}

    * `maxUnavailable` — максимальное количество недоступных узлов группы при ее обновлении.

  * [Настройки размещения](../../../overview/concepts/geo-scope.md) группы узлов {{ managed-k8s-name }} в параметрах `allocationPolicy`.

    {% include [autoscaled-node-group-restriction](../../../_includes/managed-kubernetes/autoscaled-node-group-restriction.md) %}

    {% include [note-vpc-resources](../../../_includes/managed-kubernetes/note-vpc-resources.md) %}

  * Настройки окна [обновлений](../../concepts/release-channels-and-updates.md#updates) в параметрах `maintenancePolicy`.
  * Параметры [политики развертывания](../../concepts/node-group/deploy-policy.md) (deploy policy):

    {% include [deploy-policy-parameters-api](../../../_includes/managed-kubernetes/deploy-policy/parameters-api.md) %}

  * Список изменяемых настроек в параметре `updateMask`.

    {% include [Note API updateMask](../../../_includes/note-api-updatemask.md) %}

  * Чтобы назначить узлам случайные публичные [IP-адреса](../../../vpc/concepts/address.md) из пула адресов {{ yandex-cloud }}, передайте значение `IPV4` в параметре `nodeTemplate.networkInterfaceSpecs.primaryV4AddressSpec.oneToOneNatSpec.ipVersion`.

    {% include [public-ip](../../../_includes/managed-kubernetes/public-ip.md) %}

  * Чтобы узлы использовали [нереплицируемые диски](../../../compute/concepts/disk.md#disks-types), передайте значение `network-ssd-nonreplicated` для параметра `nodeTemplate.bootDiskSpec.diskTypeId`.

    Размер нереплицируемых дисков можно менять только с шагом 93 ГБ. Максимальный размер такого диска — 4 ТБ.

    {% include [Нереплицируемый диск не имеет резервирования](../../../_includes/managed-kubernetes/nrd-no-backup-note.md) %}

  * Чтобы разрешить использование узлами группы {{ managed-k8s-name }} [небезопасных параметров ядра](../../concepts/index.md#node-group), передайте их имена в параметре `allowedUnsafeSysctls`.

  * Чтобы задать [taint-политики](../../concepts/index.md#taints-tolerations), передайте их значения в параметре `nodeTaints`.

  * Чтобы задать шаблон имени узлов {{ managed-k8s-name }}, передайте его в параметре `nodeTemplate.name`. Для уникальности имени шаблон должен содержать хотя бы одну переменную:

    {% include [node-name](../../../_includes/managed-kubernetes/node-name.md) %}

  * Чтобы создать группу узлов с [прерываемыми ВМ](../../../compute/concepts/preemptible-vm.md), передайте параметр `nodeTemplate.schedulingPolicy.preemptible`.

    
    {% include [preemtible-vm](../../../_includes/managed-kubernetes/note-preemtible-vm.md) %}


  * Чтобы указать [группу размещения](../../../compute/concepts/placement-groups.md) для узлов {{ managed-k8s-name }}, передайте идентификатор группы размещения в параметре `nodeTemplate.placementPolicy.placementGroupId`.

    {% include [placement-groups](../../../_includes/managed-kubernetes/placement-groups.md) %}

  * Чтобы добавить метаданные для узлов, передайте их в параметре `nodeTemplate.metadata`.

    {% include [connect-metadata-list](../../../_includes/managed-kubernetes/connect-metadata-list.md) %}

    {% note warning %}

    {% include [node-group-metadata-warning](../../../_includes/managed-kubernetes/node-group-metadata-warning.md) %}

    {% endnote %}

    Добавьте метаданные, указав одну или несколько пар `ключ=значение`, разделенных запятыми.

    {% include [metadata-key-explicit](../../../_includes/managed-kubernetes/metadata-key-explicit.md) %}

    {% include [node-group-metadata-postponed-update-note](../../../_includes/managed-kubernetes/node-group-metadata-postponed-update-note.md) %}

  * Чтобы добавить [DNS-записи](../../../dns/concepts/resource-record.md), передайте их настройки в параметре `nodeTemplate.networkInterfaceSpecs.primaryV4AddressSpec.dnsRecordSpecs`. В [FQDN](../../../glossary/fqdn.md) записи DNS можно использовать шаблон с переменными для имени узлов `nodeTemplate.name`.

{% endlist %}

Процесс создания группы узлов {{ managed-k8s-name }} может занять несколько минут в зависимости от количества узлов.

{% include [node-vm-explained-short](../../../_includes/managed-kubernetes/node-vm-explained-short.md) %}

{% include [node-vm-manipulation-warning](../../../_includes/managed-kubernetes/node-vm-manipulation-warning.md) %}

## Примеры {#examples}

Создайте группу узлов для кластера {{ managed-k8s-name }} с тестовыми характеристиками:

* Имя — `k8s-demo-ng`.
* Описание — `Test node group`.
* Шаблон имени узлов — `test-{instance.short_id}-{instance_group.id}`.
* [Кластер {{ k8s }}](../../concepts/index.md#kubernetes-cluster) — укажите [идентификатор](../kubernetes-cluster/kubernetes-cluster-list.md) существующего кластера, например `{{ cluster-id }}`.
* [Версия {{ k8s }}](../../concepts/release-channels-and-updates.md) на узлах группы — `1.29`.
* [Платформа](../../../compute/concepts/vm-platforms.md) для узлов — `standard-v3`.
* Количество vCPU для узлов — два.
* [Гарантированная доля vCPU](../../../compute/concepts/performance-levels.md) — 50%.
* [Размер диска](../../../compute/concepts/disk.md#maximum-disk-size) — 64 ГБ.
* [Тип диска](../../../compute/concepts/disk.md#disks-types) — `network-ssd`.
* Количество узлов — один.
* [Политика развертывания](../../concepts/node-group/deploy-policy.md):
    * Максимальное количество узлов, на которое можно расширить группу при ее изменении или обновлении — `3`.
    * Максимальное количество узлов, которые могут быть недоступны в ходе изменения или обновления группы — `1`.
* Объем RAM — два ГБ.
* Окно запуска [обновления](../../concepts/release-channels-and-updates.md#updates) — с 22:00 UTC, длительностью не более десяти часов. Параметры окна не связаны с длительностью самого обновления и временем его окончания.
* Тип [ускорения сети](../../../compute/concepts/software-accelerated-network.md) — `standard` (без ускорения).
* Сетевые настройки:
  * [Идентификатор группы безопасности](../../../vpc/operations/security-group-get-info.md), например `{{ security-group }}`.
  * [Идентификатор подсети](../../../vpc/operations/subnet-get-info.md), например `e9bj3s90g9hm********`.
  * Назначение узлам публичного и внутреннего IP-адресов — включено.
* [{{ k8s }}-метка](../../concepts/labels.md#k8s-labels) — `node-label1=node-value1`.
* [Taint-политика](../../concepts/index.md#taints-tolerations) {{ k8s }} — `taint1=taint-value1:NoSchedule`.
* [Облачная метка](../../concepts/labels.md#cloud-labels-node) — `template-label1=template-value1`.
* Разрешение на использование [небезопасных параметров ядра](../../concepts/index.md#config) — включено. Добавлены параметры `kernel.msg*` и `net.core.somaxconn`.
* ВМ, которая является единственным узлом группы, — [прерываемая](../../../compute/concepts/preemptible-vm.md).

{% list tabs group=instructions %}

- CLI {#cli}

  Выполните следующую команду:

  ```bash
  {{ yc-k8s }} node-group create \
    --name k8s-demo-ng \
    --description 'Test node group' \
    --node-name test-{instance.short_id}-{instance_group.id} \
    --cluster-id {{ cluster-id }} \
    --version 1.29 \
    --platform-id standard-v3 \
    --cores 2 \
    --core-fraction 50 \
    --disk-size 64 \
    --disk-type network-ssd \
    --fixed-size 1 \
    --max-expansion 3 \
    --max-unavailable 1 \
    --memory 2 \
    --daily-maintenance-window 'start=22:00,duration=10h' \
    --network-acceleration-type standard \
    --network-interface security-group-ids={{ security-group }},subnets=e9bj3s90g9hm********,ipv4-address=nat \
    --node-labels node-label1=node-value1 \
    --node-taints taint1=taint-value1:NoSchedule \
    --template-labels template-label1=template-value1 \
    --allowed-unsafe-sysctls='kernel.msg*,net.core.somaxconn' \
    --preemptible
  ```

- {{ TF }}

  1. Разместите конфигурационный файл для группы узлов в каталоге с [файлом описания кластера](../kubernetes-cluster/kubernetes-cluster-create.md#kubernetes-cluster-create).

      ```hcl
      resource "yandex_kubernetes_node_group" "k8s-demo-ng" {
        name        = "k8s-demo-ng"
        description = "Test node group"
        cluster_id  = "{{ cluster-id }}"
        version     = "1.29"
        instance_template {
          name = "test-{instance.short_id}-{instance_group.id}"
          platform_id = "standard-v3"
          resources {
            cores         = 2
            core_fraction = 50
            memory        = 2
          }
          boot_disk {
            size = 64
            type = "network-ssd"
          }
          network_acceleration_type = "standard"
          network_interface {
            security_group_ids = ["{{ security-group }}"]
            subnet_ids         = ["e9bj3s90g9hm********"]
            nat                = true
          }
          scheduling_policy {
            preemptible = true
          }
        }
        scale_policy {
          fixed_scale {
            size = 1
          }
        }
        deploy_policy {
          max_expansion   = 3
          max_unavailable = 1
        }
        maintenance_policy {
          auto_upgrade = true
          auto_repair  = true
          maintenance_window {
            start_time = "22:00"
            duration   = "10h"
          }
        }
        node_labels = {
          node-label1 = "node-value1"
        }
        node_taints = ["taint1=taint-value1:NoSchedule"]
        labels = {
          "template-label1" = "template-value1"
        }
        allowed_unsafe_sysctls = ["kernel.msg*", "net.core.somaxconn"]
      }
      ```

  1. Проверьте корректность конфигурационного файла.

      {% include [terraform-create-cluster-step-2](../../../_includes/mdb/terraform-create-cluster-step-2.md) %}

  1. Создайте группу узлов {{ managed-k8s-name }}.

      {% include [terraform-create-cluster-step-3](../../../_includes/mdb/terraform-create-cluster-step-3.md) %}

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./node-group-create-in-instance-pool.md)
* [{#T}](../../concepts/index.md#node-group)
