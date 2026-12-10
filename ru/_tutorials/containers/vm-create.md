# Создание ВМ с {{ coi }}


Создайте виртуальную машину из образа [{{ coi }}](../../cos/concepts/index.md) и запустите на ней [Docker-контейнер](/blog/posts/2022/03/docker-containers).

## Перед началом работы {#before-you-begin}

Если нужный Docker-образ загружен в {{ cloud-registry-full-name }}, то создайте [сервисный аккаунт](../../iam/operations/sa/create.md) с ролью [cloud-registry.artifacts.puller](../../cloud-registry/security/index.md#cloud-registry-artifacts-puller) на используемый реестр. От его имени ВМ на базе {{ coi }} будет скачивать из реестра Docker-образ.

## Создайте ВМ с Docker-контейнером на базе образа {{ coi }} {#create-vm}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет создана ВМ.
  1. [Перейдите]({{ link-console-main }}/link/compute) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. На панели слева выберите ![image](../../_assets/console-icons/server.svg) **{{ ui-key.yacloud.compute.instances_jsoza }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.button_create }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_image }}** перейдите на вкладку **{{ ui-key.yacloud.compute.instances.create.image_value_coi }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.compute.instances.create.image_coi_label_empty-button }}**.
  1. В открывшемся окне **{{ ui-key.yacloud.compute.instances.create.section_coi }}** задайте параметры, используя подсказки:

      * (Опционально) Введите **{{ ui-key.yacloud.compute.instances.create.field_coi-name }}** Docker-контейнера, который будет запущен на ВМ. Требования к имени:

          {% include [name-format](../../_includes/name-format.md) %}

      * Укажите [**{{ ui-key.yacloud.compute.instances.create.field_coi-image }}**](../../cos/concepts/docker-image.md), на основе которого будет запущен Docker-контейнер на ВМ. Вы можете сделать это одним из способов:

          * Выбрать один из доступных образов. Для этого начните вводить часть имени образа в поисковой строке. Поиск образов осуществляется во всех доступных каталогах облака.
          * Указать имя образа вручную. Для этого нажмите **{{ ui-key.yacloud.component.image-field.button_custom-image }}** и введите имя образа. Вы можете указать образ из сервиса {{ cloud-registry-name }} или любой публично доступной библиотеки Docker-образов (например, [Docker Hub](https://hub.docker.com)).

      * (Опционально) В поле **{{ ui-key.yacloud.compute.instances.create.field_coi-command }}** укажите исполняемый файл, который будет запущен при старте Docker-контейнера.
      * (Опционально) Задайте **{{ ui-key.yacloud.compute.instances.create.field_coi-arguments }}**.
      * (Опционально) Задайте **{{ ui-key.yacloud.compute.instances.create.field_coi-env }}**, которые будут доступны внутри Docker-контейнера, в формате `ключ:значение`.
      * Выберите значение поля [**{{ ui-key.yacloud.compute.instances.create.field_coi-restart-policy }}**](../../cos/concepts/restart-policy.md) для Docker-контейнера:

          * `{{ ui-key.yacloud.compute.instances.create.value_coi-restart-always }}` — всегда перезапускать Docker-контейнер при его остановке.
          * `{{ ui-key.yacloud.compute.instances.create.value_coi-restart-on-failure }}` — перезапускать Docker-контейнер, только если он завершил работу с ненулевым кодом возврата.
          * `{{ ui-key.yacloud.compute.instances.create.value_coi-restart-never }}` — не перезапускать Docker-контейнер автоматически.

      * (Опционально) Включите **{{ ui-key.yacloud.compute.instances.create.field_coi-tty }}**, чтобы использовать командную оболочку внутри Docker-контейнера.
      * (Опционально) Включите **{{ ui-key.yacloud.compute.instances.create.field_coi-stdin }}**, чтобы связать поток ввода с запущенным Docker-контейнером.
      * (Опционально) Включите **{{ ui-key.yacloud.compute.instances.create.field_coi-privileged }}**, чтобы процессы Docker-контейнера получили доступ ко всем ресурсам ВМ.

  1. Нажмите кнопку **{{ ui-key.yacloud.common.apply }}**.
  1. В блоке **{{ ui-key.yacloud.compute.instances.create.section_access }}** укажите сервисный аккаунт, созданный [ранее](#before-you-begin).
  1. Настройте остальные параметры ВМ по [инструкции](../../compute/operations/vm-create/create-linux-vm.md).

- CLI с помощью параметров {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы создать ВМ и задать параметры Docker-контейнера через YC CLI:
  1. Посмотрите описание команды:

     ```bash
     yc compute instance create-with-container --help
     ```

  1. Выполните команду:

     ```bash
     yc compute instance create-with-container \
       --name my-vm \
       --zone <зона_доступности> \
       --ssh-key ssh-key.pub \
       --service-account-name <имя_сервисного_аккаунта> \
       --create-boot-disk size=30 \
       --public-ip \
       --platform standard-v3 \
       --container-name=my-app \
       --container-image={{ registry }}/mirror/ubuntu:22.04 \
       --container-command=sleep \
       --container-arg="1000" \
       --container-env=KEY4=VALUE4,KEY5=VALUE5 \
       --container-privileged
      ```

     Где:
     * `--name` — имя ВМ.
     * `--zone` — [зона доступности](../../overview/concepts/geo-scope.md).

       {% include [list-zones](../../_includes/list-zones-yc.md) %}

     * `--ssh-key` — содержимое файла [открытого ключа](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys).
     * `--service-account-name` — имя сервисного аккаунта, созданного [ранее](#before-you-begin).
     * `--create-boot-disk size` — размер загрузочного диска.

        {% include [min-disk-size](../../_includes/cos/min-disk-size.md) %}

     * `--public-ip` — выделение публичного IP-адреса для ВМ.
     * `--container-name` — имя Docker-контейнера.
     * `--container-image` — имя Docker-образа для запуска Docker-контейнера.
     * `--container-command` — команда, которая будет выполнена при запуске Docker-контейнера.
     * `--container-arg` — параметры для команды, указанной с помощью `--container-command`.
     * `--container-env` — переменные окружения, доступные внутри Docker-контейнера, в формате `ключ=значение`. Чтобы передать несколько переменных, перечислите их через запятую. Например, `--container-env=KEY4=VALUE4,KEY5=VALUE5`.
     * `--container-privileged` — запуск Docker-контейнера в привилегированном режиме.

     Результат:

     ```text
     done (17s)
      id: epdbf646ge5q********
      folder_id: b1g88tflru0e********
      created_at: "2023-03-13T09:44:03Z"
      name: my-vm
     ...
     ```

  После создания ВМ появится в списке ВМ в разделе **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}** в [консоли управления]({{ link-console-main }}). Подробнее о работе с ВМ читайте в [пошаговых инструкциях](../../compute/operations/index.md).

- CLI с помощью файла спецификации {#spec-cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  Чтобы создать ВМ и задать параметры Docker-контейнера с помощью [файла спецификации](../../cos/concepts/coi-specifications.md#coi-spec):
  1. Посмотрите описание команды:

     ```bash
     yc compute instance create-with-container --help
     ```

  1. Подготовьте файл спецификации Docker-контейнера. Сохраните следующие данные в файл `docker-spec.yaml`:

     ```yaml
     spec:
       containers:
       - command:
         - sleep
         args:
         - 100000
         image: {{ registry }}/mirror/ubuntu:22.04
         name: my-container
         securityContext:
          privileged: true
     ```

  1. Выполните команду:

     ```bash
     yc compute instance create-with-container \
       --coi-spec-file docker-spec.yaml \
       --name my-vm \
       --zone <зона_доступности> \
       --ssh-key ssh-key.pub \
       --create-boot-disk size=30 \
       --service-account-name <имя_сервисного_аккаунта> \
       --public-ip
     ```

     Где:

     * `--coi-spec-file` — путь к [файлу спецификации](../../cos/concepts/coi-specifications.md#coi-spec) Docker-контейнера.
     * `--name` — имя ВМ.
     * `--zone` — зона доступности.

       {% include [list-zones](../../_includes/list-zones-yc.md) %}

     * `--ssh-key` — содержимое файла [открытого ключа](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys).
     * `--create-boot-disk size` — размер загрузочного диска.

        {% include [min-disk-size](../../_includes/cos/min-disk-size.md) %}

     * `--service-account-name` — имя сервисного аккаунта, созданного [ранее](#before-you-begin).
     * `--public-ip` — выделение публичного IP-адреса для ВМ.

     Результат:

     ```text
     done (1m40s)
      id: epde18u4mahl********
      folder_id: b1g7gvsi89m3********
      created_at: "2023-03-13T13:50:17Z"
      name: my-vm
      ...
     ```

  После создания ВМ появится в списке ВМ в разделе **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}** в [консоли управления]({{ link-console-main }}). Подробнее о работе с ВМ читайте в [пошаговых инструкциях](../../compute/operations/index.md).

{% endlist %}

## Как удалить созданные ресурсы {#clear-out}

Некоторые ресурсы платные. Чтобы за них не списывалась плата, удалите ресурсы, которые вы больше не будете использовать.

1. [Удалите ВМ](../../compute/operations/vm-control/vm-delete.md).
1. Если вы зарезервировали для ВМ публичный статический IP-адрес, [удалите его](../../vpc/operations/address-delete.md).
1. Если вы создали [сервисный аккаунт](#before-you-begin) для доступа к реестру {{ cloud-registry-name }}, [удалите его](../../iam/operations/sa/delete.md).