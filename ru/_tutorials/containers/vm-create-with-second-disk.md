# Создание ВМ с {{ coi }} и дополнительным томом для Docker-контейнера


В этой инструкции вы создадите [виртуальную машину](../../compute/concepts/vm.md) из образа [{{ coi }}](../../cos/concepts/index.md), в которой будет [Docker-контейнер](/blog/posts/2022/03/docker-containers) с запущенным MongoDB и подключенным дополнительным [томом](../../container-registry/concepts/docker-volume.md) объемом 10 ГБ.

## Перед началом работы {#before-you-begin}

Если нужный Docker-образ загружен в {{ cloud-registry-full-name }}, создайте [сервисный аккаунт](../../iam/operations/sa/create.md) с ролью [`cloud-registry.artifacts.puller`](../../cloud-registry/security/index.md#cloud-registry-artifacts-puller) на используемый [реестр](../../cloud-registry/concepts/registry.md). От его имени ВМ на базе {{ coi }} будет скачивать из реестра Docker-образ.

## Создайте ВМ на базе образа {{ coi }} и дополнительным томом для Docker-контейнера {#create-vm}

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды CLI для создания ВМ:

     ```bash
     yc compute instance create-with-container --help
     ```

  1. Подготовьте [спецификацию Docker Compose](../../cos/concepts/coi-specifications.md#compose-spec). Сохраните следующие данные в файл `docker-compose.yaml`:

     ```yaml
     version: '3.4'
     services:
       app2:
         container_name: container-name
         image: "mongo:latest"
         ports:
           - "27017:27017"
         restart: always
         volumes:
           - /home/yc-user/coi-data:/data
     x-yc-disks:
       - device_name: coi-data
         fs_type: ext4
         host_path: /home/yc-user/coi-data
     ```

     При создании ВМ через CLI, создается пользователь по умолчанию — `yc-user`.

  1. Создайте ВМ с несколькими дисками:

     ```bash
     yc compute instance create-with-container \
       --name coi-vm \
       --zone <зона_доступности> \
       --create-boot-disk size=30 \
       --create-disk name=data-disk,size=10,device-name=coi-data \
       --network-interface subnet-name=<имя_подсети>,nat-ip-version=ipv4 \
       --ssh-key <путь_к_открытой_части_SSH-ключа> \
       --service-account-name <имя_сервисного_аккаунта> \
       --docker-compose-file docker-compose.yaml
     ```

     Где:

     * `--name` — имя ВМ.
     * `--zone` — [зона доступности](../../overview/concepts/geo-scope.md).

       {% include [list-zones](../../_includes/list-zones-yc.md) %}

     * `--create-boot-disk` — параметры [диска](../../compute/concepts/disk.md) ВМ.

        {% include [min-disk-size](../../_includes/cos/min-disk-size.md) %}

     * `--network-interface` — параметры [сети](../../vpc/concepts/network.md#network):
       * `subnet-name` — имя [подсети](../../vpc/concepts/network.md#subnet), в которой будет размещена ВМ.
       * `nat-ip-version` — способ назначения [публичного IPv4-адреса](../../vpc/concepts/ips.md).
     * `--ssh-key` — путь к файлу с [открытым ключом](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys).
     * `--service-account-name` — имя сервисного аккаунта, созданного [ранее](#before-you-begin).
     * `--docker-compose-file` — YAML-файл со спецификацией контейнера.

     После создания ВМ появится в списке ВМ в разделе **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}** в [консоли управления]({{ link-console-main }}).

  1. Проверьте результат.

     1. [Подключитесь к ВМ по SSH](../../compute/operations/vm-connect/ssh.md).
     1. Если Docker-образ загружен в {{ cloud-registry-name }}, [пройдите аутентификацию в Docker](../../cloud-registry/operations/docker/authentication.md) в реестре, например с помощью [API-ключа](../../iam/operations/authentication/manage-api-keys.md#create-api-key) сервисного аккаунта:

        ```bash
        echo <API-ключ> | sudo docker login \
          --username api_key \
          --password-stdin \
          {{ cloud-registry }}
        ```

        Перезапустите сервис `yc-container-daemon`, чтобы Docker-контейнер запустился:

        ```bash
        sudo systemctl restart yc-container-daemon
        ```

     1. Получите идентификатор запущенного Docker-контейнера:

        ```bash
        sudo docker ps -a
        ```

        Результат:

        ```text
        CONTAINER ID   IMAGE         COMMAND                 CREATED        STATUS         PORTS         NAMES
        1f71********   mongo:latest  "docker-entrypoint.s…"  5 minutes ago  Up 5 minutes  0.0.0.0:27017->27017/tcp  container-name
        ```

     1. Подключитесь к запущенному Docker-контейнеру:

        ```bash
        sudo docker exec -it 1f71******** bash
        ```

     1. Посмотрите список подключенных дисков. Обратите внимание на смонтированный диск `/dev/vdb 11G 33k 10G 1% /data`:

        ```bash
        df -H
        ```

        Результат:

        ```text
        Filesystem  Size  Used  Avail  Use%  Mounted on
        overlay     32G   4.1G    27G   14%  /
        tmpfs       68M      0    68M   0%  /dev
        ...
        /dev/vdb    11G    33k    10G   1%  /data
        tmpfs       1.1G     0   1.1G   0%  /proc/acpi
        tmpfs       1.1G     0   1.1G   0%  /proc/scsi
        tmpfs       1.1G     0   1.1G   0%  /sys/firmware
        ```

{% endlist %}

Подробнее о работе с ВМ читайте в [пошаговых инструкциях](../../compute/operations/index.md).

## Как удалить созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Чтобы за них не списывалась плата, удалите ресурсы, которые вы больше не будете использовать.

1. [Удалите ВМ](../../compute/operations/vm-control/vm-delete.md).
1. Если вы создавали сервисный аккаунт, [удалите](../../iam/operations/sa/delete.md) его.

