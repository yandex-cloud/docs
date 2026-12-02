---
title: Managing {{ mgp-full-name }} cluster roles and users
description: In this guide, you will learn how to manage users, roles, and privileges in a {{ mgp-name }} cluster.
alternate:
  - href: en/managed-greenplum/operations/roles-and-users.md
    type: text/markdown
    title: Markdown version
---

# Role and user management

Using {{ yandex-cloud }} interfaces and SQL commands, you can add and delete users and roles, as well as modify their settings.

With SQL, you can additionally perform these actions that are unavailable in {{ yandex-cloud }} interfaces:

* Group roles together and modify group memberships.
* Grant and revoke role privileges.
* Configure database settings at the role level.

For more information on SQL commands, see [{{ GP }} help guides]({{ gp.docs.broadcom }}/7/greenplum-database/ref_guide-sql_commands-sql_ref.html).

To learn more about users and roles, see [{#T}](../concepts/cluster-users.md).

## Get a list of users and roles {#list}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To get a list of cluster users and roles, run this command:

    ```bash
    {{ yc-mdb-gp }} users list --cluster-id <cluster_ID>
    ```

    {% include [cluster-name-as-id](../../_includes/mdb/mgp/cluster-name-as-id.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [User.List](../api-ref/User/list.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request GET \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters/<cluster_ID>/users'
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. View the [server response](../api-ref/User/list.md#yandex.cloud.mdb.greenplum.v1.ListUsersResponse) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Use the [UserService.List](../api-ref/grpc/User/list.md) call and run [ListUsersRequest](../api-ref/grpc/User/list.md#yandex.cloud.mdb.greenplum.v1.ListUsersRequest), e.g., using {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/user_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                    "cluster_id": "<cluster_ID>"
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.UserService.List
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/grpc/User/list.md#yandex.cloud.mdb.greenplum.v1.ListUsersResponse) to make sure your request was successful.

- SQL {#sql}

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    Queries against `pg_roles` return users and other roles within the database.

    Run this command:

    ```sql
    SELECT rolname FROM pg_roles;
    ```

    To see a list of roles along with their privileges, run this command:

    ```sql
    SELECT
        rolname,
        rolsuper,
        rolcreatedb,
        rolcreaterole,
        rolinherit,
        rolcanlogin,
        rolconnlimit,
        rolcreaterextgpfd
    FROM pg_roles;
    ```

    Result:

    ```text
        rolname     | rolsuper | rolcreatedb | rolcreaterole | rolinherit | rolcanlogin | rolconnlimit | rolcreaterextgpfd
    ----------------+----------+-------------+---------------+------------+-------------+--------------+-------------------
     mdb_admin      | f        | f           | f             | t          | f           |           -1 | f
     gpadmin        | t        | t           | t             | t          | t           |           -1 | t
     monitor        | t        | f           | f             | t          | t           |           -1 | f
     user1          | f        | t           | t             | t          | t           |           -1 | t
    ```

    Where:

    * **t**: Privilege is available.
    * **f**: No privilege.

{% endlist %}

## Create a user or role {#create}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To create a cluster user or role, run:

    ```bash
    {{ yc-mdb-gp }} users create <username> \
        --cluster-id <cluster_ID> \
        --password <password> \
        --login=<permission_to_log_in> \
        --resource-group <resource_group_name> \
        --pool-mode <pool_mode> \
        --pool-size <server_connection_count> \
        --pool-client-idle-timeout <client_timeout> \
        --pool-idle-in-transaction-timeout <client_timeout_during_transaction>
    ```

    Where:

    * `--password`: User password.
    * `--login`: Permission to log in to the database, `true` or `false`. The default value is `true`. With `false`, the role will be created without login permissions.
    * `--resource-group`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
    * `--pool-mode`: Odyssey connection pool mode, `session` or `transaction`.
    * `--pool-size`: Number of server connections in the Odyssey pool.
    * `--pool-client-idle-timeout`: Idle timeout for a client connection, in seconds.
    * `--pool-idle-in-transaction-timeout`: Idle timeout for a client connection with an open transaction (in seconds).

    {% include [user-pooler-settings](../../_includes/mdb/mgp/user-pooler-settings.md) %}

    {% include [cluster-name-as-id](../../_includes/mdb/mgp/cluster-name-as-id.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [User.Create](../api-ref/User/create.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request POST \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters/<cluster_ID>/users' \
            --data '{
                      "user": {
                        "name": "<username>",
                        "password": "<password>",
                        "login": <permission_to_log_in>,
                        "resourceGroup": "<resource_group_name>",
                        "settings": {
                          "poolMode": "<pool_mode>",
                          "poolSize": "<server_connection_count>",
                          "poolClientIdleTimeout": "<client_timeout>",
                          "poolIdleInTransactionTimeout": "<client_timeout_during_transaction>"
                        }
                      }
                    }'
        ```

        Where:

        * `password`: User password.
        * `login`: Permission to log in to the database, `true` or `false`. The default value is `true`. With `false`, the role will be created without login permissions.
        * `resourceGroup`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
        * `settings.poolMode`: Odyssey connection pool mode, `SESSION` or `TRANSACTION`.
        * `settings.poolSize`: Number of server connections in the Odyssey pool.
        * `settings.poolClientIdleTimeout`: Idle timeout for a client connection, in seconds.
        * `settings.poolIdleInTransactionTimeout`: Idle timeout for a client connection with an open transaction (in seconds).

        {% include [user-pooler-settings](../../_includes/mdb/mgp/user-pooler-settings.md) %}

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. View the [server response](../api-ref/User/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Use the [UserService.Create](../api-ref/grpc/User/create.md) call and run [CreateUserRequest](../api-ref/grpc/User/create.md#yandex.cloud.mdb.greenplum.v1.CreateUserRequest), e.g., through {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/user_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                    "cluster_id": "<cluster_ID>",
                    "user": {
                      "name": "<username>",
                      "password": "<password>",
                      "login": <permission_to_log_in>,
                      "resource_group": "<resource_group_name>",
                      "settings": {
                        "pool_mode": "<pool_mode>",
                        "pool_size": "<server_connection_count>",
                        "pool_client_idle_timeout": "<client_timeout>",
                        "pool_idle_in_transaction_timeout": "<client_timeout_during_transaction>"
                      }
                    }
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.UserService.Create
        ```

        Where:

        * `password`: User password.
        * `login`: Permission to log in to the database, `true` or `false`. The default value is `true`. With `false`, the role will be created without login permissions.
        * `resource_group`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
        * `settings.pool_mode`: Odyssey connection pool mode, `SESSION` or `TRANSACTION`.
        * `settings.pool_size`: Number of server connections in the Odyssey pool.
        * `settings.pool_client_idle_timeout`: Idle timeout for a client connection, in seconds.
        * `settings.pool_idle_in_transaction_timeout`: Idle timeout for a client connection with an open transaction (in seconds).

        {% include [user-pooler-settings](../../_includes/mdb/mgp/user-pooler-settings.md) %}

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/grpc/User/create.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- SQL {#sql}

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    Run this command:

    ```sql
    CREATE ROLE <role_name> <attribute_list>;
    ```

    To create a user, add the `LOGIN` attribute to the role.

    For the list of available attributes, see [{#T}](../concepts/cluster-users.md#attributes).

{% endlist %}

## Changing a password {#password}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To change a user password, run this command:

    ```bash
    {{ yc-mdb-gp }} users update <username> \
        --cluster-id <cluster_ID> \
        --password <new_password>
    ```

    {% include [cluster-name-as-id](../../_includes/mdb/mgp/cluster-name-as-id.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [User.Update](../api-ref/User/update.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters/<cluster_ID>/users/<username>' \
            --data '{
                      "updateMask": "password",
                      "user": {
                        "name": "<username>",
                        "password": "<new_password>"
                      }
                    }'
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. View the [server response](../api-ref/User/update.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Use the [UserService.Update](../api-ref/grpc/User/update.md) call and run [UpdateUserRequest](../api-ref/grpc/User/update.md#yandex.cloud.mdb.greenplum.v1.UpdateUserRequest), e.g., through {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/user_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                    "cluster_id": "<cluster_ID>",
                    "update_mask": {
                      "paths": [
                        "password"
                      ]
                    },
                    "user": {
                      "name": "<username>",
                      "password": "<new_password>"
                    }
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.UserService.Update
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/grpc/User/update.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- SQL {#sql}

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    To change a user password, run this command:

    ```sql
    ALTER ROLE <username> PASSWORD '<new_password>';
    ```

{% endlist %}

## Modify user or role settings {#attributes}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To modify user or role settings, run:

    ```bash
    {{ yc-mdb-gp }} users update <username> \
        --cluster-id <cluster_ID> \
        --login=<permission_to_log_in> \
        --resource-group <resource_group_name> \
        --pool-mode <pool_mode> \
        --pool-size <server_connection_count> \
        --pool-client-idle-timeout <client_timeout> \
        --pool-idle-in-transaction-timeout <client_timeout_during_transaction>
    ```

    Only specify the parameters you need to modify.

    Where:

    * `--login`: Permission to log in to the database, `true` or `false`.
    * `--resource-group`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
    * `--pool-mode`: Odyssey connection pool mode, `session` or `transaction`.
    * `--pool-size`: Number of server connections in the Odyssey pool.
    * `--pool-client-idle-timeout`: Idle timeout for a client connection, in seconds.
    * `--pool-idle-in-transaction-timeout`: Idle timeout for a client connection with an open transaction (in seconds).

    To reset an Odyssey setting and use the cluster-level value, provide the respective parameter without a value.

    {% include [cluster-name-as-id](../../_includes/mdb/mgp/cluster-name-as-id.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [User.Update](../api-ref/User/update.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        {% include [note-updatemask](../../_includes/note-api-updatemask.md) %}

        ```bash
        curl \
            --request PATCH \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --header "Content-Type: application/json" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters/<cluster_ID>/users/<username>' \
            --data '{
                      "updateMask": "login,resourceGroup,settings.poolMode,settings.poolSize,settings.poolClientIdleTimeout,settings.poolIdleInTransactionTimeout",
                      "user": {
                        "name": "<username>",
                        "login": <permission_to_log_in>,
                        "resourceGroup": "<resource_group_name>",
                        "settings": {
                          "poolMode": "<pool_mode>",
                          "poolSize": "<server_connection_count>",
                          "poolClientIdleTimeout": "<client_timeout>",
                          "poolIdleInTransactionTimeout": "<client_timeout_during_transaction>"
                        }
                      }
                    }'
        ```

        Where:

        * `updateMask`: Comma-separated string of fields to update.
        * `login`: Permission to log in to the database, `true` or `false`.
        * `resourceGroup`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
        * `settings`: User-level Odyssey settings:

            * `poolMode`: Connection pool mode, `SESSION` or `TRANSACTION`.
            * `poolSize`: Number of server connections in the pool.
            * `poolClientIdleTimeout`: Idle timeout for a client connection, in seconds.
            * `poolIdleInTransactionTimeout`: Idle timeout for a client connection with an open transaction (in seconds).

        To reset an Odyssey setting and use the cluster-level value, specify the respective field in `updateMask`, but do not provide its value in the `settings` object.

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. View the [server response](../api-ref/User/update.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Use the [UserService.Update](../api-ref/grpc/User/update.md) call and run [UpdateUserRequest](../api-ref/grpc/User/update.md#yandex.cloud.mdb.greenplum.v1.UpdateUserRequest), e.g., through {{ api-examples.grpc.tool }}:

        {% include [note-grpc-updatemask](../../_includes/note-grpc-api-updatemask.md) %}

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/user_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                    "cluster_id": "<cluster_ID>",
                    "update_mask": {
                      "paths": [
                        "login",
                        "resource_group",
                        "settings.pool_mode",
                        "settings.pool_size",
                        "settings.pool_client_idle_timeout",
                        "settings.pool_idle_in_transaction_timeout"
                      ]
                    },
                    "user": {
                      "name": "<username>",
                      "login": <permission_to_log_in>,
                      "resource_group": "<resource_group_name>",
                      "settings": {
                        "pool_mode": "<pool_mode>",
                        "pool_size": "<server_connection_count>",
                        "pool_client_idle_timeout": "<client_timeout>",
                        "pool_idle_in_transaction_timeout": "<client_timeout_during_transaction>"
                      }
                    }
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.UserService.Update
        ```

        Where:

        * `update_mask`: List of fields to update as an array of strings (`paths[]`).
        * `login`: Permission to log in to the database, `true` or `false`.
        * `resource_group`: [Resource group](../concepts/resource-groups.md) to which the user queries belong.
        * `settings`: User-level Odyssey settings:

            * `pool_mode`: Connection pool mode, `SESSION` or `TRANSACTION`.
            * `pool_size`: Number of server connections in the pool.
            * `pool_client_idle_timeout`: Idle timeout for a client connection, in seconds.
            * `pool_idle_in_transaction_timeout`: Idle timeout for a client connection with an open transaction (in seconds).

        To reset an Odyssey setting and use the cluster-level value, specify the respective field in `update_mask.paths`, but do not provide its value in the `settings` object.

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters).

    1. Check the [server response](../api-ref/grpc/User/update.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- SQL {#sql}

    Using SQL, you can modify role attributes and configure database settings for the role.

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    To update role attributes, run this command:

    ```sql
    ALTER ROLE <role_name> <attribute_list>;
    ```

    For the list of available attributes, see [{#T}](../concepts/cluster-users.md#attributes).

{% endlist %}

## Modify group role membership {#group-roles}

To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

To add a role to a group role, run this command:

```sql
GRANT <group_role_name> TO <list_of_roles_separated_by_commas>;
```

You can retrieve user and role names from the [list of users and roles in the cluster](#list).

The `LOGIN`, `SUPERUSER`, `CREATEDB`, `CREATEROLE`, `CREATEEXTTABLE`, and `RESOURCE QUEUE` attributes are not inherited. To use all attributes of a group role, run the following command as a role that is a member of that group:

```sql
SET ROLE <group_role_name>;
```

To remove a role from a group role, run this command:

```sql
REVOKE <group_role_name> FROM <list_of_roles_separated_by_commas>;
```

## Configure role privileges {#privileges}

{% list tabs group=instructions %}

- SQL {#sql}

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    To grant privileges to a role, run this command:

    ```sql
    GRANT <list_of_privileges_separated_by_commas> ON <object_name> TO <role_name>;
    ```

    For the list of available privileges, see [{#T}](../concepts/cluster-users.md#privileges).

    To revoke privileges from a role, run this command:

    ```sql
    REVOKE <list_of_privileges_separated_by_commas> ON <object_name> FROM <role_name>;
    ```

    Instead of listing all the object's privileges, use `ALL PRIVILEGES`.

    To revoke all privileges of all the role's objects, run the command:

    ```sql
    DROP OWNED BY <role_name>;
    ```

{% endlist %}

## Delete a user or role {#remove}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    To delete a cluster user, run this command:

    ```bash
    {{ yc-mdb-gp }} users delete <username> \
        --cluster-id <cluster_ID>
    ```

    {% include [cluster-name-as-id](../../_includes/mdb/mgp/cluster-name-as-id.md) %}

- REST API {#api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. Call the [User.Delete](../api-ref/User/delete.md) method, e.g., via the following {{ api-examples.rest.tool }} request:

        ```bash
        curl \
            --request DELETE \
            --header "Authorization: Bearer $IAM_TOKEN" \
            --url 'https://{{ api-host-mdb }}/managed-greenplum/v1/clusters/<cluster_ID>/users/<username>'
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters), and the username, with the [list of cluster users](#list).

    1. Check the [server response](../api-ref/User/delete.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- gRPC API {#grpc-api}

    1. [Get an IAM token for API authentication](../api-ref/authentication.md) and put it into an environment variable:

        {% include [api-auth-token](../../_includes/mdb/api-auth-token.md) %}

    1. {% include [grpc-api-setup-repo](../../_includes/mdb/grpc-api-setup-repo.md) %}

    1. Use the [UserService.Delete](../api-ref/grpc/User/delete.md) call and run [DeleteUserRequest](../api-ref/grpc/User/delete.md#yandex.cloud.mdb.greenplum.v1.DeleteUserRequest), e.g., through {{ api-examples.grpc.tool }}:

        ```bash
        grpcurl \
            -format json \
            -import-path ~/cloudapi/ \
            -import-path ~/cloudapi/third_party/googleapis/ \
            -proto ~/cloudapi/yandex/cloud/mdb/greenplum/v1/user_service.proto \
            -rpc-header "Authorization: Bearer $IAM_TOKEN" \
            -d '{
                    "cluster_id": "<cluster_ID>",
                    "user_name": "<username>"
                }' \
            {{ api-host-mdb }}:{{ port-https }} \
            yandex.cloud.mdb.greenplum.v1.UserService.Delete
        ```

        You can get the cluster ID with the [list of clusters in the folder](cluster-list.md#list-clusters), and the username, with the [list of cluster users](#list).

    1. Check the [server response](../api-ref/grpc/User/delete.md#yandex.cloud.operation.Operation) to make sure your request was successful.

- SQL {#sql}

    To perform operations using SQL, [connect to the database](connect/index.md) as a user with the `mdb_admin` role.

    Before deleting a role, delete all its objects it owns or reassign their ownership rights and revoke all privileges for other objects.

    Run this command:

    ```sql
    DROP ROLE <role_name>;
    ```

{% endlist %}

## Examples {#examples}

### Creating a role {#role-creation}

Create a role with these test specifications:

* Name: `greenplum_user`.
* Attributes: `CREATEDB` and `CREATEROLE`.
* Capable of logging in to the system using a secure password: `password123`.

Run this command:

```sql
CREATE ROLE greenplum_user CREATEDB CREATEROLE LOGIN ENCRYPTED PASSWORD 'password123';
```

Make sure the new role with the specified attributes appeared in the list:

```sql
SELECT
    rolname,
    rolsuper,
    rolcreatedb,
    rolcreaterole,
    rolinherit,
    rolcanlogin,
    rolconnlimit,
    rolcreaterextgpfd
FROM pg_roles;
```

### Applying Odyssey settings for a user {#user-pool-settings}

Let’s assume there is a cluster named `mygp` with a `db1` database. You need to create a user named `pool_user` with the `SecretPassword` password, configure transaction pooling mode with a pool size of 20 connections, and allow connections from the `172.20.143.89` IP address.

1. Create a user:

    ```bash
    {{ yc-mdb-gp }} users create pool_user \
        --cluster-name mygp \
        --password "SecretPassword" \
        --pool-mode transaction \
        --pool-size 20
    ```

1. [Add an authentication rule](user-auth-rules.md#add-rules), specifying the username in the `--user` parameter:

    ```bash
    {{ yc-mdb-gp }} hba-rules create 1 \
        --cluster-name mygp \
        --conn-type hostssl \
        --database db1 \
        --user pool_user \
        --address 172.20.143.89/32 \
        --auth-method md5
    ```

Both commands specify the `pool_user` name, so the Odyssey settings apply to that user's connections.

{% include [greenplum-trademark](../../_includes/mdb/mgp/trademark.md) %}
