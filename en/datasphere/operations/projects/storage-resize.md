---
title: Resizing project storage
description: In this tutorial, you will learn how to resize your project storage.
alternate:
  - href: en/datasphere/operations/projects/storage-resize.md
    type: text/markdown
    title: Markdown version
---

# Resizing project storage

{% note info %}

You can only resize a project storage if you have the `datasphere.community-projects.admin` [role](../../security/index.md) in the project or the `datasphere.communities.admin` role in the project community.

You can [restrict](../community/manage-community-config.md) resizing the project storage in the community settings.

{% endnote %}

1. {% include [find project](../../../_includes/datasphere/ui-find-project.md) %}
1. Information about the project storage size is available on the project page in the **Overview** tab, under **Project storage**. Click ![pencil](../../../_assets/console-icons/pencil-to-line.svg) **Resize**.
1. Specify the size you need as an integer.
1. Click **Resize**.
1. You will be able to open the project as soon as storage resizing is complete.

{% note warning %}

The project storage is used not only for storing files also for file system and other technical needs.

{% endnote %}
