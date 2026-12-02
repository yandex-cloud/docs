---
alternate:
  - href: en/stackland/cookbooks/installation/02-installation-preparation.md
    type: text/markdown
    title: Markdown version
---
# Preparing for installation

This recipe will help you prepare the infrastructure components and configuration files for deploying a {{ stackland-name }} cluster of three combined nodes.

{% note info %}

The recipe is based on version 26.2.1, and the described resource requirements apply to this version. Requirements may vary depending on the release.

{% endnote %}

## Getting started {#before-you-begin}

To deploy {{ stackland-name }}, you will need:

* **Virtualization environment**

    Any environment where you can independently manage VMs and boot them from an ISO image will work, e.g., VMware vSphere, KVM/QEMU, Proxmox, Hyper-V, and others.

* **{{ stackland-name }} nodes**

    Resource requirements:

    * **3 VMs** with 32 vCPUs and 64 GB RAM, interconnected with an L2 network.

    * At least two disks per node:

        * **System disk**: For installing the OS, at least 150 GB.

        * **Data disk**: For applications, volumes, and object storage, at least 400 GB.

    {% note tip %}

    We recommend allocating at least 400 GB for data, since the {{ objstorage-name }} component is enabled by default in version 26.2.1. It requires 154 GB of free space on each node. The {{ objstorage-name }} is also required in other recipes.

    {% endnote %}

* **Jump host**

    Computer or VM on Ubuntu 22.04 or higher to install the cluster on and access it later. The jump host must have network access to all the cluster's VMs, as well as internet access to download `sladm` and the installation image. The jump host will also serve as a location for hosting the required infrastructure components, such as DHCP, DNS, and NTP.

    Resource requirements:

    * One VM with 2 vCPUs and 4 GB RAM.

    * One disk for the OS and data, at least 50 GB.

