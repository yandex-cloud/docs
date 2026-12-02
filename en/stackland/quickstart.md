---
alternate:
  - href: en/stackland/quickstart.md
    type: text/markdown
    title: Markdown version
---
# Installation guide

This page outlines the general process of deploying a {{ stackland-full-name }} cluster on a pre-configured infrastructure. You can use it across different environments, e.g., {{ baremetal-full-name }} servers or {{ compute-name }} virtual machines.

The practical infrastructure preparation scenarios are described separately:

* [Installing {{ stackland-name }} on {{ baremetal-full-name }}](tutorials/install-on-yc-bms.md)
* [Installing {{ stackland-name }} on {{ yandex-cloud }} VMs](tutorials/install-on-yc-vm.md)

## Getting started {#prerequisites}

### Infrastructure {#infrastructure}

To deploy {{ stackland-name }}, you need the following minimum infrastructure:

* Three servers or VMs with 32 vCPUs and 64 GB RAM connected via an L2 network.
* Each server must have at least two disks: one for the system and the other for the data. The latter stores internal data of {{ stackland-name }} components, database files, {{ objstorage-name }} objects, etc.
* The minimum system disk size is 150 GB. For servers with the `control-plane` and `combined` roles (see below), you need an SSD or NVMe as the system disk. Servers with the `worker` role can take any system disk type (HDD, SSD, or NVMe).
* The minimum size of each disk for data storage is 800 GB.
* Servers need to be able to synchronize time: preferably a local NTP or an NTP web server.

You will also need a computer or jump host to access the cluster from.

{{ stackland-name }} servers may have one of these three roles:
* `control-plane`: Managing server to deploy core {{ stackland-name }} components on.
* `worker`: Server to run user load.
* `combined`: Server that combines the `control-plane` and `worker` functions.

In small clusters (up to three nodes), you may want to use the `combined` role that allows running user loads on managing servers. We recommend using at least three nodes with control plane roles (the `control-plane` or `combined` role) to ensure cluster fault tolerance, and maintaining an odd number of such servers at all times.

{% note warning %}

For managing servers in the cluster, either use only `control-plane` roles or only `combined` roles, since you cannot use them both.

{% endnote %}

If the cluster is deployed on more than three servers, the minimum resources of every server may be reduced to 8 vCPUs and 16 GB RAM; however, the total amount of `worker` node resources must be at least 96 vCPUs and 192 GB RAM.

{% note info %}

Links and configuration examples use a notation with field and section names. For example, `$cluster.$baseDomain` stands for the `baseDomain` field in the `cluster` section.

{% endnote %}

### Network settings {#underlay}

{{ stackland-name }} servers must reside in the same L2 domain. Each host can be assigned one (recommended) or multiple IP ranges, and the infrastructure must ensure routing to these ranges (via BGP announcement, OSPF, static routing, etc.).

Specify the address range from which load balancer IP addresses will be allocated. Ensure it does not overlap with any other ranges in the configuration file. To ensure this, split the range allocated to cluster hosts in half. For example, if the `192.168.1.0/24` range is allocated for the cluster, its lower half (`192.168.1.0/25`) may be reserved for host IP addresses, while the upper one (`192.168.1.128/25`), for network load balancers. You can also use a separate subnet (`192.168.2.0/24`) for load balancer addresses.

We strongly recommend allocating one of the host range IP addresses as a virtual IP address for the Kubernetes API server. To avoid conflicts, do not assign this IP address to any host and keep it outside the range allocated to network load balancers. {{ stackland-name }} ensures that the Kubernetes API stays available at the specified address even if some of the `control-plane` servers become temporarily unavailable.

IP addresses may be assigned to cluster hosts statically or via DHCP; however, in either case, they must be stable, i.e., must not change during {{ stackland-name }} installation and cluster operation. In addition, have the MAC addresses of your servers’ network interfaces connected to the host network at hand: you will need them to create the cluster configuration file.

If the host network uses a VLAN, configure routing to the target VLAN on the machine running `sladm` in advance. The installer does not configure switches, PXE boot, kernel parameters, or the installation image to establish initial network connectivity.

