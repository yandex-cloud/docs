---
title: Creating an {{ AF }} cluster
description: How to create an {{ AF }} cluster with a Git or S3 source of DAG files.
alternate:
  - href: en/stackland/operations/airflow/create-cluster.md
    type: text/markdown
    title: Markdown version
---

# Creating an {{ AF }} cluster

The [{{ AF }} cluster](../../concepts/components/airflow.md) is created by the `AirflowCluster` resource in the [project](../projects/create-project.md) namespace. Before creating the cluster, the installation administrator must [enable {{ maf-name }}](enable.md).

The metadata database is created automatically. No database connection configuration is required.

## Getting started {#before-you-begin}

Set up the following:

* The [{{ maf-name }} component enabled](enable.md) and an accessible version catalog: Checked by the installation administrator.
* [Project namespace](../projects/manage-namespaces.md#create-namespace).
* Git repository with DAG files or S3-compatible storage.
* S3-compatible storage if remote task logs are required.
* Secret containing credentials if external S3 storage is used. For a private Git repository, the management console creates a secret from the entered data. When creating via the CLI, prepare the secret yourself.

Create the Secret and ConfigMap referenced by the configuration in the same namespace as `AirflowCluster`.

The [{{ objstorage-name }}](../../concepts/components/storage.md) component must be enabled for automatically created buckets.

### Permissions {#permissions}

Access to the {{ stackland-name }} console and access to the {{ AF }} web UI are configured separately. [Project membership](../projects/project-roles.md#assign-member) gives the ability to see the project. To work with its resources, the project administrator must [assign a role with the required permissions](../projects/project-roles.md#create-custom-role).

When preparing the role, consider the following operations:

#|
|| **Scenario** | **Kubernetes permissions** ||
|| Viewing the list and the cluster's cards | `get`, `list` for `airflowclusters` in the `airflow.stackland.yandex.cloud` group in the selected namespace ||
|| Creating, modifying, and deleting a cluster | `create`, `update`, and `delete` for `airflowclusters`. For modification via YAML, `patch` permissions may be required. ||
|| Selecting the {{ AF }} version | `get` for the `airflowimagecatalogs` cluster resource named `airflow` in the `airflow.stackland.yandex.cloud` group. This permission is granted by the installation administrator. ||
|| Selecting existing secrets and ConfigMaps | Reading the corresponding resources in the namespace. For lists in the form, `list` is needed. ||
|| Creating a ConfigMap and secret from the entered data | Creating and reading resources, `patch` for binding to the cluster, and `delete` for cleanup on error or replacement. If a binding error occurs after the cluster is created, the console also deletes the created `AirflowCluster`. ||
|| Viewing the {{ AF }} admin password | `get` for the cluster's admin secret. ||
|#

To select buckets and AccessKeys, access to the corresponding storage resources is also required. Permissions to write DAG files to Git or S3 are granted separately from cluster management permissions. If the form reports an access denial, provide the administrator with the project name, namespace, operation being performed, and the error text.

The {{ AF }} web UI uses its own account. Follow the [guide](get-admin-credentials.md) to get its credentials; assigning a role in the project by itself does not create an {{ AF }} user.

## Using the management console {#console}

1. In the {{ stackland-name }} management console, select a project and namespace.
1. In the left-hand menu, select **Airflow clusters**. If the item is hidden, expand **More**. Click **Create cluster**.
1. Under **Main settings**, specify the following:

    * **Cluster name**: Name that is unique in the selected namespace.
    * **Airflow version**: Version from the available list.
    * **Deletion protection**: Enable this option to prevent accidental deletion of the cluster. Disabled by default.
    * **Public access**: Leave it enabled to open the web interface over HTTPS. If access is disabled, [port forwarding](connect-ui.md#private-access) will be required.

1. Under **DAG**, select **Source** and configure a [Git repository](#console-git) or [S3 storage](#console-s3).
1. If required, under **Components**, set the number of replicas and resources for the scheduler, API server, triggerer, and DAG processor.

    Leave the fields empty to use the default values. If you specify component resources, fill in the CPU and memory in both groups: **Quotas** and **Limits**. Here is a sample configuration: the CPU request is `500m`, the memory request is `1Gi`, the CPU limit is `1`, and the memory limit is `2Gi`. The request must not exceed the limit. The number of replicas must be at least `1`.

1. To retain logs after pods are recreated, under **Task logs**, enable **Store logs remotely** and configure storage the [same way as for DAGs in S3](#console-s3). For DAGs and logs, use different buckets or different paths within a bucket.
1. If the DAGs require additional libraries, follow [this guide](edit-cluster.md#console-dependencies) to fill in the **Additional dependencies** section. If required, add [airflow.cfg parameters](edit-cluster.md#console-config).
1. Click **Create**. Open the created cluster and wait for the `Ready` state.

    If creation does not complete, open the **States** tab to see why. Recommendations are provided in the [Troubleshooting](troubleshooting.md) section.

### Git repository {#console-git}

In the **Source** field, select **Git repository** and fill in the **DAG Git source** section.

* **Repository address**: HTTPS or SSH address, e.g., `https://git.example.com/team/airflow-dags.git` or `git@git.example.com:team/airflow-dags.git`.
* **Git ref**: Branch, tag, or commit, e.g., `main`.
* **DAG path**: Folder inside the repository, e.g, `dags`. For the repository root, leave this field empty.

For a private HTTPS repository, under **Repository access**, enable **Use authentication** and specify the **Username** and **Password**. You can use an access token instead of a password if your Git service supports it.

For SSH, enable **Use authentication** and upload the **Private SSH key** and **known_hosts file** with the server key. Get the verified `known_hosts` file from the Git service administrator.

The console will create the required secret and ConfigMap. Do not include credentials in the repository address.

### S3 storage {#console-s3}

In the **Source** field, select **S3 storage**. Under **S3 DAG source**, set the **Storage type**:

{% list tabs %}

- Stackland Storage

    For {{ objstorage-name }} in {{ stackland-name }}, select **Stackland Storage**:

    * **Bucket configuration method**: **Create automatically** or **Select an existing one**. In the second case, specify an **Existing bucket** from the selected namespace.
    * **AccessKey configuration method**: **Create automatically** or **Select an existing one**. In the second case, specify an **Existing AccessKey**. Its permissions must allow access to the bucket.
    * **Bucket path**: The prefix of objects with DAG files, e.g., `dags/`. Do not add `/` before the path. Empty field means the bucket root.

    With automatic setup, the operator will create a bucket and access resources. The names of the created resources will appear on the cluster page.

- External S3

    For external S3-compatible storage, select **External S3**:

    * **Bucket name**: Name of an existing bucket.
    * **Secret with credentials**: Secret with access keys in the same namespace. Before filling out the form, [create it via the CLI](#external-s3) or ask an administrator to prepare this resource: you must select an existing secret in the form.
    * **Key with Access Key ID** and **Key with Secret Access Key**: Entry names in the secret, such as `access-key-id` and `secret-access-key`.
    * **Endpoint URL**, **Region**, and **Use path-style addressing**: Connection settings for your S3 service.
    * **Path to bucket**: DAG file prefix, such as `dags/`, or empty field for bucket root.

    If the endpoint uses a custom certificate authority, select **Upload certificate** under **Custom CA** and upload a PEM-formatted CA certificate, or select **Existing resource** and specify a secret or ConfigMap along with the certificate key.

{% endlist %}

For remote log storage, these same fields become available under **Task logs** after you enable **Store logs remotely**. The access key must grant permissions to write and read logs.

## Using the CLI {#create}

Check available {{ AF }} versions:

```bash
kubectl get airflowimagecatalog airflow \
  -o jsonpath='{range .spec.images[*]}{.version}{"\n"}{end}'
```

If the command does not output versions, check the resource structure: `kubectl get airflowimagecatalog airflow -o yaml`.

1. Create an `AirflowCluster` resource file, e.g., `airflow-cluster.yaml` and insert one of the following configurations:

    {% list tabs %}

    - Git and local logs

        This example uses a public Git repository and local task logs.

        {% include notitle [YAML-file](../../_includes/yamls/operations/airflow/create-cluster-external.md) %}

    - {{ objstorage-name }} for DAG and logs

        This example creates separate buckets for DAG files and task logs. DAG files are loaded from the `dags/` prefix in the bucket.

        {% include notitle [YAML-file](../../_includes/yamls/operations/airflow/create-cluster-managed.md) %}

    {% endlist %}

1. Specify the cluster name in `metadata.name` and the available version in `spec.version`. For the Git source, replace the repository URL and the `ref` value with your own.

    Both examples include public access to the web interface (`spec.publicAccess: true`) and [deletion protection](../../concepts/components/airflow.md#deletion-protection) (`spec.deletionProtection: true`). Change these parameters if necessary.

1. Apply the manifest:

    ```bash
    kubectl apply -f airflow-cluster.yaml -n <namespace>
    ```

    You can also specify the namespace in the manifest `metadata.namespace` and omit the `-n` parameter from the command.

1. Substitute the cluster name from `metadata.name` and wait for the `Ready` state:

    ```bash
    kubectl get airflowcluster <cluster_name> \
      -n <namespace> \
      -w
    ```

1. If the cluster remains in `Provisioning` for a long time or goes `Failed`, check the status conditions in `status.conditions`:

    ```bash
    kubectl describe airflowcluster <cluster_name> -n <namespace>
    ```

    Recommendations are provided in the [Troubleshooting](troubleshooting.md) section.

## Private Git repository {#private-git}

For HTTPS, create a Secret with fixed `username` and `password` keys:

```bash
kubectl create secret generic airflow-git-auth \
  -n <namespace> \
  --from-literal=username=<username> \
  --from-literal=password=<token_or_password>
```

Add a link to `spec.dags.git.authSecretRef` of the manifest:

```yaml
spec:
  dags:
    source: git
    git:
      repo: https://git.example.com/team/airflow-dags.git
      ref: main
      authSecretRef:
        name: airflow-git-auth
```

For SSH, the Secret must contain `ssh-privatekey`, and the ConfigMap must contain the `known_hosts` key:

```yaml
spec:
  dags:
    source: git
    git:
      repo: git@git.example.com:team/airflow-dags.git
      ref: main
      authSecretRef:
        name: airflow-git-ssh
      knownHostsConfigMapRef:
        name: airflow-git-known-hosts
```

The Git and S3 synchronization interval is 60 seconds and is not configurable.

## External S3 storage {#external-s3}

Create a Secret with access keys:

```bash
kubectl create secret generic airflow-s3-credentials \
  -n <namespace> \
  --from-literal=access-key-id=<key_ID> \
  --from-literal=secret-access-key=<secret_key>
```

For DAG files, specify the following in `spec`:

```yaml
spec:
  dags:
    source: s3
    s3:
      type: s3
      s3:
        bucket: airflow-dags
        region: ru-central1
        endpointUrl: https://storage.yandexcloud.net
        credentialsSecretRef:
          name: airflow-s3-credentials
          accessKeyIdPath: access-key-id
          secretAccessKeyPath: secret-access-key
        subPath: dags/
```

For remote logs, set the `taskLogs` field in `spec`:

```yaml
spec:
  taskLogs:
    type: s3
    s3:
      bucket: airflow-logs
      region: ru-central1
      endpointUrl: https://storage.yandexcloud.net
      credentialsSecretRef:
        name: airflow-s3-credentials
        accessKeyIdPath: access-key-id
        secretAccessKeyPath: secret-access-key
      subPath: logs/
```

## Next steps {#next-steps}

* [Get administrator credentials](get-admin-credentials.md).
* [Open the {{ AF }} web interface](connect-ui.md).
* [Upload DAG files](upload-dags.md) and [run DAG](run-dag.md).
* [Modify the cluster settings](edit-cluster.md) if you need to configure resources or dependencies.
