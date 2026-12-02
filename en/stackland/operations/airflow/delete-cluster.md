---
title: Deleting an {{ AF }} cluster
description: How to delete an {{ AF }} cluster and its associated data.
alternate:
  - href: en/stackland/operations/airflow/delete-cluster.md
    type: text/markdown
    title: Markdown version
---

# Deleting an {{ AF }} cluster

Deleting an `AirflowCluster` deletes the [{{ AF }} cluster](../../concepts/components/airflow.md) and its metadata database. Any automatically created buckets, along with the DAG files and task logs stored inside them, are also deleted.

This deletion does not delete or clear any objects explicitly attached via `bucketRef` or `accessKeyRef`.

{% note alert %}

Before deletion, save the DAG files and logs you need, and [export connections and variables](export-settings.md). History and settings from the metadata database will be deleted along with the cluster. This operation is irreversible.

{% endnote %}

## Using the management console {#console}

1. In the {{ stackland-name }} management console, select a project and namespace.
1. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the cluster in question.
1. If **Deletion protection** is enabled, click **Edit**, disable deletion protection, and click **Save**.
1. Click **Delete**.
1. Review the list of resources to delete and retain in the confirmation dialog. Make sure that the required DAG files and logs are saved separately, and that your [backup of connections and variables](export-settings.md#export) has been verified.
1. Enter the cluster name exactly as shown in the dialog and click **Delete cluster**.
1. Wait for the cluster to disappear from the list. Until cleanup completes, the cluster remains in the `Deleting` state.

Deleting the cluster requires permission to delete it, while disabling deletion protection requires permission to modify it.

## Using the CLI {#delete}

1. Check for [deletion protection](../../concepts/components/airflow.md#deletion-protection):

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o jsonpath='{.spec.deletionProtection}'
    ```

1. If the protection is on, disable it:

    ```bash
    kubectl patch airflowcluster <cluster_name> \
      -n <namespace> \
      --type=merge \
      -p '{"spec":{"deletionProtection":false}}'
    ```

1. Delete the resource:

    ```bash
    kubectl delete airflowcluster <cluster_name> \
      -n <namespace>
    ```

1. Wait for the deletion to complete:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -w
    ```

During deletion, the `status.phase` becomes `Deleting`. Wait for the operation to complete. If your cluster remains in this state for too long, refer to [this troubleshooting guide](troubleshooting.md#deletion).
