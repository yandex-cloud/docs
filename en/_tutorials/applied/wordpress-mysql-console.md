To set up a WordPress website with a {{ MY }} cluster:
1. [Get your cloud ready](#before-you-begin).
1. [Create a VM for WordPress](#create-vm).
1. [Create a {{ MY }} DB cluster](#create-cluster).
1. [Configure Nginx web server](#configure-nginx).
1. [Install WordPress and additional components](#install-wordpress).
1. [Complete WordPress configuration](#configure-wordpress).
1. [Configure DNS](#configure-dns).
1. [Test the website](#test-site).

If you no longer need the resources you created, [delete them](#clear-out).

## Get your cloud ready {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}

### Required paid resources {#paid-resources}

{% include [paid-resources](../_tutorials_includes/wordpress-mysql/paid-resources.md) %}

## Create a VM for WordPress {#create-vm}

To create a VM for WordPress:

{% list tabs group=instructions %}

- Management console {#console}

  1. On the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) dashboard in the [management console]({{ link-console-main }}), click ![plus](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.dashboard.DashboardPage.ResourcesSection.create-resources_rGA1t }}** and select `{{ ui-key.yacloud.iam.folder.dashboard.value_compute }}`.
  1. Under **{{ ui-key.yacloud.compute.instances.create.section_base }}**, specify the VM name: `wp-mysql-tutorial-web`.
  1. Under **{{ ui-key.yacloud.compute.instances.create.section_image }}**, select a public image: [Debian 12](/marketplace/products/yc/debian-12), [Ubuntu 22.04 LTS](/marketplace/products/yc/ubuntu-22-04-lts), or [CentOS Stream 9](/marketplace/products/yc/centos-stream-9).
  1. Under **{{ ui-key.yacloud.compute.instances.create.section_location }}**, select an [availability zone](../../overview/concepts/geo-scope.md) where your VM will reside. If you are not sure which availability zone you need, leave the default selection.
  1. Under **{{ ui-key.yacloud.compute.instances.create.section_platform }}**, navigate to the `{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}` tab and specify the [platform](../../compute/concepts/vm-platforms.md), number of vCPUs, and amount of RAM:

      * **{{ ui-key.yacloud.component.compute.resources.field_platform }}**: `Intel Ice Lake`
      * **{{ ui-key.yacloud.component.compute.resources.field_cores }}**: `2`
      * **{{ ui-key.yacloud.component.compute.resources.field_core-fraction }}**: `20%`
      * **{{ ui-key.yacloud.component.compute.resources.field_memory }}**: `2 {{ ui-key.yacloud.common.units.label_gigabyte }}`
  
  1. Under **{{ ui-key.yacloud.compute.instances.create.section_network }}**:

      * In the **{{ ui-key.yacloud.component.compute.network-select.field_subnetwork }}** field, select the network and subnet to which you want to connect your VM. If the [network](../../vpc/concepts/network.md#network) or [subnet](../../vpc/concepts/network.md#subnet) you need does not exist yet, [create it](../../vpc/operations/subnet-create.md).
      * In the **{{ ui-key.yacloud.component.compute.network-select.field_external }}** field, select a static IP address from the list, or leave `{{ ui-key.yacloud.component.compute.network-select.switch_auto }}` to assign your VM a random external IP address from the {{ yandex-cloud }} pool.

  1. Under **{{ ui-key.yacloud.compute.instances.create.section_access }}**, select **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** and specify the VM access data:

      * In the **{{ ui-key.yacloud.compute.instances.create.field_user }}** field, enter a username, e.g., `yc-user`. Do not use `root` or other reserved usernames. For operations requiring root privileges, use the `sudo` command.
      * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

      {% include [vm-no-public-ip-note](../../_includes/compute/vm-no-public-ip-note.md) %}

  1. Click **{{ ui-key.yacloud.compute.instances.create.button_create }}**.

{% endlist %}

It may take a few minutes to create your VM. When the VM [status](../../compute/concepts/vm-statuses.md) changes to `RUNNING`, proceed to the next step.

Once created, the VM is assigned a public IP address and a host name (FQDN). You can use them for SSH access.

## Create a {{ MY }} DB cluster {#create-cluster}

To create a {{ MY }} DB cluster:

{% list tabs group=instructions %}

- Management console {#console}

  1. On the folder dashboard in the [management console]({{ link-console-main }}), click ![plus](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.dashboard.DashboardPage.ResourcesSection.create-resources_rGA1t }}** and select `{{ ui-key.yacloud.iam.folder.dashboard.value_managed-mysql }}`.
  1. Under **{{ ui-key.yacloud.mdb-core.entities.ClusterPreset.label_section_1nfw1 }}**, select **{{ ui-key.yacloud.mdb-core.entities.ClusterPreset.title_custom-config_msdZ4 }}**.
  1. Under **{{ ui-key.yacloud.mdb-core.label_common-section-title_54GvX }}**:
     
     1. In the **{{ ui-key.yacloud.mdb-core.entities.Name.label_title_sF4Tc }}** field, enter the name: `wp-mysql-tutorial-db-cluster`.
     1. In the **{{ ui-key.yacloud.mdb-core.entities.Environment.label_title_mK9nQ }}** field, select `PRODUCTION`.

  1. Under **{{ ui-key.yacloud.mdb-core.label_network-section-title_skKcG }}**, in the **{{ ui-key.yacloud.mdb-core.entities.Network.label_title_sF4Tc }}** field, select the network to connect your cluster to.
  1. Under **{{ ui-key.yacloud.mdb-core.label_resource-section-title_rMryC }}**, select `Intel Ice Lake` → `s3-c2-m8` in the **{{ ui-key.yacloud.mdb-core.entities.Preset.label_title_x7hK2 }}** field.
  1. Under **{{ ui-key.yacloud.mdb-core.label_disk-autoscaling-section-title_4Dmtk }}**:
     
     1. In the **{{ ui-key.yacloud.mdb-core.entities.DiskAutoscaling.label_max-disk-size_Dl2pS }}** field, specify `100 {{ ui-key.yacloud.common.units.label_gigabyte }}`.
     1. In the **{{ ui-key.yacloud.mysql.new.entities.Hosts.label_title_K2JG5 }}** field, select an option for displaying ![blocks](../../_assets/console-icons/layout-split-rows.svg) settings and add two [hosts](../../managed-mysql/concepts/instance-types.md) in different availability zones. When creating hosts, do not enable **{{ ui-key.yacloud.mysql.new.entities.AssignPublicIp.label_title_83mKk }}** for them.

  1. Under **{{ ui-key.yacloud.mdb-core.label_database-section-title_e6jDp }}**:
     
     * In the **{{ ui-key.yacloud.mdb-core.entities.DatabaseName.label_title_k7mN2 }}** field, enter `wp-mysql-tutorial-db`.
     * In the **{{ ui-key.yacloud.mdb-core.entities.UserName.label_title_7mNp4 }}** field, enter `wordpress`.

     
     * In the **{{ ui-key.yacloud.mdb-core.entities.Password.label_title_pQ7mK }}** field, select:

       * **{{ ui-key.yacloud.mdb-core.entities.Password.label_connman-option_bF3yT }}**: To generate a password using {{ connection-manager-name }}.

       * **{{ ui-key.yacloud.mdb-core.entities.Password.label_user-option_vJ6nD }}**: To set your own password. It must be from 8 to 128 characters long.

       To view the password after creating a cluster, select the **{{ ui-key.yacloud.mysql.cluster.switch_users }}** tab and click **{{ ui-key.yacloud.mdb.cluster.users.label_go-to-password }}** for the relevant user. This will open the page of the {{ lockbox-name }} secret containing the password. To view passwords, you need the `lockbox.payloadViewer` role.

  
  1. Click **{{ ui-key.yacloud.mdb.forms.button_create }}**.

{% endlist %}

Creating a DB cluster may take a few minutes.

## Configure the Nginx web server {#configure-nginx}

{% include [configure-nginx](../_tutorials_includes/wordpress-mysql/configure-nginx.md) %}

## Install WordPress and additional components {#install-wordpress}

{% include [install-wordpress](../_tutorials_includes/wordpress-mysql/install-wordpress.md) %}

## Complete WordPress configuration {#configure-wordpress}

{% include [configure-wordpress](../_tutorials_includes/wordpress-mysql/configure-wordpress.md) %}

## Configure DNS {#configure-dns}

If you have a registered domain name, use the {{ dns-name }} service to manage the domain.

{% include [configure-a-record-and-cname](../_tutorials_includes/configure-a-record-and-cname.md) %}

## Test the website {#test-site}

{% include [test-site](../_tutorials_includes/wordpress-mysql/test-site.md) %}

## How to delete the resources you created {#clear-out}

To stop paying for the resources you created:

1. [Delete](../../dns/operations/zone-delete.md) the DNS zone.
1. [Delete](../../managed-mysql/operations/cluster-delete.md) the {{ MY }} cluster.
1. [Delete](../../compute/operations/vm-control/vm-delete.md) the VM.

If you reserved a static public IP address for the VM, [delete it](../../vpc/operations/address-delete.md).
