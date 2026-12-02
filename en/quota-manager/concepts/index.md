---
title: '{{ quota-manager-name }} concepts'
description: In this article, you will learn about {{ quota-manager-name }} concepts.
alternate:
  - href: en/quota-manager/concepts/index.md
    type: text/markdown
    title: Markdown version
---

# Concepts {{ quota-manager-name }}

{% include [about-quota](../../_includes/quota-manager/about-quota.md) %}

If the quota for the number of virtual machines (VMs) is 20 and 12 VMs have been created, consumption is 12 and the remaining quota is eight VMs.

_Limits_: Technical restrictions determined by the {{ yandex-cloud }} architecture, hardware specifications, or external constraints. The limits cannot be changed upon request. Make sure to factor them in when designing your infrastructure.

![image](../../_assets/quota-manager/quotas-limits.svg)

## Quota allocation {#quotas-allocation}

When a cloud is created, quotas receive the default values listed [here](../all-quotas.md). Before deploying your infrastructure, check the actual values in {{ quota-manager-name }}. They may differ from the values in the reference.

There are no quotas for some resources. For these resources, the management console displays **{{ ui-key.yacloud.iam.cloud.quotas.label_quota-empty }}**.

Quotas can be increased upon request within the limits. Specify target total quota limit, wait for the request to be reviewed, and check the new value before deploying your resources.

After a quota is changed, there is no resetting it to the default. Quotas do not guarantee that resources are available.

Quotas without an ID in the reference are not available in {{ quota-manager-name }}. They are listed in the respective service guide in under **Quotas and limits**. Contact [support]({{ link-console-support }}) to increase them.

## Quota update request statuses {#quota-request-statuses}

A _quota update request_ can include several quotas. Two types of statuses are available such a request: the _request status_ shows the stage of request processing, and the _quota change status_, the result for an individual quota.

In the [management console]({{ link-console-quotas }}) and [{{ cloud-center }}]({{ cloud-center-link }}/quotas), you can find the statuses on the **{{ ui-key.yacloud_org.center.quotas.tab_history }}** tab.

In the CLI and API, the request status is specified in the `status` field, with the quota update statuses specified in the `status` field of each item of the `quota_limits` list (CLI) or `quotaLimits` list (API).

### Request statuses {#request-statuses}

#|
|| **Status in the CLI and API** | **Status in the UI** | **Description** ||
|| `PENDING` | **{{ ui-key.yacloud_components.Quota-manager.request_status_pending_sgzW4 }}** | The request has been created but is not yet being processed. ||
|| `PROCESSING` | **{{ ui-key.yacloud_components.Quota-manager.request_status_processing_6VM8E }}** | The requested quota updates are under review. You can [cancel your request](../operations/set-quotas.md#cancel-quota-request) in the management console or {{ cloud-center }}. ||
|| `PROCESSED` | **{{ ui-key.yacloud_components.Quota-manager.request_status_processed_uh3ua }}** | The review is complete. Check the decision for each quota: updates may be approved in full, partially, or rejected. ||
|| `CANCELED` | **{{ ui-key.yacloud_components.Quota-manager.request_status_canceled_jgYUT }}** | The user canceled the request; its review has been terminated. ||
|| `DELETING` | **{{ ui-key.yacloud_components.Quota-manager.request_status_deleting_qvJ7M }}** | Deletion of the request has started but has not yet completed. ||
|#

### Quota change statuses {#quota-change-statuses}

#|
|| **Status in the CLI and API** | **Status in the UI** | **Description** ||
|| `PENDING` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-pending_f94b3 }}** | The change for this quota is not yet being processed. ||
|| `PROCESSING` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-processing_x2Dmo }}** | No decision on the requested quota value has been made yet. ||
|| `APPROVED` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-approved_avgVY }}** | The requested quota value has been approved in full. ||
|| `PARTIAL_APPROVED` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-partial-approved_vFYkY }}** | An increase of the quota to a value lower than requested has been approved. Check the approved value. ||
|| `REJECTED` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-rejected_vNyUA }}** | The requested change will not be applied. ||
|| `CANCELED` | **{{ ui-key.yacloud_components.Quota-manager.status_quota-limit-canceled_ouNpH }}** | The change review for this quota has been terminated. ||
|#

### Requested and approved values {#requested-and-approved-values}

The following columns and fields are used for the values of each quota in the request:

#|
|| **Column in the UI** | **CLI field** | **API (JSON) field** | **Description** ||
|| **{{ ui-key.yacloud_components.Quota-manager.column_desired-value_q4nG5 }}** | `desired_limit` | `desiredLimit` | Target total quota limit specified in the request. ||
|| **{{ ui-key.yacloud_components.Quota-manager.column_new-value_tW31x }}** | `approved_limit` | `approvedLimit` | Total quota value approved upon review. ||
|#

In the CLI, these fields are in the `quota_limits` list, and in API JSON responses, in `quotaLimits`.

## Monitoring usage {#quotas-need}

To avoid quota exhaustion, monitor your resource consumption and proactively submit requests for quota increases. For automated checks, you can get quota values and usage via the CLI or API. Make the comparison with the selected threshold and implement the sending of notifications in your own monitoring system.

## Resource types {#resources-types}

In the CLI and API, the _resource type_ determines the _quota scope level_:

* `resource-manager.cloud`: Quotas at the [cloud](../../resource-manager/concepts/resources-hierarchy.md#cloud) level.
* `organization-manager.organization`: Quotas at the organization level.


To access a quota, you also need its ID, e.g., `dns.zones.count`, and the ID of the resource it applies to.

In most services, quotas apply at the cloud level, while in {{ resmgr-name }}, {{ video-name }}, and some others, at the organization level. {{ iam-short-name }} has quotas at both levels.

Quota shared by all the cloud's folders. Creating a new folder does not increase its value. Quotas are tracked separately for each cloud.


For some quotas, the scope is additionally limited to an [availability zone](../../compute/concepts/limits.md). For example, the `compute.instanceCores.count.ru-central1-d` ID refers to the vCPU quota in the `ru-central1-d` zone. When planning to move workloads between zones, check the remaining quota in the target zone.


## Use cases {#examples}

When expanding your infrastructure, check all related quotas. For example, for new VMs in {{ compute-name }}, factor in the quotas for the number of VMs, vCPUs, RAM, and the number and size of disks. For the full list of restrictions, see [{#T}](../../compute/concepts/limits.md).

When replacing resources, take temporary usage into account. If new VMs are created before the old ones are deleted, the quotas must allow both groups to be hosted simultaneously.

#### Useful links {#see-also}

How to work with quotas:

* [Viewing quota value and usage info](../operations/read-quotas.md).
* [Requesting a quota update and checking the request status](../operations/set-quotas.md).
* [Sample CLI and API requests](../requests-examples.md).
