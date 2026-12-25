---
title: Восстановление кластера с базовым мастером из резервной копии в {{ managed-k8s-full-name }}
description: Как восстановить кластер {{ managed-k8s-name }}, перенеся базовый мастер из зоны ru-central1-b в другую зону доступности, и проверить состояние кластера.
alternate:
  - href: ru/managed-kubernetes/operations/kubernetes-cluster/restore-zonal-cluster.md
    type: text/markdown
    title: Markdown version
---

# Восстановление кластера с базовым мастером из резервной копии

Чтобы восстановить работу кластера, перенесите его [базовый мастер](../../concepts/index.md#master) из зоны доступности `ru-central1-b` в другую зону доступности.

Если кластер находится в статусе `STOPPED`, при переносе {{ managed-k8s-name }} сначала автоматически восстанавливает кластер из резервной копии, а затем переносит базовый мастер в указанную зону. Чтобы запустить оба этапа, достаточно указать новое размещение мастера.

Чтобы перенести базовый мастер в другую зону доступности:

{% list tabs group=instructions %}

- CLI {#cli}

   {% include [cli-install](../../../_includes/cli-install.md) %}

   {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

   1. Посмотрите справку по изменению кластера:

      ```bash
      {{ yc-k8s }} cluster update --help
      ```

   1. Создайте подсеть в зоне доступности `ru-central1-e` в той же облачной сети, что и кластер:

      ```bash
      yc vpc subnet create \
         --folder-id <идентификатор_каталога> \
         --name <название_подсети> \
         --zone ru-central1-e \
         --network-id <идентификатор_сети> \
         --range <диапазон_подсети>
      ```

      В команде укажите параметры подсети:

      * `--folder-id` — [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md).
      * `--name` — название подсети.
      * `--zone` — зона доступности.
      * `--network-id` — идентификатор сети, в которую входит новая подсеть.
      * `--range` — диапазон IPv4-адресов новой подсети в формате CIDR, например `10.0.0.0/22`. Выберите диапазон с префиксом от `/16` до `/28`, который не пересекается с другими подсетями в той же сети.

   1. Перенесите мастер в другую зону доступности:

      ```bash
      {{ yc-k8s }} cluster update \
         --folder-id <идентификатор_каталога> \
         --id <идентификатор_кластера> \
         --master-location subnet-id=<идентификатор_новой_подсети>,zone=ru-central1-e
      ```

      Где:

      * `--folder-id` — идентификатор каталога.
      * `--id` — [идентификатор кластера](kubernetes-cluster-list.md).
      * `--master-location` — параметры размещения мастера:
        * `subnet-id` — идентификатор новой подсети.
        * `zone` — зона доступности.

- {{ TF }} {#tf}

   {% include [master-tf-mifration-warning](../../../_includes/managed-kubernetes/master-tf-mifration-warning.md) %}

   1. Если в конфигурации мастера используется блок `zonal`, замените его одним блоком `master_location`. Сохраните исходные значения `subnet_id` и `zone`. Если уже используется `master_location`, перейдите к добавлению новой подсети.

      **Старый формат**:

      ```hcl
      resource "yandex_kubernetes_cluster" "<название_кластера>" {
         ...
         master {
            ...
            zonal {
               subnet_id = yandex_vpc_subnet.my-old-subnet.id
               zone      = "ru-central1-b"
            }
         }
         ...
      }
      ```

      **Новый формат**:

      ```hcl
      resource "yandex_kubernetes_cluster" "<название_кластера>" {
         ...
         master {
            ...
            master_location {
               subnet_id = yandex_vpc_subnet.my-old-subnet.id
               zone      = "ru-central1-b"
            }
         }
         ...
      }
      ```

   1. Убедитесь, что изменений в параметрах ресурсов {{ TF }} не обнаружено:

      ```bash
      terraform plan
      ```

      Если {{ TF }} обнаружил изменения, проверьте значения всех параметров кластера — они должны соответствовать текущему состоянию.

   1. Добавьте ресурс `yandex_vpc_subnet` для новой подсети в сети кластера. В блоке `master_location` укажите новую подсеть и ее зону доступности:

      ```hcl
      resource "yandex_vpc_subnet" "my-new-subnet" {
         name           = "<название_подсети>"
         zone           = "ru-central1-e"
         network_id     = yandex_vpc_network.k8s-network.id
         v4_cidr_blocks = ["<диапазон_подсети>"]
      }

      ...

      resource "yandex_kubernetes_cluster" "<название_кластера>" {
         ...
         master {
            ...
            master_location {
               subnet_id = yandex_vpc_subnet.my-new-subnet.id
               zone      = "ru-central1-e"
            }
         }
         ...
      }
      ```

      Для кластера старая подсеть `my-old-subnet` заменяется на подсеть `my-new-subnet` с параметрами:

      * `name` — название подсети.
      * `zone` — зона доступности `ru-central1-e`.
      * `network_id` — идентификатор сети, в которую входит новая подсеть.
      * `v4_cidr_blocks` — список диапазонов IPv4-адресов новой подсети в формате CIDR. Укажите свободный диапазон с префиксом от `/16` до `/28`, например `10.0.0.0/22`.

   1. Проверьте корректность конфигурационного файла.

      {% include [terraform-validate](../../../_includes/mdb/terraform/validate.md) %}

   1. Проверьте план и примените изменения. План должен предусматривать создание подсети в `ru-central1-e` и обновление существующего кластера. Если {{ TF }} планирует удалить или пересоздать кластер или группу узлов, исправьте конфигурацию перед применением.

      {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

{% endlist %}


## Проверьте результат переноса {#verify}

Проверьте состояние кластера:

```bash
{{ yc-k8s }} cluster get --id <идентификатор_кластера>
```

Убедитесь, что в поле `status` указано значение `RUNNING`.
