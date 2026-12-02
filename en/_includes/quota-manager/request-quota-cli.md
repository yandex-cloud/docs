[View the quota ID](../../quota-manager/all-quotas.md) and create an update request:

```bash
yc quota-manager quota-request create \
  --resource-type <resource_type> \
  --resource-id <resource_ID> \
  --desired-limit quota-id=<quota_ID>,value=<new_quota_value>
```

Where:

* `--resource-type`: [Resource type](../../quota-manager/concepts/index.md#resources-types) that determines the scope at which quotas are changed. For the cloud level, specify `resource-manager.cloud`; for the organization level, specify `organization-manager.organization`.
* `--resource-id`: Resource (cloud or organization) ID.
* `--desired-limit`: Data for the quota update:
  * `quota-id`: Quota ID.
  * `value`: Target total quota limit.

You can specify multiple quotas in a single request. To do this, add several `--desired-limit` parameters.
