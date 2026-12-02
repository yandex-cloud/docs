---
title: Running DAG in {{ AF }}
description: How to run a DAG with parameters, retry a task, set up a schedule, and perform a backfill in {{ AF }}.
alternate:
  - href: en/stackland/operations/airflow/run-dag.md
    type: text/markdown
    title: Markdown version
---

# Running DAG in {{ AF }}

This guide uses {{ AF }} 3.1.8 web UI. For testing, you can use the `hello_airflow` DAG from [this upload example](upload-dags.md#prepare-dag).

## Getting started {#before-you-begin}

Make sure the cluster status is [<Status>](upload-dags.md#check-dag), the DAG is uploaded, and you have your [sign-in credentials](get-admin-credentials.md).

## Triggering manually {#trigger}

1. [Open the {{ AF }} web UI](connect-ui.md) and go to **Dags**.
1. Find the DAG you need and open it. If the DAG is paused, unpause it using the toggle next to its name.
1. Click **Trigger**. In the window that opens, select **Single Run**.
1. If the DAG requires run parameters, fill them in. For `hello_airflow`, you can leave the default `message` value. Confirm the run by clicking **Trigger**.
1. Open **Runs** and select the run you created. Wait until it is complete.

For `hello_airflow`, the expected result is the `success` state for both the run and the `greet` task. If an error occurs, [check the task logs](view-logs.md).

A manual rerun creates a separate DAG run. Before rerunning a DAG that modifies external data, make sure reprocessing is safe.

For the UI elements, see [this {{ AF }} guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/ui.html#dag-trigger-window).

## Providing trigger parameters {#parameters}

1. For the `hello_airflow` DAG, click **Trigger** → **Single Run**.
1. Under `message`, specify `Hello from parameters!` and click **Trigger**.
1. Open the run you created, go to the `greet` task and locate the **Logs** tab. The log should contain the provided message, and the **XCom** tab should show the returned string.

The field appears because of `params` in [this DAG example](upload-dags.md#prepare-dag). The `message` parameter has the `string` type, and the form validates the entered value. Parameters apply only to the selected run and do not change the default value in the Python file.

If the DAG uses `dag_run.conf`, expand **Advanced Options** and specify the **Configuration JSON** as per the DAG author's requirements. Do not provide passwords or access keys in run parameters. Use [connections](manage-connections.md) for external connections instead.

Overriding `params` at trigger time depends on the `core.dag_run_conf_overrides_params` setting. If a task uses the default value instead of the entered value, verify this setting with your cluster administrator. For more information, see [this Apache guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/params.html).

## Rerunning a failed task {#rerun-task}

Use **Clear Task Instance** to rerun a task within an existing run. First, inspect the [logs](view-logs.md#task-logs) and resolve the root cause of the error, such as restoring access to an external service or fixing a [connection](manage-connections.md). Make sure reprocessing the data is safe.

1. Navigate to **Dags** → your DAG → **Runs** and select the failed run.
1. In the graph or task list, select the failed task. In its action menu, click **Clear Task Instance**.
1. In the confirmation window, select the rerun scope:

    * **Downstream:** Include dependent tasks in this run. This option is selected by default; disable it if you only want to rerun the selected task.
    * **Upstream:** Include preceding tasks.
    * **Past** and **Future:** Include tasks from other runs. Leave them disabled to rerun tasks only within the current run.
    * **Clear only failed tasks**: Limit the selection to failed tasks.

1. Review the **Affected Tasks** list and click **Confirm**.
1. Make sure the DAG is not paused. Wait for the selected tasks to rerun, then check their states and the new attempt on the **Logs** tab.

If fixing the issue required updating the Python code, [verify the uploaded version](upload-dags.md#update-dag) before rerunning. Whether version selection is available in the **Clear** window depends on how the DAG is stored; simply updating the file does not confirm which code the retry attempt uses.

Manually setting the task status to `success` changes its status without running any code. To rerun the task, use **Clear Task Instance**. For more information, see [this Apache guide on rerunning tasks](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dag-run.html#re-run-tasks).

## Pausing or unpausing a DAG {#pause-dag}

1. Find the DAG you need under **Dags**.
1. Turn off the toggle next to the DAG's name to pause it, or turn it on to resume scheduling.

Pausing a DAG does not terminate already running tasks or stop the cluster. Subsequent tasks wait until the DAG is unpaused. For more information, see [this Apache guide on pausing a DAG](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dags.html#dag-pausing-deactivation-and-deletion). To stop core components, use [cluster suspension in the management console](pause-resume.md#pause).

## Setting up schedule {#schedule}

The schedule is defined in the DAG's Python code. In [this example](upload-dags.md#prepare-dag), replace `schedule=None` with `schedule="0 9 * * *"`, keeping the remaining parameters unchanged. This cron expression configures a daily run at 09:00 UTC, as the time zone is determined by `start_date`, which is set to `timezone.utc` in the example.

1. [Update the DAG file](upload-dags.md#update-dag) in Git or S3 and verify the change on the **Code** tab.
1. Open the DAG information on the **Details** tab and verify the schedule. Keep in mind the time zone used to display dates in the UI.
1. Enable the DAG using the toggle next to its name.
1. Once the scheduled time arrives, open **Runs**. Verify that a `scheduled` run has appeared and check its result.

With `catchup=False`, as in the example, {{ AF }} does not create all missed runs since `start_date`. With `catchup=True`, enabling or unpausing a DAG may trigger processing of missed intervals. Setting `schedule=None` disables automatic runs even when the DAG is enabled.

For other schedules, keep in mind the difference between the run time and the logical date for data processing. For more information, see [this Apache guide on running DAGs](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dag-run.html#data-interval).

## Backfilling a past period {#backfill}

Backfill creates runs for a selected past period based on the DAG's schedule. To test this, first [configure a schedule](#schedule), as backfill is unavailable for the original `hello_airflow` with `schedule=None`.

1. Open your DAG and click **Trigger** → **Backfill**.
1. Under **Date Range**, specify the **From** and **To** dates. Check the time zone for the dates.
1. In **Reprocess Behavior**, select:

    * **Missing Runs**: Create only missing runs.
    * **Missing and Errored Runs**: Also reprocess dates of failed runs.
    * **All Runs**: Also reprocess dates of already completed runs.

1. In **Max Active Runs**, specify the maximum number of concurrent runs allowed for this operation. For an initial test, use `1`.
1. If needed, enable **Run Backwards** to start with later dates. Specify DAG parameters in **Run Parameters** or under **Advanced Options** → **Configuration JSON** if they are required to process the selected period.
1. Verify the calculated number of runs. If the DAG is paused, unpause it using **Unpause … on trigger**. Click **Run Backfill**.
1. Open the **Backfills** tab, then check the created runs on the **Runs** tab and review the [task results](view-logs.md).

Before selecting **All Runs**, make sure reprocessing will not create unwanted duplicates in external systems. If a run in the `running` or `queued` state already exists for a date, a new run is not created for it. For more information, see [this Apache guide on backfills](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/backfill.html).
