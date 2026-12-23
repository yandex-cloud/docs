---
title: Изменить вычислительные ресурсы виртуальной машины
description: Следуя данной инструкции, вы сможете изменить вычислительные ресурсы виртуальной машины.
alternate:
  - href: ru/compute/operations/vm-control/vm-update-resources.md
    type: text/markdown
    title: Markdown version
---

# Изменить вычислительные ресурсы виртуальной машины


После создания ВМ вы можете изменить ее вычислительные ресурсы. Как изменить имя, описание и метки ВМ читайте в разделе [{#T}](vm-update.md).

{% note warning %}

При изменении вычислительных ресурсов ВМ они могут быть перераспределены равномерно по двум [NUMA](https://ru.wikipedia.org/wiki/Неоднородный_доступ_к_памяти)-узлам физического сервера. Это приводит к смене PCI-топологии и возможному изменению адреса сетевого адаптера на PCI-шине.

Учитывайте это при работе с операционными системами, чувствительными к таким изменениям. Например, в ОС Windows настройки сетевого адаптера могут быть сброшены к значениям по умолчанию — получение сетевых настроек по [DHCP](https://ru.wikipedia.org/wiki/DHCP). Как следствие, доступ к ВМ может быть потерян.

{% endnote %}

## Изменить конфигурацию vCPU и RAM {#update-vcpu-ram}

В этом разделе приведена инструкция для изменения количества и производительности ядер процессора (vCPU), а также количества памяти (RAM).

{% note warning %}


{% include [vcpu-note](../../../_includes/compute/vcpu-note.md) %}

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы изменить vCPU и RAM ВМ:

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), которому принадлежит ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. Выберите нужную ВМ в списке.
  1. На панели над вкладками нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg), выберите ![stop](../../../_assets/console-icons/square.svg) **{{ ui-key.yacloud.common.stop }}** и в открывшемся окне подтвердите остановку ВМ.
  1. Подождите, пока ВМ перейдет в статус `Stopped`, и на панели над вкладками нажмите кнопку ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}** измените [конфигурацию](../../concepts/performance-levels.md) ВМ. Для этого:

      * Перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}**.
      * Выберите [платформу](../../concepts/vm-platforms.md).
      * Укажите [гарантированную долю](../../concepts/performance-levels.md) и необходимое количество vCPU, а также объем RAM.
      * При необходимости сделайте ВМ [прерываемой](../../concepts/preemptible-vm.md).

  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instance.edit.button_update }}**.
  1. На панели над вкладками нажмите кнопку ![play](../../../_assets/console-icons/play.svg) **{{ ui-key.yacloud.common.start }}** и в открывшемся окне подтвердите запуск ВМ.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для обновления параметров ВМ:

      ```bash
      yc compute instance update --help
      ```

  1. Получите список ВМ в каталоге по умолчанию:

      {% include [compute-instance-list](../../_includes_service/compute-instance-list.md) %}

  1. Выберите идентификатор (`ID`) или имя (`NAME`) нужной ВМ, например `first-instance`.
  1. Остановите ВМ:

      ```bash
      yc compute instance stop first-instance
      ```

  1. Получите текущую [конфигурацию](../../concepts/performance-levels.md) ВМ вместе с [метаданными](../../concepts/vm-metadata.md):

      ```bash
      yc compute instance get --full first-instance
      ```

  1. Измените конфигурацию ВМ:

      ```bash
      yc compute instance update first-instance \
        --memory 32 \
        --cores 4 \
        --core-fraction 100
      ```

      Данная команда изменит конфигурацию ВМ:
      
      * **Гарантированный уровень vCPU** — на 100%.
      * **vCPU** — на 4.
      * **RAM** — на 32 ГБ.

  1. Запустите ВМ:

      ```bash
      yc compute instance start first-instance
      ```

- API {#api}

  Чтобы изменить vCPU и RAM ВМ, воспользуйтесь методом REST API [update](../../api-ref/Instance/update.md) для ресурса [Instance](../../api-ref/Instance/) или вызовом gRPC API [InstanceService/Update](../../api-ref/grpc/Instance/update.md).

{% endlist %}

## Добавить GPU к существующей виртуальной машине {#add-gpu}

{% note warning %}

{% include [gpu-add-to-vm-notice](../../../_includes/compute/gpu-add-to-vm-notice.md) %}

{% include [gpu-driver-versions](../../../_includes/compute/gpu-driver-versions.md) %}

{% endnote %}

Чтобы добавить [GPU](../../concepts/gpus.md) к существующей ВМ, измените платформу и укажите количество GPU.

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы изменить количество GPU на ВМ:

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), которому принадлежит ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. Выберите нужную ВМ в списке.
  1. На панели над вкладками нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg), выберите ![stop](../../../_assets/console-icons/square.svg) **{{ ui-key.yacloud.common.stop }}** и в открывшемся окне подтвердите остановку ВМ.
  1. Подождите, пока ВМ перейдет в статус `Stopped`, и на панели над вкладками нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}**:

      * Перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-gpu }}**.
      * Выберите одну из [платформ](../../concepts/vm-platforms.md#gpu-platforms):

          * {{ v100-broadwell }}
          * {{ v100-cascade-lake }}
          * {{ a100-epyc }}
          * {{ t4-ice-lake }}
          * {{ t4i-ice-lake }}

      * Выберите одну из предлагаемых конфигураций с необходимым количеством GPU, vCPU и объемом RAM.

  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instance.edit.button_update }}**.
  1. На панели над вкладками нажмите кнопку ![play](../../../_assets/console-icons/play.svg) **{{ ui-key.yacloud.common.start }}** и в открывшемся окне подтвердите запуск ВМ.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для обновления параметров ВМ:

      ```bash
      yc compute instance update --help
      ```

  1. Получите список ВМ в каталоге по умолчанию:

      {% include [compute-instance-list](../../_includes_service/compute-instance-list.md) %}

  1. Выберите идентификатор (`ID`) или имя (`NAME`) нужной ВМ, например `first-instance`.
  1. Остановите ВМ:

      ```bash
      yc compute instance stop first-instance
      ```

  1. Получите текущую [конфигурацию](../../concepts/performance-levels.md) ВМ вместе с [метаданными](../../concepts/vm-metadata.md):

      ```bash
      yc compute instance get --full first-instance
      ```

  1. Измените конфигурацию ВМ:

      ```bash
      yc compute instance update first-instance \
        --platform=standard-v3-t4 \
        --cores=8 \
        --memory=32 \
        --gpus=1
      ```

      После выполнения данной команды изменятся следующие характеристики ВМ:

      * **Платформа** — на {{ t4-ice-lake }}.
      * **vCPU** — на 8.
      * **RAM** — на 32 ГБ.
      * **GPU** — на 1.

  1. Запустите ВМ:

      ```bash
      yc compute instance start first-instance
      ```

