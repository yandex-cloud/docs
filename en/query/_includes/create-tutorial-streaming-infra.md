1. Create a connection:

    1. In the [management console]({{ link-console-main }}), select the folder where you want to create a connection.
    1. [Navigate]({{ link-console-yq }}) to **{{ ui-key.yacloud.iam.folder.dashboard.label_yq_ru }}**.
    1. In the left-hand panel, select ![study](../../_assets/console-icons/graduation-cap.svg) **Tutorial**.
    1. Navigate to **Streaming**.
    1. Under **Create infrastructure for tutorial**, click **Create connection**.
    1. In the window that opens, under **Connection type parameters**, select the database and service account you created earlier.
    1. Click **Create**.

1. Create a [data binding](../concepts/glossary.md):

    1. This will open the `create data binding` page.
    1. Under **Binding parameters**, select the `yellow-taxi` stream you created earlier.
    1. Click **Create**.
