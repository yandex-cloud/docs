---
title: How to connect to a Linux VM over SSH
description: 'Follow this guide to connect to a VM using an SSH key pair: the public key resides on the VM, and the private one is kept by the user.'
alternate:
  - href: en/compute/operations/vm-connect/ssh.md
    type: text/markdown
    title: Markdown version
---

# Connecting to a Linux VM over SSH

To connect to a [VM](../../concepts/vm.md) via SSH, you need a key pair with the public key located on the VM and the private key kept by the user. This method is more secure than connecting with a username and password.

To enable another user to connect to your VM, add an SSH key for them by following [this guide](#vm-authorized-keys).

{% note info %}

When creating a VM accessible via [{{ oslogin }}](./os-login.md), specify SSH keys in the [metadata](../../concepts/metadata/sending-metadata.md). This way, you will be able to [connect to the VM via SSH](#vm-connect) even if you disable {{ oslogin }} access for it.

{% endnote %}

To connect to a Linux VM via SSH:

1. [Create an SSH key pair](#creating-ssh-keys).
1. [Copy the public key](#copy-key) to the **{{ ui-key.yacloud.compute.instances.create.field_key }}** field on the VM creation page.
1. [Connect to the VM](#vm-connect).


## Creating an SSH key pair {#creating-ssh-keys}

{% list tabs group=operating_system %}

- Management console {#console}

  {% include [vm-ssh-prepare-key-console](../../../_includes/vm-ssh-prepare-key-console.md) %}

- Linux/macOS {#linux-macos}

  {% include [vm-ssh-prepare-key-linux-macos](../../../_includes/vm-ssh-prepare-key-linux-macos.md) %}

- Windows 10/11 {#windows}

  {% include [vm-ssh-prepare-key-win-10-11](../../../_includes/vm-ssh-prepare-key-win-10-11.md) %}

- Windows 7/8 {#windows7-8}

  {% include [vm-ssh-prepare-key-win-7-8](../../../_includes/vm-ssh-prepare-key-win-7-8.md) %}

{% endlist %}

{% note warning %}

Store your private key securely, as you will not be able to connect to the VM without it.

{% endnote %}

## Copying a public key to the clipboard {#copy-key}

The [previously created](#creating-ssh-keys) public key has the following format:

```text
<key_type> <public_key_body> <optional_comment>
```

Here is an example:

> ```text
> ssh-ed25519 AAAAC3NzaC1lZDI1NTE5ABFLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCz user@Desktop
> ```

{% note tip %}

The `<optional_comment>` section is not used when connecting over SSH, so you can skip it.

{% endnote %}

Open the `<key_name>.pub` file using any text editor, such as Notepad, and copy the key from it. The key must be written as a single line (without returns or line breaks).

You can also copy the key using the command line:

{% list tabs group=operating_system %}

- Linux/macOS {#linux-macos}

  In the terminal, use one of the following methods to copy the key:

    * Manually. To do this, output the file content to the screen:

        ```bash
        cat <key_file_path>/<key_name>.pub
        ```

        This will display the public key. Copy it to the clipboard.

    * Use the appropriate command:

        * For Linux: `cat <key_file_path>/<key_name>.pub | xclip -selection clipboard`.
        * For macOS: `cat <key_file_path>/<key_name>.pub | pbcopy`.

        The above-mentioned commands copy the entire content of the file, including the optional comment.

- Windows {#windows}

  1. Run `cmd.exe` or `powershell.exe`.
  1. Use one of the following methods to copy the key:

      * Manually. To do this, output the file content to the screen:

          ```shell
          type <key_file_path>\<key_name>.pub
          ```

          This will display the public key. Copy it to the clipboard.

      * Use the appropriate command:

          ```shell
          type <key_file_path>\<key_name>.pub | clip
          ```

          The above-mentioned command copies the entire content of the file, including the optional comment.

{% endlist %}

After that, paste the public key into the **{{ ui-key.yacloud.compute.instances.create.field_key }}** field when creating a VM in the [management console]({{ link-console-main }}).

## Connecting to a VM {#vm-connect}

{% include [vm-connect](../../../_includes/compute/vm-connect-ssh.md) %}

## Adding SSH keys for other users {#vm-authorized-keys}

You can add SSH keys for another VM user. To do this, create a new user and add a file with the authorized keys for this user.

{% note tip %}

To specify multiple users with keys at the same time when [creating](../vm-create/create-with-cloud-init-scripts.md) a VM, use [metadata](../../concepts/metadata/sending-metadata.md).

You cannot use metadata to add users with keys to an existing VM.

{% endnote %}

To configure users from within the VM, follow these steps:

1. [Connect](#vm-connect) to the VM under the username you specified when creating the VM in the management console.

    {% note info %}

    To get info on a VM with custom metadata, run this command:

    ```bash
    yc compute instance get --full <VM_name>
    ```

    {% endnote %}

1. Create a new user named `testuser` and specify `bash` as the default shell for this user:

    ```bash
    sudo useradd -m -d /home/testuser -s /bin/bash testuser
    ```

1. Switch to the new user:

    ```bash
    sudo su - testuser
    ```

1. Create a folder named `.ssh` in the new user's home directory:

    ```bash
    mkdir .ssh
    ```

1. In the `.ssh` folder, create a file named `authorized_keys`:

    ```bash
    touch .ssh/authorized_keys
    ```

1. Add the new user's public key to the `authorized_keys` file:

    ```bash
    echo "<public_key>" >> /home/testuser/.ssh/authorized_keys
    ```

    Where `<public_key>` is the contents of the [public key](#creating-ssh-keys) file for SSH access to the VM.

    The `authorized_keys` file lists all authorized public keys. Each key is specified on a new line in `<key_type> <public_key_body> <optional_comment>` format. Here is an example of a file with multiple keys:

    ```text
    ssh-ed25519 AAAAC3NzaC1lZDI1NTE5ABFLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCz user1@Desktop
    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDdlxLIFyapYheN7OZNhTaNqEHefjmU5mtzK********+gRPCzxyz user2@Desktop
    ```

    To add a new key, specify it on a new line at the end of the file. To preserve access for previous users, do not modify or delete the existing keys.

1. Update access permissions for the `authorized_keys` file and `.ssh` folder:

    ```bash
    chmod 700 ~/.ssh
    chmod 600 ~/.ssh/authorized_keys
    ```

1. Disconnect from the VM by running `exit`.
1. [Restart the VM](../vm-control/vm-stop-and-start.md#restart).
1. Check the connection for the new user:

   ```bash
   ssh testuser@<VM_public_IP_address>
   ```

   Where `<VM_public_IP_address>` is the VM's [public IP address](../../../vpc/concepts/address.md#public-addresses) for internet access.

   {% include [vm-find-public-ip](../../../_includes/compute/vm-find-public-ip.md) %}

#### What's next {#what-is-next}

[Using {{ yandex-cloud }} from within a VM](auth-inside-vm.md)

#### Useful links {#see-also}

* [{#T}](cloud-shell.md)
* [{#T}](rdp.md)
* [{#T}](powershell.md)
* [{#T}](os-login.md)
