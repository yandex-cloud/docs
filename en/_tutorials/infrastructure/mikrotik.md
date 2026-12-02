# Installing a Mikrotik CHR virtual router

In {{ yandex-cloud }}, you can deploy a virtual Mikrotik Cloud Hosted Router on a ready-made VM image. To install the Mikrotik Cloud Hosted Router and check how it runs:

1. [Get your cloud ready](#before-you-begin).
1. [Create a security group](#create-security-group).
1. [Create a VM with the Mikrotik Cloud Hosted Router](#create-router).
1. [Change the administrator password on the router](#change-password).
1. [Create a test VM](#create-test-vm).
1. [Check the connection between the router and test VM](#test-connection).

If you no longer need the resources you created, [delete them](#clear-out).


## Get your cloud ready {#before-you-begin}

{% include [before-you-begin](../_tutorials_includes/before-you-begin.md) %}


### Required paid resources {#paid-resources}

{% note alert %}

When using a Mikrotik Cloud Hosted Router image without a license, the router throughput is limited to 1 Mbps. To remove this limitation, [install a license](https://help.mikrotik.com/docs/spaces/ROS/pages/18350234/Cloud+Hosted+Router+CHR#CloudHostedRouter,CHR-CHRLicensing).

{% endnote %}

The cost of using a virtual router and a test VM includes:

* Fee for disks and continuously running VMs (see [{{ compute-full-name }} pricing](../../compute/pricing.md)).
* Fee for using a public IP address (see [{{ vpc-full-name }} pricing](../../vpc/pricing.md)).

## Create a security group {#create-security-group}

To open the Mikrotik Cloud Hosted Router web UI from a browser in future, create a [security group](../../vpc/concepts/security-groups.md) and allow inbound HTTP connections on port `80`. For security, allow connecting only from your current public IP address. Also, allow the entire outbound traffic so that the router could access external resources, including the licensing server:

1. [Get](https://2ip.io) the public IP address of the computer or network to connect to the router from.
1. In the [management console]({{ link-console-main }}), select the folder where you need to create a security group.
1. [Navigate]({{ link-console-main }}/link/vpc) to **{{ ui-key.yacloud.iam.folder.dashboard.label_vpc }}**.
1. In the left-hand panel, select ![image](../../_assets/console-icons/shield.svg) **{{ ui-key.yacloud.vpc.label_security-groups }}**.
1. Click **{{ ui-key.yacloud.vpc.network.security-groups.button_create }}**.
1. Specify the security group name: `mikrotik-router-group`.
1. In the **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-network }}** field, select the network to assign the security group to. If you do not have the required [network](../../vpc/concepts/network.md#network) yet, [create it](../../vpc/operations/network-create.md).
1. Click **{{ ui-key.yacloud.vpc.network.security-groups.button_add-rule }}** and specify the new rule settings in the window that opens:

   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-ingress }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `80`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `TCP`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-source }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `<your_public_IP_address>/32`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-description }}**: `Mikrotik Router`.

1. Click **{{ ui-key.yacloud.common.save }}**.
1. Click **{{ ui-key.yacloud.vpc.network.security-groups.button_add-rule }}** again and specify the outgoing rule settings:

   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-direction }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-direction-egress }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-port-range }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.button_select-all-port-range }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-protocol }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_any }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-destination }}**: `{{ ui-key.yacloud.vpc.network.security-groups.forms.value_sg-rule-destination-cidr }}`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-cidr-blocks }}**: `0.0.0.0/0`.
   * **{{ ui-key.yacloud.vpc.network.security-groups.forms.field_sg-rule-description }}**: `Mikrotik Router Egress`.

1. Click **{{ ui-key.yacloud.common.save }}**.
1. Click **{{ ui-key.yacloud.common.create }}**.

## Create a VM with the Mikrotik Cloud Hosted Router {#create-router}

1. In the [management console]({{ link-console-main }}), navigate to the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) dashboard, click **{{ ui-key.yacloud.iam.folder.dashboard.button_add }}**, and select `{{ ui-key.yacloud.iam.folder.dashboard.value_compute }}`.
1. Under **{{ ui-key.yacloud.compute.instances.create.section_image }}**, in the **{{ ui-key.yacloud.compute.instances.create.placeholder_search_marketplace-product }}** field, enter `Cloud Hosted Router` and select a public [Cloud Hosted Router](/marketplace/products/yc/cloud-hosted-router) image.
1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_allocation-policy }}**, select an [availability zone](../../overview/concepts/geo-scope.md) to create your VM in. If you do not know which availability zone you need, leave the default one.
1. Under **{{ ui-key.yacloud.compute.instances.create.section_platform }}**, navigate to the `{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}` tab and specify the [platform](../../compute/concepts/vm-platforms.md), number of vCPUs, and amount of RAM:

    * **{{ ui-key.yacloud.component.compute.resources.field_platform }}**: `Intel Ice Lake`
    * **{{ ui-key.yacloud.component.compute.resources.field_cores }}**: `2`
    * **{{ ui-key.yacloud.component.compute.resources.field_core-fraction }}**: `100%`
    * **{{ ui-key.yacloud.component.compute.resources.field_memory }}**: `2 {{ ui-key.yacloud.common.units.label_gigabyte }}`

