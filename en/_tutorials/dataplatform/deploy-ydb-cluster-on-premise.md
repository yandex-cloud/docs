# Deploying a {{ ydb-short-name }} cluster in an external infrastructure

Since {{ ydb-short-name }} is open-source, you can [manually deploy]({{ ydb.docs }}devops/deployment-options/) a {{ ydb-short-name }} cluster on your on-premises hardware or within a third-party cloud provider's infrastructure.

In this tutorial, you will use [Ansible](https://www.ansible.com/) to deploy a {{ ydb-short-name }} cluster on servers located outside of {{ yandex-cloud }}.

{% note info %}

For information about alternative ways to deploy a {{ ydb-short-name }} cluster externally, see [{{ ydb-short-name }} deployment options]({{ ydb.docs }}devops/deployment-options/).

{% endnote %}

To deploy a [{{ ydb-short-name }} cluster](../../ydb/concepts/resources.md#cluster) in an external infrastructure using Ansible:

1. [Set up the infrastructure for cluster deployment](#prepare-infrastructure).
1. [Set up the control machine](#prepare-controller).
1. [Deploy a cluster](#deploy-cluster).
1. [Test the cluster](#test-cluster-operation).
1. [Migrate your data from a backup](#restore-data).
1. [Manage your cluster](#manage-cluster).

If deploying with Ansible is not the right fit for you, consider [alternative external deployment options](#ansible-alternatives) available for {{ ydb-short-name }} clusters.

## Set up the infrastructure for cluster deployment {#prepare-infrastructure}

### Choose where to host your cluster servers {#choose-site}

You can deploy a {{ ydb-short-name }} cluster on physical servers or virtual machines. Because {{ ydb-short-name }} works with data without the host server's file system and accesses disks directly as block devices, we recommend using physical (local) [SSD](https://en.wikipedia.org/wiki/Solid-state_drive) or [NVMe](https://en.wikipedia.org/wiki/NVM_Express) disks in your clusters.

If deploying your cluster on VMs, avoid network disks because they degrade DBMS performance. Make sure to prevent vCPU and RAM overcommit: check that each VM has a dedicated allocation of vCPUs and memory which the hypervisor will not reallocate to other VMs on the same host.

For production environments and performance testing, use disks of at least 800 GB without storage virtualization. You can only deploy a {{ ydb-short-name }} cluster on VMs with network disks to try out the database and test its features.

You can also use [{{ baremetal-full-name }}](../../baremetal/index.yaml) dedicated servers to host your cluster. Note that {{ baremetal-name }} servers are subject to [quotas](../../baremetal/concepts/limits.md#baremetal-quotas), which you can [request]({{ link-console-support }}) to increase to match your workload requirements.

### Select your cluster configuration {#choose-cluster-config}

When deploying a {{ ydb-short-name }} cluster, you must select an [operating mode]({{ ydb.docs }}concepts/topology#cluster-config) for the {{ ydb-short-name }} distributed storage. Consider your expected cluster workload and database availability requirements. This choice determines your future cluster configuration.

Once a cluster is created, you cannot change its operating mode. However, you can scale the cluster later by adding new servers without causing downtime or disrupting data access.

The minimum fault-tolerant cluster configuration requires three servers and uses the `mirror-3-dc` mode. Each of the three servers must be equipped with four disks: one disk for the OS and three for data. The {{ ydb-short-name }} cluster stores a copy of your data on each server, which enables it to stay up and running even if a server fails.

{% note warning %}

To make sure your data remains available during a full data center outage, distribute your servers across three different data centers.

{% endnote %}

For a ready-to-use example of an Ansible playbook for deploying a cluster in `mirror-3-dc` mode, refer to our GitHub [repository](https://github.com/ydb-platform/ydb-ansible-examples/tree/main/3-nodes-mirror-3-dc). Since this is the most common operating mode, this tutorial utilizes that example to guide you through {{ ydb-short-name }} cluster deployment.

The repository also includes example playbooks for setups with stricter fault-tolerance requirements:

* A cluster in `mirror-3-dc` [mode](https://github.com/ydb-platform/ydb-ansible-examples/tree/main/9-nodes-mirror-3-dc) deployed on nine servers across three data centers. It stays up even if an entire data center and one additional rack go down.
* A cluster in `block-4-2` [mode](https://github.com/ydb-platform/ydb-ansible-examples/tree/main/8-nodes-block-4-2) deployed on eight servers in one data center. It can sustain the loss of two racks.

For more on cluster operating modes and hardware requirements, see [{{ ydb-short-name }} cluster topology]({{ ydb.docs }}concepts/topology).

### Prepare the servers {#prepare-servers}

A {{ ydb-short-name }} cluster is made up of storage nodes, which save data to disks, and storage nodes, which process queries. In Ansible parameters, storage nodes are called `static`, while database nodes are referred to as `dynamic`. In this example, each cluster server runs one storage node and two database nodes.

Before installation, make sure your servers meet the [system requirements]({{ ydb.docs }}devops/concepts/system-requirements) for YDB and the specs of your selected deployment example:

* **CPU architecture**: `x86-64` with support for `AVX2` instructions.

    `ARM` architecture is not supported for {{ ydb-short-name }} server deployments.
* **vCPU count per server**: 24 vCPUs (for this specific example).

    The storage node and both database nodes use 8 vCPUs each. This requirement only applies to the example configuration; you can reduce the vCPU count by adjusting the installation settings and the number of database nodes.
* **Minimum RAM per server**: 16 GB.

    We recommend using error-correcting code (ECC) memory to protect against hardware failures.
* **Disks**:

    * One system disk.
    * At least three data disks with a minimum capacity of 80 GB each (or 800 GB for production environments).
    
    {{ ydb-short-name }} utilizes the full disk capacity. The installation playbook partitions and wipes the disks, so make sure they do not store any critical data, partitions, or file systems.
* **Operating system**: Linux with kernel version `4.19` or higher and `libc` version `2.30` or higher, such as Ubuntu 20.04 or Debian 11.

    For peak performance, go with operating systems using kernel versions 6.6 and up: they feature improved subsystems for I/O, the scheduler, and memory management.
* **Software**: Each server must run Python version 3.8 or higher, accessible at `/usr/bin/python3`.
* **Access permissions**: The user account Ansible uses to connect to the servers must have passwordless `sudo` privileges.
* **Network**:

    * All servers must be interconnected over the network. Your control machine needs SSH access to each of them over TCP port 22.
    * Server FQDNs must resolve to IP addresses on the control machine, all cluster servers, and the machine running the {{ ydb-short-name }} CLI.
    * All servers must have internet access, as the playbook installs system packages from the distribution repositories.
    * The NTP servers specified in `system_ntp_servers` must be accessible from the cluster network. The playbook uses these servers to configure clock synchronization.
    * The network configuration must allow TCP connections on the following ports:

        * `2135–2138`: gRPC for client-cluster communication.
        * `19001–19004`: Interconnect for intra-cluster node interactions.
        * `8765–8768`: HTTP interface for the {{ ydb-short-name }} UI.
        
        Use the `offset` field in the `ydb_dynnodes` [parameter](#setup-parameters) to change the port numbers used by your database nodes. When `offset` is set to `0`, the nodes default to ports `2136`, `19002`, and `8766`.

        In the repository example, the `offset` values are set to `1` and `2`. This means the database nodes will use TCP ports `2137` and `2138`, `19003` and `19004`, and `8767` and `8768`. Both your applications and the {{ ydb-short-name }} CLI require network access to the gRPC ports of all nodes.

## Set up the control machine {#prepare-controller}

Ansible runs on a control machine with SSH access to all cluster servers. This may be your local workstation or a dedicated server. Make sure your control machine has Python (versions `3.10` to `3.14`) installed along with the `venv` package for managing virtual environments.

This guide uses {{ ydb-short-name }} version `24.4.4.12`, `ansible-core` version `2.16.14`, the `ydb-ansible-examples` repository at commit `4e7cca2fa2ebb5a9e3c6bae186d2eed504d7277b`, and the `ydb-ansible` collection at commit `732eddb6d4aa99bdb4b2ca1658ba97c91e07aecd`. If you use other versions, your steps and results may vary.

To set up the control machine, proceed as follows:

1. Create and activate a new Python virtual environment:

    ```bash
    python3 -m venv venv-ansible
    source venv-ansible/bin/activate
    ```
1. Clone the repository containing {{ ydb-short-name }} examples:

    ```bash
    git clone https://github.com/ydb-platform/ydb-ansible-examples.git
    cd ydb-ansible-examples
    git checkout 4e7cca2fa2ebb5a9e3c6bae186d2eed504d7277b
    ```
1. Install the dependencies required to deploy the example:

    ```bash
    pip3 install -r requirements.txt
    ansible-galaxy collection install git+https://github.com/ydb-platform/ydb-ansible.git,732eddb6d4aa99bdb4b2ca1658ba97c91e07aecd
    ```

    The pip3 command uses the `requirements.txt` file to install `ansible-core` version `2.16.14`, while the ansible-galaxy command installs the `ydb_platform.ydb` playbook collection from the `ydb-ansible` repository in the specified revision.

For more information on setting up the control machine, see [Preparing for deployment](../../iam/concepts/access-control/index.md).

### Configure the cluster {#set-cluster-config-files}

Configure your new cluster. You can find the configuration files in the directory containing the minimal cluster deployment example (`3-nodes-mirror-3-dc`). All file paths mentioned in the next steps will be relative to this directory.

#### SSH connection settings {#ssh-connection}

The Ansible configuration is saved in `ansible.cfg`. In the repository example, SSH host verification is disabled via `host_key_checking = False`, and `ssh_args` includes the `UserKnownHostsFile=/dev/null` and `StrictHostKeyChecking=no` arguments. This configuration simplifies automation but reduces SSH connection security. Use it only for test and temporary installations.

For production deployments of {{ ydb-short-name }}, we recommend that you enforce SSH host verification and configure trusted keys manually. Proceed as follows:

1. Navigate to the relevant example directory:

    ```bash
    cd 3-nodes-mirror-3-dc
    ```
1. Open the main Ansible configuration file, `ansible.cfg`, in a text editor.
1. Set the `host_key_checking` value to `True`.
1. In the `ssh_args` parameter, remove the `UserKnownHostsFile=/dev/null` and `StrictHostKeyChecking=no` arguments, then save the changes.
1. Get the public keys of the cluster servers and display their fingerprints:

    ```bash
    ssh-keyscan -H <server_1_fqdn> <server_2_fqdn> <server_3_fqdn> > ydb_known_hosts
    ssh-keygen -lf ydb_known_hosts
    ```
1. Verify the fingerprints over a trusted channel.
1. If the fingerprints match, add the verified keys to the `~/.ssh/known_hosts` file on your control machine:

    ```bash
    cat ydb_known_hosts >> ~/.ssh/known_hosts
    ```

For more on the Ansible configuration file, see [this Ansible article](https://docs.ansible.com/projects/ansible/latest/reference_appendices/config.html).

#### Installation parameters {#setup-parameters}

Set the installation parameters:

1. Make sure your control machine terminal is open to the `3-nodes-mirror-3-dc` directory of the example repository.
1. Open the main inventory file, `inventory/50-inventory.yaml`, in a text editor and make the following changes:

    * In the `hosts` and `ydb_brokers` sections, replace `static-node-1.ydb-cluster.com`, `static-node-2.ydb-cluster.com`, and `static-node-3.ydb-cluster.com` with the FQDNs of your servers.
    * In the `ansible_user` field, enter the username Ansible will use to connect to the cluster servers over SSH.
    * In the `ansible_ssh_private_key_file` field, provide the local path to the SSH key for Ansible to connect to the cluster servers.
    * In the `ydb_disks` section, list the names of the disks allocated for {{ ydb-short-name }} data on your servers.

        This example assumes your OS is installed on `/dev/vda` (omitted from the configuration file) and that `/dev/vdb`, `/dev/vdc`, and `/dev/vdd` are used for {{ ydb-short-name }} data.

        {% note tip %}

        To find out the names of your server disks, use the `lsblk` command.

        {% endnote %}

    * In the `ydb_version` field, specify the {{ ydb-short-name }} version from the [downloads page]({{ ydb.docs }}downloads/ydb-open-source-database).

        If you have already downloaded the distribution package, remove the `ydb_version` field, uncomment the `ydb_archive` field, and enter the local path to your archive file. Do not specify the archive path in the `ydb_version` field.
    * The `ydb_tls_dir` field defines the path to the directory containing TLS certificates. Add your certificates to this directory. For more information on adding certificates, see [Preparing TLS keys and certificates]({{ ydb.docs }}devops/deployment-options/manual/initial-deployment/deployment-preparation#tls-certificates).

        If you do not have custom TLS certificates, delete the `ydb_tls_dir` line. In this case, the playbook will automatically generate self-signed certificates for all cluster servers and save them on your control machine in the `files/TLS` folder. The script located in the `TLS` directory of the examples repository also generates certificates for cluster server names.
    * In the `ydb_cores_static` and `ydb_cores_dynamic` fields, specify the number of vCPUs reserved on each server for the [storage node]({{ ydb.docs }}concepts/glossary#storage-node) and [database nodes]({{ ydb.docs }}concepts/glossary#database-node), respectively.

        The example sets a value of `8` for both fields, and the `ydb_dynnodes` section specifies two database nodes per server. In total, this configuration requires 24 vCPUs per server, 8 for the storage node and 16 for the database nodes.
        
        If your servers have fewer vCPUs, decrease the values in the `ydb_cores_static` and `ydb_cores_dynamic` fields, or specify a single database node in the `ydb_dynnodes` section.
    * In the `ydb_database_groups` field, specify the initial number of storage groups in the database. For testing environments with small disks, a value of `1` is recommended.

        For disks exceeding 800 GB in `mirror-3-dc` mode, we recommend setting this to 84% of the total number of disks, rounded down.
    * Set the `system_timezone` and `system_ntp_servers` values to match your infrastructure's location. When deploying an on-premises cluster, we strongly advise using a local NTP server. For more information, see [Deploying a cluster using configuration V1]({{ ydb.docs }}devops/deployment-options/ansible/initial-deployment/deployment-configuration-v1#inventory-create).
    * In the `ydb_domain` field, leave the `Root` value from the `files/config.yaml` file. In the `ydb_dbname` field, specify your database name. In the example, the database path is defined as `/Root/database`.

To learn more about the settings in `50-inventory.yaml`, see [Deploying a cluster using configuration V1]({{ ydb.docs }}devops/deployment-options/ansible/initial-deployment/deployment-configuration-v1#inventory-create).

#### {{ ydb-short-name }} configuration {#cluster-config}

1. Make sure your control machine terminal is open to the `3-nodes-mirror-3-dc` directory of the example repository.
1. Open the {{ ydb-short-name }} configuration file, `files/config.yaml`, in a text editor and make the following changes:

    In the `hosts` and `blob_storage_config` sections, replace the host names with the FQDNs of your cluster servers.

    In a three-node `mirror-3-dc` setup, each server represents an independent data center. Therefore, the `data_center` field values for the three hosts must be different from one another.

    Leave paths like `/dev/disk/by-partlabel/ydb_disk_1` unchanged. The playbook automatically creates partitions with labels specified in the `ydb_disks` section of your `inventory/50-inventory.yaml` file. Do not modify the rest of the settings in `files/config.yaml`.

To learn more about the settings in `config.yaml`, see [Deploying a cluster using configuration V1]({{ ydb.docs }}devops/deployment-options/ansible/initial-deployment/deployment-configuration-v1#ydb-config-prepare).

#### Root user password {#root-password}

The {{ ydb-short-name }} root user password is stored in the `inventory/99-inventory-vault.yaml` file, which is encrypted using [Ansible Vault](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html).

To set the `root` user password:

1. Make sure your control machine terminal is open to the `3-nodes-mirror-3-dc` directory of the example repository.
1. The encryption password is stored in `ansible_vault_password_file`. Open this file in a text editor.

    The example file contains the `password` placeholder; replace it with your own password.
1. Create a file containing the `root` user password and encrypt it:

    ```bash
    cat > inventory/99-inventory-vault.yaml <<'EOF'
    all:
      children:
        ydb:
          vars:
            ydb_password: '<root_user_password>'
    EOF
    ansible-vault encrypt inventory/99-inventory-vault.yaml
    ```

    Make sure to wrap your password in single quotes so YAML parses it as a string. If the password string contains a single quote, escape it by duplicating the character (e.g., `pa''ssword`).

As a result, the `root` user will get full access to the cluster. You can restrict these privileges later.

For more information on Ansible Vault, see [this Ansible guide](https://docs.ansible.com/projects/ansible/latest/vault_guide/index.html).

## Deploy the cluster {#deploy-cluster}

When all your configuration files are ready, start the cluster installation:

1. Make sure your control machine terminal is open to the `3-nodes-mirror-3-dc` directory of the example repository.
1. Run this command:

    ```bash
    ansible-playbook ydb_platform.ydb.initial_setup
    ```

    Shortly after the process begins, you will need to confirm a full wipe of the configured data disks (specified in the `ydb_disks` section of the `inventory/50-inventory.yaml` file). Before confirming, double-check that the list does not include the system disk or any disks containing critical data.
    
Cluster deployment may take from a few minutes to half an hour, depending on your environment and settings.

As a final step, the playbook runs test queries against temporary tables. Upon successful installation, these test queries will return `count 3` and `sum 6`, and the final `PLAY RECAP` summary will show `failed=0` for each of the servers:

```text
TASK [ydb_platform.ydb.ydbd_dynamic : run test queries] ****************
ok: [static-node-1.ydb-cluster.com] => (item={'instance': 'a'}) => {... "msg": "all test queries were successful, details: {\"count\":3,\"sum\":6}\n"}
...
PLAY RECAP *************************************************************
static-node-1.ydb-cluster.com : ok=167  changed=80   unreachable=0    failed=0    skipped=167  rescued=0    ignored=0
static-node-2.ydb-cluster.com : ok=136  changed=69   unreachable=0    failed=0    skipped=113  rescued=0    ignored=0
static-node-3.ydb-cluster.com : ok=136  changed=69   unreachable=0    failed=0    skipped=113  rescued=0    ignored=0
```

After the installation, the cluster will include the `Root` domain, a database with the name from the `ydb_dbname` field, and the `root` user.

For more on {{ ydb-short-name }} cluster deployment, see [Deploying a cluster using configuration V1]({{ ydb.docs }}/devops/deployment-options/ansible/initial-deployment/deployment-configuration-v1).

## Test the cluster {#test-cluster-operation}

### Testing in the {{ ydb-short-name }} UI {#ui-check}

The easiest way to test your new cluster is to use the [{{ ydb-short-name }} UI]({{ ydb.docs }}reference/ydb-ui/), which is available on TCP port `8765` of each server.

If your browser has direct access to this port, you can open the {{ ydb-short-name }} UI at `http://<server_fqdn>:8765`.

If not, configure SSH tunneling. To do this, run the following command on the local machine:

```bash
ssh -L 8765:localhost:8765 -i <private_key> <username>@<cluster_server_FQDN>
```

After the connection is established, the {{ ydb-short-name }} UI will be accessible in your browser at `http://localhost:8765`.

To test your cluster:

1. In your browser, open the cluster state page:

    * Direct access: `http://<server_fqdn>:8765/monitoring/cluster/tenants`.
    * Via an SSH tunnel: `http://localhost:8765/monitoring/cluster/tenants`.
    
    Check that all cluster metrics are green.
1. Open the storage group state page in your browser:

    * Direct access: `http://<server_fqdn>:8765/monitoring/cluster/storage`.
    * Via an SSH tunnel: `http://localhost:8765/monitoring/cluster/storage`.
    
    Check that all `VDisks` indicators are green, and that each indicator displays an `OK` status on hover.

### Testing via the {{ ydb-short-name }} CLI {#ydb-cli-test}

You can test your cluster using the native load tests available in the {{ ydb-short-name }} CLI. Proceed as follows:

1. [Install]({{ ydb.docs }}reference/ydb-cli/install) the {{ ydb-short-name }} CLI.
1. Make sure your control machine terminal is open to the `3-nodes-mirror-3-dc` directory of the example repository.
1. Create a {{ ydb-short-name }} CLI connection profile:

    ```bash
    ydb \
      config profile create <profile_name> \
      -d /<domain>/<database_name> \
      -e grpcs://<server_FQDN>:2135 \
      --ca-file $(pwd)/files/TLS/certs/ca.crt \
      --user root \
      --password-file <path_to_password_file>
    ```

    Where:

    * `<profile_name>`: Name for your new connection profile.
    * `-d`: Path to the database, where `<domain>` is the `ydb_domain` value, and `<database_name>` uses the `ydb_dbname` field value from `inventory/50-inventory.yaml` you configured [previously](#setup-parameters). The database path used in this example is `/Root/database`.
    * `-e`: Server host endpoint formatted as `protocol://host:port`. You may specify the FQDN of any server in the cluster. The default port is `2135`.
    * `--ca-file`: Path to the root TLS certificate for `grpcs` database connections. The path to the `ca.crt` file in the example points to the playbook-generated certificates. If you used custom certificates, specify the path to your `ca.crt` file.
    * `--password-file`: Path to the password file. Remove this parameter to enter the password manually.
1. Run a test [YQL]({{ ydb.docs }}yql/reference/) query:

    ```bash
    ydb -p <profile_name> sql -s 'SELECT 1;'
    ```

    The command will output the `SELECT 1` query result in the terminal, in table format.
1. Create a test table named `kv_test`:

    ```bash
    ydb -p <profile_name> workload kv init --init-upserts 1000 --cols 4
    ```

    This command will create the `kv_test` table with four columns and 1,000 rows.
1. Make sure the `kv_test` table was created and populated with test data:

    ```bash
    ydb -p <profile_name> sql -s 'select * from kv_test limit 10;'
    ```

    This command will output the first ten table rows to the terminal.
1. Run an `upsert` load test with timestamp output:

    ```bash
    ydb -p <profile_name> workload kv run upsert --print-timestamp
    ```

    The command will return a table with info on transactions per second, retries, error rates, and request latency percentiles:

    ```text
    Window Txs/Sec Retries Errors  p50(ms) p95(ms) p99(ms) pMax(ms)        Timestamp
    1          727 0       0       11      27      71      116     2024-02-14T12:56:39Z
    2          882 0       0       10      21      29      38      2024-02-14T12:56:40Z
    3          848 0       0       10      22      30      105     2024-02-14T12:56:41Z
    4          901 0       0       9       20      27      42      2024-02-14T12:56:42Z
    5          879 0       0       10      22      31      59      2024-02-14T12:56:43Z
    ...
    ```
1. Delete the `kv_test` table:

    ```bash
    ydb -p <profile_name> workload kv clean
    ```

To learn more on creating a test table and tests, see [Key-Value load]({{ ydb.docs }}reference/ydb-cli/workload-kv).

## Migrate your data from a backup {#restore-data}

If you previously exported your data from a {{ ydb-full-name }} cloud cluster to a {{ objstorage-full-name }} [bucket](../../storage/concepts/bucket.md) using the `ydb export s3` {{ ydb-short-name }} CLI [command]({{ ydb.docs }}reference/ydb-cli/export-import/export-s3) or saved a local copy using the `ydb tools dump` [command]({{ ydb.docs }}reference/ydb-cli/export-import/tools-dump#schema-objects), you can import that backup data into your new external {{ ydb-short-name }} cluster.

To restore data saved in a bucket, use the `ydb import s3` {{ ydb-short-name }} CLI command. For detailed instructions and recovery examples, see [Importing data from an S3 compatible storage]({{ ydb.docs }}reference/ydb-cli/export-import/import-s3).

To restore data from a local copy, use the `ydb tools restore` {{ ydb-short-name }} CLI command. For detailed instructions and recovery examples, see [Importing data from the file system]({{ ydb.docs }}reference/ydb-cli/export-import/tools-restore#schema-objects).

## Manage your cluster {#manage-cluster}

You can use your Ansible project for cluster maintenance. Run cluster maintenance playbooks from the same directory you used to deploy the cluster.

### Restarting a cluster {#cluster-restart}

To restart the cluster, run the `ydb_platform.ydb.restart` playbook. This playbook will restart the [storage nodes]({{ ydb.docs }}concepts/glossary#storage-node) first, followed by the [database nodes]({{ ydb.docs }}concepts/glossary#database-node).

For more information, see [Restarting {{ ydb-short-name }} clusters deployed with Ansible]({{ ydb.docs }}devops/deployment-options/ansible/restart).

### Updating the {{ ydb-short-name }} configuration {#update-ydb-config}

To update your cluster configuration, make the required changes to the `files/config.yaml` file and run the `ydb_platform.ydb.update_config` playbook.

For more information, see [Updating configuration of {{ ydb-short-name }} clusters deployed with Ansible]({{ ydb.docs }}devops/deployment-options/ansible/update-config).

### {{ ydb-short-name }} version upgrade {#update-ydb-version}

To update your {{ ydb-short-name }} version, make changes to the main inventory file, `inventory/50-inventory.yaml`, and run the `ydb_platform.ydb.update_executable` playbook. This playbook will perform a rolling restart of the cluster nodes.

{% note alert %}

Before upgrading your {{ ydb-short-name }} version, review the {{ ydb-short-name }} version [compatibility rules]({{ ydb.docs }}devops/concepts/versioning).

{% endnote %}

For more on {{ ydb-short-name }} cluster version upgrades, see [Updating {{ ydb-short-name }} version on clusters deployed with Ansible]({{ ydb.docs }}devops/deployment-options/ansible/update-executable).

### Data backup {#backup-data}

Fault tolerance protects cluster data from hardware failures. To mitigate risks associated with logical errors, such as bulk data erasure or data corruption by applications or users, you must regularly back up your data and store backups outside the cluster.

To set up regular data backups, use either the `ydb export s3` command to back up data to a {{ objstorage-full-name }} bucket, or the `ydb tools dump` command to back up to local files. 

For more on backup options, see [Backup and recovery]({{ ydb.docs }}devops/backup-and-recovery/).

## If Ansible is not the right fit {#ansible-alternatives}

If you prefer not to use Ansible for {{ ydb-short-name }} cluster deployment for any reason, you can deploy the cluster manually. In this case, you will need to manually perform the same steps the Ansible playbook runs on each server:

1. Create the `ydb` system user and increase the open file descriptor limits.
1. Download the open-source {{ ydb-short-name }} [distribution]({{ ydb.docs }}downloads/ydb-open-source-database) and install the `ydbd` executable binary with its libraries.
1. Partition the data disks and prepare the TLS keys and certificates for each server.
1. Prepare the cluster configuration file and start the storage nodes.
1. Initialize the cluster, create the database, and start the database nodes.
1. Configure accounts and test the database.

For information on {{ ydb-short-name }} cluster external deployment options, see [{{ ydb-short-name }} deployment options]({{ ydb.docs }}devops/deployment-options/).
