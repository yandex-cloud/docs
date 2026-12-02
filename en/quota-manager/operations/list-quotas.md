---
title: How to view the list of services and quotas
alternate:
  - href: en/quota-manager/operations/list-quotas.md
    type: text/markdown
    title: Markdown version
---

# Viewing the list of services and quotas

{% include [get-quota-roles](../../_includes/quota-manager/get-quota-roles.md) %}

{% include [quota-level-access](../../_includes/quota-manager/quota-level-access.md) %}

## Viewing the list of services that have available quotas {#list-services}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  1. Select a cloud in the [management console]({{ link-console-main }}) or an organization in [{{ cloud-center }}]({{ cloud-center-link }}).

  1. In the left-hand panel, open ![image](../../_assets/console-icons/square-plus.svg) **{{ ui-key.yacloud.dashboard.label_quotas_gAtoT }}**.

     The **{{ ui-key.yacloud_org.center.quotas.tab_quotas }}** tab has two types of services:

     * **{{ ui-key.yacloud_components.Quota-manager.label_quotas-with-usage_dWfzm }}**: Consumption of at least one quota is greater than zero.
     * **{{ ui-key.yacloud_components.Quota-manager.label_quotas-without-usage_nAfZB }}**: Consumption across all quotas is zero.

  1. To only show quotas that are close to being used up, click **{{ ui-key.yacloud_components.Quota-manager.value_usage-status-almost-expired_9NhmR }}** at the top right. To clear filters, click **{{ ui-key.yacloud_components.Quota-manager.value_status-all_uAiLf }}**.
  
  You can also [request a quota increase](set-quotas.md) on this same page.

- CLI {#cli}

  {% include [cli-install](../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../_includes/default-catalogue.md) %}

  View the list of services with cloud-level quotas:

  {% include [list-quota-services-cli](../../_includes/quota-manager/list-quota-services-cli.md) %}

- API {#api}

    To get the list of services, use the [listServices](../api-ref/QuotaLimit/listServices.md) REST API method for the [QuotaLimit](../api-ref/QuotaLimit/) resource or the [QuotaLimitService/ListServices](../api-ref/grpc/QuotaLimit/listServices.md) gRPC API call.

{% endlist %}

## Viewing the list of service quotas {#list-service-quotas}

{% list tabs group=instructions %}

- Management console or {{ cloud-center }} {#console}

  1. Select a cloud in the [management console]({{ link-console-main }}) or an organization in [{{ cloud-center }}]({{ cloud-center-link }}).

  1. In the left-hand panel, open ![image](../../_assets/console-icons/square-plus.svg) **{{ ui-key.yacloud.dashboard.label_quotas_gAtoT }}**.

  1. On the **{{ ui-key.yacloud_org.center.quotas.tab_quotas }}** tab, enter the service name and the quota name or ID in the search bar.

  1. In the **{{ ui-key.yacloud_components.Quota-manager.label_quotas-with-usage_dWfzm }}** or **{{ ui-key.yacloud_components.Quota-manager.label_quotas-without-usage_nAfZB }}** group, expand the appropriate section.

- CLI {#cli}

  Run this command:

  ```bash
  yc quota-manager quota-limit list \
    --service=<service_ID> \
    --resource-type=<resource_type> \
    --resource-id=<resource_ID>
  ```

  Where:

  * `--service`: Service ID you got when [viewing the list of services](#list-services).
  * `--resource-id`: Cloud or organization ([resource](../../resource-manager/concepts/resources-hierarchy.md)) ID.
  * `--resource-type`: [Resource type](../../quota-manager/concepts/index.md#resources-types) that determines the scope at which quotas are viewed. For the cloud level, specify `resource-manager.cloud`; for the organization level, specify `organization-manager.organization`.


  Here is an example:

  ```bash
  yc quota-manager quota-limit list \
    --service=compute \
    --resource-type=resource-manager.cloud \
    --resource-id=b1gia87mbaom********
  ```

  This returns a list of {{ compute-name }} quotas in the `b1gia87mbaom********` cloud. Here is a part of the response:

  ```text
  resource:
    id: b1gia87mbaom********
    type: resource-manager.cloud
  quota_limits:
    - quota_id: compute.dedicatedHosts.count
      limit: 1
      usage: 0
    - quota_id: compute.diskPlacementGroups.count
      limit: 5
      usage: 1
    - quota_id: compute.diskPools.count
      limit: 0
      usage: 0
    - quota_id: compute.disks.count
      limit: 64
      usage: 30
    - quota_id: compute.filesystems.count
      limit: 100
      usage: 1
    - quota_id: compute.hddDisks.size
      limit: 1116691496960
      usage: 464930209792
  ...
  ```

  Where:

  * `limit`: Quota value.
  * `usage`: Quota consumption.

- API {#api}

    To get the list of quotas for a specific service, use the [list](../api-ref/QuotaLimit/list.md) REST API method for the [QuotaLimit](../api-ref/QuotaLimit/) resource or the [QuotaLimitService/List](../api-ref/grpc/QuotaLimit/list.md) gRPC API call.

{% endlist %}
