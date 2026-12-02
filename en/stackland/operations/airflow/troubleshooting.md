---
title: Troubleshooting {{ AF }}
description: Diagnosing {{ AF }} clusters, DAG import errors, queued and running tasks.
alternate:
  - href: en/stackland/operations/airflow/troubleshooting.md
    type: text/markdown
    title: Markdown version
---

# Troubleshooting {{ AF }}

Start diagnostics from the `AirflowCluster` status and `status.conditions`.

## General diagnostics {#general}

### Using the management console {#console}

1. Select a project and namespace. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the cluster in question.
1. Check the cluster state in the page header.
1. Open the **States** tab. Find conditions with the `False` status and review the reason and error message. For condition descriptions, see [below](#provisioning).
1. On the **General** tab, check the DAG source, log storage, components, and additional dependencies. The **Related resources** section provides links to the created metadata database and storage resources.
1. Optionally, switch to the **YAML** tab to check the full configuration and `status.conditions`. You can edit the YAML if you have permissions to modify the cluster.

If the cluster is ready, but a DAG is missing or a task fails to run, proceed to [import errors](#dag-import), [execution diagnostics](#dag-not-running), or [task states](#task-waiting). The `Ready` status does not indicate that DAG files have been successfully loaded and are running without errors

### Using the CLI {#cli}

1. Review the cluster state:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o wide
    ```

1. Get the status conditions and cluster events:

    ```bash
    kubectl describe airflowcluster <cluster_name> \
      -n <namespace>
    ```

1. Get the cluster UID to search for its resources:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -o jsonpath='{.metadata.uid}'
    ```

1. Check {{ AF }} pods by providing the obtained UID below:

    ```bash
    kubectl get pods -n <namespace> \
      -l 'tier=airflow,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
    ```

## Creation form is unavailable or the version list is empty {#console-access}

1. Check the selected project and namespace, your project membership, and [resource permissions](create-cluster.md#permissions).
1. If the version list fails to load, send the error message to your installation administrator. They must check that the [component is enabled](enable.md), the `AirflowImageCatalog airflow` catalog exists, and the user has read permissions for it.
1. If you get an error when creating a cluster with private Git, private certificates, or private package repositories, check that you have permissions to create, read, bind, and clean up `Secret` and `ConfigMap`. Having permissions to create `AirflowCluster` is not sufficient.

## DAG import error {#dag-import}

1. [Open the {{ AF }} web interface](connect-ui.md) and navigate to **Home**.
1. If there are file parsing errors, open **Dag Import Errors**. Locate the file by name, expand the entry, and review the traceback. Check the error timestamp to make sure it was caused by your latest update and is not a historical entry.
1. Fix the root cause:

    * `SyntaxError`: Fix the Python code and [update the file in the source repository](upload-dags.md#update-dag).
    * `ModuleNotFoundError` or `ImportError`: Check the import path, code compatibility with {{ AF }} 3.1.8, and make sure the required provider or library is installed. If required, [add dependencies](edit-cluster.md#console-dependencies).
    * Error reading a variable or connection during file parsing: Check the ID and move the call to settings or external services inside the active task if such a call is not required to build the DAG.

1. Wait for synchronization and a new parsing cycle to complete. Confirm there is no error and the DAG appears in **Dags** with the expected code.

If there is no **Dag Import Errors** section, check [Git](#git) or [S3](#s3-dags) settings, file path, and Git ref. Make sure the file does create a DAG object and that its name and path are not excluded via `.airflowignore`. For more information, see this [DAG loading guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dags.html#loading-dags).

## DAG is visible, but a run does not appear {#dag-not-running}

1. Check that the cluster is `Ready` and the DAG is enabled using the toggle next to its name.
1. On the **Code** tab, check the current values for `schedule`, `start_date`, and, if specified, `end_date`. If `schedule=None`, automatic runs are disabled. [Trigger the DAG manually](run-dag.md#trigger) as a test run.
1. For [schedules](run-dag.md#schedule), check the time zone and the scheduled time of the next run. The actual start time and the logical date may not match.
1. On the **Runs** tab, check the active runs. The `max_active_runs` limit may delay the creation or start of new runs.
1. If a manual run also fails, use the [instructions below](#task-waiting) to check the state of its tasks.

## Task is pending {#task-waiting}

Navigate to **Dags** → target DAG → **Runs** → run → task. Check the task state and the **Details** tab. On the graph, review the states of previous tasks.

#|
|| **State** | **What to check** ||
|| `none` | Task dependencies, trigger rules, and the completion status of previous tasks. ||
|| `scheduled` | The task is scheduled. Check available slots in its pool under **Admin** → **Pools**, DAG concurrency limits, and scheduler health in the {{ stackland-name }} console. ||
|| `queued` | The task is assigned to the executor. {{ stackland-name }} uses `KubernetesExecutor`: if the task is stuck in this state, the administrator must check its pod creation and startup, quotas, resources, and image pulling. ||
|| `up_for_retry` | The task has remaining automatic retry attempts. Review the log of the last attempt and check the `retry_delay` interval defined in the code. ||
|| `up_for_reschedule` or `deferred` | The task is waiting for a condition or event. Check its source; for `deferred`, also check the `triggerer` health. ||
|| `upstream_failed` | First fix the error in the upstream task, then [rerun the affected tasks](run-dag.md#rerun-task); make sure **Downstream** is selected. ||
|#

Task logs may not be available until the task starts. If the delay cannot be explained by dependencies or applicable limits, contact the administrator and send them the cluster name, namespace, `dag_id`, run ID, `task_id`, timestamp, and task state. For a pod stuck in `Pending`, provide `kubectl describe pod` events; for an image pull error, send its exact error message. For more information about task states, see [this {{ AF }} guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/tasks.html#task-instances).

## Task failed with an error {#task-failed}

1. Open the [logs for the failed attempt](view-logs.md#task-logs) and track down the original error.
1. In case of a connection error, check the [connection ID and settings](manage-connections.md), permissions in the external service, and network access from the task.
1. If a variable is missing, check its key in [Variables](manage-variables.md). If there is an import error, check the installed dependencies.
1. After fixing the issue, [rerun the task using Clear](run-dag.md#rerun-task) and check the new attempt. Before rerunning, make sure that the partially completed task is safe to rerun.

## Cluster remains in provisioning {#provisioning}

Check the status conditions whose `status` field has the `False` value:

#|
|| **Status condition** | **What to check** ||
|| `ImageResolved` | A version from `spec.version` is present in `AirflowImageCatalog airflow`. ||
|| `DatabaseReady` | Readiness of an automatically created metadata database. In case of prolonged waiting, use the recommendations from the [Database errors](#database) section. ||
|| `DAGStorageReady` | Secret with Git and S3 credentials, `known_hosts` ConfigMap, bucket, and access resources. ||
|| `LogStorageReady` | `spec.taskLogs` settings, bucket, and S3 credentials. ||
|| `DependenciesReady` | The list of additional packages, their versions, repositories, and credentials. Recommendations are provided in the [Package installation errors](#dependencies) section. ||
|| `AuthSecretsReady` | Administrative secret, non-empty `username` and `password` keys, safekeeping of the original username. ||
|| `SecuritySecretsReady` | Configuring cluster protection settings. Contact the installation administrator in case you get an error. ||
|| `MigrationReady` | Metadata database update. If you get `MigrationFailed`, resend the error message to the installation administrator. ||
|| `InitialUserReady` | Configuring the {{ AF }} administrator account, including after changing the password secret. Contact the installation administrator in case you get an error. ||
|| `ComponentsReady` | Status of the {{ AF }} pods in the cluster namespace and messages about errors during their start. ||
|#

For an exact reason, see the `reason` and `message` fields of the relevant condition. Make sure that its `observedGeneration` matches the current `metadata.generation`.

If you were unable to fix the error by following the instructions below, send your installation administrator the cluster name, namespace, and the `reason` and `message` values.

## Git errors {#git}

If credentials were provided via the console form, check the **Repository access** section when [editing the cluster](edit-cluster.md#console). Do not repopulate masked fields unless you want to specify new credentials.

For a private HTTPS repository, a secret must contain non-empty `username` and `password` keys. The following is required for SSH:

* `ssh-privatekey` in the secret from `authSecretRef`.
* `known_hosts` key in ConfigMap from `knownHostsConfigMapRef`.

Key names are fixed. Also, check the repository URL, existence of the branch, tag, or commit from `ref`, and the `subPath` path.

For errors during DAG file uploads, see the `git-sync` container log:

```bash
kubectl get pods -n <namespace> \
  -l 'tier=airflow,component=dag-processor,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
kubectl logs -n <namespace> <pod_name> -c git-sync
```

## Errors during DAG S3 synchronization

If DAG files from S3 do not appear in the web UI, check:

* Bucket name, endpoint, region, and `forcePathStyle` mode.
* Keys specified in `credentialsSecretRef` and access permissions for the bucket.
* CA certificate for the endpoint with a private certification authority.
* Existence of DAG files under a prefix from `subPath`.
* Network access to S3 from the namespace.

View the synchronization log:

```bash
kubectl get pods -n <namespace> \
  -l 'tier=airflow,component=dag-processor,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
kubectl logs -n <namespace> <pod_name> -c dag-sync
```

If pods remain `Pending`, review their events:

```bash
kubectl describe pod <pod_name> -n <namespace>
```

Keep in mind the [S3 source limitations](../../concepts/components/airflow.md#s3). If pods are not running due to a lack of resources or storage unavailability, send the events to your installation administrator.

## The password from the secret does not work {#admin-password}

Find the administrative secret [by cluster UID](get-admin-credentials.md#find-secret). If the `username` key has been changed, restore the original username: you cannot update the administrator name.

After [updating the `password` key](get-admin-credentials.md#rotate-password), wait until the secret is processed and check `status.conditions` for `InitialUserReady`. If an error occurs, send the `reason` and `message` values to your installation administrator.

If the cluster has switched back to `Ready` but you cannot log in with the new password, the existing user's password could remain unchanged. To restore access, manually set the password from the secret in {{ AF }}. To do this, you need permissions for running commands in pods (`pods/exec`). In case you do not have such permissions, contact your installation administrator.

1. If the cluster is paused, [resume it](pause-resume.md#resume). Find a running API server pod by providing the UID from the [Find secret](get-admin-credentials.md#find-secret) guide in the command below:

    ```bash
    kubectl get pods -n <namespace> \
      -l 'tier=airflow,component=api-server,airflow.stackland.yandex.cloud/owner-uid=<cluster_UID>'
    ```

1. Run the [password change command](https://airflow.apache.org/docs/apache-airflow-providers-fab/stable/cli-ref.html#reset-password) in the pod you found:

    ```bash
    kubectl exec -it <pod_name> \
      -n <namespace> \
      -c api-server -- \
      airflow users reset-password --username <username>
    ```

    Use the username from the `username` key of the administrative secret. In the interactive request, enter the password from the `password` key and confirm it.

1. Log out of the web UI, then log in anew with the password from the secret.

## Database errors {#database}

The metadata database is created and configured automatically. If `DatabaseReady=False` has persisted over a long period of time or {{ AF }} throws a database connection error, contact your installation administrator. Provide the cluster name, namespace, and error message.

## Package installation errors {#dependencies}

If `DependenciesReady=False`, start with `reason` and `message`:

* `SecretNotFound`, `InvalidSecret`, or `InvalidCABundle`: Check the secret from `spec.dependencies.repositories` (credentials, CA, and APT signature key). See the requirements in the [Package repositories](edit-cluster.md#package-repositories) section.
* `ImageBuildPending` or `ImageReplicationPending`: Dependencies are still being prepared for use. Wait until the update is complete. If the status remains unchanged for a long time, contact your installation administrator.
* `ImageBuildFailed`: Check the package names and versions, repository availability, and the compatibility of dependencies with the {{ AF }} version from `spec.version`.

Fix `spec.dependencies` or the secret you are using. If the reason is unclear based on `message`, forward this message to your installation administrator.

In case of `ImagePullBackOff` in pod events, you should also contact your installation administrator.

## Web UI is not published {#public-access}

Check `spec.publicAccess` and the cluster status. If `spec.publicAccess: false`, use [internal access](connect-ui.md#private-access) or [update the setting](edit-cluster.md#mutable-fields).

When `spec.publicAccess: true`, wait for the `Ready` status and get the address from `status.apiServerURL` using the [Open the web UI](connect-ui.md#public-access) guide. If the address does not appear or is unavailable, provide the cluster name, namespace, and error message to your installation administrator.

## Deletion is not completed {#deletion}

Cluster deletion includes deleting its data and automatically created buckets and may take time. If the `Deleting` status remains unchanged for a long time, provide the `kubectl describe airflowcluster <cluster_name> -n <namespace>` command output to your installation administrator.

Do not disable {{ maf-name }} until all clusters are deleted completely.