- API {#api}

  Чтобы изменить платформу и конфигурацию ВМ, воспользуйтесь методом REST API [update](../../api-ref/Instance/update.md) для ресурса [Instance](../../api-ref/Instance/) или вызовом gRPC API [InstanceService/Update](../../api-ref/grpc/Instance/update.md).

{% endlist %}

## Изменить количество GPU {#update-gpu}

{% note warning %}

{% include [gpu-add-to-vm-notice](../../../_includes/compute/gpu-add-to-vm-notice.md) %}

{% include [gpu-driver-versions](../../../_includes/compute/gpu-driver-versions.md) %}

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы изменить количество [GPU](../../concepts/gpus.md) на существующей ВМ:

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), которому принадлежит ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. Выберите нужную ВМ в списке.
  1. На панели над вкладками нажмите значок ![ellipsis](../../../_assets/console-icons/ellipsis.svg), выберите ![stop](../../../_assets/console-icons/square.svg) **{{ ui-key.yacloud.common.stop }}** и в открывшемся окне подтвердите остановку ВМ.
  1. Подождите, пока ВМ перейдет в статус `Stopped`, и на панели над вкладками нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}**:

      * Перейдите на вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-gpu }}**.
      * Выберите одну из [платформ](../../concepts/vm-platforms.md#gpu-platforms):

          * {{ v100-broadwell }}
          * {{ v100-cascade-lake }}
          * {{ a100-epyc }}
          * {{ t4-ice-lake }}
          * {{ t4i-ice-lake }}

      * Выберите одну из предлагаемых конфигураций с необходимым количеством GPU, vCPU и объемом RAM.

  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instance.edit.button_update }}**.
  1. На панели над вкладками нажмите кнопку ![play](../../../_assets/console-icons/play.svg) **{{ ui-key.yacloud.common.start }}** и в открывшемся окне подтвердите запуск ВМ.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для обновления параметров ВМ:

      ```bash
      yc compute instance update --help
      ```

  1. Получите список ВМ в каталоге по умолчанию:

      {% include [compute-instance-list](../../_includes_service/compute-instance-list.md) %}

  1. Выберите идентификатор (`ID`) или имя (`NAME`) нужной ВМ, например `first-instance`.
  1. Остановите ВМ:

      ```bash
      yc compute instance stop first-instance
      ```

  1. Получите текущую [конфигурацию](../../concepts/performance-levels.md) ВМ вместе с [метаданными](../../concepts/vm-metadata.md):

      ```bash
      yc compute instance get --full first-instancegit
      ```

  1. Измените конфигурацию ВМ:

      ```bash
      yc compute instance update first-instance \
        --gpus=2 \
        --cores=56 \
        --memory=238
      ```

      Данная команда изменит количество GPU на 2. 

      Значения параметров `--cores` (количество vCPU) и `--memory` (размер RAM в ГБ) зависят от платформы и количества GPU. Смотрите [список доступных конфигураций](../../concepts/gpus.md#config).

  1. Запустите ВМ:

      ```bash
      yc compute instance start first-instance
      ```

- API {#api}

  Чтобы изменить количество GPU, воспользуйтесь методом REST API [update](../../api-ref/Instance/update.md) для ресурса [Instance](../../api-ref/Instance/) или вызовом gRPC API [InstanceService/Update](../../api-ref/grpc/Instance/update.md).

{% endlist %}

## Включить программно ускоренную сеть {#enable-software-accelerated-network}

{% note warning %}

Функциональность доступна только по согласованию с вашим аккаунт-менеджером.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы включить [программно ускоренную сеть](../../concepts/software-accelerated-network.md) на существующей ВМ:

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), которому принадлежит ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. Выберите нужную ВМ в списке.
  1. На панели над вкладками нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg), выберите ![stop](../../../_assets/console-icons/square.svg) **{{ ui-key.yacloud.common.stop }}** и в открывшемся окне подтвердите остановку ВМ.
  1. Подождите, пока ВМ перейдет в статус `Stopped`, и нажмите кнопку ![pencil](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_platform }}** откройте вкладку **{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}** и включите опцию **{{ ui-key.yacloud.component.compute.resources.field_sw-accelerated-net }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instance.edit.button_update }}**.
  1. На панели над вкладками нажмите кнопку ![play](../../../_assets/console-icons/play.svg) **{{ ui-key.yacloud.common.start }}** и в открывшемся окне подтвердите запуск ВМ.

{% endlist %}