1. Under **{{ ui-key.yacloud.compute.instances.create.section_network }}**:

    * In the **{{ ui-key.yacloud.component.compute.network-select.field_subnetwork }}** field, select the network the previously created `mikrotik-router-group` security group was assigned to and a subnet. If you do not have the required [subnet](../../vpc/concepts/network.md#subnet) yet, [create it](../../vpc/operations/subnet-create.md).
    * In the **{{ ui-key.yacloud.component.compute.network-select.field_external }}** field, select a static IP address from the list, or leave `{{ ui-key.yacloud.component.compute.network-select.switch_auto }}` to assign your VM a random external IP address from the {{ yandex-cloud }} pool.
    * In the **{{ ui-key.yacloud.component.compute.network-select.field_security-groups }}** field, select the `mikrotik-router-group` group.

1. Under **{{ ui-key.yacloud.compute.instances.create.section_access }}**, select **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** and specify the VM access credentials:

    * In the **{{ ui-key.yacloud.compute.instances.create.field_user }}** field, enter a username. Do not use `root` or other reserved usernames.
    * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

    Note that you only need this data for VM creation. You cannot use the data for router access.

1. Under **{{ ui-key.yacloud.compute.instances.create.section_base }}**, specify the VM name: `mikrotik-router`.
1. Click **{{ ui-key.yacloud.compute.instances.create.button_create }}**.

It may take a few minutes to create a VM. When the VM status changes to `RUNNING`, you can log in to the router's web interface.

{% note alert %}

Set a complex administrator password immediately after VM creation. By default, you can log in to the router using the `admin` username with an empty password, and the router is exposed to the internet over its public IP address.

{% endnote %}


## Change the administrator password on the router {#change-password}

The router is created with a public IP address, so you need to change the default administrator password for security reasons.

1. In the [management console]({{ link-console-main }}), select the folder.
1. [Navigate]({{ link-console-main }}/link/compute) to **{{ ui-key.yacloud.iam.folder.dashboard.label_compute }}**.
1. Copy the `mikrotik-router` VM public IP address and open it in your browser.
1. On the login page that opens, enter `admin` in the **Login** field, leave the **Password** field blank, and click **Login**.
1. Set a new administrator password: in the **System** section, select **Users**, open the `admin` user, and enter the new password in the **Password** field.


## Create a test VM {#create-test-vm}

Create a test VM in the subnet that hosts the router, to test connectivity between the router and VM.

1. In the [management console]({{ link-console-main }}), navigate to the [folder](../../resource-manager/concepts/resources-hierarchy.md#folder) dashboard, click **{{ ui-key.yacloud.iam.folder.dashboard.button_add }}**, and select `{{ ui-key.yacloud.iam.folder.dashboard.value_compute }}`.
1. Under **{{ ui-key.yacloud.compute.instances.create.section_image }}**, in the **{{ ui-key.yacloud.compute.instances.create.placeholder_search_marketplace-product }}** field, enter `Ubuntu` and select a public [Ubuntu](/marketplace?tab=software&search=Ubuntu&categories=os) image.
1. Under **{{ ui-key.yacloud.k8s.node-groups.create.section_allocation-policy }}**, select the [availability zone](../../overview/concepts/geo-scope.md) the `mikrotik-router` VM resides in.
1. Under **{{ ui-key.yacloud.compute.instances.create.section_platform }}**, navigate to the `{{ ui-key.yacloud.component.compute.resources.label_tab-custom }}` tab and specify the [platform](../../compute/concepts/vm-platforms.md), number of vCPUs, and amount of RAM:

    * **{{ ui-key.yacloud.component.compute.resources.field_platform }}**: `Intel Ice Lake`
    * **{{ ui-key.yacloud.component.compute.resources.field_cores }}**: `2`
    * **{{ ui-key.yacloud.component.compute.resources.field_core-fraction }}**: `20%`
    * **{{ ui-key.yacloud.component.compute.resources.field_memory }}**: `1 {{ ui-key.yacloud.common.units.label_gigabyte }}`

1. Under **{{ ui-key.yacloud.compute.instances.create.section_network }}**:

    * In the **{{ ui-key.yacloud.component.compute.network-select.field_subnetwork }}** field, select the network and subnet hosting the `mikrotik-router` VM.
    * In the **{{ ui-key.yacloud.component.compute.network-select.field_external }}** field, select `{{ ui-key.yacloud.component.compute.network-select.switch_none }}`.

1. Under **{{ ui-key.yacloud.compute.instances.create.section_access }}**, select **{{ ui-key.yacloud.compute.instance.access-method.label_oslogin-control-ssh-option-title }}** and specify the VM access credentials:

    * In the **{{ ui-key.yacloud.compute.instances.create.field_user }}** field, enter a username. Do not use `root` or other reserved usernames. To perform operations requiring superuser privileges, use the `sudo` command.
    * {% include [access-ssh-key](../../_includes/compute/create/access-ssh-key.md) %}

1. Under **{{ ui-key.yacloud.compute.instances.create.section_base }}**, specify the VM name: `test-vm`.
1. Click **{{ ui-key.yacloud.compute.instances.create.button_create }}**.


## Check the connection between the router and test VM {#test-connection}

{% note alert %}

If you use WinBox to access the router, connect to the router using the VM IP address. MAC access is not supported in {{ yandex-cloud }}.

{% endnote %}

Make sure that a network connection is established between the router and test VM:

1. Open the router's administrator interface in the browser.
1. In the **Login** field, enter `admin`; in the **Password** field, enter the administrator password you set earlier.
1. Click **Terminal**.
1. In the terminal that opens, run the `ping <test_VM_internal_IP_address>` command.

If the packets reach the test VM, you can start configuring the router. You can find the router manual in the [Mikrotik documentation](https://wiki.mikrotik.com/wiki/Main_Page).


## Delete the resources you created {#clear-out}

To stop paying for the resources you created:

1. [Delete](../../compute/operations/vm-control/vm-delete.md) the `mikrotik-router` and `test-vm` VMs.
1. [Delete](../../vpc/operations/security-group-delete.md) the `mikrotik-router-group` security group.
1. [Delete](../../vpc/operations/address-delete.md) the public static IP if you reserved one.
