---
title: Setting up variables in {{ AF }}
description: How to create, import, and export variables in the {{ AF }} web UI.
alternate:
  - href: en/stackland/operations/airflow/manage-variables.md
    type: text/markdown
    title: Markdown version
---

# Setting up variables in {{ AF }}

Variables store global key-value pairs for DAGs. This guide uses {{ AF }} 3.1.8 web UI. To provide a specific value for a single run, use [run parameters](run-dag.md#parameters).

## Creating a variable {#create}

1. [Open the web UI](connect-ui.md) as an {{ AF }} administrator or a user with permissions to manage variables.
1. Select **Admin** → **Variables** and click **Add Variable**.
1. Fill in the fields:

    * **Key**: Unique name, e.g., `example_message`.
    * **Value**, e.g., `Hello from Variable!`.
    * **Description**: Optional field defining the purpose of the variable.

1. Click **Save** and find the variable by its key.

To read the variable at task runtime, add the following to a `@task`-decorated function:

```python
from airflow.sdk import Variable

message = Variable.get("example_message")
```

To test this, replace `message` retrieval in the `greet` task from the [DAG example](upload-dags.md#prepare-dag) with the above lines, preserving proper indentation, then [update the DAG](upload-dags.md#update-dag). After you run it, the task logs and XCom should display `Hello from Variable!`. Do not log values of variables that contain secrets.

Learn more about variables in [this {{ AF }} guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/core-concepts/variables.html).

## Editing or deleting a variable {#edit-delete}

1. Under **Admin** → **Variables**, find the required key.
1. To edit the variable, click the pencil icon (**Edit Variable**), enter a new value or description, and click **Save**.
1. To delete the variable, click the delete icon in its row, check the key, and confirm by clicking **Delete**.

Modifying a variable does not automatically trigger a DAG run. Run the task that reads the variable to check the updated value. If you delete a variable that is still in use, reading it without a default value will fail.

## Exporting selected values via the UI {#export}

1. Under **Admin** → **Variables**, select the required rows. If the list spans multiple pages, make sure all required keys are selected.
1. Click **Export** on the action bar and save the JSON file.

UI exports only include the selected keys and values without descriptions. If a value or JSON field is masked with `***`, the masked placeholder may be written to the file. To transfer secrets and preserve descriptions, use the [CLI export](export-settings.md#export). Store configuration files in a secure location.

## Importing values via the UI {#import}

1. Prepare a JSON file with keys and values, for example:

    ```json
    {
      "example_message": "Hello from Variable!",
      "environment": "test"
    }
    ```

1. Under **Admin** → **Variables**, clear row selections, if any, and click **Import Variables**.
1. Under **Upload a JSON File**, select a file.
1. In **Select Variable Conflict Resolution**, choose how to handle duplicate keys:

    * **Fail**: Stop the import if a key already exists.
    * **Skip**: Keep the existing value and skip the duplicate key.
    * **Overwrite**: Replace the existing value with the imported one.

1. Click **Import**, wait for the import to complete, and find the imported keys in the list. Test the values by running a task that uses them.

Before applying **Overwrite**, back up your existing settings. A file containing `***` masks will not restore the original secret values. To restore a full backup created via the CLI, use [this workflow](export-settings.md#restore).

The workflow does not cover variables defined via the environment or external secret store. For more information, see [this guide on storing variables](https://airflow.apache.org/docs/apache-airflow/3.1.8/howto/variable.html).
