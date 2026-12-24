---
title: How to manage community restrictions
description: Follow this guide to restrict the {{ ml-platform-name }} resources and features available across all your community projects.
alternate:
  - href: en/datasphere/operations/community/manage-community-config.md
    type: text/markdown
    title: Markdown version
---

# Managing community restrictions

{% include [stop-create-dataset](../../../_includes/datasphere/stop-create-datasets.md) %}

{% note info %}

You can restrict the {{ ml-platform-name }} resources and features available across all your community projects only if you have the `datasphere.communities.admin` role in the community.

{% endnote %}

1. {% include [ui-find-community](../../../_includes/datasphere/ui-find-community.md) %}
1. Select the community for which you want to configure the {{ ml-platform-name }} features.
1. Go to the **Restrictions** tab.
1. Under **Project mode**:

    * **Connect external IDEs**: Enables [working with projects from any local IDE](../projects/remote-connect.md) that supports the use of remote {{ jlab }} servers.
    * **Maximum number of VMs in the project**: Number of VMs available in community projects.

1. Under **Resources**:

    * **Changing the size of project storage**: Enables project storage resizing.
    * **Deploying models**: Enables service deployment using [nodes](../../concepts/deploy/index.md#node) and [aliases](../../concepts/deploy/index.md#alias) in community projects.
    * **{{ dataproc-full-name }} templates**: Enables the use of [{{ dataproc-name }} templates](../../concepts/data-processing-template.md) in community projects.
    * **Datasets**: Enables creating [datasets](../../concepts/dataset.md) in community projects.

1. Under **Configurations**, you can select [computing resource configurations](../../concepts/configurations.md) that will be available across all your community projects.
