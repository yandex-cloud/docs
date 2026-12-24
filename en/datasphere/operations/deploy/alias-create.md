---
alternate:
  - href: en/datasphere/operations/deploy/alias-create.md
    type: text/markdown
    title: Markdown version
---
# Creating an alias

[Aliases](../../concepts/resource-model.md#resources) enable distributing the load across [nodes](../../concepts/deploy/index.md#node) and updating the deployed services without stopping them.

To create an alias:
1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. In the top-right corner, click **Create resource**. In the pop-up window, select **Alias**.
1. Specify the alias parameters as follows:
    * In the **Name** field, enter a name for the alias.
    * In the **Prefix** field, select an available alias prefix.
    * Under **Nodes and load balancing**, select the node to redirect alias requests to. Specify the percentage of requests to redirect to the node. To add another node, click ![Add](../../../_assets/console-icons/plus.svg) **Add**.
    * Optionally, under **Metadata**, click ![Add](../../../_assets/console-icons/plus.svg) **Add** and specify the alias metadata in `key-value` format.
    * Under **Folder**, select the folder for the new resources.
    * Under **Access control list (ACL)**, select **Type**: **Public** or **Private**.
1. Click **Save**.

To view all created aliases:
1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, select **Alias**.

#### Useful links {#see-also}

* [{#T}](alias-update.md)
* [{#T}](alias-delete.md)