* **Network**

    All three VMs must reside in the same virtual network (L2 domain). IP addresses may be assigned statically or via DHCP; however, in either case, they must be stable, i.e., must not change during installation and operation.

    For detailed requirements regarding the network configuration, see the [Installation guide](../../quickstart.md#underlay).

* **NTP server**

    This is optional and only required if the {{ stackland-name }} cluster has no internet access.

* **DNS**

    When deploying {{ stackland-name }} within an enterprise environment, you can use the existing DNS infrastructure. If this is not possible, you can deploy your own one.

    For details on configuring DNS, see the [Installation guide](../../quickstart.md#dns).

{% note info %}

Why are combined nodes selected? Because the `combined` role combines the features of `control-plane` (cluster management, etcd) and `worker` (the user's load). For a three-node cluster, this is the optimal choice, as you get a fault-tolerant `control-plane` and can run applications on the same servers without additional `worker` nodes.

{% endnote %}

## Step 1. Installing and configuring DHCP {#configure-dhcp}

### Starting a jump host's VM {#create-jump-host}

1. Download the [Ubuntu Server 22.04 ISO image](https://releases.ubuntu.com/jammy/ubuntu-22.04.5-live-server-amd64.iso) and upload it to your virtualization system's image storage.

1. Create a VM with the required resources. Select a network interface connected to the same network where the future cluster nodes will be located, and configure the VM to boot from the ISO image.

1. Follow the official guides to install the operating system.

{% note tip %}

Only install a DHCP server if the network has no alternative DHCPs.

{% endnote %}

### Assigning a static IP address to a server {#configure-static-ip}

Before installing the DHCP server, make sure the **server has a static IP address on the network interface** connected to your network, i.e., where the future cluster nodes will be located. Allowing it to get an address automatically could lead to conflicts.

To assign a static IP address to a server:

1. Find the Netplan configuration file:

    ```bash
    sudo vim /etc/netplan/00-installer-config.yaml
    ```

1. Edit it as in the example below. Replace `ens18`, `172.19.11.151/24`, and `172.19.11.254` with your data:

    ```yaml
    network:
      version: 2
      renderer: networkd
      ethernets:
        ens18:                                # Name of your network interface.
          dhcp4: no                           # Disable DHCP for the server
          addresses:
            - 172.19.11.151/24                # Static IP of the server
          routes:
            - to: default
              via: 172.19.11.254              # Address of the main gateway (router)
          nameservers:
            addresses: [77.88.8.8, 77.88.8.1] # DNS servers
    ```

1. Apply the new configuration:

    ```bash
    sudo netplan apply
    ```

### Installing and configuring ISC DHCP Server {#install-dhcp}

Now you can install the server.

1. Update the list of packages and install the server:

    ```bash
    sudo apt update
    sudo apt install isc-dhcp-server -y
    ```

    The configuration consists of two key files: `/etc/default/isc-dhcp-server` and `/etc/dhcp/dhcpd.conf`.

1. Now you need to tell the server on which network interface to listen to clients' requests. Open the configuration file, find the `INTERFACESv4` variable, and specify the name of your network interface, the same one you used in the Netplan file:

    ```bash
    sudo vim /etc/default/isc-dhcp-server
    ```

    ```bash
    INTERFACESv4="ens18"
    ```

1. Edit the main `/etc/dhcp/dhcpd.conf` file to define which parameters the client will receive. Below is a configuration example; do not forget to tailor the parameters to your network:

    ```plaintext
    # General settings applying to all subnets.
    default-lease-time 600;
    max-lease-time 7200;

    ddns-update-style none;

    # Subnet configuration.
    subnet 172.19.11.0 netmask 255.255.255.0 {
        range 172.19.11.129 172.19.11.135;           # Address pool to provide clients with.
        option routers 172.19.11.254;                # Default gateway (your router).
        option domain-name-servers 172.19.11.151;    # DNS servers (you can specify your own ones).
        option broadcast-address 172.19.11.255;      # Broadcast address
        option ntp-servers 172.19.11.151;            # NTP server.
    }
    ```

1. Start the service and configure it to run at boot:

    ```bash
    sudo systemctl restart isc-dhcp-server
    sudo systemctl enable isc-dhcp-server
    ```

1. Check the operation status:

    ```bash
    sudo systemctl status isc-dhcp-server
    ```

    If there are no errors, you will see the `active (running)` status.

## Step 2: Preparing cluster nodes {#prepare-nodes}

The examples below feature the Proxmox virtualization system.

1. Download the [{{ stackland-name }} ISO image](https://storage.yandexcloud.net/stackland-public/stackland/26.2.1/images/stackland-amd64-26.2.1.iso) and upload it to your virtualization system's image storage.

1. Create three VMs with the required resources.

    ![Created VMs in the Proxmox UI](../../_assets/cookbooks/installation/02-01-proxmox-created-vms.png)

1. Configure each created VM to boot from the {{ stackland-name }} ISO image.

    ![Device boot order menu in the Proxmox UI](../../_assets/cookbooks/installation/02-02-proxmox-boot-order-menu.png)

1. Now you can get the MAC addresses of the cluster node interfaces and configure static IP addresses in the DHCP server settings.

    {% note warning %}

    The cluster nodes' IP addresses must be static and must not change after the initial configuration.

    {% endnote %}

    Edit the `/etc/dhcp/dhcpd.conf` configuration file by adding `host` sections with information about the cluster nodes.

    {% note info %}

    Static IP addresses must be specified outside the dynamic allocation range. In the example below, they do not overlap with the range from `172.19.11.129 to 172.19.11.135`.

    {% endnote %}

    Sample configuration:

    ```plaintext
    # General settings applying to all subnets.
    default-lease-time 600;
    max-lease-time 7200;

    ddns-update-style none;

    # Subnet configuration.
    subnet 172.19.11.0 netmask 255.255.255.0 {
        range 172.19.11.129 172.19.11.135;           # Address pool to provide clients with.
        option routers 172.19.11.254;                # Default gateway (your router).
        option domain-name-servers 172.19.11.151;    # DNS servers (you can specify your own ones).
        option broadcast-address 172.19.11.255;      # Broadcast address

      # Reserving a static IP address for a specific device
      host node1 {
          hardware ethernet bc:24:11:6f:e0:08;
          fixed-address 172.19.11.136;                 # Assigned static IP address:
          option host-name "node1.proxmox.internal";
      }

      host node2 {
          hardware ethernet bc:24:11:16:fb:ce;
          fixed-address 172.19.11.137;
          option host-name "node2.proxmox.internal";
      }

      host node3 {
          hardware ethernet bc:24:11:2f:0b:d7;
          fixed-address 172.19.11.138;
          option host-name "node3.proxmox.internal";
      }
    }
    ```

1. Restart the service:

    ```bash
    sudo systemctl restart isc-dhcp-server
    ```

1. Start all three VMs. Server boot takes a few minutes. After booting, the Talos UI will appear in the console, and the hosts will receive the IP addresses you specified in the DHCP settings.

    ![Talos UI in the VM console](../../_assets/cookbooks/installation/02-03-talos-vm-console.png)

    If you see a dashboard that displays the `Maintenance` stage, the installation image booted successfully.

## Step 3: Installing and configuring DNS and NTP servers {#configure-dns-ntp}

When deploying {{ stackland-name }} within an enterprise environment, you can use the existing DNS infrastructure. Configure your own DNS server if you cannot use the existing infrastructure or wish to gain a deeper understanding of DNS operations.

{% note warning %}

For the {{ stackland-name }} cluster to work correctly, control over its own DNS zone must be delegated to it.

{% endnote %}

In our example, the name of the zone for deployment is `stackland.internal`.

We recommend using [BIND](https://www.isc.org/bind/) as the DNS server and [Chrony](https://chrony-project.org/) as the NTP server.

1. Install BIND and Chrony from Ubuntu repositories as usual:

    ```bash
    sudo apt install bind9 bind9utils dnsutils unzip -y
    ```

1. Configure your Chrony to accept NTP requests. Edit the `/etc/chrony/chrony.conf` file by adding the following line:

    ```plaintext
    allow 0.0.0.0/0      # enabling connections from any address
    # allow 172.19.11.0/24 # enabling connections from a specific network
    ```

1. Restart Chrony:

    ```bash
    sudo systemctl restart chrony
    ```

1. Configure BIND as the system's caching DNS resolver. To do this, edit `/etc/bind/named.conf.options` and add the IP addresses of those public DNS servers that will perform actual resolution to the `forwarders {}` section. We recommend using Yandex DNS servers: `77.88.8.8` and `77.88.8.1`.

    ```plaintext
    options {
        ...
        forwarders {
            77.88.8.8;
            77.88.8.1;
        };
        ...
    };
    ```

1. Create the `internal` parent zone file (`/etc/bind/db.internal`). Replace `172.19.11.151` with the IP address of your jump host:

    ```plaintext
    ; /etc/bind/db.internal

    $TTL 1H
    @       IN      SOA     ns1.internal. admin.internal. (
                            2026052808     ; Serial
                            3H             ; Refresh
                            30M            ; Retry
                            1W             ; Expire
                            5M)            ; Negative Cache TTL

    @       IN      NS      ns1.internal.
    ns1.internal.           IN      A       172.19.11.151

    ; Delegating `stackland.internal` on threenodes
    stackland.internal.     IN      NS      node1.proxmox.internal.
    stackland.internal.     IN      NS      node2.proxmox.internal.
    stackland.internal.     IN      NS      node3.proxmox.internal.

    ```

1. Also, create a zone file for the cluster nodes. In our example, it is the `proxmox.internal`: it will be used when defining the IP addresses of the intended cluster's nodes.

    Replace `node1`, `node2`, and `node3` with the names you intend to assign to the nodes and the node IP addresses they got from DHCP.

    ```plaintext
    ; /etc/bind/db.proxmox.internal

    $TTL 1H
    @       IN      SOA     node1.proxmox.internal. admin.proxmox.internal. (
                            2026052809     ; Serial
                            3H             ; Refresh
                            30M            ; Retry
                            1W             ; Expire
                            5M)            ; Negative Cache TTL

    @   IN  NS   ns1.internal.

    node1  IN  A  172.19.11.136
    node2  IN  A  172.19.11.137
    node3  IN  A  172.19.11.138
    ```

1. Edit `/etc/bind/named.conf.local`, adding the newly created zones:

    ```plaintext
    ; /etc/bind/named.conf.local

    zone "internal" {
        type master;
        file "/etc/bind/db.internal";
        forwarders {};
    };

    zone "proxmox.internal" {
        type master;
        file "/etc/bind/db.proxmox.internal";
    };
    ```

1. Reload BIND with this command:

    ```bash
    sudo systemctl restart named
    ```

1. To ensure the correct display of the newly created zones' names, specify the jump host's private IP address as the upstream DNS resolver (`DNS=`) in the `/etc/systemd/resolved.conf` configuration file and reload the service configuration.

    ```bash
    sudo rndc reconfig
    sudo systemctl restart systemd-resolved
    ```

1. Verify that domain name resolution works as expected:

    ```bash
    nslookup ns1.internal.
    Server:		127.0.0.1
    Address:	127.0.0.1#53

    Name:	ns1.internal
    Address: 172.19.11.151
    ```

    ```bash
    nslookup node1.proxmox.internal
    Server:		127.0.0.53
    Address:	127.0.0.53#53

    Non-authoritative answer:
    Name:	node1.proxmox.internal
    Address: 172.19.11.136
    ```

{% note tip %}

For more details on zone delegation, see our [Installation guide](../../quickstart.md#dns).

{% endnote %}

## Step 4: Preparing the configuration file {#prepare-config}

Now, you will prepare configuration files for installing the cluster.

{% note tip %}

For more details, see the [Installation guide](../../quickstart.md#configuration).

{% endnote %}

The configuration consists of the following three parts:

1. **Cluster configuration** (`StacklandClusterConfig`): General cluster settings, including the platform, subnets, and load balancer.

1. **Host configuration** (`StacklandHostsList`): Settings for individual servers, including roles and network interfaces.

1. **Secrets** (`StacklandSecretsConfig`): Sensitive data, such as a license key or an internal CA certificate.

For the installation, you will prepare three separate files with the configuration.

{% note alert %}

You cannot change the `hostsNetwork`, `clusterNetwork`, and `servicesNetwork` parameters further on without re-installing the cluster.

{% endnote %}

{% note warning %}

`defaultStorageClass`: Default storage class. The valid values are `stackland-nvme`, `stackland-ssd`, `stackland-hdd`, and `stackland-other`.

The value is selected depending on the disk type in use. In our example that features virtualization, the `stackland-other` is suitable, since VirtIO (`/dev/vdX`) are used.

{% endnote %}

* Cluster configuration file

    ```yaml
    apiVersion: stackland.yandex.cloud/v1alpha1
    kind: StacklandClusterConfig
    metadata:
      name: main
    spec:
      platform:
        type: "baremetal"                           # Deployment platform. This parameter currently has no impact
        loadBalancer:
          type: "cilium-l2"                         # Load balancer type
          ipPools:
            - ranges:                               # Load balancer IP address range
              - start: 172.19.11.72
                end: 172.19.11.75
      cluster:
        baseDomain: "stackland.internal"            # Cluster domain. This zone was delegated to the DNS.
        networking:
          hostsNetwork:
            - cidr: 172.19.11.128/25                 # Subnet in which the IP addresses of the cluster hosts are located.
          clusterNetwork:
            - cidr: 10.244.0.0/16                    # Subnet from which the IP addresses of the cluster pods are allocated.
          servicesNetwork:
            - cidr: 10.96.0.0/12                     # Subnet from which the IP addresses of the cluster services are allocated.
        storage:
          defaultStorageClass: "stackland-other"     # Default storage class

      genericHostConfig:                            # General settings for all cluster hosts
        disksConfig:
          - installDisk:
              name: "/dev/sda"                      # System installation disk
        networkConfig:
          routes:                                   # Static route settings
            - to: 0.0.0.0/0
              via: "172.19.11.254"
              iface: "ens18"
          resolvers:
            - 172.19.11.151                         # DNS IP address. In this case, it is the jump host's IP address.
          timeservers:
            - 172.19.11.151                         # NTP IP address. In this case, it is the jump host's IP address.
          addresses:
            - interface: "ens18"
              dhcp: true                            # Use DHCP to get an IP address
    ```

* Cluster host configuration file

    ```yaml
    apiVersion: stackland.yandex.cloud/v1alpha1
    kind: StacklandHostsList
    metadata:
      name: main
    spec:
      hosts:
        - hostname: "node1.proxmox.internal"        # Host FQDN
          role: "combined"                          # Host role
          networkConfig:
            interfaces:
              - macaddress: "bc:24:11:6f:e0:08"     # MAC address
                name: "ens18"                       # Interface name

        - hostname: "node2.proxmox.internal"
          role: "combined"
          networkConfig:
            interfaces:
              - macaddress: "bc:24:11:16:fb:ce"
                name: "ens18"

        - hostname: "node3.proxmox.internal"
          role: "combined"
          networkConfig:
            interfaces:
              - macaddress: "bc:24:11:2f:0b:d7"
                name: "ens18"
    ```

The configuration file with the secrets is generated using the `sladm` utility. A **license key is required** for that.

This command will create a self-signed intermediate CA certificate and key with which to sign certificates for the {{ stackland-name }} services. If authentication for cross-service communication is required by the company's certificate authority, refer to the [tutorial](../../quickstart.md#prepare-secrets) on adding and updating secrets.

{% note alert %}

After installing the cluster, you cannot edit the certificate and key uploaded in this step. To do this, you will need to completely re-install the {{ stackland-name }} cluster.

{% endnote %}

1. Upload the `sladm` tool and unpack it:

    ```bash
    wget https://storage.yandexcloud.net/stackland-public/stackland/26.2.1/sladm-26.2.1-linux-amd64.zip
    unzip sladm-26.2.1-linux-amd64.zip
    chmod +x sladm
    ```

1. Prepare your license key (`key.json`) and start the secret generation:

    ```bash
    sladm secrets add --out config/secrets.yml --license-key key.json
    ```

Final structure of the configuration files:

```bash
tree
.
├── config
│   ├── secrets.yml
│   ├── StacklandClusterConfig.yml
│   └── StacklandHostsList.yml
├── key.json
└── sladm
```

## Summary {#summary}

You prepared an infrastructure for deploying {{ stackland-name }}:

* You configured a jump host with a DHCP server for automatic IP address allocation to the cluster nodes, a BIND DNS server with delegation for the `stackland.internal` zone, and a Chrony NTP server for time synchronization.

* Configured three VMs for the nodes of the {{ stackland-name }} cluster from the ISO image.

* You prepared the configuration files: `StacklandClusterConfig.yml` with general cluster and network settings, `StacklandHostsList.yml` describing the cluster nodes, and `secrets.yml` containing secrets, such as a license key or an internal CA certificate generated by the `sladm` utility.

Now, everything is ready for the installation.
