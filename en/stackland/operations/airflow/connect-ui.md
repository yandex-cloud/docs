---
title: Opening the {{ AF }} web UI
description: How to connect to the {{ AF }} cluster web UI.
alternate:
  - href: en/stackland/operations/airflow/connect-ui.md
    type: text/markdown
    title: Markdown version
---

# Opening the {{ AF }} web UI

You need [administrator credentials](get-admin-credentials.md) to log in. Public HTTPS access is enabled by default via `spec.publicAccess: true`.

If the certificates for the management console or the {{ AF }} web UI were issued by an [internal certification authority](../../concepts/components/certificate-manager.md), obtain the root and intermediate CA certificates from your installation administrator. Import them into your OS or browser certificate store and configure trust for the root CA for HTTPS. Complete these preliminary steps before entering your credentials.

## Using the management console {#console}

1. In the {{ stackland-name }} management console, select a project and namespace.
1. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the cluster in question.
1. Wait for the `Ready` status. If the cluster is paused, [resume it](pause-resume.md#resume).
1. On the **General** tab, in the **Access** section, obtain the username and password as described in [this guide](get-admin-credentials.md#console).
1. Click **Open web UI**. {{ AF }} will open in a new browser tab.
1. Log in using the {{ AF }} cluster administrator credentials.

The button appears when your cluster has a published HTTPS address. If **Public access** is disabled, use [port forwarding](#private-access). If public access is enabled but no address appears, check the [cluster state](troubleshooting.md#public-access).

## Public access {#public-access}

1. Wait for the `Ready` state and get the address:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o jsonpath='{.status.apiServerURL}'
    ```

1. Open the HTTPS address in your browser.

1. Enter the username and password you obtained by following the [Getting administrator credentials](get-admin-credentials.md) guide.

If the `status.apiServerURL` field is empty, check the cluster state as described in [Troubleshooting](troubleshooting.md#public-access).

## Internal access {#private-access}

If `spec.publicAccess: false`, connect to the web UI via port forwarding:

1. Get the cluster UID:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o jsonpath='{.metadata.uid}'
    ```

1. Find the cluster’s service by inserting the UID:

    ```bash
    kubectl get service \
      -n <namespace> \
      -l 'tier=airflow,component=api-server,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
    ```

1. Forward your local port to the service:

    ```bash
    kubectl port-forward \
      -n <namespace> \
      service/<service_name> 8080:8080
    ```

1. Open `http://127.0.0.1:8080` and log in with administrator credentials.

The command is active as long as the `kubectl port-forward` process is running.

## Next steps {#next-steps}

* [Upload DAG files](upload-dags.md).
* [Run the DAG](run-dag.md).
* [View the results and task logs](view-logs.md).
* [Set up connections](manage-connections.md) to access external systems.
* [Configure variables](manage-variables.md) for global DAG properties.
