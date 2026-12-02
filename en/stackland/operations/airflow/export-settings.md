---
title: Saving and restoring connections and variables in {{ AF }}
description: How to export settings from the {{ AF }} metadata database and import them into another cluster.
alternate:
  - href: en/stackland/operations/airflow/export-settings.md
    type: text/markdown
    title: Markdown version
---

# Saving and restoring connections and variables in {{ AF }}

Before [deleting the cluster](delete-cluster.md) or migrating DAGs, save Connections and Variables from its metadata database. To fully dump the values in {{ AF }} 3.1.8, use the CLI. The UI does not have an export for connections, and the variables export may contain masked values.

The dump includes settings from the metadata database. Run history, DAG files, logs, cluster configuration, and values from the environment or an external secrets store are not included in it. Save them separately if they are needed for the migration.

## Getting started {#before-you-begin}

Prepare `kubectl` with access to the installation and local Python 3 for validating JSON. You need permissions to read `AirflowCluster`, get a list of pods, and run commands in pods (`pods/exec`). The {{ AF }} web UI credentials are not sufficient for this operation; if you do not have access, contact the installation administrator.

1. Make sure the source cluster is in the `Ready` state. If required,[resume it](pause-resume.md#resume).
1. During the dump, stop modifying connections and variables: the two export commands do not create a single atomic snapshot.
1. Get the cluster UID:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o jsonpath='{.metadata.uid}'
    ```

1. Find the running API server pod:

    ```bash
    kubectl get pods -n <namespace> \
      -l 'tier=airflow,component=api-server,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
    ```

    Use the pod name with all containers ready in the following commands.

## Exporting settings {#export}

{% note warning %}

The export files contain decrypted passwords and secret values. Store them in a directory with restricted access. Do not add them to the repository and do not transmit them via logs or messages.

{% endnote %}

1. Create a new local folder for the copy and navigate to it. Run these commands in one terminal:

    ```bash
    umask 077
    mkdir airflow-settings-backup
    cd airflow-settings-backup
    ```

1. Export the connections:

    ```bash
    kubectl exec <pod_name> -n <namespace> \
      -c api-server -- \
      airflow connections export - --file-format json > connections.json
    ```

1. Export the variables:

    ```bash
    kubectl exec <pod_name> -n <namespace> \
      -c api-server -- \
      airflow variables export - > variables.json
    ```

    Both commands must complete successfully. The message about the number of exported records is output separately from the JSON.

1. Make sure the files contain a valid JSON without printing the values to the screen:

    ```bash
    python3 -m json.tool connections.json > /dev/null
    python3 -m json.tool variables.json > /dev/null
    ```

1. Match the number of dumped records against the expected count. An empty `{}` JSON object is only acceptable if there are actually no corresponding settings in the database. To verify the migration, restore the copy in the prepared cluster and test the DAGs that use it before deleting the source cluster.

## Restoring settings {#restore}

1. [Create the target cluster](create-cluster.md), install the required [providers and dependencies](edit-cluster.md#console-dependencies), and wait for `Ready`. Find its API server pod [the same way as for the source cluster](#before-you-begin). In the following commands, use the namespace and pod of the target cluster specifically.
1. From the local directory containing the copy, transfer the JSON files into the pod:

    ```bash
    kubectl exec -i <target_cluster_pod> -n <namespace> \
      -c api-server -- sh -c 'umask 077; cat > /tmp/airflow-connections.json' < connections.json
    kubectl exec -i <target_cluster_pod> -n <namespace> \
      -c api-server -- sh -c 'umask 077; cat > /tmp/airflow-variables.json' < variables.json
    ```

1. Import the settings:

    ```bash
    kubectl exec <target_cluster_pod> -n <namespace> \
      -c api-server -- airflow connections import /tmp/airflow-connections.json
    kubectl exec <target_cluster_pod> -n <namespace> \
      -c api-server -- airflow variables import \
      --action-on-existing-key skip /tmp/airflow-variables.json
    ```

    These commands preserve existing records when the IDs match. Read the import result: individual records may be skipped or fail with an error. If you need to intentionally replace the existing settings, save them first, then use `--overwrite` for the connections and `--action-on-existing-key overwrite` for the variables.

1. In the target cluster's web interface, open **Admin** → **Connections** and **Admin** → **Variables**. Make sure the required IDs are available. [Upload the DAG](upload-dags.md) and run a test execution to confirm access to external systems and reading of variables.
1. After the import, delete the temporary files from the pod:

    ```bash
    kubectl exec <target_cluster_pod> -n <namespace> \
      -c api-server -- rm /tmp/airflow-connections.json /tmp/airflow-variables.json
    ```

Store the local copy in accordance with your organization's policies. For more information about the commands, see the [{{ AF }} CLI reference](https://airflow.apache.org/docs/apache-airflow/3.1.8/cli-and-env-variables-ref.html#connections).
