```bash
yc quota-manager quota-limit list-services --resource-type resource-manager.cloud
```

The `--resource-type` parameter ([resource type](../../quota-manager/concepts/index.md#resources-types)) determines the scope at which quotas are viewed. For the organization level, specify `organization-manager.organization`.
