In this tutorial, you will set up [CI/CD]({{ link-src-docs }}/sourcecraft/concepts/ci-cd) between {{ sf-name }} and {{ src-name }}. To make this work, you will create a repository, set up function deployment, and check the result. The integration between {{ src-name }} and {{ yandex-cloud }} will be implemented using a [service connection]({{ link-src-docs }}/sourcecraft/concepts/service-connections).

{% include [service-connection-role-warning](../../_includes/sourcecraft/service-connection-role-warning.md) %}

To set up CI/CD for {{ sf-name }} function deployment from a {{ src-name }} repository, do the following:
1. [Create a service account](#create-sa).
1. [Create a repository](#repository).
1. [Create a service connection](#create-service-connection).
1. [Edit the CI/CD configuration](#push-changes).
1. [Test CI/CD pipeline execution](#check-ci-cd).
1. [Check the function updates](#check-function).

If you no longer need the resources you created, [delete them](#clear-out).

## Required paid resources {#paid-resources}

The infrastructure support cost includes fees for the number of function calls, computing resources allocated for the function, and outgoing traffic (see [{{ sf-name }} pricing](../../functions/pricing.md)).

## Create a service account {#create-sa}

This [service account](../../iam/concepts/users/service-accounts.md) will be used to create a function and its versions.

{% list tabs group=instructions %}

- Management console {#console}

  1. Log in to the {{ yandex-cloud }} [management console]({{ link-console-main }}).
  1. On the left side of the screen, click the line with the name of the folder where you want to deploy a function from {{ sf-name }}.
  1. [Navigate]({{ link-console-main }}/link/iam) to **{{ ui-key.yacloud.iam.folder.dashboard.label_iam }}**.
  1. Click **{{ ui-key.yacloud.iam.folder.service-accounts.button_add }}**.
  1. Name the service account: `functions-cicd-sa`.
  1. Click ![image](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.iam.folder.service-account.label_add-role }}** and select the `functions.admin` [role](../../functions/security/index.md#functions-admin).
  1. Click **{{ ui-key.yacloud.iam.folder.service-account.popup-robot_button_add }}**.

- CLI {#cli}

  1. Create a service account named `functions-cicd-sa`:

      ```bash
      yc iam service-account create --name functions-cicd-sa
      ```

      Result:

      ```bash
      id: ajehb3tcdfa1********
      folder_id: b1g86q4m5vej********
      created_at: "2025-05-28T16:05:14.237381531Z"
      name: functions-cicd-sa
      ```

  1. Assign the `functions.admin` [role](../../functions/security/index.md#functions-admin) for the folder to the service account:

      ```bash
      yc resource-manager folder add-access-binding <folder_ID> \
        --role functions.admin \
        --subject serviceAccount:<service_account_ID>
      ```

      Result:

      ```bash
      done (3s)
      effective_deltas:
        - action: ADD
          access_binding:
            role_id: functions.admin
            subject:
              id: ajehb3tcdfa1********
              type: serviceAccount
      ```

- API {#api}

  To create a service account, use the [create](../../iam/api-ref/ServiceAccount/create.md) REST API method for the [ServiceAccount](../../iam/api-ref/ServiceAccount/index.md) resource or the [ServiceAccountService/Create](../../iam/api-ref/grpc/ServiceAccount/create.md) gRPC API call.

  To assign the `functions.admin` [role](../../functions/security/index.md#functions-admin) for a folder to a service account, use the [setAccessBindings](../../iam/api-ref/ServiceAccount/setAccessBindings.md) method for the [ServiceAccount](../../iam/api-ref/ServiceAccount/index.md) resource or the [ServiceAccountService/SetAccessBindings](../../iam/api-ref/grpc/ServiceAccount/setAccessBindings.md) gRPC API call.

{% endlist %}

## Create a repository {#repository}

The repository will be created from the [yc-cloud-functions-template]({{ link-src-main }}/sourcecraft/yc-cloud-functions-template). This repository will store function code examples for different programming languages and frameworks, as well as CI/CD process settings.

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. Open the [service home page]({{ link-src-main }}).
  1. {% include [open-create-repo](../../_includes/sourcecraft/open-create-repo.md) %}
  1. Go to the ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.repoCreate.title_create-blank_2CxnQ }}** tab.
  1. Under **{{ ui-key.sourcecraft.repoCreate.title_new-repo-details_riAaE }}**:
      * In the **{{ ui-key.sourcecraft.repoCreate.title_owner-field_7gbCn }}** field, select the [organization]({{ link-src-docs }}/sourcecraft/concepts/#org) in which you created the {{ yandex-cloud }} service account.
      * In the **{{ ui-key.sourcecraft.repoCreate.title_repo-field_p5MD3 }}** field, specify a name for the repository.

        The name must be unique within the organization and can include the following [ASCII characters](https://en.wikipedia.org/wiki/ASCII): lowercase and uppercase Latin letters, numbers, commas, hyphens, and underscores.

        The repository’s address is displayed below its name.

      * Optionally, in the **{{ ui-key.sourcecraft.repoSettings.field_description_1274t }}** field, enter a description for the repository.

  1. Under **{{ ui-key.sourcecraft.repoCreate.section_template_vc5Jc }}**, click **{{ ui-key.sourcecraft.repoCreate.button_browse-templates_bP3xB }}**. On the **{{ ui-key.sourcecraft.repoCreate.title_system-templates_8rLGu }}** tab, select [yc-cloud-functions-template]({{ link-src-main }}/sourcecraft/yc-cloud-functions-template) and click **{{ ui-key.sourcecraft.repo.button_use-template_ttBnP }}**.

      To view the template contents, click **{{ ui-key.sourcecraft.repoCreate.button_preview-template_2WJAq }}**.

      The template contains:

      * [.sourcecraft/ci.yaml]({{ link-src-main }}/sourcecraft/yc-cloud-functions-template/browse/.sourcecraft/ci.yaml) file with a pre-installed configuration of a CI/CD process you can run [manually]({{ link-src-docs }}/sourcecraft/operations/run-workflow-manually) to publish your function to a specific [runtime](../../functions/concepts/runtime/index.md#runtimes) or automatically for the `nodejs22` runtime when creating a commit to the repository main branch.
      * Directories with function code examples for different programming languages and frameworks.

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
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_basic_wmaiy }}**, enter `functions-deploy` in the **{{ ui-key.sourcecraft.serviceConnections.field_name_sYZ26 }}** field.
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_scope_9gXcu }}**, select the repository you created earlier.
  1. Under **{{ ui-key.sourcecraft.serviceConnections.section_cloud-settings_tDMfn }}**, select:

      * The folder where you assigned the role to the service account.
      * The `functions-cicd-sa` service account.

        {% include [service-connection-synchronization](../../_includes/sourcecraft/service-connection-synchronization.md) %}

  1. Click **{{ ui-key.sourcecraft.serviceConnections.button_create-connection_uyK29 }}**.

{% endlist %}

{% include [service-connection-details](../../_includes/sourcecraft/service-connection-details.md) %}

{% include [service-connection-repository-level](../../_includes/sourcecraft/service-connection-repository-level.md) %}

## Edit the CI/CD configuration {#push-changes}

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. {% include [select-organization](../../_includes/sourcecraft/select-organization.md) %}
  1. In the left-hand panel, select ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.lib.repositories_vLJYc }}**.
  1. Select the repository you created earlier.
  1. On the repository page, go to ![image](../../_assets/console-icons/code.svg) **{{ ui-key.sourcecraft.repo.code_raqgr }}** → ![image](../../_assets/console-icons/code-trunk.svg) **{{ ui-key.sourcecraft.repo.branches_pLA5W }}**.
  1. Select the branch labeled **{{ ui-key.sourcecraft.repo.default-branch-label_dCMkT }}**. The template triggers the workflow automatically on pushes to `main` and `master`.
  1. Open `.sourcecraft/ci.yaml`.
  1. In the top-right corner, click ![image](../../_assets/console-icons/pencil.svg) **{{ ui-key.sourcecraft.repo.action_edit_ahQT7 }}**.
  1. In `tokens.SERVICE_CONNECTION_WITH_TOKEN`, change `service_connection` from `default-service-connection` to `functions-deploy`, the name of the [service connection you created](#create-service-connection).

      If your default branch has a name other than `main` or `master`, add its name to the `filter.branches` list under `on.push`.

  1. In the `deploy-nodejs-function` [workflow]({{ link-src-docs }}/sourcecraft/concepts/ci-cd#workflows), check the function settings:

      * `YC_FUNCTION_NAME`: Function name, e.g., `test-function-nodejs`.
      * `YC_FUNCTION_RUNTIME`: [Runtime](../../functions/concepts/runtime/index.md#runtimes), e.g., `nodejs22`.
      * `YC_FUNCTION_ENTRYPOINT`: Function entry point, e.g., `index.handler`. Specify it based on your runtime as described in [this guide](../../functions/quickstart/create-function/index.md).
      * `SOURCE_PATH`: Repository path to the function code, e.g., `./nodejs`.

      You can also specify more settings:

      * `ENVIRONMENT`: Environment variables for the function, e.g., `MY_ENV=SOURCECRAFT`. This is an equivalent of the `--environment` parameter in the [yc serverless function version create](../../cli/cli-ref/serverless/cli-ref/function/version/create.md) {{ yandex-cloud }} CLI command.
      * `PUBLIC`: This setting makes the function publicly available when takes the `true` value. This is an equivalent of the [yc serverless function allow-unauthenticated-invoke](../../cli/cli-ref/serverless/cli-ref/function/allow-unauthenticated-invoke.md) {{ yandex-cloud }} CLI command.

  1. In the top-right corner, click **{{ ui-key.sourcecraft.repo.action_commit_brj4B }}**.
  1. Make a commit:

      1. In the **{{ ui-key.sourcecraft.repo.field_commit-message_sfUsG }}** field, describe your changes.
      1. Under **{{ ui-key.sourcecraft.repo.field_commit-branch_d1Mzi }}**, select **{{ ui-key.sourcecraft.repo.field_text_commit-directly-to-the-branch_mBfk8 }}** `<branch_name>`. Make sure this is the branch where you opened the file.
      1. If **{{ ui-key.sourcecraft.repo.field_after-commit-action_mKjo4 }}** is available, select **{{ ui-key.sourcecraft.repo.option_just-commit_to5sC }}**.
      1. Click **{{ ui-key.sourcecraft.repo.button_commit_si86H }}**.

{% endlist %}

After saving the changes, `deploy-nodejs-function` will start.

Similarly, you can edit the function code in `nodejs/index.js`. This will also trigger the workflow for publishing the new function version.

{% note tip %}

The example below shows how to automatically run a workflow for the `nodejs22` runtime. For other runtimes, use [manual]({{ link-src-docs }}/sourcecraft/operations/run-workflow-manually) run or edit the `on` section in `.sourcecraft/ci.yaml`.

{% cut "Example of automatic run for Python 3.12" %}

```yaml
on:
  push:
    - workflows: [deploy-python-function] 
      filter: 
        branches: ["master", "main"]
```

{% endcut %}

{% endnote %}

To deploy a function from {{ sf-name }} in CI/CD configuration, use `yc-function`, a ready-made {{ src-name }} [cube]({{ link-src-docs }}/sourcecraft/concepts/ci-cd#cubes) suitable for common use cases.

For more complex {{ sf-name }} deployment where you need all the [{{ yandex-cloud }} CLI](../../cli/cli-ref/serverless/cli-ref/function/index.md) capabilities, you can use the `yc-iam` and `yc-cli` cubes.

{% cut "Examples of CI/CD configuration with ready-made yc-iam and yc-cli cubes" %}

```yaml
on:
  push:
    - workflows: [cicd]
      filter:
        branches: ["master", "main"]

tokens:
  # Token name (can be any).
  <token_name>:
    service_connection: functions-deploy
    # Requested access scope:
    # org: All repositories
    # repo: Specific repository
    # ref: Branch or tag
    scope: repo

workflows:
  cicd:
    tasks:
      - name: deploy-latest
        env:
          SOURCE_PATH: "./nodejs"
          YC_FUNCTION_NAME: "test-function-nodejs"
          YC_FUNCTION_RUNTIME: "nodejs22"
          YC_FUNCTION_ENTRYPOINT: "index.handler"
          # The cube exchanges the {{ src-name }} token for the {{ yandex-cloud }} IAM token
          # and saves it to the IAM_TOKEN variable within the outputs section.
        cubes:
          - name: get-iam-token
            env:
              ID_TOKEN: ${{ tokens.<token_name>.id_token}}
              YC_SA_ID: ${{ tokens.<token_name>.service_account_id }}
            image: {{ registry }}/sourcecraft/yc-iam:latest

          # The cube with pre-installed {{ yandex-cloud }} CLI retrieves 
          # the IAM_TOKEN variable from outputs and uses it to check if there is a function from {{ sf-name }}
          # with a certain name; if that function does not exist, the cube creates it.
          - name: check-and-create-function
            env:
              # In the outputs section, insert the name of the IAM token cube,
              # e.g., get-iam-token.
              YC_IAM_TOKEN: ${{ cubes.<IAM_token_cube_name>.outputs.IAM_TOKEN }}
              YC_FOLDER_ID: ${{ tokens.<token_name>.folder_id }}
            image:
              name: {{ registry }}/sourcecraft/yc-cli:latest
              entrypoint: ""
            script:
              - |
                yc config set folder-id $YC_FOLDER_ID
                echo "Checking if function exists..."
                if ! yc serverless function get --name=$YC_FUNCTION_NAME; then
                  echo "Function does not exist. Creating new function..."
                  yc serverless function create --name=$YC_FUNCTION_NAME
                else
                  echo "Function already exists. Proceeding to version deployment..."
                fi

          # The cube with pre-installed {{ yandex-cloud }} CLI retrieves 
          # the IAM_TOKEN variable from outputs and uses it to create a new version of the function from {{ sf-name }}.
          - name: deploy-function-version
            env:
              # In the outputs section, insert the name of the IAM token cube,
              # e.g., get-iam-token.
              YC_IAM_TOKEN: ${{ cubes.<IAM_token_cube_name>.outputs.IAM_TOKEN }}
              YC_FOLDER_ID: ${{ tokens.<token_name>.folder_id }}
            image:
              name: {{ registry }}/sourcecraft/yc-cli:latest
              entrypoint: ""
            script:
              - mkdir -p ./tmp
              - cp "$SOURCE_PATH"/*.js* ./tmp
              - echo "Deploying new function version..."
              - |
                yc config set folder-id $YC_FOLDER_ID
                yc serverless function version create \
                  --function-name=$YC_FUNCTION_NAME \
                  --runtime $YC_FUNCTION_RUNTIME \
                  --entrypoint $YC_FUNCTION_ENTRYPOINT \
                  --execution-timeout 5s \
                  --source-path ./tmp
```

{% endcut %}

## Test CI/CD pipeline execution {#check-ci-cd}

{% list tabs group=instructions %}

- {{ src-name }} UI {#src}

  1. {% include [select-organization](../../_includes/sourcecraft/select-organization.md) %}
  1. In the left-hand panel, select ![image](../../_assets/console-icons/archive.svg) **{{ ui-key.sourcecraft.lib.repositories_vLJYc }}**.
  1. Select the repository you created earlier.
  1. On the repository page, go to ![image](../../_assets/console-icons/terminal-line.svg) **{{ ui-key.sourcecraft.repo.title_navigation-automations_qSpsZ }}** → ![image](../../_assets/console-icons/arrows-3-rotate-right.svg) **{{ ui-key.sourcecraft.repo.action_cicd_4jypo }}**.
  1. In the automation executions list, you will see a new execution with the ![image](../../_assets/console-icons/circle.svg) **{{ ui-key.sourcecraft.cicd.value_status-created_9AAET }}** status. Wait for the status to change to ![image](../../_assets/console-icons/circle-check.svg) **{{ ui-key.sourcecraft.cicd.value_succeeded_3Dd8C }}**.

{% endlist %}

## Check that the function was created {#check-function}

Make sure in {{ sf-name }} there is now a function with the name you specified in `.sourcecraft/ci.yaml`, e.g., `test-function-nodejs`.

{% list tabs group=instructions %}

- Management console {#console}

  1. In the [management console]({{ link-console-main }}), select the folder where you created the service account.
  1. [Navigate]({{ link-console-main }}/link/functions) to **{{ ui-key.yacloud.iam.folder.dashboard.label_serverless-functions }}**.
  1. The list should now contain `test-function-nodejs`. Select it.
  1. Under **{{ ui-key.yacloud.serverless-functions.item.overview.label_title-history }}**, you should now see the function's version with the same timestamp as the [CI/CD process execution](#check-ci-cd).
  1. Navigate to the **{{ ui-key.yacloud.serverless-functions.item.switch_editor }}** tab.
  1. In the code editor, `index.js` should now feature this code:

      ```javascript
      // Example Node.js function handler
          export const handler = async function (event, context) {
              // Log the incoming event for debugging
              console.log('Received event:', event);

              // Access request body (if it's a POST request)
              const requestBody = event.body ? JSON.parse(event.body) : {};

              // Access query parameters
              const name = event.queryStringParameters ? event.queryStringParameters.name : 'World';

              return {
                  statusCode: 200,
                  headers: {
                      'Content-Type': 'application/json',
                  },
                  body: JSON.stringify({
                      message: `Hello, ${name}! Your request body was:`,
                      data: requestBody,
                  }),
              };
          };
      ```

- CLI {#cli}

  1. List the functions in the folder you selected when [creating the service connection](#create-service-connection):

      ```bash
      yc serverless function list --folder-id <folder_id>
      ```

      Result:

      ```text
      +----------------------+----------------------+----------------------+--------+
      |          ID          |         NAME         |      FOLDER ID       | STATUS |
      +----------------------+----------------------+----------------------+--------+
      | b097d9ous3ge******** | test-function-nodejs | b1g86q4m5vej******** | ACTIVE |
      +----------------------+----------------------+----------------------+--------+
      ```

      The command output should now contain the `test-function-nodejs` function.

  1. Get a list of versions of the `test-function-nodejs` function:

      ```bash
      yc serverless function version list --function-id <function_ID>
      ```

      Result:

      ```text
      +----------------------+----------------------+----------+---------------+---------+---------------------+
      |          ID          |     FUNCTION ID      | RUNTIME  |  ENTRYPOINT   |  TAGS   |     CREATED AT      |
      +----------------------+----------------------+----------+---------------+---------+---------------------+
      | b097d9ousd36******** | b097d9ous3ge******** | nodejs22 | index.handler | $latest | 2025-05-28 05:05:12 |
      +----------------------+----------------------+----------+---------------+---------+---------------------+
      ```

      The command output should now contain the function's version with the same timestamp as the [CI/CD process execution](#check-ci-cd).

- API {#api}

  To get a list of functions, use the [list](../../functions/functions/api-ref/Function/list.md) REST API method for the [Function](../../functions/functions/api-ref/Function/index.md) resource or the [FunctionsService/List](../../functions/functions/api-ref/grpc/Function/list.md) gRPC API call.

  The list should now feature the `test-function-nodejs` function.

  To get a list of function versions, use the [listVersions](../../functions/functions/api-ref/Function/listVersions.md) REST API method for the [Function](../../functions/functions/api-ref/Function/index.md) resource or the [FunctionsService/ListVersions](../../functions/functions/api-ref/grpc/Function/listVersions.md) gRPC API call.

  The list should now contain a new version of the function with the same timestamp as the [CI/CD process execution](#check-ci-cd).

{% endlist %}

## Delete the resources you created {#clear-out}

If you no longer need the resources you created, delete them:

1. [Delete the function](../../functions/operations/function/function-delete.md).
1. [Delete the service account](../../iam/operations/sa/delete.md).

## Useful links {#see-also}

* [Setting up CI/CD to deploy an application to {{ serverless-containers-full-name }} using GitHub Actions]({{ link-src-docs }}/sourcecraft/tutorials/ci-cd-sourcecraft-github-actions)
* [Configuring a service connection to {{ yandex-cloud }}]({{ link-src-docs }}/sourcecraft/operations/service-connections) in {{ src-name }}
* [Integration with GitHub Actions in {{ src-name }}]({{ link-src-docs }}/sourcecraft/concepts/gh-actions)
* [yc-cloud-functions-template]({{ link-src-main }}/sourcecraft/yc-cloud-functions-template) repository in {{ src-name }}
* [yc-ci-cd-serverless]({{ link-src-main }}/sourcecraft/yc-ci-cd-serverless) repository in {{ src-name }}
