---
title: Pausing or resuming an {{ AF }} cluster
description: How to suspend and resume an {{ AF }} cluster's components.
alternate:
  - href: en/stackland/operations/airflow/pause-resume.md
    type: text/markdown
    title: Markdown version
---

# Pausing or resuming an {{ AF }} cluster

Pausing stops the main {{ AF }} components. The cluster configuration, metadata database, buckets, and credentials are saved.

If you need to pause the schedule of a single DAG, use the [toggle in the {{ AF }} web interface](run-dag.md#pause-dag). Pausing the entire cluster also makes its web interface unavailable.

A weekly [cleanup of metadata older than 90 days](../../concepts/components/airflow.md#metadata-retention) continues during suspension.

{% note warning %}

Pausing terminates the active pods of the main components. Do not use it when running critical tasks.

{% endnote %}

## Pausing a cluster {#pause}

### Using the management console {#pause-console}

1. In the {{ stackland-name }} management console, select a project and namespace.
1. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the cluster in question.
1. Click **Pause** and confirm the action.
1. Wait for the `Paused` status.

### Using the CLI {#pause-cli}

1. Install `spec.pause: true`:

    ```bash
    kubectl patch airflowcluster <cluster_name> \
      -n <namespace> \
      --type=merge \
      -p '{"spec":{"pause":true}}'
    ```

1. Wait for the `Paused` status:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -w
    ```

## Resuming a cluster {#resume}

### Using the management console {#resume-console}

1. In the {{ stackland-name }} management console, select a project and namespace.
1. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the paused cluster.
1. Click **Resume** and confirm the action.
1. Wait for the `Ready` status. After that, you can [open the {{ AF }} web interface](connect-ui.md#console) again.

### Using the CLI {#resume-cli}

1. Install `spec.pause: false`:

    ```bash
    kubectl patch airflowcluster <cluster_name> \
      -n <namespace> \
      --type=merge \
      -p '{"spec":{"pause":false}}'
    ```

1. Wait for the `Ready` status:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -w
    ```

After resuming, the scheduler resumes processing DAG files. Check the schedules and task statuses in the web UI.
