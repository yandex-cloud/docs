# Setting up CI/CD to deploy an application to {{ serverless-containers-full-name }} using GitHub Actions


In this tutorial, you will set up a [CI/CD process]({{ link-src-docs }}/sourcecraft/concepts/ci-cd) to deploy a containerized application to [{{ serverless-containers-name }}](../../serverless-containers/concepts/index.md) from a {{ src-name }} [repository]({{ link-src-docs }}/sourcecraft/concepts/#repos) using [GitHub Actions]({{ link-src-docs }}/sourcecraft/concepts/gh-actions). The integration between {{ src-name }} and {{ yandex-cloud }} will be implemented using a [service connection]({{ link-src-docs }}/sourcecraft/concepts/service-connections).

{% include [service-connection-role-warning](../../_includes/sourcecraft/service-connection-role-warning.md) %}

To set up CI/CD to deploy an application to {{ serverless-containers-name }} from a {{ src-name }} repository using GitHub Actions:
1. [Create a service account](#create-sa).
1. [Create a registry](#create-registry).
1. [Create a repository](#create-repository-sc).
1. [Create a service connection](#create-service-connection).
1. [Configure CI/CD](#config-ci-cd).
1. [Test CI/CD](#check-ci-cd).
1. [Make sure the container has been created](#check-result).

If you no longer need the resources you created, [delete them](#clear-out).

### Required paid resources {#paid-resources}

The infrastructure support cost includes:
* Fee for storing the created Docker images (see [{{ container-registry-name }} pricing](../../container-registry/pricing.md).
* Fee for the container invocation count, computing resources allocated for the application, and outgoing traffic (see [{{ serverless-containers-name }} pricing](../../serverless-containers/pricing.md).

## Create a service account {#create-sa}

You will use this [service account](../../iam/concepts/users/service-accounts.md) to push Docker images to [registries](../../container-registry/concepts/registry.md) in {{ container-registry-full-name }} and deploy [containers](../../serverless-containers/concepts/container.md) to {{ serverless-containers-name }}.

{% list tabs group=instructions %}

- Management console {#console}

  1. Log in to the {{ yandex-cloud }} [management console]({{ link-console-main }}).
  1. On the left side of the screen, click the line with the name of the folder where you want to deploy your container.
  1. [Navigate]({{ link-console-main }}/link/iam) to **{{ ui-key.yacloud.iam.folder.dashboard.label_iam }}**.
  1. Click **{{ ui-key.yacloud.iam.folder.service-accounts.button_add }}**.
  1. In the **{{ ui-key.yacloud.iam.folder.service-account.popup-robot_field_name }}** field, specify `github-action`.
  1. Click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.iam.folder.service-account.label_add-role }}** and select these roles:

      * `container-registry.images.pusher`: To work with Docker images in the registry.
      * `serverless-containers.editor`: To manage the container.
      * `iam.serviceAccounts.user`: To enable specifying a service account when creating a container revision. This account will be used to pull the Docker image from the registry.

  1. Click **{{ ui-key.yacloud.iam.folder.service-account.popup-robot_button_add }}**.

- CLI {#cli}

  1. Create a service account:

      ```bash
      yc iam service-account create \
        --name github-action \
        --folder-name <folder_name>
      ```

      Result:

      ```yaml
      id: ajeab0cnib1p********
      folder_id: b0g12ga82bcv********
      created_at: "2025-10-03T09:44:35.989446Z"
      name: github-action
      ```

  1. Assign the service account the following [roles](../../iam/concepts/access-control/roles.md) for the folder:

      * `iam.serviceAccounts.user`: To enable specifying a service account when creating a container revision. This account will be used to pull the Docker image from the registry:

        ```bash
        yc resource-manager folder add-access-binding <folder_name> \
          --service-account-name github-action \
          --role iam.serviceAccounts.user \
          --folder-name <folder_name>
        ```

      * `serverless-containers.editor`: To manage the container:

        ```bash
        yc resource-manager folder add-access-binding <folder_name> \
          --service-account-name github-action \
          --role serverless-containers.editor \
          --folder-name <folder_name>
        ```

      * `container-registry.images.pusher`: To work with Docker images in the registry:

        ```bash
        yc resource-manager folder add-access-binding <folder_name> \
          --service-account-name github-action \
          --role container-registry.images.pusher \
          --folder-name <folder_name>
        ```

- API {#api}

  1. Create a service account named `github-action`. Do it by using the [create](../../iam/api-ref/ServiceAccount/create.md) REST API method for the [ServiceAccount](../../iam/api-ref/ServiceAccount/index.md) resource or the [ServiceAccountService/Create](../../iam/api-ref/grpc/ServiceAccount/create.md) gRPC API call.
  1. Assign the service account these [roles](../../iam/concepts/access-control/roles.md) for the current folder:

      * `iam.serviceAccounts.user`: To enable specifying a service account when creating a container revision. This account will be used to pull the Docker image from the registry.
      * `serverless-containers.editor`: To manage the container.
      * `container-registry.images.pusher`: To work with Docker images in the registry.

      Do it by using the [setAccessBindings](../../resource-manager/api-ref/Folder/setAccessBindings.md) REST API method for the [Folder](../../resource-manager/api-ref/Folder/index.md) resource or the [FolderService/SetAccessBindings](../../resource-manager/api-ref/grpc/Folder/setAccessBindings.md) gRPC API call.

{% endlist %}

## Create a registry {#create-registry}

The registry in {{ container-registry-name }} will house the application’s Docker image.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select **{{ ui-key.yacloud.iam.folder.dashboard.label_container-registry }}**.
  1. Click **{{ ui-key.yacloud.cr.overview.button_create }}**.
  1. Specify `github-action` as the registry name.
  1. Click **{{ ui-key.yacloud.cr.overview.popup-create_button_create }}**.
  1. Save the new registry’s ID, as you will need it later.

- CLI {#cli}

  Create a registry named `github-action` in the same folder as the service account:

  ```bash
  yc container registry create \
    --name github-action \
    --folder-name <folder_name>
  ```

  Result:

  ```text
  id: crpd50616s9a********
  folder_id: b0g12ga82bcv********
  name: github-action
  status: ACTIVE
  created_at: "2025-10-03T10:34:06.601Z"
  ```

  Save the new registry’s ID, as you will need it later.

- API {#api}

  Use the [create](../../container-registry/api-ref/Registry/create.md) REST API method for the [Registry](../../container-registry/api-ref/Registry/index.md) resource or the [RegistryService/CreateRegistryRequest](../../container-registry/api-ref/grpc/Registry/create.md) gRPC API call.

  Save the new registry’s ID, as you will need it later.

{% endlist %}

## Create a repository {#create-repository-sc}

The repository will be created from the [yc-ci-cd-serverless]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless) template and store the `Dockerfile`, auxiliary files for creating the Docker image, and the CI/CD process settings.

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. Open the [service home page]({{ link-src-main }}).
  1. {% include [open-create-repo](../../_includes/sourcecraft/open-create-repo.md) %}
  1. Go to the ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.repoCreate.title_create-blank_2CxnQ }}** tab.
  1. Under **{{ ui-key.sourcecraft.repoCreate.title_new-repo-details_riAaE }}**:
      * In the **{{ ui-key.sourcecraft.repoCreate.title_owner-field_7gbCn }}** field, select the [organization]({{ link-src-docs }}/sourcecraft/concepts/#org) in which you created the {{ yandex-cloud }} service account.
      * In the **{{ ui-key.sourcecraft.repoCreate.title_repo-field_p5MD3 }}** field, specify a name for the repository.

        The name must be unique within the organization and can include the following [ASCII characters](https://ru.wikipedia.org/wiki/ASCII): lowercase and uppercase Latin letters, numbers, commas, hyphens, and underscores.

        The repository’s address is displayed below its name.

      * Optionally, in the **{{ ui-key.sourcecraft.repoSettings.field_description_1274t }}** field, enter a description for the repository.

  1. Under **{{ ui-key.sourcecraft.repoCreate.section_template_vc5Jc }}**, click **{{ ui-key.sourcecraft.repoCreate.button_browse-templates_bP3xB }}**. On the **{{ ui-key.sourcecraft.repoCreate.title_system-templates_8rLGu }}** tab, select [yc-ci-cd-serverless]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless) and click **{{ ui-key.sourcecraft.repo.button_use-template_ttBnP }}**.

      To view the template contents, click **{{ ui-key.sourcecraft.repoCreate.button_preview-template_2WJAq }}**.

      The template contains:

      * [.sourcecraft/ci.yaml]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless/browse/.sourcecraft/ci.yaml) file with a pre-installed configuration of the CI/CD process that runs when a commit is created and does the following:
        * Obtains a {{ yandex-cloud }} IAM token using a service connection named `default-service-connection`.
        * Installs [Docker Buildx](https://github.com/docker/buildx) in the [worker]({{ link-src-docs }}/sourcecraft/concepts/ci-cd#workers) environment using the [Docker Setup Buildx](https://github.com/marketplace/actions/docker-setup-buildx) GitHub Action.
        * Authenticates with {{ container-registry-name }} using the [Docker Login](https://github.com/marketplace/actions/docker-login) GitHub Action and the {{ yandex-cloud }} IAM token.
        * Builds a Docker image from the `Dockerfile` located at the repository root and pushes it to {{ container-registry-name }} using the [Build and Push Docker images](https://github.com/marketplace/actions/build-and-push-docker-images) GitHub Action.
        * Deploys a container in {{ serverless-containers-name }} from the built Docker image.
      * [Dockerfile]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless/browse/Dockerfile), [index.html]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless/browse/index.html), and [docker/nginx/conf.d/default.conf]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless/browse/docker/nginx/conf.d/default.conf) with the configuration of a container with a static web app based on [Nginx](https://nginx.org/{{ lang }}/).

  1. Under **{{ ui-key.sourcecraft.repoCreate.title_visibility_gvkRA }}**, select who can access the repository:

      * **{{ ui-key.sourcecraft.lib.visibility_public_jKYXV }}** — anyone can view the repository without signing in. Only invited users can make changes.
      * **{{ ui-key.sourcecraft.lib.visibility_internal_mAn8y }}** — only members of the organization that owns the repository can access it.
      * **{{ ui-key.sourcecraft.lib.visibility_private_cAVRE }}** — only invited users can access the repository.

  1. Click **{{ ui-key.sourcecraft.repoCreate.button_create-repo_nMrwv }}**.

{% endlist %}

## Create a service connection {#create-service-connection}

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. {% include [select-organization](../../_includes/sourcecraft/select-organization.md) %}
  1. In the left-hand panel, select ![image](../../_assets/console-icons/sliders.svg) **{{ ui-key.sourcecraft.orgCommon.title_organization-settings_w5Ur9 }}** → ![image](../../_assets/console-icons/cloud-nut-hex.svg) **{{ ui-key.sourcecraft.mainApp.route_service-connections_2PPgz }}**.
  1. Click ![plus](../../_assets/console-icons/plus.svg) **{{ ui-key.sourcecraft.serviceConnections.button_add-connection_6Bj7i }}**.
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_basic_wmaiy }}**, enter `default-service-connection` in the **{{ ui-key.sourcecraft.serviceConnections.field_name_sYZ26 }}** field.
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_scope_9gXcu }}**, select the repository you created earlier.
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_cloud-settings_tDMfn }}**, select:

      * The folder where you created the service account and registry.
      * The `github-action` service account.

        {% include [service-connection-synchronization](../../_includes/sourcecraft/service-connection-synchronization.md) %}

  1. Click **{{ ui-key.sourcecraft.serviceConnections.button_create-connection_uyK29 }}**.

{% endlist %}

{% include [service-connection-details](../../_includes/sourcecraft/service-connection-details.md) %}

{% include [service-connection-repository-level](../../_includes/sourcecraft/service-connection-repository-level.md) %}

## Configure CI/CD {#config-ci-cd}

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. {% include [select-organization](../../_includes/sourcecraft/select-organization.md) %}
  1. In the left-hand panel, select ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.lib.repositories_vLJYc }}**.
  1. Select the repository you created earlier.
  1. On the repository page, go to ![image](../../_assets/console-icons/code.svg) **{{ ui-key.sourcecraft.repo.code_raqgr }}** → ![image](../../_assets/console-icons/code-trunk.svg) **{{ ui-key.sourcecraft.repo.branches_pLA5W }}**.
  1. Select the branch labeled **{{ ui-key.sourcecraft.repo.default-branch-label_dCMkT }}**.
  1. Open `.sourcecraft/ci.yaml`.
  1. In the top-right corner, click ![image](../../_assets/console-icons/pencil.svg) **{{ ui-key.sourcecraft.repo.action_edit_ahQT7 }}**.
  1. In the `YC_DOCKER_REGISTRY_URI` parameter, specify the ID of the registry you [previously](#create-registry) created:

      ```yaml
      YC_DOCKER_REGISTRY_URI: {{ registry }}/<registry_ID>
      ```

  1. In the top-right corner, click **{{ ui-key.sourcecraft.repo.action_commit_brj4B }}**.
  1. Make a commit:

      1. In the **{{ ui-key.sourcecraft.repo.field_commit-message_sfUsG }}** field, describe your changes.
      1. Under **{{ ui-key.sourcecraft.repo.field_commit-branch_d1Mzi }}**, select **{{ ui-key.sourcecraft.repo.field_text_commit-directly-to-the-branch_mBfk8 }}** `<branch_name>`. Make sure this is the branch where you opened the file.
      1. If **{{ ui-key.sourcecraft.repo.field_after-commit-action_mKjo4 }}** is available, select **{{ ui-key.sourcecraft.repo.option_just-commit_to5sC }}**.
      1. Click **{{ ui-key.sourcecraft.repo.button_commit_si86H }}**.

{% endlist %}

After saving the changes, `demo-service-connection-workflow` will start.

## Test CI/CD {#check-ci-cd}

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. {% include [select-organization](../../_includes/sourcecraft/select-organization.md) %}
  1. In the left-hand panel, select ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.lib.repositories_vLJYc }}**.
  1. Select the repository you created earlier.
  1. On the repository page, go to ![image](../../_assets/console-icons/terminal-line.svg) **{{ ui-key.sourcecraft.repo.title_navigation-automations_qSpsZ }}** → ![image](../../_assets/console-icons/arrows-3-rotate-right.svg) **{{ ui-key.sourcecraft.repo.action_cicd_4jypo }}**.
  1. In the list of automation executions, you will see a new execution. Wait for the status to change to ![image](../../_assets/console-icons/circle-check.svg) **{{ ui-key.sourcecraft.cicd.value_succeeded_3Dd8C }}**.

{% endlist %}

## Make sure the container has been created {#check-result}

{% list tabs group=instructions %}

- Management console {#console}

  1. Open the [management console]({{ link-console-main }}).
  1. [Navigate]({{ link-console-main }}/link/serverless-containers) to **{{ ui-key.yacloud.iam.folder.dashboard.label_serverless-containers }}**.
  1. In the list, you should see `demo-serverless-container1`; select it.

      Under **{{ ui-key.yacloud.serverless-containers.section-revisions }}**, you should now see the container revision with the same timestamp as the [CI/CD process execution](#check-ci-cd).

- CLI {#cli}

  Run this command:

  ```bash
  yc serverless container revision list \
    --container-name demo-serverless-container1 \
    --folder-name <folder_name>
  ```

  Set `--container-name` to the container name from `.sourcecraft/ci.yaml` and `--folder-name` to the name of the folder you selected when creating the service connection.

  Result:

  ```text
  +----------------------+----------------------+--------------------------------------------------------+---------------------+
  |          ID          |     CONTAINER ID     |                 IMAGE                                  |     CREATED AT      |
  +----------------------+----------------------+--------------------------------------------------------+---------------------+
  | bba27hejd69a******** | bba83i1mrb5s******** | {{ registry }}/yc/serverless/demo-serverless-container1     | 2025-10-04 09:38:14 |
  +----------------------+----------------------+--------------------------------------------------------+---------------------+
  ```

- API {#api}

  Use the [listRevisions](../../serverless-containers/containers/api-ref/Container/listRevisions.md) REST API method for the [Container](../../serverless-containers/containers/api-ref/Container/index.md) resource or the [ContainerService/ListRevisions](../../serverless-containers/containers/api-ref/grpc/Container/listRevisions.md) gRPC API call.

{% endlist %}

## Delete the resources you created {#clear-out}

To stop paying for the resources you created:
1. [Delete](../../serverless-containers/operations/delete.md) the container.
1. [Delete](../../container-registry/operations/docker-image/docker-image-delete.md) the Docker image.
1. [Delete](../../container-registry/operations/registry/registry-delete.md) the registry.

## Useful links {#see-also}

* [Configuring CI/CD between {{ src-name }} and {{ sf-full-name }}](../../tutorials/serverless/ci-cd-sourcecraft-functions.md)
* [Service connections]({{ link-src-docs }}/sourcecraft/concepts/service-connections)
* [Configuring a service connection to {{ yandex-cloud }}]({{ link-src-docs }}/sourcecraft/operations/service-connections) in {{ src-name }}
* [Integration with GitHub Actions in {{ src-name }}]({{ link-src-docs }}/sourcecraft/concepts/gh-actions)
* [Using GitHub Actions in {{ src-full-name }} CI/CD]({{ link-src-docs }}/sourcecraft/operations/gh-actions)
* [{{ GL }} pipelines in {{ src-name }} CI/CD]({{ link-src-docs }}/sourcecraft/concepts/gl-pipelines)
* [Using a {{ GL }} pipeline in the {{ src-name }} CI/CD]({{ link-src-docs }}/sourcecraft/operations/gl-pipelines)
* [serverless-functions repository in {{ src-name }}]({{ link-src-main }}/yandex-cloud-examples/serverless-functions)
* [yc-ci-cd-serverless repository in {{ src-name }}]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless)
