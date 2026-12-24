---
title: How to change project settings in {{ ml-platform-full-name }}
description: Follow this guide to change your project settings.
alternate:
  - href: en/datasphere/operations/projects/update.md
    type: text/markdown
    title: Markdown version
---

# Changing project settings

You can change the project name and description, set consumption limits, and configure integration with other {{ yandex-cloud }} services on the project edit page:

1. {% include [include](../../../_includes/datasphere/ui-find-project.md) %}
1. To change the project name or description, click ![pencil](../../../_assets/console-icons/pencil-to-line.svg) to the right of its current name. In the window that opens:
   * **Name**: Specify the project name.
   * Click **Add description** to add a description, if required.
   * Click **Save**.
1. To change other settings, go to the **Settings** tab.
1. Click **![pencil](../../../_assets/console-icons/pencil-to-line.svg) Edit** in the appropriate section.

   * Under **General settings**:

     * **Stop inactive VM after**: Set the inactivity period after which idle dedicated VM will be automatically stopped and deleted from the project.
     * **VM configuration for remote connection**: Select the configuration for the VM to create when [connecting](remote-connect.md) to the local IDE.

   * Under **Advanced settings**:

     * **Default folder**: Specify the default [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) for working with {{ yandex-cloud }} resources.
     * **Service account**: Specify the [service account](../../../iam/concepts/users/service-accounts.md) which {{ ml-platform-name }} will use to create {{ dataproc-name }} clusters and perform other actions in {{ yandex-cloud }} services. The service account must have the required [roles](../../../iam/concepts/access-control/roles.md).
     * **Subnet**: Specify a [subnet](../../../vpc/concepts/network.md#subnet) if you need one to connect to other {{ yandex-cloud }} services. The subnet must be in the same [availability zone](../../../overview/concepts/geo-scope.md) as the community you created. Along with the subnet, make sure to specify a service account with the `vpc.user` role. To retain access to the internet and pip repositories in the project, the specified subnet must have a set up [NAT gateway](../../../vpc/concepts/gateways.md), and the service account must have the `vpc.gateways.user` role.

     {% include [subnet-create](../../../_includes/subnet-create.md) %}

     * **Security group**: Specify a [security group](../../../vpc/concepts/security-groups.md), if used in your organization.
     * **{{ dataproc-full-name }} cluster**: Select the [{{ dataproc-name }} cluster](../../../data-proc/operations/cluster-create.md), if required.

   * Under **Limits**, you can set up [limits](restrictions.md) for your project.

   * Click **Save**.

#### Useful links {#see-also}

* [{#T}](restrictions.md)
* [{#T}](install-dependencies.md)
* [{#T}](control-compute-resources.md)
* [{#T}](../user-images.md)

