---
title: Examples of requests to {{ quota-manager-full-name }}
description: This article provides examples of {{ quota-manager-name }} API requests for quota management.
alternate:
  - href: en/quota-manager/requests-examples.md
    type: text/markdown
    title: Markdown version
---

# Examples of requests for quota management

{% include [preview-quota](../_includes/quota-manager/preview-quota.md) %}

To avoid quota exhaustion, monitor your resource consumption and proactively submit requests for quota increases. You can automate these actions using the {{ quota-manager-full-name }} CLI or API. Quotas do not guarantee that resources are available.

## Getting started {#before-you-begin}

To use the examples, prepare your selected interface and assign roles for the cloud or organization to which the quotas belong:

{% list tabs group=instructions %}

- CLI {#cli}

  1. {% include [cli-install](../_includes/cli-install.md) %}

      {% include [default-catalogue](../_includes/default-catalogue.md) %}

  1. Make sure the user or service account authenticated in the CLI profile has the appropriate [role](../iam/concepts/access-control/roles.md):

      {% include [before-begin-api-assign-roles](../_includes/quota-manager/before-begin-api-assign-roles.md) %}

- REST API {#api}

    1. Install [cURL](https://curl.haxx.se).
    1. [Create a service account](../iam/operations/sa/create.md) and [assign](../iam/operations/sa/assign-role-for-sa.md) it the appropriate [role](../iam/concepts/access-control/roles.md):

        {% include [before-begin-api-assign-roles](../_includes/quota-manager/before-begin-api-assign-roles.md) %}

    1. {% include [before-begin-api-get-iam-token](../_includes/quota-manager/before-begin-api-get-iam-token.md) %}
    1. Save the IAM token in the environment variable:

       ```bash
       export IAM_TOKEN=<IAM_token>
       ```

- gRPC API {#grpc-api}

    1. Install the [gRPCurl](https://github.com/fullstorydev/grpcurl) utility.
    1. [Create a service account](../iam/operations/sa/create.md) and [assign](../iam/operations/sa/assign-role-for-sa.md) it the appropriate [role](../iam/concepts/access-control/roles.md):

        {% include [before-begin-api-assign-roles](../_includes/quota-manager/before-begin-api-assign-roles.md) %}

    1. {% include [before-begin-api-get-iam-token](../_includes/quota-manager/before-begin-api-get-iam-token.md) %}
    1. Save the IAM token in the environment variable:

       ```bash
       export IAM_TOKEN=<IAM_token>
       ```

{% endlist %}

Below are examples of CLI and API requests and responses for quota management. Long responses are shown in abbreviated form. The examples use the following parameters:

{% list tabs group=instructions %}

- CLI {#cli}

  * `--quota-id`: Quota ID. The examples use the `iam.accessKeys.count` is the number of static access keys per cloud, an [{{ iam-name }} quota](../iam/concepts/limits.md).
  * `--resource-id`: Resource ID. The examples use a cloud ID. To run requests from the examples, specify your cloud [ID](../resource-manager/operations/cloud/get-id.md).
  * `--resource-type` ([resource type](concepts/index.md#resources-types)) determines the scope at which quotas are worked on. For the cloud level, specify `resource-manager.cloud`; for the organization level, specify `organization-manager.organization`.
  * `--filter`: Filter expression. You can filter requests only by status.
  * `<request_ID>`: ID of your quota update request.

- API {#api}

    * `${IAM_TOKEN?}`: The value of the environment variable containing the service account's [IAM token](../iam/operations/iam-token/create-for-sa.md).
    * `uuidgen -t`: Command for generating a request UUID to provide in the `X-Request-Id` header. Providing a UUID is optional, but it helps tracking a particular request in the system.
    * `quotaId` in the REST API or `quota_id` in the gRPC API: Quota ID. The examples use the `iam.accessKeys.count` ID representing the number of static access keys per cloud, an [{{ iam-name }} quota](../iam/concepts/limits.md).
    * `resource.id`: Resource ID. The examples use a cloud ID. To run requests from the examples, specify your cloud [ID](../resource-manager/operations/cloud/get-id.md).
    * `resource.type` ([resource type](concepts/index.md#resources-types)) determines the scope at which quotas are worked on. For the cloud level, specify `resource-manager.cloud`; for the organization level, specify `organization-manager.organization`.
    * `<request_ID>`: ID of your quota update request.

{% endlist %}

## Viewing quota ID {#get-quota-id}

You can look up a specific quota's ID in [{#T}](all-quotas.md).

## Viewing quota value and usage info {#get-quota-info}

To view the quota value and usage info:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  {% include [get-quota-info-cli](../_includes/quota-manager/get-quota-info-cli.md) %}

  {% include [get-quota-info-cli-output](../_includes/quota-manager/get-quota-info-cli-output.md) %}

- REST API {#api}

    Use the [get](api-ref/QuotaLimit/get.md) REST API method for the [QuotaLimit](api-ref/QuotaLimit/) resource.

    **Request example**

    {% include [get-quota-info](../_includes/quota-manager/get-quota-info.md) %}

    **Response example**

    {% include [get-quota-info-response-curl](../_includes/quota-manager/get-quota-info-response-curl.md) %}

- gRPC API {#grpc-api}

    Use the [QuotaLimitService/Get](api-ref/grpc/QuotaLimit/get.md) gRPC API call.

    **Request example**

    {% include [get-quota-info-grpc](../_includes/quota-manager/get-quota-info-grpc.md) %}

    **Response example**

    {% include [get-quota-info-response-grpc](../_includes/quota-manager/get-quota-info-response-grpc.md) %}

{% endlist %}

## Viewing value and usage info for all quotas of the service {#get-quota-service}

To view the values and usage info for all quotas of the service:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:
  
  {% include [get-quota-service-cli](../_includes/quota-manager/get-quota-service-cli.md) %}

  {% include [get-quota-service-cli-output](../_includes/quota-manager/get-quota-service-cli-output.md) %}

- REST API {#api}

    Use the [list](api-ref/QuotaLimit/list.md) REST API method for the [QuotaLimit](api-ref/QuotaLimit/) resource.

    **Request example**

    {% include [get-quota-service](../_includes/quota-manager/get-quota-service.md) %}

    **Response example**

    {% include [get-quota-service-response-curl](../_includes/quota-manager/get-quota-service-response-curl.md) %}

- gRPC API {#grpc-api}

    Use the [QuotaLimitService/List](api-ref/grpc/QuotaLimit/list.md) gRPC API call.

    **Request example**

    {% include [get-quota-service-grpc](../_includes/quota-manager/get-quota-service-grpc.md) %}

    **Response example**

    {% include [get-quota-service-response-grpc](../_includes/quota-manager/get-quota-service-response-grpc.md) %}

{% endlist %}

## Requesting quota updates {#request-quota-change}

To update quotas, submit a request specifying the resource ID and type, quota IDs, and target values. To increase a quota, the new value must be greater than the current one.

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  {% include [request-quota-change-cli](../_includes/quota-manager/request-quota-change-cli.md) %}

  {% include [request-quota-change-legend2](../_includes/quota-manager/request-quota-change-legend2.md) %}

  **Response example**

  {% include [request-quota-change-cli-response](../_includes/quota-manager/request-quota-change-cli-response.md) %}

  Each quota update request is reviewed separately. In the example, the `storage.buckets.count` update is rejected because the requested value is already set.

- REST API {#api}

    Use the [create](api-ref/QuotaRequest/create.md) REST API methods for the [QuotaRequest](api-ref/QuotaRequest/) resource.

    **Request example**

    {% include [request-quota-change](../_includes/quota-manager/request-quota-change.md) %}
  
    **Response example**

    {% include [request-quota-change-response-curl](../_includes/quota-manager/request-quota-change-response-curl.md) %}

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/Create](api-ref/grpc/QuotaRequest/create.md) gRPC API call.

    **Request example**

    {% include [request-quota-change-grpc](../_includes/quota-manager/request-quota-change-grpc.md) %}
  
    **Response example**

    {% include [request-quota-change-response-grpc](../_includes/quota-manager/request-quota-change-response-grpc.md) %}

{% endlist %}

## Viewing a list of quota update requests {#list-quota-requests}

To view the list of quota update requests:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  {% include [list-quota-requests-cli-example](../_includes/quota-manager/list-quota-requests-cli-example.md) %}

  **Response example**

  {% include [list-quota-requests-cli-response](../_includes/quota-manager/list-quota-requests-cli-response.md) %}

- REST API {#api}

    Use the [list](api-ref/QuotaRequest/list.md) REST API method for the [QuotaRequest](api-ref/QuotaRequest/) resource.

    **Request example**

    {% include [list-quota-requests](../_includes/quota-manager/list-quota-requests.md) %}

    **Response example**

    {% include [list-quota-requests-response-curl](../_includes/quota-manager/list-quota-requests-response-curl.md) %}

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/List](api-ref/grpc/QuotaRequest/list.md) gRPC API call.

    **Request example**

    {% include [list-quota-requests-grpc](../_includes/quota-manager/list-quota-requests-grpc.md) %}

    **Response example**

    {% include [list-quota-requests-response-grpc](../_includes/quota-manager/list-quota-requests-response-grpc.md) %}

{% endlist %}

## Viewing the status of a quota update request {#view-request-status}

To view the status of a quota update request:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  {% include [get-quota-request-cli-example](../_includes/quota-manager/get-quota-request-cli-example.md) %}

  **Response example**

  {% include [get-quota-request-cli-response](../_includes/quota-manager/get-quota-request-cli-response.md) %}

- REST API {#api}

    Use the [get](api-ref/QuotaRequest/get.md) REST API method for the [QuotaRequest](api-ref/QuotaRequest/) resource. Provide the quota update request ID.

    **Request example**

    {% include [list-quota-requests](../_includes/quota-manager/view-request-status.md) %}

    **Response example (request pending)**

    {% include [view-request-status-response-curl](../_includes/quota-manager/view-request-status-response-curl.md) %}

    **Response example (request canceled)**

    ```json
    {
      "resource": {
        "id": "b1gia87mbaom********",
        "type": "resource-manager.cloud"
      },
      "quotaLimits": [
        {
          "quotaId": "iam.accessKeys.count",
          "desiredLimit": 1001,
          "status": "CANCELED",
          "modifiedBy": "ajeol2afu1js********"
        }
      ],
      "id": "atd67f3m9k92********",
      "createdAt": "2025-09-01T11:48:31.847524Z",
      "status": "CANCELED",
      "createdBy": "ajeol2afu1js********"
    }
    ```

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/Get](api-ref/grpc/QuotaRequest/get.md) gRPC API call. Provide the quota update request ID.

    **Request example**

    {% include [view-request-status-grpc](../_includes/quota-manager/view-request-status-grpc.md) %}

    **Response example (request pending)**

    {% include [view-request-status-response-grpc](../_includes/quota-manager/view-request-status-response-grpc.md) %}

    **Response example (request canceled)**

    ```json
    {
      "id": "atd67f3m9k92********",
      "resource": {
        "id": "b1gia87mbaom********",
        "type": "resource-manager.cloud"
      },
      "createdAt": "2025-09-01T11:48:31.847524Z",
      "status": "CANCELED",
      "quotaLimits": [
        {
          "quotaId": "iam.accessKeys.count",
          "desiredLimit": 1001,
          "status": "CANCELED",
          "modifiedBy": "ajeol2afu1js********"
        }
      ],
      "createdBy": "ajeol2afu1js********"
    }
    ```

{% endlist %}

## Viewing a list of requests filtered by status {#filter-list-quota-requests}

To view a list of requests filtered by status:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  ```bash
  yc quota-manager quota-request list \
    --resource-type resource-manager.cloud \
    --resource-id <cloud_ID> \
    --filter "status in ('CANCELED','PENDING')"
  ```

  In our example, the filter selects `CANCELED` or `PENDING` requests.

  **Response example**

  ```text
  quota_requests:
    - id: atdusk8qi57o********
      resource:
        id: b1gia87mbaom********
        type: resource-manager.cloud
      created_at: "2025-09-15T15:13:46.928383Z"
      status: PENDING
      quota_limits:
        - quota_id: iam.accessKeys.count
          desired_limit: 1015
          status: PROCESSING
      created_by: ajeol2afu1js********
    - id: atdb761kojdb********
      resource:
        id: b1gia87mbaom********
        type: resource-manager.cloud
      created_at: "2025-09-01T19:40:03.838651Z"
      status: CANCELED
      quota_limits:
        - quota_id: iam.accessKeys.count
          desired_limit: 1040
          status: CANCELED
          modified_by: ajegtlf2q28a********
      created_by: ajegtlf2q28a********
    - id: atd2od8goloa********
      resource:
        id: b1gia87mbaom********
        type: resource-manager.cloud
      created_at: "2025-09-01T19:26:47.312728Z"
      status: CANCELED
      quota_limits:
        - quota_id: iam.accessKeys.count
          desired_limit: 1030
          status: CANCELED
          modified_by: ajegtlf2q28a********
      created_by: ajegtlf2q28a********
    ...
  ```

- REST API {#api}

    Use the [list](api-ref/QuotaRequest/list.md) REST API method for the [QuotaRequest](api-ref/QuotaRequest/) resource with the `filter` parameter. You can filter requests only by status.

    **Request example**

    {% include [filter-list-quota-requests](../_includes/quota-manager/filter-list-quota-requests.md) %}

    **Response example**
  
    ```json
    {
      "quotaRequests": [
        {
          "resource": {
            "id": "b1gia87mbaom********",
            "type": "resource-manager.cloud"
          },
          "quotaLimits": [
            {
              "quotaId": "iam.accessKeys.count",
              "desiredLimit": 1001,
              "status": "PROCESSING"
            }
          ],
          "id": "atdp0kd3799e********",
          "createdAt": "2025-09-01T08:46:28.091109Z",
          "status": "PENDING",
          "createdBy": "ajegtlf2q28a********"
        },
        {
          "resource": {
            "id": "b1gia87mbaom********",
            "type": "resource-manager.cloud"
          },
          "quotaLimits": [
            {
              "quotaId": "iam.accessKeys.count",
              "desiredLimit": 10000,
              "status": "CANCELED",
              "modifiedBy": "ajegtlf2q28a********"
            }
          ],
          "id": "atdg5kdelhfr********",
          "createdAt": "2025-08-25T15:30:03.773669Z",
          "status": "CANCELED",
          "createdBy": "ajegtlf2q28a********"
        }
      ]
    }
    ```

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/List](api-ref/grpc/QuotaRequest/list.md) gRPC API call with the `filter` parameter. You can filter requests only by status.

    **Request example**

    {% include [filter-list-quota-requests-grpc](../_includes/quota-manager/filter-list-quota-requests-grpc.md) %}

    **Response example**
  
    ```json
    {
      "quotaRequests": [
        {
          "id": "atdp0kd3799e********",
          "resource": {
            "id": "b1gia87mbaom********",
            "type": "resource-manager.cloud"
          },
          "createdAt": "2025-09-01T08:46:28.091109Z",
          "status": "PENDING",
          "quotaLimits": [
            {
              "quotaId": "iam.accessKeys.count",
              "desiredLimit": 1001,
              "status": "PROCESSING"
            }
          ],
          "createdBy": "ajegtlf2q28a********"
        },
        {
          "id": "atd9im7tcr89********",
          "resource": {
            "id": "b1gia87mbaom********",
            "type": "resource-manager.cloud"
          },
          "createdAt": "2025-09-01T17:24:01.580902Z",
          "status": "CANCELED",
          "quotaLimits": [
            {
              "quotaId": "iam.accessKeys.count",
              "desiredLimit": 10000,
              "status": "CANCELED",
              "modifiedBy": "ajegtlf2q28a********"
            }
          ],
          "createdBy": "ajegtlf2q28a********"
        }
      ]
    }
    ```

{% endlist %}

## Canceling a quota update request {#cancel-quota-request}

To cancel a quota update request:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  ```bash
  yc quota-manager quota-request cancel \
    --id <request_ID> \
    --quota-id iam.accessKeys.count
  ```

  **Response example**

  ```text
  id: atdusk8qi57o********
  resource:
    id: b1gia87mbaom********
    type: resource-manager.cloud
  created_at: "2025-09-15T15:13:46.928383Z"
  status: CANCELED
  quota_limits:
    - quota_id: iam.accessKeys.count
      desired_limit: 1015
      status: CANCELED
      modified_by: ajeol2afu1js********
  created_by: ajeol2afu1js********
  ```

- REST API {#api}

    Use the [cancel](api-ref/QuotaRequest/cancel.md) REST API method for the [QuotaRequest](api-ref/QuotaRequest/) resource. Provide the request ID and, in the `quotaIds` field, the IDs of the quotas whose update you want to cancel.

    **Request example**

    {% include [cancel-quota-request](../_includes/quota-manager/cancel-quota-request.md) %}

    **Response example**
  
    ```json
    {
      "done": false,
      "metadata": {
        "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CancelQuotaRequestMetadata",
        "quotaRequestId": "atdandtanku3********"
      },
      "id": "atdu5jt4dtve********",
      "description": "Cancel quota request",
      "createdAt": "2025-09-01T12:28:43.805955898Z",
      "createdBy": "ajeol2afu1js********",
      "modifiedAt": "2025-09-01T12:28:43.805955898Z"
    }
    ```

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/Cancel](api-ref/grpc/QuotaRequest/cancel.md) gRPC API call. Provide the request ID and, in the `quota_ids` field, the IDs of the quotas whose update you want to cancel.

    **Request example**

    {% include [cancel-quota-request-grpc](../_includes/quota-manager/cancel-quota-request-grpc.md) %}

    **Response example**
  
    ```json
    {
      "id": "atd6ervtiljj********",
      "description": "Cancel quota request",
      "createdAt": "2025-09-01T11:50:32.151491373Z",
      "createdBy": "ajeol2afu1js********",
      "modifiedAt": "2025-09-01T11:50:32.151491373Z",
      "metadata": {
        "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CancelQuotaRequestMetadata",
        "quotaRequestId": "atd67f3m9k92********"
      }
    }
    ```

{% endlist %}

## Viewing a list of operations for a quota update request {#list-operation-request}

To view a list of operations for a quota update request:

{% list tabs group=instructions %}

- CLI {#cli}

  Run this command:

  ```bash
  yc quota-manager quota-request list-operations \
    --id <request_ID>
  ```

  **Response example**

  ```text
  +----------------------+---------------------+----------------------+---------------------+--------+----------------------+
  |          ID          |     CREATED AT      |      CREATED BY      |     MODIFIED AT     | STATUS |     DESCRIPTION      |
  +----------------------+---------------------+----------------------+---------------------+--------+----------------------+
  | atds4r7oishc******** | 2025-09-15 15:23:07 | ajeol2afu1js******** | 2025-09-15 15:23:14 | DONE   | Cancel quota request |
  | atdg006longe******** | 2025-09-15 15:13:46 | ajeol2afu1js******** | 2025-09-15 15:14:01 | DONE   | Create quota request |
  +----------------------+---------------------+----------------------+---------------------+--------+----------------------+
  ```

- REST API {#api}

    Use the [listOperations](api-ref/QuotaRequest/listOperations.md) REST API method for the [QuotaRequest](api-ref/QuotaRequest/) resource. Provide the quota update request ID.

    **Request example**

    {% include [list-operation-request](../_includes/quota-manager/list-operation-request.md) %}

    **Response example**
  
    ```json
    {
      "operations": [
        {
          "done": true,
          "metadata": {
            "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CancelQuotaRequestMetadata",
            "quotaRequestId": "atd67f3m9k92********"
          },
          "response": {
            "@type": "type.googleapis.com/google.protobuf.Empty"
          },
          "id": "atd6ervtiljj********",
          "description": "Cancel quota request",
          "createdAt": "2025-09-01T11:50:32.151Z",
          "createdBy": "ajeol2afu1js********",
          "modifiedAt": "2025-09-01T11:50:41.792964295Z"
        },
        {
          "done": true,
          "metadata": {
            "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CreateQuotaRequestMetadata",
            "quotaRequestId": "atd67f3m9k92********"
          },
          "response": {
            "@type": "type.googleapis.com/google.protobuf.Empty"
          },
          "id": "atdb3g33v9a9********",
          "description": "Create quota request",
          "createdAt": "2025-09-01T11:48:31.880Z",
          "createdBy": "ajeol2afu1js********",
          "modifiedAt": "2025-09-01T11:48:47.971065163Z"
        }
      ]
    }
    ```

- gRPC API {#grpc-api}

    Use the [QuotaRequestService/ListOperations](api-ref/grpc/QuotaRequest/listOperations.md) gRPC API call. Provide the quota update request ID.

    **Request example**

    {% include [list-operation-request-grpc](../_includes/quota-manager/list-operation-request-grpc.md) %}

    **Response example**
  
    ```json
    {
      "operations": [
        {
          "id": "atd6ervtiljj********",
          "description": "Cancel quota request",
          "createdAt": "2025-09-01T11:50:32.151Z",
          "createdBy": "ajeol2afu1js********",
          "modifiedAt": "2025-09-01T11:50:41.792964295Z",
          "done": true,
          "metadata": {
            "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CancelQuotaRequestMetadata",
            "quotaRequestId": "atd67f3m9k92********"
          },
          "response": {
            "@type": "type.googleapis.com/google.protobuf.Empty"
          }
        },
        {
          "id": "atdb3g33v9a9********",
          "description": "Create quota request",
          "createdAt": "2025-09-01T11:48:31.880Z",
          "createdBy": "ajeol2afu1js********",
          "modifiedAt": "2025-09-01T11:48:47.971065163Z",
          "done": true,
          "metadata": {
            "@type": "type.googleapis.com/yandex.cloud.quotamanager.v1.CreateQuotaRequestMetadata",
            "quotaRequestId": "atd67f3m9k92********"
          },
          "response": {
            "@type": "type.googleapis.com/google.protobuf.Empty"
          }
        }
      ]
    }
    ```

{% endlist %}
