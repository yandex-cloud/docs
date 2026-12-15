---
title: Начало работы с интерфейсом командной строки
description: Следуя данной инструкции, вы научитесь работать с интерфейсом командной строки.
alternate:
  - href: ru/cli/quickstart.md
    type: text/markdown
    title: Markdown version
---

# Начало работы с интерфейсом командной строки {{ yandex-cloud }} CLI



_Интерфейс командной строки {{ yandex-cloud }} (CLI)_ — скачиваемое программное обеспечение для управления вашими облачными ресурсами через командную строку.

{% include [supported-os](../_includes/cli/supported-os.md) %}

CLI удобно использовать для автоматизации процессов, в том числе в bash-скриптах или сценариях CI/CD. Также с помощью CLI вы можете управлять ресурсами {{ yandex-cloud }} из окружений без графического интерфейса, например изнутри [виртуальной машины](../compute/concepts/vm.md) {{ compute-full-name }}.

В CLI поддерживается большинство сервисов {{ yandex-cloud }}. Информация о доступности интерфейсов для каждого сервиса приведена в разделе [{#T}](../overview/concepts/interfaces.md).

{% note info %}

В некоторых сервисах, например [{{ message-queue-full-name }}](../message-queue/concepts/index.md), [{{ postbox-full-name }}](../postbox/concepts/index.md) и [{{ cns-full-name }}](../notifications/concepts/index.md), для поддержки различных сторонних инструментов и SDK реализован HTTP API, совместимый с API Amazon. Эти сервисы не поддерживаются в {{ yandex-cloud }} CLI. Для работы с ними используйте сторонние инструменты, например [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html).

[{{ objstorage-full-name }}](../storage/concepts/index.md) поддерживает работу как через {{ yandex-cloud }} CLI, так и через AWS CLI.

{% endnote %}


Установите CLI на компьютер, с которого хотите управлять ресурсами {{ yandex-cloud }}. Для этого в терминале компьютера выполните команды, представленные ниже.

## Установка {#install}

{% include [interactive-install-cli-intro](../_includes/cli/interactive-install-cli-intro.md) %}

Чтобы _вручную_ настроить директорию установки CLI, автодополнение, скрипт автозапуска оболочки и добавить CLI в переменную окружения `PATH`, воспользуйтесь [неинтерактивной установкой CLI с помощью скрипта](./operations/install-cli.md#non-interactive).

{% include [install-cli](../_includes/cli/install-cli.md) %}

## Создание профиля {#initialize}

{% include [note-auth-without-gui](../_includes/cli/note-auth-without-gui.md) %}


{% note tip %}

{% include [cli-proxy-setup](../_includes/cli/cli-proxy-setup.md) %}

{% endnote %}



{% list tabs group=authentication %}

- Аккаунт на Яндексе {#yandex-account}
  
  {% include [include](../_includes/cli/passport-profile-create.md) %}
  
- Федеративный аккаунт {#federated-account}

  {% include [include](../_includes/cli/auth-federated-user.md) %}

- Аккаунт локального пользователя {#local-account}

  {% include [include](../_includes/cli/auth-local-user.md) %}

{% endlist %}


## Примеры команд {#example}

Ниже описано, как создать [облачную сеть](../vpc/concepts/network.md#network), [подсеть](../vpc/concepts/network.md#subnet) и [виртуальную машину](../compute/concepts/vm.md), подключенную к этой подсети.
1. Посмотрите описание команд CLI для работы с облачными сетями:

   ```bash
   yc vpc network --help
   ```

1. Создайте облачную сеть в [каталоге](../resource-manager/concepts/resources-hierarchy.md#folder), указанном в вашем профиле CLI:

   ```bash
   yc vpc network create \
     --name my-yc-network \
     --labels my-label=my-value \
     --description "my first network via yc"
   ```

1. Создайте подсеть в облачной сети `my-yc-network`:

   
   ```bash
   yc vpc subnet create \
     --name my-yc-subnet-a \
     --zone {{ region-id }}-a \
     --range 10.1.2.0/24 \
     --network-name my-yc-network \
     --description "my first subnet via yc"
   ```



1. Получите список всех облачных сетей в каталоге, указанном в вашем профиле CLI:

   ```bash
   yc vpc network list
   ```

   Результат:

   ```text
   +----------------------+------------------+-------------------------+
   |          ID          |       NAME       |       DESCRIPTION       |
   +----------------------+------------------+-------------------------+
   | skesdqhkc644******** | my-ui-network    | my first network via ui |
   | c6449hbqqar1******** | my-yc-network    | my first network via yc |
   +----------------------+------------------+-------------------------+
   ```

   Получите тот же список с большим количеством деталей в формате YAML:

   ```bash
   yc vpc network list --format yaml
   ```

   Результат:

   ```text
   - id: skesdqhkc644********
     folder_id: ijkl9012
     created_at: "2018-09-05T09:51:16Z"
     name: my-ui-network
     description: "my first network via ui"
     labels: {}
   - id: c6449hbqqar1********
     folder_id: ijkl9012
     created_at: "2018-09-05T09:55:36Z"
     name: my-yc-network
     description: "my first network via yc"
     labels:
       my-label: my-value
   ```

1. Создайте ВМ и подключите к подсети `my-yc-subnet-a`:
   1. [Подготовьте](../compute/operations/vm-connect/ssh.md#creating-ssh-keys) пару ключей (открытый и закрытый) для [SSH-доступа](../glossary/ssh-keygen.md) на ВМ.
   1. Создайте ВМ Linux:

      
      ```bash
      yc compute instance create \
        --name my-yc-instance \
        --network-interface subnet-name=my-yc-subnet-a,nat-ip-version=ipv4 \
        --zone {{ region-id }}-a \
        --ssh-key ~/.ssh/id_ed25519.pub
      ```



      Где `ssh-key` – путь к открытому ключу для SSH-доступа. В операционной системе ВМ будет автоматически создан пользователь `yc-user` с указанным открытым ключом.
1. Подключитесь к ВМ по SSH:
   1. Узнайте [публичный IP-адрес](../vpc/concepts/address.md#public-addresses) ВМ. Для этого посмотрите подробную информацию о вашей ВМ:

      ```bash
      yc compute instance get my-yc-instance
      ```

      В выводе команды найдите адрес ВМ в блоке `one_to_one_nat`:

      ```yaml
      one_to_one_nat:
        address: 130.193.32.90
        ip_version: IPV4
      ```

   1. Подключитесь к ВМ по SSH от имени пользователя `yc-user`, используя закрытый ключ и полученный публичный IP-адрес ВМ:

      ```bash
      ssh yc-user@130.193.32.90
      ```

1. Удалите ВМ `my-yc-instance`, подсеть `my-yc-subnet-a` и сеть `my-yc-network`:

   ```bash
   yc compute instance delete my-yc-instance
   yc vpc subnet delete my-yc-subnet-a
   yc vpc network delete my-yc-network
   ```


#### Полезные ссылки {#see-also}

* [{#T}](operations/update-cli.md)
