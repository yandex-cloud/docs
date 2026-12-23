---
title: Управление политикой обслуживания
description: Следуя данной инструкции, вы сможете управлять политикой обслуживания.
alternate:
  - href: ru/compute/operations/vm-control/vm-update-policies.md
    type: text/markdown
    title: Markdown version
---

# Управление политикой обслуживания


Чтобы включить и настроить [политику обслуживания ВМ](../../concepts/maintenance-policies.md), выполните следующие шаги:

1. [Создайте ВМ с настроенной политикой обслуживания](#create).
1. [Проверьте обработку событий обслуживания](#check).
1. [Подключитесь к ВМ по SSH](#ssh).
1. [Создайте скрипт для отслеживания событий обслуживания ВМ](#script).
1. [Симулируйте наступление события обслуживания ВМ](#simulate).
1. [Опционально. Измените тип политики обслуживания для ВМ](#change-policy).

## Создайте ВМ с настроенной политикой обслуживания {#create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. Начните [создание ВМ Linux](../vm-create/create-linux-vm.md) с именем `mnt-vm1` и образом Ubuntu 22.04 LTS. Настройте доступ по SSH и публичный IP-адрес.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_additional }}** в поле **{{ ui-key.yacloud.compute.components.MaintenancePolicyField.label_maintenance-policy_edr8e }}** выберите **{{ ui-key.yacloud.compute.components.MaintenancePolicyField.option_restart_title_7i3QA }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.create.button_create }}**.

  Для ВМ без GPU время ожидания перед перезапуском составит одну минуту. В консоли управления можно выбрать только тип политики. Чтобы изменить время ожидания, используйте CLI, {{ TF }} или API.

- CLI {#cli}

  Создайте ВМ с политиками обслуживания:

  ```
  FOLDER_ID=$(yc config get folder-id)

  yc compute instance create --name mnt-vm1 --hostname mnt-vm1\
    --folder-id $FOLDER_ID \
    --zone {{ region-id }}-a \
    --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2204-lts \
    --cores=2 --memory=4G --core-fraction=100 \
    --network-interface subnet-name=default-{{ region-id }}-a,ipv4-address=auto,nat-ip-version=ipv4 \
    --ssh-key ~/.ssh/id_ed25519.pub \
    --maintenance-policy restart \
    --maintenance-grace-period 1m
  ```

- {{ TF }} {#tf}

  1. Создайте {{ TF }}-манифест `mnt-vm.tf`:

      ```
      terraform {
        required_providers {
          yandex = {
            source  = "yandex-cloud/yandex"
            version = "~> 0.105.0"
          }
        }
      }

      variable "folder_id" {
        type = string
      }

      data "yandex_compute_image" "vm_image" {
        family = "ubuntu-2204-lts"
      }

      data "yandex_vpc_subnet" "vm_subnet" {
        folder_id = var.folder_id
        name      = "default-{{ region-id }}-a"
      }

      resource "yandex_compute_instance" "vm_instance" {
        name                     = "mnt-vm1"
        folder_id                = var.folder_id
        hostname                 = "mnt-vm1"
        zone                     = "{{ region-id }}-a"
        maintenance_policy       = "restart" # restart| migrate | unspecified
        maintenance_grace_period = "1m"

        resources {
          cores  = 2
          memory = 4
        }

        boot_disk {
          initialize_params {
            image_id = data.yandex_compute_image.vm_image.id
          }
        }

        network_interface {
          subnet_id = data.yandex_vpc_subnet.vm_subnet.id
          nat       = true
        }

        metadata = {
          ssh-keys = "ubuntu:${file("~/.ssh/id_ed25519.pub")}"
        }
      }
      ```

  1. Примените {{ TF }}-манифест:

      ```bash
      export YC_TOKEN=$(yc iam create-token)
      export TF_VAR_folder_id=$(yc config get folder-id)

      terraform init
      terraform apply
      ```

- API {#api}

    Воспользуйтесь методом REST API [create](../../api-ref/Instance/create.md) для ресурса [Instance](../../api-ref/Instance/index.md) или вызовом gRPC API [InstanceService/Create](../../api-ref/grpc/Instance/create.md).

    При создании ВМ задайте параметры [политики обслуживания](../../concepts/maintenance-policies.md): тип политики (`maintenancePolicy`) `RESTART`, интервал ожидания (`maintenanceGracePeriod`) 60 секунд.

{% endlist %}

## Проверьте обработку событий обслуживания {#check}

Проверить конфигурацию политик обслуживания ВМ после ее создания можно с помощью CLI. Выполните команду:

```
yc compute instance get --name=mnt-vm1 --format=json | grep maintenance
```

Ожидаемый результат:

```
  "maintenance_policy": "RESTART",
  "maintenance_grace_period": "60s"
```

## Подключитесь к ВМ по SSH {#ssh}

Получите IP-адрес ВМ и сохраните его в переменную, а затем подключитесь к ВМ по SSH с именем вашего пользователя:

```
VM_IP=$(yc compute instance get --name=mnt-vm1 --format=json | jq -r '.network_interfaces[0].primary_v4_address.one_to_one_nat.address')

ssh <имя_пользователя>@$VM_IP
```

## Создайте скрипт для отслеживания событий обслуживания ВМ {#script}

Создайте файл `mnt-pol.sh` и добавьте в него следующий код:

```
#!/bin/bash

while true
do 
  echo -n `date`" : "
  curl \
    --silent \
    --header Metadata-Flavor:Google http://metadata.google.internal/computeMetadata/v1/instance/maintenance-event
  echo
  sleep 1
done
```

Запустите скрипт:

```
chmod u+x mnt-pol.sh
./mnt-pol.sh
```

## Симулируйте наступление события обслуживания ВМ {#simulate}

Симулировать наступление события обслуживания с помощью CLI. Выполните команду:

```
yc compute instance simulate-maintenance-event --name=mnt-vm1
```

Убедитесь, что событие отображается в терминале:

```
yc-user@mnt-vm1:~$ ./mnt-pol.sh
Tue Jan 16 14:14:40 UTC 2024 : NONE
Tue Jan 16 14:14:41 UTC 2024 : NONE
...
Tue Jan 16 14:23:38 UTC 2024 : NONE
Tue Jan 16 14:23:39 UTC 2024 : TERMINATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:23:40 UTC 2024 : TERMINATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:23:41 UTC 2024 : TERMINATE_ON_HOST_MAINTENANCE
...
Tue Jan 16 14:24:48 UTC 2024 : TERMINATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:24:49 UTC 2024 : NONE
```

## Измените тип политики обслуживания для ВМ {#change-policy}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог, в котором находится ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. На панели слева выберите ![server](../../../_assets/console-icons/server.svg) **{{ ui-key.yacloud.compute.instances_jsoza }}** и нажмите на имя ВМ `mnt-vm1`.
  1. На панели над вкладками нажмите кнопку ![image](../../../_assets/console-icons/pencil.svg) **{{ ui-key.yacloud.common.edit }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_additional }}** в поле **{{ ui-key.yacloud.compute.components.MaintenancePolicyField.label_maintenance-policy_edr8e }}** выберите **{{ ui-key.yacloud.compute.components.MaintenancePolicyField.option_migrate_title_91Mwf }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instance.edit.button_update }}**.

- CLI {#cli}

  Изменить тип политики обслуживания для ВМ можно указав новое значение параметра `--maintenance-policy` командой:

  ```
  yc compute instance update --name=mnt-vm1 --maintenance-policy=migrate
  ```

{% endlist %}

Симулируйте наступление события обслуживания с помощью CLI:

```
yc compute instance simulate-maintenance-event --name=mnt-vm1
```

Снова запустите скрипт и убедитесь, что политика изменилась:

```
yc-user@mnt-vm1:~$ ./mnt-pol.sh
Tue Jan 16 14:32:09 UTC 2024 : NONE
Tue Jan 16 14:32:10 UTC 2024 : NONE
...
Tue Jan 16 14:32:23 UTC 2024 : MIGRATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:32:24 UTC 2024 : MIGRATE_ON_HOST_MAINTENANCE
...
Tue Jan 16 14:33:23 UTC 2024 : MIGRATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:33:24 UTC 2024 : MIGRATE_ON_HOST_MAINTENANCE
Tue Jan 16 14:33:25 UTC 2024 : NONE
```