To enable VLAN tagging on a node's physical interface, set the `vlanId` field for the logical interface to a value from `1` to `4094`. The `name` field remains a logical ID: `addresses[].interface` and routes must reference it, while the physical interface is selected by `macaddress`, PCI ID, or bus path. Addresses, DHCP, routes, and the API virtual IP address are configured on the tagged VLAN interface rather than on its physical parent interface.

You cannot use a single physical interface across multiple logical interfaces. This restriction applies both to combinations of tagged and untagged interfaces and to wildcard selectors that resolve to the same physical device.

Apart from the physical (host) network ranges, {{ stackland-name }} also uses multiple virtual IPv4 ranges to allocate addresses for Kubernetes pods and services. These can be any ranges from the RFC1918 list. You may want to select wide ranges (`/16` or `/12`) that do not overlap with the ones used in the host network.

### DNS {#dns}

The `$cluster.$baseDomain` DNS zone must be delegated to hosts with the `control-plane` or `combined` role (see the `hosts:` section of the configuration).

If you are unable to delegate the zone, you can use wildcard entries or specify the required entries separately.

The following FQDNs must point to:

* `api.sys.$cluster.$baseDomain`: Virtual IP address of the Kubernetes API (`$virtualIPs.$api`). If this is also impossible, they must point to IP addresses of nodes from the `hosts` section with the `control-plane` or `combined` role.
* `*.sys.$cluster.$baseDomain`: First IP address from the range allocated for load balancers.

If you are unable to use wildcards, then the following FQDNs must point to the first IP address from the range allocated for load balancers:

* `alertmanager.sys.$cluster.$baseDomain`
* `auth.sys.$cluster.$baseDomain`
* `console.sys.$cluster.$baseDomain`
* `dashboard.sys.$cluster.$baseDomain`
* `grafana.sys.$cluster.$baseDomain`
* `prometheus.sys.$cluster.$baseDomain`
* `storage.sys.$cluster.$baseDomain`

## Initial configuration {#configuration}

Before installing {{ stackland-name }}, describe the new cluster infrastructure in configuration files. {{ stackland-name }} configuration files use the YAML format and Kubernetes resource syntax. You can store the configuration in one or more files. The installer automatically loads all files that end with `.yml` or `.yaml` from the specified directory and its subdirectories. To include multiple resources in a single configuration file, use `---` as a separator. We recommend defining each resource in a dedicated file. This helps you manage configuration and track changes more easily.

No matter how resources are distributed across files, the {{ stackland-name }} configuration includes three required parts:

* **Cluster configuration** (the `StacklandClusterConfig` resource): Includes general cluster settings, such as domain, network ranges, platform parameters, and load balancer settings.
* **Host configuration** (the `StacklandHostsList` resource): Includes cluster server details, such as host names, roles, and node-specific settings.
* **Secrets** (the `StacklandSecretsConfig` resource): Includes secrets, such as a license key or an internal CA certificate. Use the `sladm secrets` command to manage this resource.

