---
title: Attaching a file storage to a VM
description: Follow this guide to attach a file storage to a VM.
alternate:
  - href: en/compute/operations/filesystem/attach-to-vm.md
    type: text/markdown
    title: Markdown version
---

# Attaching a file storage to a VM

{% note warning %}

A [file storage](../../concepts/filesystem.md) can only be attached to a [VM](../../concepts/vm.md) running the Linux [operating system](../../concepts/filesystem.md#os) with kernel version 5.4 or higher.

To check the kernel version, run `sudo uname -r`.

{% endnote %}

The connection consists of the following stages: attaching the storage to the VM in {{ compute-name }} and mounting the device in the VM's operating system. For attaching, select an interface convenient for you and run the mount commands inside the VM.

## Prepare your VM {#prepare-vm}

If the VM is in the `RUNNING` [status](../../concepts/vm-statuses.md), [stop it](../vm-control/vm-stop-and-start.md#stop). Wait for the `STOPPED` status.

## Attach the file storage {#attach-filesystem}

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) where you created the file storage.
  1. [Navigate]({{ link-console-main }}/link/compute) to **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
  1. In the left-hand panel, select ![image](../../../_assets/console-icons/hard-drive.svg) **{{ ui-key.yacloud.compute.storage_uisyT }}** and go to the **{{ ui-key.yacloud.compute.file-storages_pNPw1 }}** tab.
  1. In the appropriate file storage row, click ![image](../../../_assets/console-icons/ellipsis.svg) and select ![image](../../../_assets/console-icons/plug-connection.svg) **{{ ui-key.yacloud.compute.nfs.button_attach-instance-to-the-filesystem }}**.
  1. In the window that opens:
     1. Select the VM.
     1. Specify the device name to represent the file storage in the VM, e.g., `storagename`. Save this name as you will need it when mounting the storage.
     1. Click **{{ ui-key.yacloud.compute.nfs.button_attach-instance-to-the-filesystem }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. See the description of the [CLI](../../../cli/) command for attaching a file storage to a VM:

     ```bash
     yc compute instance attach-filesystem --help
     ```

  1. Get a list of file storages in the default [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder):

     {% include [compute-filesystem-list](../../_includes_service/compute-filesystem-list.md) %}

  1. Get a list of VMs in the default folder:

     ```bash
     yc compute instance list
     ```

     Result:

     ```text
     +----------------------+-------+---------------+---------+--------------+-------------+
     |          ID          | NAME  |    ZONE ID    | STATUS  |  EXTERNAL IP | INTERNAL IP |
     +----------------------+-------+---------------+---------+--------------+-------------+
     | epdj4upltbiv******** | vm-01 | {{ region-id }}-a | RUNNING | 51.250.**.** | 192.168.*.* |
     | 1pc3088tkv4m******** | vm-02 | {{ region-id }}-a | RUNNING | 84.201.**.** | 192.168.*.* |
     +----------------------+-------+---------------+---------+--------------+-------------+
     ```

  1. Attach a file storage to the VM in :

     ```bash
     yc compute instance attach-filesystem \
       --id <VM_ID> \
       --filesystem-id <file_storage_ID> \
       --device-name <device_name>
     ```

     Where:
     * `--id`: VM ID.

       Instead of the ID, you can specify the VM name in the `--name` parameter.

     * `--filesystem-id`: File storage ID.

       Instead of the ID, you can specify the file storage name in the `--filesystem-name` parameter.

     * `--device-name`: Device name to represent the file storage in the VM, e.g., `storagename`. This is an optional setting.

       By default, the file storage ID is used as the device name. Save this name as you will need it when mounting the storage.

     Result:

     ```text
     id: epdj4upltbiv********
     folder_id: b1g681qpemb4********
     created_at: "2024-04-29T15:50:19Z"
     name: vm-01
     ...
     filesystems:
     - mode: READ_WRITE
       device_name: storagename
       filesystem_id: epdtcr9blled********
     ...
     ```

  1. Check the storage attachment:

     ```bash
     yc compute instance get <VM_name>
     ```

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  Set the `allow_stopping_for_update` parameter to `true` on your VM, if you have not done it yet.

  To attach a file storage to your VM, add the `filesystem` section with the `filesystem_id` parameter to the VM description (see the example below).
  1. Open the {{ TF }} configuration file and add a section specifying the storage to the VM description:

     ```hcl
     ...
     resource "yandex_compute_instance" "vm-1" {
       name        = "vm-01"
       platform_id = "standard-v3"
       zone        = "{{ region-id }}-a"

       filesystem {
         filesystem_id = "epdtcr9blled********"
         device_name   = "storagename"
       }
     }
     ...
     ```

     Save the `device_name` value, as you will need it when mounting the storage.

  1. In the terminal, navigate to the configuration file directory.
  1. Make sure the configuration is correct using this command:

     ```bash
     terraform validate
     ```

     If the configuration is valid, you will get this message:

     ```bash
     Success! The configuration is valid.
     ```

  1. Run this command:

     ```bash
     terraform plan
     ```

     You will see a list of resources and their properties. No changes will be made at this step. {{ TF }} will show any errors detected in the configuration.
  1. Apply the configuration changes:

     ```bash
     terraform apply
     ```

  1. Type `yes` and press **Enter** to confirm the changes.

  1. Check whether the storage has been attached to the VM using the [management console]({{ link-console-main }}) or this [CLI](../../../cli/) command:

     ```bash
     yc compute instance get <VM_name>
     ```

- API {#api}

  To attach a file storage to your VM, use the [attachFilesystem](../../api-ref/Instance/attachFilesystem.md) REST API method for the [Instance](../../api-ref/Instance/index.md) resource or the [InstanceService/AttachFilesystem](../../api-ref/grpc/Instance/attachFilesystem.md) gRPC API call.

  Save the device name as you will need it when mounting the storage.

{% endlist %}

## Start the VM {#start-vm}

[Run the VM](../vm-control/vm-stop-and-start.md#start) if it was stopped and wait for the `RUNNING` status.

## Mount the file storage {#mount-filesystem}

1. [Connect](../vm-connect/ssh.md) to your VM over SSH.
1. Create a mount directory, e.g., `/mnt/vfs0`:

   ```bash
   sudo mkdir -p /mnt/vfs0
   ```

1. Mount the file storage:

   ```bash
   sudo mount -t virtiofs <device_name> <mount_path>
   ```

   Where:
   * `<device_name>`: The device name you specified when attaching the storage in {{ compute-name }}. For example, `storagename`. If you did not specify a name, [use the file storage ID](get-info.md?tabs=instructions_cli).

     {% cut "How to find out the device name via the CLI" %}

     Run the following on a computer with the YC CLI configured:

     ```bash
     yc compute instance get <VM_name>
     ```

     Result:

     ```text
     ...
     filesystems:
       - mode: READ_WRITE
         device_name: storagename
         filesystem_id: epdtcr9blled********
     ...
     ```

     The device name is specified in the `device_name` field in the `filesystems` section.

     {% endcut %}

   * `<mount_path>`: An existing directory into which the file storage will be mounted. For example, `/mnt/vfs0`.

1. Check that the file storage has been mounted:

   ```bash
   df -T
   ```

   Result:

   ```text
   Filesystem        Type         1K-blocks    Used Available Use% Mounted on
   udev              devtmpfs        988600       0    988600   0% /dev
   tmpfs             tmpfs           203524     780    202744   1% /run
   /dev/vda2         ext4          13354932 1909060  10861420  15% /
   tmpfs             tmpfs          1017604       0   1017604   0% /dev/shm
   tmpfs             tmpfs             5120       0      5120   0% /run/lock
   tmpfs             tmpfs          1017604       0   1017604   0% /sys/fs/cgroup
   tmpfs             tmpfs           203520       0    203520   0% /run/user/1000
   storagename       virtiofs      66774660       0  66774660   0% /mnt/vfs0
   ```

1. To mount the file storage every time the VM starts, add the following line to the `/etc/fstab` file:

   ```text
   <device_name> <mount_path> virtiofs    rw    0   0
   ```

## What's next {#what-is-next}

* Configure the applications on the VM so that they write files to the mounted storage.
* To share files, attach the storage to another VM in the same availability zone.
* If space becomes insufficient, [increase the storage size](update.md).
