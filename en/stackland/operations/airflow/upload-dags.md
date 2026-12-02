---
title: Uploading DAG files to {{ AF }}
description: How to upload, update, or delete DAG files from Git or S3 in an {{ AF }} cluster.
alternate:
  - href: en/stackland/operations/airflow/upload-dags.md
    type: text/markdown
    title: Markdown version
---

# Uploading DAG files to {{ AF }}

DAG files are pulled into the cluster from the Git repository or S3 storage selected when [creating the cluster](create-cluster.md). In this guide, we use regular DAG for manual triggering in {{ AF }} 3.1.8.

## Getting started {#before-you-begin}

1. Make sure the cluster is in the `Ready` state. If required,[resume it](pause-resume.md#resume).
1. In the {{ stackland-name }} management console, select a project and namespace. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Open the cluster in question.
1. On the **General** tab, check **DAG source**: verify the repository and Git ref or bucket, as well as the path within the source.
1. Ensure you have write permissions for the selected Git repository or bucket. The {{ AF }} web UI admin credentials do not grant such permissions.

## Prepare the DAG file {#prepare-dag}

Save the code below to the `hello_airflow.py` file:

```python
from datetime import datetime, timezone

from airflow.sdk import Param, dag, get_current_context, task


@dag(
    dag_id="hello_airflow",
    start_date=datetime(2026, 1, 1, tzinfo=timezone.utc),
    schedule=None,
    catchup=False,
    params={"message": Param("Hello from Airflow!", type="string")},
    tags=["example"],
)
def hello_airflow():
    @task
    def greet():
        message = get_current_context()["params"]["message"]
        print(message)
        return message

    greet()


hello_airflow()
```

This DAG contains a single task, `greet`, which writes a message to the log and returns it as an XCom value. The default message is `Hello from Airflow!`; when triggering manually, you can use the `message` [parameter](run-dag.md#parameters) to provide it. If you need to disable scheduled triggering, use `schedule=None`. No additional packages are required for this example.

If your DAGs use libraries that are not included in the cluster image, [add the dependencies](edit-cluster.md#console-dependencies) first and wait for the cluster to become ready.

## Importing from Git {#git}

1. Add `hello_airflow.py` to the repository directory specified in **DAG path**. If this field is empty, use the repository root.
1. Commit the change and push it to the branch specified in **Git ref**.

    If the cluster is configured to use a specific tag or commit, [change the Git ref](edit-cluster.md#console) to the revision that contains the new file.

1. Wait for synchronization to complete and [check whether the DAG has appeared](#check-dag).

The repository URL and DAG path cannot be changed after the cluster is created. If you have another source, you will have to [create a new cluster](create-cluster.md) for it.

## Exporting from S3 {#s3}

Upload the file to the bucket and prefix specified in the DAG source. For example, if the path is `dags/`, the object key should be `dags/hello_airflow.py`.

### Using the {{ stackland-name }} management console {#console-s3}

This method is good for an {{ objstorage-name }} bucket in {{ stackland-name }}.

1. If the bucket was created automatically, find its name on the cluster page: **General** → **Related resources** → **DAG bucket**.
1. In the same project and namespace, open **Object Storage**, select the bucket you need, and go to **Objects**.
1. Open the folder matching the path within the source. If the folder does not exist, expand the menu next to **Upload object**, select **Create folder**, enter a name, and click **Create**. Open the folder you created. If the path is empty, upload the file to the bucket root.
1. Click **Upload object**, select `hello_airflow.py`, and click **Upload**.
1. Wait for the upload confirmation message and [check whether the DAG has appeared](#check-dag).

### External S3 storage {#external-s3}

Use your S3 service console or a configured S3 client with write permissions for the bucket. Here is an example for AWS CLI with the `airflow-dags` profile:

```bash
aws --profile airflow-dags \
  --endpoint-url=https://<S3_endpoint> \
  --region=<region> \
  s3 cp hello_airflow.py s3://<bucket_name>/dags/hello_airflow.py
```

For endpoint, region, and bucket name, provide the appropriate values from your storage. If the DAG source is configured to point to the root of your bucket, do not add `dags/` to the object key. For more info on this command, see the [AWS CLI reference](https://docs.aws.amazon.com/cli/latest/reference/s3/cp.html).

## Checking whether DAG has appeared {#check-dag}

1. [Open the {{ AF }} web UI](connect-ui.md).
1. Go to **Dags** and locate `hello_airflow` there.
1. Open your DAG and check the uploaded code on the **Code** tab.

Note that Git and S3 are synchronized every 60 seconds. After this, it takes some time to parse the file, so do not expect your DAG to appear immediately. The `Ready` cluster status alone does not confirm that the DAG has been loaded.

If the DAG does not appear, check the selected repository or bucket, path, Git ref, and access permissions. For troubleshooting, see our guides on [Git errors](troubleshooting.md#git), [DAG S3 sync errors](troubleshooting.md#s3-dags), and [DAG import errors](troubleshooting.md#dag-import).

Once your DAG has appeared, [run it](run-dag.md).

## Updating your DAG {#update}

1. Change the Python file. To update an existing DAG, keep its `dag_id`; using a different value will create a separate DAG.
1. Publish the change to the configured source:

    * For Git, push the commit to the selected branch. If you are using a tag or a specific commit, [change the Git ref](edit-cluster.md#console).
    * For S3, upload a new version of the file using the same object key, including the prefix. If prompted for confirmation, allow overwriting the object.

1. Wait for synchronization to complete and the file to parse. In {{ AF }}, open **Dags** → your DAG → **Code** and verify the updated snippet. If the UI prompts you to select a version, choose the latest one.
1. Perform a [manual trigger](run-dag.md#trigger) and check the [output and logs](view-logs.md). For a selected run or task, the **Code** tab allows you to inspect the code associated with that specific execution.

Completed tasks do not automatically rerun after a file update. Subsequent runs are determined by the schedule or by manual triggering. If you need to rerun a task within an existing run, use [Clear](run-dag.md#rerun-task).

To roll back to the previous code, restore the file in Git or S3, or specify the previous Git ref and repeat the verification. This does not undo any changes that tasks have already made to external systems.

## Deleting your DAG {#delete-dag}

If you need to temporarily stop runs, simply [pause your DAG](run-dag.md#pause-dag).

To remove a DAG from the source while preserving its history:

1. Choose a time when the DAG has no active runs and pause it. Pausing a DAG does not terminate running tasks.
1. Remove the DAG definition from the Python file, or delete the entire file if it contains no other required DAGs:

    * For Git, push the change to the configured branch; if required, update the cluster's Git ref.
    * For S3, delete the respective object from the configured bucket and prefix.

1. Wait for synchronization and change processing to complete. {{ AF }} will mark the DAG as missing from the source. Its history remains in the metadata database until [scheduled cleanup](../../concepts/components/airflow.md#metadata-db).

To delete the history, back up any required outputs and logs first. Under **Dags**, find the DAG in question (adjusting the list filters if required), open its action menu, and select **Delete Dag**. Read the warning and confirm the deletion by clicking **Delete**. This will delete the metadata for the DAG, its runs, and its tasks. This does not delete the Python file from Git or S3, nor does it undo data processing in external systems.

If you only delete the metadata while leaving the DAG definition in the source, the DAG will re-appear after the file is parsed. For more information, see [this Apache guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/dags.html#dag-pausing-deactivation-and-deletion) on the DAG lifecycle.
