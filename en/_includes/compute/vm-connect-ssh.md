You can connect to a VM with the `RUNNING` status over SSH. It may take some time for all services to initialize after the VM [starts](../../compute/operations/vm-control/vm-stop-and-start.md#start). If you get a connection error, try again in a few minutes.

The VM [security groups](../../vpc/concepts/security-groups.md) must allow incoming TCP traffic on port 22.

To connect, specify the VM [public IP address](../../vpc/concepts/address.md#public-addresses). You can find out the public IP address in the management console: on the VM page, go to the **{{ ui-key.yacloud.compute.instance.overview.section_network }}** section and find the **{{ ui-key.yacloud.compute.instance.overview.label_public-ipv4 }}** field. If you created your VM with an internal IP address only, [assign it a public IP address](../../compute/operations/vm-control/vm-attach-public-ip.md).

You can also use [internal IP addresses](../../vpc/concepts/address.md#internal-addresses) and [FQDNs](../../vpc/concepts/address.md#fqdn) to establish an SSH connection between VMs within a single [cloud network](../../vpc/concepts/network.md#network) in {{ yandex-cloud }}.

{% list tabs group=operating_system %}

- Linux/macOS {#linux-macos}

  In the terminal, run this command:

  ```bash
  ssh <username>@<VM_public_IP_address>
  ```

  Where:
  * `<user_name>`: VM account user name. If you created your VM via the CLI, `yc-user` is the default user.
  * `<VM_public_IP_address>`: VM [public IP address](../../vpc/concepts/address.md#public-addresses) for internet access.

      {% include [vm-find-public-ip](./vm-find-public-ip.md) %}

  If you have multiple private keys, specify the one you need:

  ```bash
  ssh -i <key_path/key_file_name> <username>@<VM_public_IP_address>
  ```

  If this is your first time connecting to the VM, you will get this unknown host warning:

  ```text
  The authenticity of host '51.250.83.243 (51.250.83.243)' can't be established.
  ED25519 key fingerprint is SHA256:6Mjv93NJDCaf/vu3NYwiLQK4tKI+4cfLtkd********.
  This key is not known by any other names.
  Are you sure you want to continue connecting (yes/no/[fingerprint])?
  ```

  {% include [vm-ssh-verify-fingerprint](./vm-ssh-verify-fingerprint.md) %}

  Type `yes` into the terminal and press **Enter**.

- Windows 10/11 {#windows}

  Make sure the Windows account has read access to the key folder.

  To connect to the VM, run the following command in the command line:

  ```shell
  ssh <username>@<VM_public_IP_address>
  ```

  Where:

  * `<username>`: VM account user name. If you created your VM via the CLI, `yc-user` is the default user.
  * `<VM_public_IP_address>`: VM [public IP address](../../vpc/concepts/address.md#public-addresses) for internet access.

      {% include [vm-find-public-ip](./vm-find-public-ip.md) %}

  If you have multiple private keys, specify the one you need:

  ```shell
  ssh -i <key_path\key_file_name> <username>@<VM_public_IP_address>
  ```

  If this is your first time connecting to the VM, you will get this unknown host warning:

  ```text
  The authenticity of host '89.169.132.223 (89.169.132.223)' can't be established.
  ECDSA key fingerprint is SHA256:DfjfFB+in0q0MGi0HnqLNMdHssLfm1yRanB********.
  Are you sure you want to continue connecting (yes/no/[fingerprint])?
  ```

  {% include [vm-ssh-verify-fingerprint](./vm-ssh-verify-fingerprint.md) %}

  Type `yes` in the command line and press **Enter**.

- Windows 7/8 {#windows7-8}

  Establish a connection using PuTTY:
  1. Run Pageant.
     1. Right-click the Pageant icon in the task bar.
     1. In the context menu, select **Add key**.
     1. Select a PuTTY-generated private key in `.ppk` format. Enter the password for this key, if it is set.
  1. Run PuTTY.
     1. In the **Host Name (or IP address)** field, enter the [public IP address](../../vpc/concepts/address.md#public-addresses) of the VM you want to connect to. Specify port `22` and **SSH** connection type.

        {% include [vm-find-public-ip](./vm-find-public-ip.md) %}

        ![ssh_add_ip](../../_assets/compute/ssh-putty/ssh_add_ip.png)

     1. In the tree on the left, select **Connection** → **SSH** → **Auth**.
     1. Enable **Allow agent forwarding**.

        ![ssh_choose_private_key](../../_assets/compute/ssh-putty/authentication_parameters.png)

     1. In the tree on the left, select **Connection** → **SSH** → **Auth** → **Credentials**.

     1. In the **Private key file for authentication** field, select the private key file.

        ![ssh_choose_private_key](../../_assets/compute/ssh-putty/ssh_choose_private_key.png)

     1. Go back to the **Sessions** menu. In the **Saved sessions** field, enter any name for the session and click **Save**. This will save the session settings under the specified name. You can use this session profile to connect with Pageant.

        ![ssh_save_session](../../_assets/compute/ssh-putty/ssh_save_session.png)

     1. Click **Open**. If this is your first time connecting to the VM, you may get this unknown host warning:

        ![ssh_unknown_host_warning](../../_assets/compute/ssh-putty/ssh_unknown_host_warning.png)

        Click **Accept**. This will open a terminal window prompting you to enter the username to use for connection. Type the username you specified when creating the VM and press **Enter**. If you created your VM via the CLI, `yc-user` is the default user.

        If everything is configured correctly, a connection to the server will be established.

        ![ssh_login](../../_assets/compute/ssh-putty/ssh_login.png)

  If you saved the session profile in PuTTY, you can use Pageant for future connections:
  1. Right-click the Pageant icon in the task bar.
  1. Select **Saved sessions**.
  1. In the saved sessions list, select the session you need.

- {{ cloud-shell-full-name }} {#console}

  {% include [cloud-shell-connect](../../compute/_includes_service/cloud-shell-connect.md) %}

{% endlist %}

For more information on how to solve connection issues, see [FAQ](../../compute/qa/connection.md).
