---
title: Specifics of working with temporary {{ dataproc-full-name }} clusters
description: In this article, you will learn about working with temporary {{ dataproc-name }} clusters, the Spark connector, and {{ dataproc-name }} templates.
alternate:
  - href: en/datasphere/concepts/temporary-data-processing-clusters.md
    type: text/markdown
    title: Markdown version
---

# Specifics of working with temporary {{ dataproc-name }} clusters

If you have no existing {{ dataproc-full-name }} clusters or you need a cluster for a short time, use temporary {{ dataproc-name }} clusters. You can create them using the following:

* [Spark connector](#spark-with-temporary-cluster) (preferred)
* [{{ dataproc-name }} template](#template)

To use {{ dataproc-name }} clusters, [pre-configure a project](data-processing.md#settings).

Regardless of the deployment option, all {{ dataproc-name }} clusters are charged based on the [{{ dataproc-full-name }} pricing policy](../../data-proc/pricing.md). To view all the clusters available in your project, navigate to **Project resources** ⟶ ![image](../../_assets/data-processing/data-processing.svg) **{{ dataproc-full-name }}** on the project page.

## Spark connector {#spark-with-temporary-cluster}

When creating a Spark connector, you can create a temporary {{ dataproc-name }} cluster and configure its parameters. {{ ml-platform-name }} will create such a cluster the first time you run computations in your notebook and will monitor it all by itself. The cluster starts and stops together with the notebook VM.

The notebook VM will be stopped if there are no computations on it for the period of time specified in the **Stop inactive VM after** parameter. You can also force shut down the notebook VM.

To learn more about using Spark connectors, see [this guide](../operations/data/spark-connectors.md).

## {{ dataproc-name }} templates {#template}

In a {{ dataproc-name }} template, you select one of the preset cluster configurations. Based on the {{ dataproc-name }} template activated in the project, {{ ml-platform-name }} deploys a temporary cluster using the appropriate project parameters.

{{ ml-platform-name }} monitors the project and its temporary clusters on its own. If a project's VMs are idle for two hours, the project gets terminated and the temporary cluster gets deleted. You can [set up a VM shutdown timer](../operations/projects/update.md) in the **Stop inactive VM after** parameter or force shut down the notebook VM.

You can also share {{ dataproc-name }} templates with other users.

To learn more about using {{ dataproc-name }} templates, see [this guide](../operations/data-processing-template.md).

#### Useful links {#see-also}

* [{#T}](data-processing-template.md).
* [{#T}](../tutorials/data-processing-integration.md).
* [{#T}](spark-connector.md).
