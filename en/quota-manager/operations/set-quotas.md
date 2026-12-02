---
title: How to change quotas
description: Follow this guide to request a quota change, as well as check the status of your request or cancel it.
alternate:
  - href: en/quota-manager/operations/set-quotas.md
    type: text/markdown
    title: Markdown version
---

# Changing quotas

Quotas can be increased upon request within the platform's technical limits.

{% include [request-quota-roles](../../_includes/quota-manager/request-quota-roles.md) %}

Interfaces for viewing and requesting quotas:

* [{{ cloud-center }}]({{ cloud-center-link }}/quotas): Link to the quota page for the last selected organization.
* [Management console]({{ link-console-quotas }}): Link to the quota page for the last selected cloud.
* [CLI](../../quota-manager/cli-ref/index.md) and [API](../../quota-manager/api-ref/authentication.md): Managing organization and cloud quotas. To manage quota update requests, contact [support]({{ link-console-support }}).

In most services, quotas apply at the cloud level. In {{ resmgr-name }}, {{ video-name }}, and some other services quotas apply at the organization level. {{ iam-short-name }} has quotas at both levels.

## Requesting quota updates {#request-quota-change}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [request-quota](../../_includes/quota-manager/request-quota.md) %}

- CLI {#cli}

  {% include [request-quota-cli](../../_includes/quota-manager/request-quota-cli.md) %}

- API {#api}

    To create a quota update request, use the [create](../api-ref/QuotaRequest/create.md) REST API method for the [QuotaRequest](../api-ref/QuotaRequest/) resource or the [QuotaRequestService/Create](../api-ref/grpc/QuotaRequest/create.md) gRPC API call.

{% endlist %}

You can also contact [support]({{ link-console-support }}) to request a quota increase; specify your cloud or organization, as well as the quotas and desired values.

You can view the default quotas in the relevant documentation:

* [Quota reference](../all-quotas.md).
* [Platform overview](../../overview/concepts/quotas-limits.md#quotas-limits-default) section.
* **Concepts > Quotas and Limits** page for each service.

There is no reset to default values in {{ quota-manager-name }}.

## Viewing the quota update request status and operations {#view-request-status}

Check the [request status and the change result for each quota](../concepts/index.md#quota-request-statuses):

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [view-request-status-console](../../_includes/quota-manager/view-request-status-console.md) %}

- CLI {#cli}

  1. View the list of quota update requests and find the status of your request.

     {% include [list-quota-requests-cli](../../_includes/quota-manager/list-quota-requests-cli.md) %}

     In each request, the `status` field contains the overall status. In the `quota_limits` list, each quota specifies `status` (the change status), `desired_limit` (the requested total value), and `approved_limit` (the approved value).

  1. See the list of operations with the request:

     {% include [list-oper-quota-request-cli](../../_includes/quota-manager/list-oper-quota-request-cli.md) %}

- API {#api}

    To view the quota update request status, use the [get](../api-ref/QuotaRequest/get.md) REST API method for the [QuotaRequest](../api-ref/QuotaRequest/) resource or the [QuotaRequestService/Get](../api-ref/grpc/QuotaRequest/get.md) gRPC API call.

    In the JSON response, the `status` field means the request status. In the `quotaLimits` list, each quota specifies `status` (the change status), `desiredLimit` (the requested total value), and `approvedLimit` (the approved value).

    To view quota update request operations, use the [listOperations](../api-ref/QuotaRequest/listOperations.md) REST API method for the [QuotaRequest](../api-ref/QuotaRequest/) resource or the [QuotaRequestService/ListOperations](../api-ref/grpc/QuotaRequest/listOperations.md) gRPC API call.

{% endlist %}

## Viewing a list of quota update requests {#list-quota-requests}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [list-quota-requests-console](../../_includes/quota-manager/list-quota-requests-console.md) %}

- CLI {#cli}

  {% include [list-quota-requests-cli](../../_includes/quota-manager/list-quota-requests-cli.md) %}

- API {#api}

    To view a list of quota update requests, use the [list](../api-ref/QuotaRequest/list.md) REST API method for the [QuotaRequest](../api-ref/QuotaRequest/) resource or the [QuotaRequestService/List](../api-ref/grpc/QuotaRequest/list.md) gRPC API call.

{% endlist %}

## Canceling a quota update request {#cancel-quota-request}

In the management console and {{ cloud-center }}, you can cancel a request having the **{{ ui-key.yacloud_components.Quota-manager.request_status_processing_6VM8E }}** (`PROCESSING`) status. You can cancel changes to individual quotas in a request via the CLI or API.

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  {% include [cancel-quota-request-console](../../_includes/quota-manager/cancel-quota-request-console.md) %}

- CLI {#cli}

  {% include [cancel-quota-requests-cli](../../_includes/quota-manager/cancel-quota-requests-cli.md) %}

- API {#api}

    To cancel a quota update request, use the [cancel](../api-ref/QuotaRequest/cancel.md) REST API method for the [QuotaRequest](../api-ref/QuotaRequest/) resource or the [QuotaRequestService/Cancel](../api-ref/grpc/QuotaRequest/cancel.md) gRPC API call.

    Provide the request ID. In the `quotaIds` field for the REST API or `quota_ids` for the gRPC API, specify the IDs of the quotas whose changes you want to cancel.

{% endlist %}