You can additionally set the [configurations of specific components](#component-configuration), e.g., `StorageConfig`, `MonitoringConfig`, `LoggingConfig`, or `SecretsStoreConfig`. These resources allow you to change component settings before their first installation.

Below is an example of a configuration file (to make it simple, all resources are combined into one file):

{% include notitle [YAML-file](_includes/yamls/quickstart/configuration.md) %}

For a cluster running gVisor or Kata, enable `spec.cluster.networking.cilium.socketLB.hostNamespaceOnly`. On a running cluster, follow the steps from [Configuring Cilium for gVisor and Kata](operations/cluster/upgrade-cluster.md#cilium-socket-lb).

{% note tip %}

If an individual component requires a storage class other than the default one, configure it prior to starting the component for the first time. For more information, see [Switching storage class of a component](operations/disk-storage/change-storage-class.md).

{% endnote %}

### Prior to installation

You must have a license key to get access to the required {{ stackland-name }} components. We recommend deploying {{ stackland-name }} from a machine running Ubuntu 22.04 or higher, or a Linux distribution with similar features.

### Downloading the files {#download-files}

Download `sladm` and the installation image:

```bash
wget https://storage.yandexcloud.net/stackland-public/stackland/{{ version }}/sladm-{{ version }}-linux-amd64.zip
unzip sladm-{{ version }}-linux-amd64.zip
chmod +x sladm

wget https://storage.yandexcloud.net/stackland-public/stackland/{{ version }}/images/stackland-amd64-{{ version }}.iso
wget https://storage.yandexcloud.net/stackland-public/stackland/{{ version }}/images/stackland-amd64-{{ version }}.iso.sha256
sha256sum -c stackland-amd64-{{ version }}.iso.sha256
```

### Preparing secrets {#prepare-secrets}

Before starting the installation, create a `StacklandSecretsConfig` resource containing the required secrets. Typically, this file is stored separately from other configuration files and not included in the version control system if the latter is used for configuration management. For this reason, the `StacklandSecretsConfig` resource is usually kept in a dedicated file named `secrets.yaml`.

Use the following command to initially create the `StacklandSecretsConfig` resource:

```bash
sladm secrets add --out config/secrets.yaml --license-key key.json
```

Where:
* `--out`: Path to the file to store the `StacklandSecretsConfig` resource.
* `--license-key`: Path to the license key file.

This command creates an internal CA certificate and key for signing {{ stackland-name }} certificates. Your organization security policies might require cross-service communication to be authenticated by the company’s certificate authority. In this case, generate an intermediate CA certificate and key, sign it with your organization's certificate authority, and provide it in `sladm secrets add` as follows:

```bash
sladm secrets add \
  --out config/secrets.yaml \
  --license-key key.json \
  --int-ca-chain ca.crt \
  --int-ca-key ca.key
```

Here, `ca.crt` and `ca.key` stand for the signed intermediate CA certificate and key. For more information about certificate management, see [Certificate Manager](concepts/components/certificate-manager.md).

In `--license-key`, specify the path to the file with the registration key obtained from the vendor. For more information, see [{#T}](concepts/licensing.md).

You can update an existing `StacklandSecretsConfig` resource with the `sladm secrets update` command. Provide a new license key as well as the intermediate CA certificate and key in any combination, using the same flags as in the `sladm secrets add` command. Here is an example:

```bash
sladm secrets update config/secrets.yaml \
  --int-ca-chain ca.crt \
  --int-ca-key ca.key
```

This command will replace the intermediate CA certificate and key in your resource. The `--regenerate` flag forces the system to regenerate all secrets except those you specify explicitly. Here is an example:

```bash
sladm secrets update config/secrets.yaml --license-key key.json --regenerate
```

This command will generate a new self-signed intermediate CA certificate and key. Use `--regenerate` with caution to avoid losing secrets from clusters you have already deployed.

### Configuring components before installation {#component-configuration}

During the first cluster installation, you can specify your own component settings, e.g., enable [{{ objstorage-name }}](concepts/components/storage.md), change the Prometheus storage size, or select the Loki log retention period. If the component configuration is not specified, it will be set to default.

A component configuration is the YAML manifest of a custom resource containing the `apiVersion`, `kind`, `metadata.name`, and `spec` fields. Only one configuration is allowed for each resource type, and the resource name must be `main`.

{% note info %}

The configuration from your file completely replaces the standard component configuration. Start with the generated template and modify only the values you need to change, preserving the other fields.

{% endnote %}

In the example below, the {{ objstorage-name }} component is enabled during cluster installation. For storage, three servers with SSDs are used. The size of each volume is `500Gi`, while the S3 API cache is `512` MB. Such storage requires at least three nodes with suitable disks and resources: `worker` when roles are separate or `combined` when roles are combined.

Before you start, create configurations for the cluster, hosts, and [secrets](#prepare-secrets) in the `config/` directory.

1. Generate an {{ objstorage-name }} configuration template:

   ```bash
   sladm config gen-defaults components --filter storage --out-dir config/components
   ```

   Where:

   * `--filter`: Component names separated by commas, e.g., `storage` for {{ objstorage-name }} or `monitoring,logging,secrets-store` for {{ monitoring-name }}, Logging Stack, and Secrets Store. Without this parameter, or if set to `all`, templates for all components available for the custom configuration are created.
   * `--out-dir` (`-o`): Template directory. The default value is `./components`. If the directory does not exist, the command will create it.

   The command works without a connection to the cluster and creates the `config/components/storage.yaml` file. Repeated generation to the same directory will overwrite the files with the same names.

1. Edit `config/components/storage.yaml`:

   ```yaml
   apiVersion: stackland.yandex.cloud/v1alpha1
   kind: StorageConfig
   metadata:
     name: main
   spec:
     enabled: true
     settings:
       api:
         s3CacheMB: 512
       storage:
         diskType: SSD
         servers: 3
         size: 500Gi
   ```

   Where:

   * `spec.enabled: true`: Enables the component. {{ objstorage-name }} is disabled in the template.
   * `spec.settings.api.s3CacheMB`: S3 API cache size in RAM, in megabytes.
   * `spec.settings.storage.diskType`: Disk type for storage, `SSD` or `HDD`.
   * `spec.settings.storage.servers`: Number of storage servers. Each server is deployed on a separate node.
   * `spec.settings.storage.size`: PVC size for a storage volume, not the total useful storage capacity. For SSDs, the recommended minimum is `138Gi`.

   Save the required `diskType`, `servers`, and `size` fields: one fragment with `s3CacheMB` is not sufficient for configuring {{ objstorage-name }}.

1. Check the entire configuration directory:

   ```bash
   sladm validate --config config/
   ```

   In the `--config` parameter, specify the directory with all configurations: for the cluster, hosts, secrets, and components. You can store component files in subdirectories as in this example.

   Before proceeding with installation, fix any errors the command warns you about.

After a successful check, continue [configuring servers](#server-installation) and [installing the cluster](#installation). Specify the same `config/` directory in the `--config` parameter of the `sladm install` command. The components will be installed with the specified settings.

{% note warning %}

This configuration method is designed for the first installation of a new cluster. Running `sladm install` again does not apply changes from these files to already installed components. For a running cluster, change the settings via the relevant custom resources while factoring in component limitations.

Some fields cannot be changed after the resource is created. For example, specify the size and class of the Prometheus storage in `MonitoringConfig` before installation. For more about the parameters, see the [{{ monitoring-name }}](concepts/components/monitoring.md#configuration) section.

{% endnote %}

## Pre-configuring servers {#server-installation}

Boot your servers from the installation ISO image. On the boot screen, select **Talos ISO**.

If your servers support network booting and share the same L2 domain with the bastion, you can use PXE instead of an ISO image. This scenario is described in [Installing {{ stackland-name }} on {{ baremetal-full-name }} via PXE](tutorials/install-on-yc-bms-pxe.md).

To configure an untagged node network without DHCP, use the [Network Config (`F3`)](https://docs.siderolabs.com/talos/v1.11/deploy-and-manage-workloads/interactive-dashboard#network-config-screen-f3) screen. After booting the node from the ISO into maintenance mode, press **F3** and manually configure the server's network. Fill in the fields according to your configuration:

* **Hostname**: Host name, e.g., `cp1.stackland.internal`.
* **DNS Servers**: `<DNS server address>`, optional during the initial setup.
* **Time Servers**: `<NTP server address>`, optional during the initial setup.
* **Interface**: Interface for which to configure network settings, e.g., `eth0`. This interface must have its MAC address specified in the configuration file.
* **Mode**: `Static`.
* **Addresses**: Server address, e.g., `192.168.23.2/24`. This address must match `installationIP` in the cluster configuration file.
* **Gateway**: Gateway address, e.g., `192.168.23.1`. For a cluster without internet access, you can specify any unoccupied address from the host range.

In the same way, configure the other servers.

Before adding the `vlan=` parameter, find out the physical interface name. You can view it in the **Interface** selector on the **Network Config (`F3`)** screen. If the node is already accessible over the network in maintenance mode, run:

```bash
talosctl get -i -n <node-address> linkstatus
```

If you need a tagged VLAN to establish initial connectivity, configure it via kernel settings when booting Talos. In the bootloader menu, select **Talos ISO**, press **E**, locate the line starting with `linux`, and append the following parameters:

```text
vlan=<interface>.<vlan-id>:<interface> ip=<installation-ip>::<gateway>:<netmask>:<hostname>:<interface>.<vlan-id>:off:<dns-server>::
```

If DHCP is available in the target VLAN, use the shorter syntax:

```text
vlan=<interface>.<vlan-id>:<interface> ip=<interface>.<vlan-id>:dhcp
```

For example, with VLAN `100`, physical interface `eth0`, and node address `172.20.1.10/24`:

```text
vlan=eth0.100:eth0 ip=172.20.1.10::172.20.1.1:255.255.255.0:cp1-vlan-lite:eth0.100:off:77.88.8.8::
```

Do not replace the existing parameters of the `linux` line, add the new ones separated by a space. To boot with the modified parameters, press **Ctrl + X** or **F10**. Replace `eth0` with the name of the discovered physical interface, and replace the remaining values with the node parameters from your configuration file.

Kernel parameters only create the VLAN interface for initial connectivity in maintenance mode and do not persist after installation. The persistent VLAN configuration is defined by the `vlanId` field in the {{ stackland-name }} configuration file; `sladm` propagates it to the Talos machine configuration during installation.

For virtualized nodes, you can use one of two options: expose the virtual network interface as an access port for the target VLAN, or attach it to a trunk port and configure the VLAN via kernel parameters as described above.

## Installing a cluster {#installation}

### Installation with internet access {#installation-online}

Install your cluster using the final configuration file you created in the previous steps:

```bash
sladm install --config config/
```

Where `--config`: Path to the directory with resource configuration files or to a single configuration file containing all resources.

Before starting the installation, the `sladm install` command checks whether nodes are ready and shows an error message if it detects any issues. The cluster remains unchanged in this case. If you want to proceed with installation despite issues, use the `--ignore-checks` flag:

```bash
sladm install --config config/ --ignore-checks
```

You can also run the check separately without starting the {{ stackland-name }} installation:

```bash
sladm validate --config config/
```

### Installation without internet access {#installation-offline}

The air-gapped installation of {{ stackland-name }} targets isolated environments without internet access. It includes three stages: preparing artifacts on an internet-connected machine, transferring them to an isolated machine, and deploying the cluster.

#### Preparing artifacts on an internet-connected machine {#offline-prepare}

On an internet-connected machine, do the following:

1. Pull the container images:

   ```bash
   sladm pull \
     --config config/ \
     --image-bundle full
   ```

   Where:
   * `--config`: Path to the directory with {{ stackland-name }} configuration files.
   * `--image-bundle`: Image bundle type. Use `full` to get all required images.

   The command will create a directory named `stackland-{{ version }}-full-oci` with container images in OCI format. The directory takes up 20 to 25 GB.

   {% note info %}

   The `full` package only contains the basic {{ stackland-name }} components. To load images of separately licensed components, such as {{ speechsense-name }}, use a dedicated command with `--image-bundle speechsense`. For more information, see [{#T}](operations/speechsense/install-images.md).

   {% endnote %}

1. Prepare the files to move:

   * `stackland-{{ version }}-full-oci/`: Directory with container images.
   * `config/`: Directory with configuration files.
   * `stackland-{{ version }}-amd64.iso`: Installation ISO image.
   * `sladm`: Installer.

#### Transferring artifacts to an isolated machine {#offline-transfer}

Transfer the artifacts you prepared to the machine that will run the installation. The transfer method depends on the security policies in your organization:

* Removable media (USB and external drives).
* Secure file storage systems.
* Isolated network segments with controlled access.

{% note warning %}

Make sure the target machine has enough free space to store all artifacts (at least 25 GB).

{% endnote %}

#### Installing a cluster in an isolated environment {#offline-install}

On your isolated machine, run the installation using the local image package:

```bash
sladm install \
  --config config/ \
  --image-bundle-folder stackland-{{ version }}-full-oci \
  --image-bundle full
```

Where:
* `--config`: Path to the directory with {{ stackland-name }} configuration files.
* `--image-bundle-folder`: Path to the directory with pulled container images.
* `--image-bundle`: Image bundle type, which must match the one specified when pulling images.

The installer automatically uses images from the local package rather than pulling them from the registry. The installation process takes about an hour and requires no internet access.

{% note info %}

For air-gapped installation, the system will deploy all required components from your local image package.

{% endnote %}

### General installation info {#installation-common}

Keep in mind that {{ stackland-name }} manages its own infrastructure layer, including the OS. If the servers where you are installing {{ stackland-name }} already have an OS, it will be deleted. {{ stackland-name }} is based on [Talos](https://www.talos.dev/), an open-source minimalistic Linux-based OS. Talos is not a common Linux distribution; in particular, it does not provide remote SSH access or other interactive administration features. {{ stackland-name }} components will apply all required settings automatically.

### Resuming installation {#resume-installation}

If your {{ stackland-name }} installation fails, you do not need to restart it from scratch. After resolving the issue, such as rebooting a faulty node or fixing network settings, you can re-run it using the same `sladm install` command. The installer automatically identifies the stage where the failure occurred and resumes from that point, skipping completed steps.

The default timeout for installing {{ stackland-name }} is one hour. You can override it with the `--installation-timeout` flag as needed:

```bash
sladm install --config config/ --installation-timeout 2h
```

If the installation does not complete within the allotted time, re-run it as described above. To speed up the process, use `--ignore-checks`. In most cases, this is enough to complete the installation successfully.

Once the installation is complete, the system will create a context for the `cluster-admin` role in the deployed cluster. It will be created in the local file the `$KUBECONFIG` environment variable (`$HOME/.kube/config` by default) points to. This is a superuser role that allows performing any operations, including destructive ones. If access to the `kubeconfig` file is unlimited on the host from which you ran installation, you may want to specify an alternative path to the created `kubeconfig` file using `--kubeconfig-path`:

```bash
sladm install \
  --config config/ \
  --kubeconfig-path <path to directory with limited access permissions>/kubeconfig
```

By default, the installer does not replace the existing `kubeconfig` file; instead, it adds a new context named `admin@$cluster.$baseDomain` to it. Before running queries to the cluster, use the `kubectl config set-context admin@$cluster.$baseDomain` command to activate that context.

The installer will also create artifacts in the `_out` directory. Once the {{ stackland-name }} cluster is deployed, save the content of this directory, as you might need it when collecting diagnostic data and analyzing potential issues (see [Diagnostics and troubleshooting](operations/troubleshooting.md)).

After the installation is complete, `sladm` will display the cluster connection details, such as the management console address and default credentials.

## Testing the cluster {#verification}

Once the cluster is deployed, you can access its various components:

* `https://console.sys.$cluster.$baseDomain`: Cluster management console.
* `https://dashboard.sys.$cluster.$baseDomain`: Cluster dashboard.
* `https://grafana.sys.$cluster.$baseDomain`: Cluster charts in Grafana.
* `https://prometheus.sys.$cluster.$baseDomain`: Cluster metrics in Prometheus.
* `https://alertmanager.sys.$cluster.$baseDomain`: Cluster alerts in Alertmanager.

Once you make sure the console is available, create a user on whose behalf you will proceed with configuring, and download its `kubeconfig`.

If you configured {{ objstorage-name }} using the [example above](#component-configuration), check the applied configuration using `kubeconfig` as the cluster administrator:

```bash
kubectl get storageconfig main -o yaml
```

Make sure the preconfigured values are set in `spec`: `enabled: true`, `settings.api.s3CacheMB: 512`, `settings.storage.diskType: SSD`, `settings.storage.servers: 3`, and `settings.storage.size: 500Gi`. After successfully installing a component, the `status.phase` field must have the `Ready` value.

## Installation errors and how to fix them {#troubleshooting}

If the {{ stackland-name }} cluster deployment still fails, resolve the issue and reset all cluster machines to their initial state before re-running the installation. Proceed as follows:

* Boot the server from the {{ stackland-name }} installation image.
* In the menu that opens, select **Reset Talos installation and return to maintenance mode**.
* Wait until the server reboots.
* Make sure you see `Maintenance` under **STAGE** on the dashboard displayed on your server's local console (see the image below).

![talos-dashboard](_assets/talos-dashboard.png)

This reset method preserves network settings, including the server IP address. If you need to change them, you can do so manually via the menu accessed by pressing **F3** (see the image below). Enter the complete configuration (you cannot edit the existing settings), and then, reboot the server.

Alternatively, you can wipe the hard drive using any preferred method, e.g., by:

* Booting the server from [SystemRescueCd](https://www.system-rescue.org/) and erasing the first few megabytes with the `dd` command.
* Deleting and recreating the disk if deploying in a virtual environment.

![talos-network-menu](_assets/talos-network-menu.png)

If re-installation is also unsuccessful, collect diagnostic data as described in [Diagnostics and troubleshooting](operations/troubleshooting.md) and contact the {{ stackland-name }} team for assistance.
