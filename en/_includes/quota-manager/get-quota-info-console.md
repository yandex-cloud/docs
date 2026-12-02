1. Select a cloud in the [management console]({{ link-console-main }}) or an organization in [{{ cloud-center }}]({{ cloud-center-link }}).

1. In the left-hand panel, open ![image](../../_assets/console-icons/square-plus.svg) **{{ ui-key.yacloud.dashboard.label_quotas_gAtoT }}**.

1. On the **{{ ui-key.yacloud_org.center.quotas.tab_quotas }}** tab, enter the service name and the quota name or ID in the search bar.

1. Expand the service in question in one of the groups:

   * **{{ ui-key.yacloud_components.Quota-manager.label_quotas-with-usage_dWfzm }}**: Consumption of at least one quota is greater than zero.
   * **{{ ui-key.yacloud_components.Quota-manager.label_quotas-without-usage_nAfZB }}**: Consumption across all quotas is zero.

1. View the quota value in the **{{ ui-key.yacloud_components.Quota-manager.column_usage_jynXV }}** column:

   * Numbers mean [quota usage](*quota-usage) / [quota value](*quota-limit).
   * **{{ ui-key.yacloud_components.Quota-manager.label_quota-empty_vNSZR }}**: Quota value not set.

1. To only show services whose quotas are close to being used up, click **{{ ui-key.yacloud_components.Quota-manager.value_usage-status-almost-expired_9NhmR }}** above.

If quotas are close to being exhausted or have not been allocated, you can [request an update](../../quota-manager/operations/set-quotas.md#request-quota-change) on the same page.
