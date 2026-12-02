```bash
yc quota-manager quota-request cancel --id <request_ID> --quota-id=<quota_ID>
```

Where:

* `--id`: Quota update request ID.
* `--quota-id`: Quota ID in the request. To specify multiple quotas, add multiple `--quota-id` parameters.
