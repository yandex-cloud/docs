---
alternate:
  - href: en/iam/operations/sa/create.md
    type: text/markdown
    title: Markdown version
---
# Creating a service account

{% note warning %}

Creating service accounts may be prohibited by [access policies](../../concepts/access-control/access-policies.md) at the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder), [cloud](../../../resource-manager/concepts/resources-hierarchy.md#cloud), or [organization](../../../organization/concepts/organization.md) level.

{% endnote %}

Create a [service account](../../concepts/users/service-accounts.md) to manage resources under a different account.

To pause a service account without deleting it, [suspend](suspend-reactivate.md#suspend) it. A suspended account cannot be used until [reactivated](suspend-reactivate.md#reactivate).

You must have the `iam.serviceAccounts.admin` [role](../../../iam/security/#iam-serviceAccounts-admin) or higher for the [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder) to create a service account.

{% note info %}

A service account is created inside a [folder](../../../resource-manager/concepts/resources-hierarchy.md#folder). Once a service account has been created, you cannot change the folder.

{% include [sa-binding-roles](../../../_includes/iam/sa-binding-roles.md) %}

{% endnote %}

## Creating a service account {#create-sa}

{% list tabs group=instructions %}

- Management console {#console}

  {% include [create-sa-via-console-without-role](../../../_includes/iam/create-sa-via-console-without-role.md) %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. View the description of the command for creating a service account:

      ```bash
      yc iam service-account create --help
      ```

  1. Create a service account named `my-robot`:

      ```bash
      yc iam service-account create --name my-robot
      ```

      The naming requirements are as follows:

      {% include [name-format](../../../_includes/name-format.md) %}

- {{ TF }} {#tf}

  {% include [terraform-install](../../../_includes/terraform-install.md) %}

  1. In the configuration file, specify the properties of the resources you want to create:
    
     ```hcl
     resource "yandex_iam_service_account" "sa" {
       name        = "<service_account_name>"
       description = "<service_account_description>"
       folder_id   = "<folder_ID>"
     }
     ```

     * `name`: Service account name. This is a required parameter.
     * `description`: Service account description. This is an optional setting.
     * `folder_id`: [Folder ID](../../../resource-manager/operations/folder/get-id.md). This is an optional setting. It defaults to the value specified in the provider settings.

     For more on the properties of the `yandex_iam_service_account` resource in {{ TF }}, see [this provider guide]({{ tf-provider-resources-link }}/iam_service_account).
    
  1. Make sure the configuration files are correct.

     1. In the terminal, navigate to the directory where you created your configuration file.
     1. Run a check using this command:

        ```bash
        terraform plan
        ```

     If the configuration is correct, the terminal will display information about the service account. Otherwise, {{ TF }} will show any detected errors. 

  1. Deploy the cloud resources.

     1. If the configuration is correct, run this command:

        ```bash
        terraform apply
        ```

     1. Confirm creating the service account by typing `yes` in the terminal and pressing **Enter**.

        This will create the service account. You can check it using the [management console]({{ link-console-main }}) or this [CLI](../../../cli/quickstart.md) command:
        
        ```bash
        yc iam service-account list
        ```

- API {#api}

  To create a service account, use the [create](../../api-ref/ServiceAccount/create.md) REST API method for the [ServiceAccount](../../api-ref/ServiceAccount/index.md) resource or the [ServiceAccountService/Create](../../api-ref/grpc/ServiceAccount/create.md) gRPC API call.

{% endlist %}


## Examples {#examples}

### Adding a description when creating an access key {#add-description}

Create a service account and set its name and description as follows:

{% list tabs group=instructions %}

- CLI {#cli}

  ```bash
  yc iam service-account create --name my-robot \
    --description "this is my favorite service account"
  ```

- {{ TF }} {#tf}

  ```hcl
   resource "yandex_iam_service_account" "sa" {
     name        = "my-robot"
     description = "this is my favorite service account"
   }
  ```

- API {#api}

  ```bash
  curl \
    --request POST \
    --header 'Content-Type: application/json' \
    --header "Authorization: Bearer <IAM_token>" \
    --data '{
      "folderId": "b1gvmob95yys********",
      "name": "my-robot",
      "description": "this is my favorite service account"
    }' \
    https://iam.{{ api-host }}/iam/v1/serviceAccounts
  ```

{% endlist %}

### Setting your service account lifetime {#add-expires-at}

Create a service account with a limited lifetime. Once this lifetime expires, the system will automatically [suspend](../../concepts/users/service-accounts.md#sa-suspend) the account.

{% list tabs group=instructions %}

- CLI {#cli}

  ```bash
  yc iam service-account create --name my-robot \
    --expires-at 2026-12-02T15:04:05Z
  ```

  When setting the `--expires-at` parameter value, use the [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) format.

- API {#api}

  ```bash
  curl \
    --request POST \
    --header 'Content-Type: application/json' \
    --header "Authorization: Bearer <IAM_token>" \
    --data '{
      "folderId": "<folder_ID>",
      "name": "<service_account_name>",
      "expiresAt": "2026-12-02T15:04:05Z"
    }' \
    https://iam.{{ api-host }}/iam/v1/serviceAccounts
  ```

  When setting the `expiresAt` field value, use the [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) format.

{% endlist %}

#### Useful links {#see-also}

* [{#T}](list-get.md)
* [{#T}](assign-role-for-sa.md)
* [{#T}](set-access-bindings.md)
* [{#T}](suspend-reactivate.md)
* [{#T}](../../concepts/users/service-accounts.md#sa-key)
