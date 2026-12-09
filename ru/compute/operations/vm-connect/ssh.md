---
title: Как подключиться к виртуальной машине Linux по SSH
description: 'Следуя данной инструкции, вы сможете подключиться к ВМ с помощью пары ключей SSH: открытый ключ размещается на ВМ, а закрытый ключ хранится у пользователя.'
alternate:
  - href: ru/compute/operations/vm-connect/ssh.md
    type: text/markdown
    title: Markdown version
---

# Подключиться к виртуальной машине Linux по SSH

Для подключения к [ВМ](../../concepts/vm.md) по [SSH](../../../glossary/ssh-keygen.md) используется пара ключей: открытый ключ размещается на ВМ, а закрытый ключ хранится у пользователя. Этот способ безопаснее, чем подключение по логину и паролю.

Чтобы другой пользователь мог подключиться к ВМ, добавьте для него SSH-ключ по [инструкции](#vm-authorized-keys).

{% note info %}

При создании ВМ с доступом по [{{ oslogin }}](./os-login.md) указывайте SSH-ключи в [метаданных](../../concepts/metadata/sending-metadata.md). Так вы сможете [подключиться к ВМ по SSH](#vm-connect), даже если отключите для нее доступ по {{ oslogin }}.

{% endnote %}

Чтобы подключиться к ВМ Linux по SSH:

1. [Создайте пару SSH-ключей](#creating-ssh-keys).
1. [Скопируйте открытый ключ](#copy-key) в поле **{{ ui-key.yacloud.compute.instances.create.field_key }}** на странице создания ВМ.
1. [Подключитесь к ВМ](#vm-connect).


Обучающее видео поможет вам подключиться к ВМ Linux по SSH:

{% list tabs group=operating_system %}

- Linux/macOS {#linux-macos}

  
  <iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvujof7tlqigs4ufgs?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>

  [Смотреть видео на YouTube](https://www.youtube.com/watch?v=0Q4kivQo0g4&list=PL1x4ET76A10bW1KU3twrdm7hH376z8G5R&index=10&pp=iAQB).



- Windows 10/11 {#windows}

  
  <iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvfxj66n2cs7nlgbzd?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>

  [Смотреть видео на YouTube](https://www.youtube.com/watch?v=M7m75y80VFM&list=PL1x4ET76A10bW1KU3twrdm7hH376z8G5R&index=11&pp=iAQB).



- Windows 7/8 {#windows7-8}

  
  <iframe width="640" height="360" src="https://runtime.strm.yandex.ru/player/video/vplvmhu4vhxduzmdtmdk?autoplay=0&mute=0" allow="autoplay; fullscreen; picture-in-picture; encrypted-media" frameborder="0" scrolling="no"></iframe>

  [Смотреть видео на YouTube](https://www.youtube.com/watch?v=rNA-bEbSHZ8&list=PL1x4ET76A10bW1KU3twrdm7hH376z8G5R&index=12&pp=iAQB).



{% endlist %}


## Создание пары ключей SSH {#creating-ssh-keys}

{% list tabs group=operating_system %}

- Консоль управления {#console}

  {% include [vm-ssh-prepare-key-console](../../../_includes/vm-ssh-prepare-key-console.md) %}

- Linux/macOS {#linux-macos}

  {% include [vm-ssh-prepare-key-linux-macos](../../../_includes/vm-ssh-prepare-key-linux-macos.md) %}

- Windows 10/11 {#windows}

  {% include [vm-ssh-prepare-key-win-10-11](../../../_includes/vm-ssh-prepare-key-win-10-11.md) %}

- Windows 7/8 {#windows7-8}

  {% include [vm-ssh-prepare-key-win-7-8](../../../_includes/vm-ssh-prepare-key-win-7-8.md) %}

{% endlist %}

{% note warning %}

Надежно сохраните закрытый ключ: без него подключиться к ВМ будет невозможно.

{% endnote %}

## Копирование открытого ключа в буфер обмена {#copy-key}

[Созданный ранее](#creating-ssh-keys) открытый ключ имеет следующий формат:

```text
<тип_ключа> <тело_открытого_ключа> <опциональный_комментарий>
```

Пример:

> ```text
> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5ABFLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCz user@Desktop
> ```

{% note tip %}

Блок `<опциональный_комментарий>` не используется при SSH-подключении, вы можете не копировать его.

{% endnote %}

Откройте файл `<имя_ключа>.pub` с помощью любого текстового редактора, например Notepad, и скопируйте из него ключ. Ключ должен быть записан одной строкой (не должно быть переносов и разрывов строки).

Ключ можно скопировать и с помощью командной строки:

{% list tabs group=operating_system %}

- Linux/macOS {#linux-macos}

  В терминале скопируйте ключ одним из следующих способов:

    * Вручную. Для этого выведите на экран содержимое файла:

        ```bash
        cat <путь_к_файлу_ключа>/<имя_ключа>.pub
        ```

        Открытый ключ будет выведен на экран. Скопируйте его в буфер обмена.

    * При помощи соответствующей команды:

        * Для Linux: `cat <путь_к_файлу_ключа>/<имя_ключа>.pub | xclip -selection clipboard`.
        * Для macOS: `cat <путь_к_файлу_ключа>/<имя_ключа>.pub | pbcopy`.

        Указанные выше команды копируют все содержимое файла, в том числе опциональный комментарий.

- Windows {#windows}

  1. Запустите `cmd.exe` или `powershell.exe`.
  1. Скопируйте ключ одним из следующих способов:

      * Вручную. Для этого выведите на экран содержимое файла:

          ```shell
          type <путь_к_файлу_ключа>\<имя_ключа>.pub
          ```

          Открытый ключ будет выведен на экран. Скопируйте его в буфер обмена.

      * При помощи соответствующей команды:

          ```shell
          type <путь_к_файлу_ключа>\<имя_ключа>.pub | clip
          ```

          Указанная выше команда копирует все содержимое файла, в том числе опциональный комментарий.

{% endlist %}

После этого вставьте открытый ключ в поле **{{ ui-key.yacloud.compute.instances.create.field_key }}** при создании ВМ через [консоль управления]({{ link-console-main }}).

## Подключение к ВМ {#vm-connect}

{% include [vm-connect](../../../_includes/compute/vm-connect-ssh.md) %}

## Добавление SSH-ключей для других пользователей {#vm-authorized-keys}

Вы можете добавить SSH-ключи для другого пользователя ВМ. Для этого нужно создать нового пользователя и добавить для него файл с авторизованными ключами.

{% note tip %}

Чтобы задать одновременно нескольких пользователей с ключами при [создании](../vm-create/create-with-cloud-init-scripts.md) ВМ, используйте [метаданные](../../concepts/metadata/sending-metadata.md).

Добавить пользователей с ключами через метаданные в существующую ВМ нельзя.

{% endnote %}

Чтобы настроить пользователей изнутри ВМ, воспользуйтесь инструкцией:

1. [Подключитесь](#vm-connect) к ВМ от имени пользователя, которого вы указали при создании ВМ в консоли управления.

    {% note info %}

    Получить информацию о ВМ вместе с пользовательскими метаданными можно с помощью команды:

    ```bash
    yc compute instance get --full <имя_ВМ>
    ```

    {% endnote %}

1. Создайте нового пользователя `testuser` и укажите для него оболочку `bash` для использования по умолчанию:

    ```bash
    sudo useradd -m -d /home/testuser -s /bin/bash testuser
    ```

1. Переключитесь на созданного пользователя:

    ```bash
    sudo su - testuser
    ```

1. Создайте папку `.ssh` в домашней директории нового пользователя:

    ```bash
    mkdir .ssh
    ```

1. Создайте в папке `.ssh` файл `authorized_keys`:

    ```bash
    touch .ssh/authorized_keys
    ```

1. Добавьте в файл `authorized_keys` публичный ключ нового пользователя:

    ```bash
    echo "<публичный_ключ>" >> /home/testuser/.ssh/authorized_keys
    ```

    Где `<публичный_ключ>` — содержимое файла [публичного ключа](#creating-ssh-keys) для доступа к ВМ по SSH.

    Файл `authorized_keys` содержит список авторизованных публичных ключей. Каждый ключ записывается с новой строки в формате `<тип_ключа> <тело_открытого_ключа> <опциональный_комментарий>`. Пример содержимого файла с несколькими ключами:

    ```text
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5ABFLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCz user1@Desktop
    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDdlxLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCzxyz user2@Desktop
    ```

    Чтобы добавить новый ключ, допишите его в конец файла с новой строки. Не изменяйте и не удаляйте уже существующие ключи, если хотите сохранить доступ предыдущих пользователей.

1. Измените права доступа к файлу `authorized_keys` и каталогу `.ssh`:

    ```bash
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
    ```

1. Отключитесь от ВМ командой `exit`.
1. [Перезапустите ВМ](../vm-control/vm-stop-and-start.md#restart).
1. Проверьте подключение для нового пользователя:

   ```bash
   ssh testuser@<публичный_IP-адрес_ВМ>
   ```

   Где `<публичный_IP-адрес_ВМ>` — [публичный IP-адрес](../../../vpc/concepts/address.md#public-addresses) виртуальной машины для доступа к ней через интернет.

   {% include [vm-find-public-ip](../../../_includes/compute/vm-find-public-ip.md) %}

#### Что дальше {#what-is-next}

[Узнайте, как работать с {{ yandex-cloud }} изнутри ВМ](auth-inside-vm.md)

#### Полезные ссылки {#see-also}

* [{#T}](cloud-shell.md)
* [{#T}](rdp.md)
* [{#T}](powershell.md)
* [{#T}](os-login.md)
