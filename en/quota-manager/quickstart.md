---
title: Getting started with {{ quota-manager-full-name }}
description: Follow this guide to view quotas for your services.
alternate:
  - href: en/quota-manager/quickstart.md
    type: text/markdown
    title: Markdown version
---

# Getting started with {{ quota-manager-full-name }}

{{ quota-manager-name }} allows you to manage quotas of your {{ yandex-cloud }} services using different interfaces.

**Quotas**: Resource usage limits. Quotas can be increased upon request within {{ yandex-cloud }}'s technical _limits_.

{% include [quota-level-access](../_includes/quota-manager/quota-level-access.md) %}

## Getting started {#before-you-begin}

Make sure the user or service account has the appropriate [role](../iam/concepts/access-control/roles.md) for the cloud or organization:

{% include [before-begin-api-assign-roles](../_includes/quota-manager/before-begin-api-assign-roles.md) %}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  No additional preparations are required.

- CLI {#cli}

  {% include [cli-install](../_includes/cli-install.md) %}

  {% include [default-catalogue](../_includes/default-catalogue.md) %}

- REST API {#api}

    1. Install [cURL](https://curl.haxx.se).
    1. [Create a service account](../iam/operations/sa/create.md) and [assign](../iam/operations/sa/assign-role-for-sa.md) it one of the roles listed above.
    1. {% include [before-begin-api-get-iam-token](../_includes/quota-manager/before-begin-api-get-iam-token.md) %}
    1. Save the IAM token you got in the environment variable:

       ```bash
       export IAM_TOKEN=<IAM_token>
       ```

- gRPC API {#grpc-api}

    1. Install the [gRPCurl](https://github.com/fullstorydev/grpcurl) utility.
    1. [Create a service account](../iam/operations/sa/create.md) and [assign](../iam/operations/sa/assign-role-for-sa.md) it one of the roles listed above.
    1. {% include [before-begin-api-get-iam-token](../_includes/quota-manager/before-begin-api-get-iam-token.md) %}
    1. Save the IAM token you got in the environment variable:

       ```bash
       export IAM_TOKEN=<IAM_token>
       ```

{% endlist %}

## Getting quota info {#get-quota-info}

Quotas apply at the cloud or organization level. If the level is unknown, look at both levels and find the required service.

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [get-quota-info-console](../_includes/quota-manager/get-quota-info-console.md) %}

- CLI {#cli}

  1. View the list of services with cloud-level quotas:

     {% include [list-quota-services-cli](../_includes/quota-manager/list-quota-services-cli.md) %}

  1. View the `iam.accessKeys.count` quota value and usage info:

     {% include [get-quota-info-cli](../_includes/quota-manager/get-quota-info-cli.md) %}

     Where:

     * `--resource-id`: [Cloud](../resource-manager/operations/cloud/get-id.md) or [organization](../organization/operations/organization-get-id.md) ID.
     * `--quota-id`: Quota ID from the [reference](all-quotas.md). In the example, ￼ is the number of static access keys in the cloud.
     * `--resource-type`: [Resource type](concepts/index.md#resources-types) that determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.

     {% include [get-quota-info-response-legend](../_includes/quota-manager/get-quota-info-response-legend.md) %}

- REST API {#api}

    1. Get the list of services with cloud-level quotas using the [listServices](api-ref/QuotaLimit/listServices.md) method:

       ```bash
       curl \
         --request GET \
         --header "Authorization: Bearer ${IAM_TOKEN?}" \
         'https://{{ api-host-quota-manager }}/quota-manager/v1/quotaLimits/services?resourceType=resource-manager.cloud'
       ```

       The `resourceType` parameter ([resource type](concepts/index.md#resources-types)) determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.

       If the response contains a non-empty `nextPageToken` field, provide its value in the `pageToken` parameter of the next request. Repeat your requests until you have retrieved all services.

    1. Get the `iam.accessKeys.count` quota value and usage info using the [get](api-ref/QuotaLimit/get.md) method for the [QuotaLimit](api-ref/QuotaLimit/index.md) resource:

       ```bash
       curl \
         --request GET \
         --header "Authorization: Bearer ${IAM_TOKEN?}" \
         'https://{{ api-host-quota-manager }}/quota-manager/v1/quotaLimits/iam.accessKeys.count?resource.id=<cloud_ID>&resource.type=resource-manager.cloud'
       ```

       Where:

       * `resource.id`: [Cloud](../resource-manager/operations/cloud/get-id.md) or [organization](../organization/operations/organization-get-id.md) ID.
       * `iam.accessKeys.count`: ID of the quota for the number of static access key in the cloud. For a different quota, use the ID from the [reference](all-quotas.md).
       * `resource.type`: [Resource type](concepts/index.md#resources-types) that determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.

       {% include [get-quota-info-response-legend](../_includes/quota-manager/get-quota-info-response-legend.md) %}

- gRPC API {#grpc-api}

    1. Get the list of services with cloud-level quotas using the [QuotaLimitService/ListServices](api-ref/grpc/QuotaLimit/listServices.md) method:

       ```bash
       grpcurl \
         -H "Authorization: Bearer ${IAM_TOKEN?}" \
         -d '{"resource_type": "resource-manager.cloud"}' \
         {{ api-host-quota-manager }}:443 yandex.cloud.quotamanager.v1.QuotaLimitService/ListServices
       ```

       The `resource_type` field ([resource type](concepts/index.md#resources-types)) determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.

       If the response contains a non-empty `nextPageToken` field, provide its value in the `page_token` field of the next request. Repeat your requests until you have retrieved all services.

    1. Get the `iam.accessKeys.count` quota value and usage info using the [QuotaLimitService/Get](api-ref/grpc/QuotaLimit/get.md) method:

       ```bash
       grpcurl \
         -H "Authorization: Bearer ${IAM_TOKEN?}" \
         -d '{"resource": {"id": "<cloud_ID>", "type": "resource-manager.cloud"}, "quota_id": "iam.accessKeys.count"}' \
         {{ api-host-quota-manager }}:443 yandex.cloud.quotamanager.v1.QuotaLimitService/Get
       ```

       Where:

       * `resource.id`: [Cloud](../resource-manager/operations/cloud/get-id.md) or [organization](../organization/operations/organization-get-id.md) ID.
       * `quota_id`: Quota ID from the [reference](all-quotas.md). In the example, `iam.accessKeys.count` is the number of static access keys in the cloud.
       * `resource.type`: [Resource type](concepts/index.md#resources-types) that determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.

       {% include [get-quota-info-response-legend](../_includes/quota-manager/get-quota-info-response-legend.md) %}

{% endlist %}

## Requesting quota changes {#request-quota-change}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [request-quota](../_includes/quota-manager/request-quota.md) %}

- CLI {#cli}

  1. Create a quota update request:

     ```bash
     yc quota-manager quota-request create \
       --resource-id <cloud_ID> \
       --resource-type resource-manager.cloud \
       --desired-limit quota-id=iam.accessKeys.count,value=1001
     ```

     In the example, a new value for the `1001` quota is requested. You can replace it with another one.

     Save the value of the `id` field from the response, which is the request ID.

  1. Check the request status:

     ```bash
     yc quota-manager quota-request get \
       --id <request_ID>
     ```

     In the response, the `status` field shows the request status. The result of updating each quota is provided in the `quota_limits` list.

  {% include [quota-request-review](../_includes/quota-manager/quota-request-review.md) %}

- REST API {#api}

    1. Create a request using the [create](api-ref/QuotaRequest/create.md) method for the [QuotaRequest](api-ref/QuotaRequest/index.md) resource:

       ```bash
       curl \
         --request POST \
         --header "Authorization: Bearer ${IAM_TOKEN?}" \
         --header "Content-Type: application/json" \
         --data '{"resource": {"id": "<cloud_ID>", "type": "resource-manager.cloud"}, "desiredQuotaLimits": [{"quotaId": "iam.accessKeys.count", "desiredLimit": "1001"}]}' \
         'https://{{ api-host-quota-manager }}/quota-manager/v1/quotaRequests'
       ```

       In the example, the final value of the `1001` quota is requested. Replace it with the required value.

       Save the value of the `id` field from the response, which is the request ID. The `id` and `done` fields relate to the request creation operation, not to its review.

    1. Check the request status using the [get](api-ref/QuotaRequest/get.md) method:

       ```bash
       curl \
         --request GET \
         --header "Authorization: Bearer ${IAM_TOKEN?}" \
         'https://{{ api-host-quota-manager }}/quota-manager/v1/quotaRequests/<request_ID>'
       ```

       In the response, the `status` field shows the request status. The result of updating each quota is provided in the `quotaLimits` list.

    {% include [quota-request-review](../_includes/quota-manager/quota-request-review.md) %}

- gRPC API {#grpc-api}

    1. Create a request using the [QuotaRequestService/Create](api-ref/grpc/QuotaRequest/create.md) method:

       ```bash
       grpcurl \
         -H "Authorization: Bearer ${IAM_TOKEN?}" \
         -d '{"resource": {"id": "<cloud_ID>", "type": "resource-manager.cloud"}, "desired_quota_limits": [{"quota_id": "iam.accessKeys.count", "desired_limit": "1001"}]}' \
         {{ api-host-quota-manager }}:443 yandex.cloud.quotamanager.v1.QuotaRequestService/Create
       ```

       In the example, the final value of the `1001` quota is requested. Replace it with the required value.

       Save the value of the `id` field from the response, which is the request ID. The `id` and `done` fields relate to the request creation operation, not to its review.

    1. Check the request status using the [QuotaRequestService/Get](api-ref/grpc/QuotaRequest/get.md) method:

       ```bash
       grpcurl \
         -H "Authorization: Bearer ${IAM_TOKEN?}" \
         -d '{"quota_request_id": "<request_ID>"}' \
         {{ api-host-quota-manager }}:443 yandex.cloud.quotamanager.v1.QuotaRequestService/Get
       ```

       In the response, the `status` field shows the request status. The result of updating each quota is provided in the `quotaLimits` list.

    {% include [quota-request-review](../_includes/quota-manager/quota-request-review.md) %}

{% endlist %}

You can also contact [support]({{ link-console-support }}) to request a quota increase; specify your cloud or organization, as well as the quotas and desired values.

[*quota-usage]: {% include notitle [quota-usage](../_popups/quota-manager/quotas.md#quota-usage) %}

[*quota-limit]: {% include notitle [quota-limit](../_popups/quota-manager/quotas.md#quota-limit) %}
