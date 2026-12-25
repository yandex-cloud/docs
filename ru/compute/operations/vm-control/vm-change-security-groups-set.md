---
alternate:
  - href: ru/compute/operations/vm-control/vm-change-security-groups-set.md
    type: text/markdown
    title: Markdown version
---
# Изменить группы безопасности сетевого интерфейса виртуальной машины

[Сетевому интерфейсу](../../concepts/network.md) ВМ можно назначить одновременно несколько [групп безопасности](../../../vpc/operations/security-group-create.md).

Как изменить имя, описание и метки ВМ читайте в разделе [{#T}](vm-update.md).

{% list tabs group=instructions %}

- Консоль управления {#console}

  Чтобы изменить перечень применяемых к виртуальной машине групп безопасности:
  
  1. В [консоли управления]({{ link-console-main }}) выберите каталог, которому принадлежит ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. Нажмите на имя нужной ВМ.
  1. Измените группы безопасности сетевого интерфейса ВМ в блоке **{{ ui-key.yacloud.compute.instance.overview.label_network-interface }}**:
     
     * В правом верхнем углу блока нажмите ![image](../../../_assets/console-icons/ellipsis.svg) и выберите ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.compute.instance.overview.button_edit-network-interface }}**.
     * В открывшемся окне в поле **{{ ui-key.yacloud.compute.instance.edit-network-interface.field_security-groups-ids }}** добавьте или удалите применяемые к сетевому интерфейсу ВМ группы безопасности.
     * Нажмите кнопку **{{ ui-key.yacloud.common.save }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды [CLI](../../../cli/) для изменения сетевого интерфейса ВМ:

     ```bash
     yc compute instance update-network-interface --help
     ```

  1. Получите список ВМ в [каталоге](../../../resource-manager/concepts/resources-hierarchy.md#folder) по умолчанию:

     {% include [compute-instance-list](../../_includes_service/compute-instance-list.md) %}

  1. Получите список сетевых интерфейсов нужной ВМ и групп безопасности, которые к ним применены:

     ```bash
     yc compute instance get <имя_или_идентификатор_ВМ>
     ```

     Результат:

     ```yml
     ...
     network_interfaces:
       - index: "0"
         mac_address: d0:0d:24:**:**:**
         subnet_id: e2lpp96bvvgp********
         primary_v4_address:
           address: 10.128.0.33
         security_group_ids:
           - enpi8m85mj14********
     ...
     ```

     Сохраните значение поля `index` нужного сетевого интерфейса.

  1. Получите список групп безопасности в каталоге:

     ```bash
     yc vpc security-group list
     ```

  1. Назначьте сетевому интерфейсу новый набор групп безопасности:

     ```bash
     yc compute instance update-network-interface <имя_или_идентификатор_ВМ> \
       --network-interface-index <номер_интерфейса> \
       --security-group-id <идентификатор_группы_1> \
       --security-group-id <идентификатор_группы_2>
     ```

     Где:

     * `--network-interface-index` — сохраненный ранее номер сетевого интерфейса ВМ.
     * `--security-group-id` — идентификатор группы безопасности. Чтобы назначить несколько групп, повторите параметр для каждой.

     Команда заменяет весь набор групп безопасности интерфейса. Чтобы добавить группу к уже назначенным, укажите в параметре и новые, и прежние группы.

     Чтобы убрать с интерфейса все группы безопасности, используйте параметр `--clear-security-groups`.

- {{ TF }} {#tf}

  {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. Укажите группы безопасности в параметре `security_group_ids` блока `network_interface` нужного сетевого интерфейса в конфигурации ресурса `yandex_compute_instance`:

     ```hcl
     resource "yandex_compute_instance" "vm-1" {
       ...
       network_interface {
         ...
         security_group_ids = ["<идентификатор_группы_1>", "<идентификатор_группы_2>"]
       }
     }
     ```

     Более подробную информацию о параметрах ресурса `yandex_compute_instance` читайте в [документации провайдера]({{ tf-provider-resources-link }}/compute_instance).

  1. Примените изменения:

     {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

     Проверить новый набор групп безопасности можно в [консоли управления]({{ link-console-main }}) или с помощью команды CLI:

     ```bash
     yc compute instance get <имя_или_идентификатор_ВМ>
     ```

- API {#api}

  Чтобы изменить группы безопасности сетевого интерфейса ВМ, воспользуйтесь методом REST API [updateNetworkInterface](../../api-ref/Instance/updateNetworkInterface.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/UpdateNetworkInterface](../../api-ref/grpc/Instance/updateNetworkInterface.md). Передайте новый список групп в поле `securityGroupIds` и укажите `securityGroupIds` в поле `updateMask`.

{% endlist %}
