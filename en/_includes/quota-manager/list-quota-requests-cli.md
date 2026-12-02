```bash
yc quota-manager quota-request list \
  --resource-type <resource_type> \
  --resource-id <resource_ID> \
  --limit <number_of_requests>
```

Where:

* `--resource-type`: [Resource type](../../quota-manager/concepts/index.md#resources-types) that determines the scope at which quota update requests are viewed. For the cloud level, specify `resource-manager.cloud`; for the organization level, specify `organization-manager.organization`.
* `--resource-id`: Resource (cloud or organization) ID.
* `--limit`: Maximum number of requests in the output.
