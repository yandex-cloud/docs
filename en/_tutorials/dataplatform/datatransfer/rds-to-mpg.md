

To set up data transfer from [Amazon RDS for {{ PG }}](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html) to a {{ mpg-name }} database using {{ data-transfer-name }}:

1. [Get your cloud ready](#before-you-begin).
1. [Prepare your test data](#prepare-data).
1. [Prepare and activate the transfer](#prepare-transfer).
1. [Test the transfer](#verify-transfer).

If you no longer need the resources you created, [delete them](#clear-out).

Data transfers are supported for {{ PG }} version 9.4 and later. The {{ PG }} version in the {{ mpg-name }} cluster must be equal to or higher than the {{ PG }} version in the Amazon RDS instance.

{% note info %}

Use of Amazon services is not covered by the [{{ yandex-cloud }} Terms of Use]({{ link-cloud-terms-of-use }}) and is governed by a separate agreement between the client and Amazon. Yandex is not responsible for the relationship between Amazon and the client arising in connection with the client's use of Amazon products or services.

{% endnote %}

## Get your cloud ready {#before-you-begin}


### Required paid resources {#paid-resources}

* {{ mpg-name }} cluster: host computing resources, storage and backup size (see [{{ mpg-name }} pricing](../../../managed-postgresql/pricing.md)).
* Public IP addresses if public access is enabled for cluster hosts (see [{{ vpc-name }} pricing](../../../vpc/pricing.md)).
* Each transfer: use of computing resources and the number of transferred data rows (see [{{ data-transfer-name }} pricing](../../../data-transfer/pricing.md)).
* NAT gateway: hourly use of the gateway and its outgoing traffic (see [{{ vpc-name }} pricing](../../../vpc/pricing.md#nat-gateways)).


### Set up your infrastructure {#deploy}

{% list tabs group=instructions %}

- Manually {#manual}

    1. If you do not have an AWS account, [create](https://aws.amazon.com/resources/create-account/) one.
    1. In Amazon RDS, [create a parameter group](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithDBInstanceParamGroups.html) and set the `rds.logical_replication` parameter to `1`. You can leave the other parameters at their defaults.
    1. [Create an instance of Amazon RDS for {{ PG }}](https://aws.amazon.com/ru/getting-started/hands-on/create-connect-postgresql-db/) (source cluster).

        When creating an instance, configure it as required:

        * Enable public access for the instance.
        * In the instance's security group, add a rule that allows incoming TCP traffic from any IP address to the {{ PG }} instance port (`5432` by default).
        * Assign the instance the parameter group you created earlier.

        {% note info %}

        If you changed the parameter group of an existing instance, restart it for the changes to take effect. While restarting, the instance will be unavailable.

        {% endnote %}

    1. [Create a {{ mpg-name }} target cluster](../../../managed-postgresql/operations/cluster-create.md#create-cluster) using any suitable configuration with publicly accessible hosts. Specify the following settings:

        * **{{ ui-key.yacloud.mdb.forms.database_field_name }}**: `mpg_db`.
        * **{{ ui-key.yacloud.mdb.forms.database_field_user-login }}**: `mpg_user`.
        * **{{ ui-key.yacloud.mdb.forms.database_field_user-password }}**: `<target_password>`.

        {% include [public-access](../../../_includes/mdb/note-public-access.md) %}

    1. Make sure that the {{ mpg-name }} cluster's security group has been [properly configured](../../../managed-postgresql/operations/connect/index.md#configuring-security-groups) and allows connections to the cluster from the internet.
    1. Set up a [NAT gateway](../../../vpc/operations/create-nat-gateway.md) for the subnet that hosts the target cluster to ensure the cluster has access to the internet.
    1. [Download an AWS certificate](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html#UsingWithRDS.SSL.RegionCertificates) for the region where the Amazon RDS for {{ PG }} instance resides.

- {{ TF }} {#tf}

    1. {% include [terraform-install-without-setting](../../../_includes/mdb/terraform/install-without-setting.md) %}
    1. {% include [terraform-authentication](../../../_includes/mdb/terraform/authentication.md) %}

    1. Set up the [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html). The AWS provider for {{ TF }} uses the AWS CLI configuration to access the service.
    1. [Configure the {{ TF }} provider](../../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider). Instead of manually creating the provider configuration file, you can [download it](https://github.com/yandex-cloud-examples/yc-terraform-provider-settings/blob/main/provider.tf). Save it to a separate working directory.
    1. Edit the `provider.tf` file:

        * [Specify the parameter values](../../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider) for the `yandex` provider. If you have not added the authentication credentials to environment variables, specify them in the configuration file.
        * Add the `aws` provider to `required_providers`:

            ```hcl
            required_providers {
              ...
              aws = {
                source  = "hashicorp/aws"
                version = ">= 3.70"
              }
            }
            ```

        * Add a description for the `aws` provider. In the parameters, specify the region where the Amazon RDS for {{ PG }} instance will reside (`eu-north-1` in this example):

            ```hcl
            provider "aws" {
              region = "eu-north-1"
            }
            ```

    1. Download the [rds-pg-mpg.tf](https://github.com/yandex-cloud-examples/yc-data-transfer-postgresql-from-aws-rds/blob/main/rds-pg-mpg.tf) configuration file to your current working directory.

        This file describes:

        * Infrastructure required for the Amazon RDS for {{ PG }} instance:

            * Subnet group
            * Security group rule
            * Parameter group

            The instance will use the default network, subnets, and security group.

        * Amazon RDS for {{ PG }} instance (source cluster).
        * Infrastructure required for the {{ mpg-name }} target cluster:

            * [Network](../../../vpc/concepts/network.md#network) and [subnet](../../../vpc/concepts/network.md#subnet)
            * Egress [NAT gateway](../../../vpc/operations/create-nat-gateway.md) for the cluster
            * [Security group](../../../vpc/concepts/security-groups.md)

        * {{ mpg-name }} target cluster.
        * Source and target endpoints.
        * Transfer.

    1. [Download an AWS certificate](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html#UsingWithRDS.SSL.RegionCertificates) for the region where the Amazon RDS for {{ PG }} instance will reside.
    1. In `rds-pg-mpg.tf`, specify the following:

        * {{ PG }} versions for Amazon RDS for {{ PG }} and {{ mpg-name }}.
        * Parameter family for the Amazon RDS [parameter group](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithDBInstanceParamGroups.html).
        * Path to the previously downloaded AWS certificate.
        * Amazon RDS for {{ PG }} and {{ mpg-name }} user passwords.

    1. Run the `terraform init` command in the directory with the configuration file. This command initializes the providers specified in the configuration file, making their resources and data sources available for use.
    1. Create the resources:

       {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

       {% include [explore-resources](../../../_includes/mdb/terraform/explore-resources.md) %}

{% endlist %}

## Prepare your test data {#prepare-data}

1. Install `psql`:

    ```bash
    sudo apt update && sudo apt install --yes postgresql-client
    ```

1. Connect to the database in the Amazon RDS for {{ PG }} source cluster:

    ```bash
    psql "host=<host_URL> \
    port=<{{ PG }}_port> \
    sslmode=verify-full \
    sslrootcert=<path_to_certificate_file> \
    dbname=<DB_name> \
    user=<username>"
    ```

    The default {{ PG }} port is `5432`.

    {% note info %}

    It may take up to an hour after the instance is created for an internet connection to become available.

    {% endnote %}

1. Populate the database with test data. In this example, we will use a simple table containing information from car sensors.

    Create a table:

    ```sql
    CREATE TABLE measurements (
        device_id varchar(200) NOT NULL,
        datetime timestamp NOT NULL,
        latitude real NOT NULL,
        longitude real NOT NULL,
        altitude real NOT NULL,
        speed real NOT NULL,
        battery_voltage real,
        cabin_temperature real NOT NULL,
        fuel_level real,
        PRIMARY KEY (device_id)
    );
    ```

    Populate the table with data:

    ```sql
    INSERT INTO measurements VALUES
    ('iv9a94th6rztooxh5ur2', '2022-06-05 17:27:00', 55.70329032, 37.65472196,  427.5,    0, 23.5, 17, NULL),
    ('rhibbh3y08qmz3sdbrbu', '2022-06-06 09:49:54', 55.71294467, 37.66542005, 429.13, 55.5, NULL, 18, 32);
    ```

## Prepare and activate a transfer {#prepare-transfer}

{% list tabs group=instructions %}

- Manually {#manual}

    1. [Create a `{{ PG }}`-type source endpoint](../../../data-transfer/operations/endpoint/source/postgresql.md) and specify the following properties for the connection to the Amazon RDS for {{ PG }} instance:

        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.connection_type.title }}**: `{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.PostgresConnectionType.on_premise.title }}`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.OnPremisePostgres.host.title }}**: Host URL.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.OnPremisePostgres.port.title }}**: `5432`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.OnPremisePostgres.ca_certificate.title }}**: Select the AWS certificate file.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.database.title }}**: `postgres`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.user.title }}**: `postgres`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.password.title }}**: `<user_password>`.

    1. [Create a `{{ PG }}`-type target endpoint](../../../data-transfer/operations/endpoint/target/postgresql.md) with the following target cluster connection settings:

        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.connection_type.title }}**: `{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.PostgresConnectionType.mdb_cluster_id.title }}`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.postgres.console.form.postgres.PostgresConnectionType.mdb_cluster_id.title }}**: `<{{ PG }}_target_cluster_name>` from the drop-down list.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.database.title }}**: `mpg_db`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.user.title }}**: `mpg_user`.
        * **{{ ui-key.yc-data-transfer.data-transfer.console.form.common.console.form.common.Connection.password.title }}**: `<user_password>`.

    1. [Create](../../../data-transfer/operations/transfer.md#create) a **_{{ ui-key.yc-data-transfer.data-transfer.console.form.transfer.console.form.transfer.TransferType.snapshot_and_increment.title }}_**-type transfer and configure it to use the previously created endpoints.
    1. [Activate the transfer](../../../data-transfer/operations/transfer.md#activate) and wait for its status to change to **{{ ui-key.yacloud.data-transfer.label_connector-status-RUNNING }}**.

- {{ TF }} {#tf}

    1. In `rds-pg-mpg.tf`, set `transfer_enabled` to `1`.

    1. Validate your {{ TF }} configuration using this command:

        ```bash
        terraform validate
        ```

        {{ TF }} will display any configuration errors detected in your files.

    1. Create the required infrastructure:

        {% include [terraform-apply](../../../_includes/mdb/terraform/apply.md) %}

    1. The transfer will be activated automatically in 5 to 10 minutes. Wait for its status to change to **{{ ui-key.yacloud.data-transfer.label_connector-status-RUNNING }}**.

{% endlist %}

## Test the transfer {#verify-transfer}

Make sure the transfer works correctly by testing copying and replication.

### Test copying {#verify-copy}

1. [Connect to the database in the target {{ mpg-name }} cluster](../../../managed-postgresql/operations/connect/index.md).
1. Run this query:

    ```sql
    SELECT * FROM measurements;
    ```

### Test replication {#verify-replication}

1. Connect to the database in the Amazon RDS for {{ PG }} source cluster:

    ```bash
    psql "host=<host_URL> \
    port=<{{ PG }}_port> \
    sslmode=verify-full \
    sslrootcert=<path_to_certificate_file> \
    dbname=<DB_name> \
    user=<username>"
    ```

    The default {{ PG }} port is `5432`.

1. Populate the `measurements` table with data:

    ```sql
    INSERT INTO measurements VALUES
    ('iv7b74th678tooxdagrf', '2020-06-08 17:45:00', 53.70987913, 36.62549834, 378.0, 20.5, 5.3, 20, NULL);
    ```

1. Check that the added row appears in the target database:

    1. [Connect to the database in the target {{ mpg-name }} cluster](../../../managed-postgresql/operations/connect/index.md).
    1. Run this query:

        ```sql
        SELECT * FROM measurements;
        ```

    {% note info %}

    It may take a few minutes to replicate the data.

    {% endnote %}

## How to delete the resources you created {#clear-out}

To stop paying for the resources you created:

{% list tabs group=instructions %}

- Manually {#manual}

    {% note info %}

    Before deleting any resources, [deactivate the transfer](../../../data-transfer/operations/transfer.md#deactivate).

    {% endnote %}

    1. [Delete the transfer](../../../data-transfer/operations/transfer.md#delete).
    1. [Delete the endpoints](../../../data-transfer/operations/endpoint/index.md#delete).
    1. [Delete the Amazon RDS for {{ PG }} instance](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_DeleteInstance.html).
    1. [Delete the {{ mpg-name }} cluster](../../../managed-postgresql/operations/cluster-delete.md).
    1. [Delete the route table](../../../vpc/operations/delete-route-table.md).
    1. [Delete the NAT gateway](../../../vpc/operations/delete-nat-gateway.md).

- {{ TF }} {#tf}

    {% include [terraform-clear-out](../../../_includes/mdb/terraform/clear-out.md) %}

{% endlist %}
