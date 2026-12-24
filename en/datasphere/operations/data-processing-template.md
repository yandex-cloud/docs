---
alternate:
  - href: en/datasphere/operations/data-processing-template.md
    type: text/markdown
    title: Markdown version
---
# Working with {{ dataproc-name }} templates

[{{ dataproc-name }} templates](../concepts/data-processing-template.md) enable you to preset a cluster configuration for your project, making it easier to deploy temporary clusters. You can find a list of templates on your project page under **Project resources** → ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**, the **Shared** tab.

{% include [data-proc-template-presetting](../../_includes/datasphere/settings-for-data-processing.md) %}

## Creating a {{ dataproc-name }} template {#create}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Click **Create template**.
1. In the **Template name** field, enter a name for the template. Follow these naming requirements:

    {% include [name-format](../../_includes/name-format.md) %}

1. Click **Create**. You will see a page with detailed info on the template you created.

## Activating a {{ dataproc-name }} template {#activate}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Click ![options](../../_assets/console-icons/ellipsis.svg) next to the template you need and select **Activate**.

The system will create a cluster based on the activated {{ dataproc-name }} template when you run your project in the IDE.

## Sharing a {{ dataproc-name }} template {#share}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Select the template from the list.
1. Go to the **Access** tab.
1. Enable the visibility option next to the name of the community you want to share the template in.

To make a template available for use in a different project, the project admin needs to [add](./projects/use-shared-resource.md) that template on the **Shared** tab.

## Editing a template {#edit}

You can only change the name of an existing template. To update the configuration, [recreate](#create) the template.

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![data-proc-template](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}**.
1. Select the template from the list, click ![options](../../_assets/console-icons/ellipsis.svg), and select **Edit**.
1. Edit the name and click **Save**.

## Deleting a {{ dataproc-name }} template {#delete}

1. {% include [ui-find-project](../../_includes/datasphere/ui-find-project.md) %}
1. Under **Project resources**, click ![data-proc-template](../../_assets/datasphere/data-processing-template.svg) **{{ dataproc-full-name }}**.
1. In the list, select the template you want to delete.
1. Click ![options](../../_assets/console-icons/ellipsis.svg) and select **Delete**.
1. Click **Confirm**.

{% include [deletion-time](../../_includes/datasphere/deletion-time.md) %}
