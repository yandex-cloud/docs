---
title: Viewing the results and {{ AF }} task logs
description: How to check a DAG run, read task logs, and view XCom in the {{ AF }} web UI.
alternate:
  - href: en/stackland/operations/airflow/view-logs.md
    type: text/markdown
    title: Markdown version
---

# Viewing the results and {{ AF }} task logs

This guide uses {{ AF }} 3.1.8 web UI. Before starting, [run your DAG](run-dag.md).

## Open search result {#run-result}

1. [Open {{ AF }} web UI](connect-ui.md), go to **Dags**, and select your DAG.
1. On the **Runs** tab, select the run you need by its timestamp and ID.
1. Check the status of the run and its tasks. Use **Graph** to view dependencies, and **Grid** to compare tasks across different runs.

Check the statuses of individual tasks even if the run finished with `success`: the overall run status depends on the leaf tasks and their trigger rules. For more information, see the [{{ AF }} guides](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dag-run.html#dag-run-status).

## Read task logs {#task-logs}

1. In the selected run, open the task you need and go to the **Logs** tab.
1. If the task was rerun, select the specific attempt. Each attempt has its own log.
1. Locate the error message or the expected output. For the `greet` task in [this example](upload-dags.md#prepare-dag), the log should have `Hello from Airflow!`.

The value returned by the task is available on the **XCom** tab. For `greet`, it is `Hello from Airflow!`.

For a description of each tab, see the [{{ AF }} web UI overview](https://airflow.apache.org/docs/apache-airflow/3.1.8/ui.html#task-instance-tabs); for selecting attempts, see how [task instance history](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dag-run.html#task-instance-history) works.

After resolving the root cause of the error, you can [rerun the task](run-dag.md#rerun-task). If the task has not started executing yet, refer to [troubleshooting pending tasks](troubleshooting.md#task-waiting).

## If the log is unavailable {#missing-logs}

Check the selected run, task, and attempt. A task that has not started running yet might not have a log.

Next, in the {{ stackland-name }} management console, open the {{ AF }} cluster page and check the **Task logs** under **General**:

* With local storage, logs may be lost after a pod is recreated or deleted. For subsequent runs, [enable remote logging](edit-cluster.md#console).
* With remote logging, check the bucket, path, and read/write permissions for logs. The connection error message on the **Logs** tab will help identify the root cause.

Changing the storage method does not migrate the existing logs. Enable remote logging before running tasks whose logs you need to keep. For more information, see [Task logs](../../concepts/components/airflow.md#task-logs).
