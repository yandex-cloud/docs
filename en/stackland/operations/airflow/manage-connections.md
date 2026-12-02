---
title: Setting up connections in {{ AF }}
description: How to create and update external system connections in the {{ AF }} web UI.
alternate:
  - href: en/stackland/operations/airflow/manage-connections.md
    type: text/markdown
    title: Markdown version
---

# Setting up connections in {{ AF }}

A connection stores settings for connecting a DAG to a database, storage system, or other service. This guide uses {{ AF }} 3.1.8 web UI and connections stored in the cluster's metadata database.

## Getting started {#before-you-begin}

1. [Open the web UI](connect-ui.md) as an {{ AF }} administrator or a user with permissions to manage connections.
1. Obtain the target service address, authentication credentials, and permissions for the intended operations.
1. Make sure the provider package for your selected connection type is installed. For example, PostgreSQL requires `apache-airflow-providers-postgres`. If the required type is unavailable in the form, [add the package](edit-cluster.md#console-dependencies) and wait until the cluster is ready.

## Creating a connection {#create}

1. In the left-hand {{ AF }} menu, select **Admin** → **Connections**.
1. Click **Add Connection**.
1. Fill in the fields:

    * **Connection ID**: Unique ID the DAG code will use to reference this connection, e.g., `analytics_db`.
    * **Connection Type**: External service type, e.g., **Postgres** for PostgreSQL.
    * Connection fields: **Host**, **Port**, **Login**, **Password**, and other fields available for the selected type. For a PostgreSQL connection, specify the database name in **Database**.
    * **Description**: Optional description of the connection's purpose.

1. If the provider requires additional settings, specify them in **Extra Fields** or **Extra Fields JSON**. The available settings depend on the provider and may include, for example, TLS settings.
1. Click **Save** and find your new connection in the list using its **Connection ID**.
1. In your DAG code, provide this ID in the connection parameter of the selected operator or hook. For example, `PostgresHook` uses `postgres_conn_id="analytics_db"`.
1. [Run the DAG](run-dag.md#trigger) that accesses the service and check the [task logs](view-logs.md#task-logs).

The **Test Connection** button may be disabled by {{ AF }} settings or unavailable for the selected provider. A successful web UI test does not replace testing the actual task, as network access and the runtime environment may differ.

For more information on connection fields and testing, see [this {{ AF }} guide](https://airflow.apache.org/docs/apache-airflow/3.1.8/howto/connection.html).

## Editing a connection {#edit}

1. Go to **Admin** → **Connections** and find the relevant **Connection ID**.
1. Click the pencil icon (**Edit Connection**) in the connection row.
1. Update the settings you need and click **Save**. Leave any masked fields showing `***` unchanged unless you want to overwrite the saved credentials.
1. Rerun the DAG that uses this connection, or [retry the failed task](run-dag.md#rerun-task).

## Deleting a connection {#delete}

1. Make sure the connection is no longer used by any active DAGs. [Save its settings](export-settings.md) if required.
1. Navigate to **Admin** → **Connections**, find the connection, and click the delete button in its row.
1. Check the connection ID in the confirmation dialog and click **Delete**.

Deleting a connection does not delete the external service or its data. Tasks that continue referencing this ID may fail.

## Saving connections before deleting a cluster {#export}

The connections UI version 3.1.8 does not support export. [Use the CLI to export and restore connections](export-settings.md): it saves connections from the metadata database, including passwords.

Connections from environment variables or an external secret store are not displayed in this list. Platform-managed connections for DAG synchronization and log storage are configured in the [cluster specification](edit-cluster.md), not on the **Connections** page. For more on connection visibility, see [this article](https://airflow.apache.org/docs/apache-airflow/3.1.8/howto/connection.html#visibility-in-ui-and-cli).
