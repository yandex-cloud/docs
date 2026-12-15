---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/billing/cli-ref/v1/single-report/export/
alternate:
  - href: ru/cli/cli-ref/billing/cli-ref/v1/single-report/export.md
    type: text/markdown
    title: Markdown version
---

# yc billing v1 single-report export

Generates a report for the requested period, using the selected format, aggregation and filters.
Requires the billing.accounts.getReport permission on the billing account.
Use [OperationService.Get](https://yandex.cloud/en/docs/api-design-guide/concepts/operation)
to retrieve the finished report.

#### Command Usage

Syntax:

`yc billing v1 single-report export <BILLING-ACCOUNT-ID>`

#### Flags

#|
||Flag | Description ||
|| `--billing-account-id` | `string`

Billing account ID (required) ||
|| `--start-date` | `time`

The begin of consumption period. Is rounded up to days (required) (RFC3339) ||
|| `--end-date` | `time`

End of the consumption period, rounded up to a day. (RFC3339) ||
|| `--include-subaccounts` | If true, include subaccounts data in the exported consumption report ||
|| `--report-type` | `enum`

The type of report to generate. If not specified, a full report without resources (EXPORT_REPORT_TYPE_FULL_WITHOUT_RESOURCES) is generated Possible Values: 'export-report-type-full-with-resources', 'export-report-type-full-without-resources', 'export-report-type-aggregated-by-ba', 'export-report-type-aggregated-by-cloud', 'export-report-type-aggregated-by-folder', 'export-report-type-aggregated-by-service', 'export-report-type-aggregated-by-sku', 'export-report-type-detailed-by-sku', 'export-report-type-detailed-by-resource' ||
|| `--format` | `enum`

The output format of the report file (CSV or XLSX). If not specified, CSV (EXPORT_FORMAT_TYPE_CSV) is used Possible Values: 'export-format-type-csv', 'export-format-type-xlsx' ||
|| `--cloud-ids` | `[]string`

Optional. List of cloud IDs to filter the data. If specified, only usage data from these clouds will be included in the report. If omitted, data from all clouds available to the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified cloud IDs). ||
|| `--folder-ids` | `[]string`

Optional. List of folder IDs to filter the data. If specified, only usage data from these folders will be included in the report. If omitted, data from all folders available to the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified folder IDs). ||
|| `--service-ids` | `[]string`

Optional. List of service IDs to filter the data. If specified, only usage data from these services will be included. If omitted, data from all services used by the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified service IDs). ||
|| `--sku-ids` | `[]string`

Optional. List of SKU (Stock Keeping Unit) IDs to filter the data. If specified, only usage data from these specific SKUs will be included. If omitted, data from all SKUs used by the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified SKU IDs). ||
|| `--resource-ids` | `[]string`

Optional. List of resource IDs to filter the data. If specified, only usage data from these specific resources will be included. If omitted, data from all resources used by the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified resource IDs). ||
|| `--service-instance-ids` | `[]string`

Optional. List of service instance IDs to filter the data. If specified, only usage data from these specific service instances will be included. If omitted, data from all service instances used by the billing account will be included. The filter is applied with OR logic (results include data matching any of the specified service instance IDs). ||
|| `--labels` | `shorthand/json`

Optional. Filter by labels: key is label key, value is list of label values to match. The filter logic is (value1 OR value2 OR ...) for each key, and between different keys depends on 'labels_or_filter_logic'.

{% cut "Description" %}

> - values ([]string)\
List of label values associated with a specific label key.

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{key={
  values = string,...
}, key=...}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "<key>": {
    "values": [
      "string", ...
    ]
  }, ...
}
```

{% endcut %} ||
|| `--labels-or-filter-logic` | Optional. Controls the logic for combining different label filters. When false (default): AND logic between different label keys. When true: OR logic between different label keys. Within each label key, multiple values are always combined with OR logic. ||
|| `--billing-account-ids` | `[]string`

Optional. List of billing account IDs to filter the data. Has effect only when 'include_subaccounts' is true: it narrows down which subaccounts of the billing account are included in the report (and in the adjustments summary). If omitted while 'include_subaccounts' is true, data from all subaccounts is included. Has no effect when 'include_subaccounts' is false. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc billing v1 single-report export --example-json > request.json
or
yc billing v1 single-report export --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc billing v1 single-report export -r request.json
or
yc billing v1 single-report export -r request.yaml ||
|#

#### Global Flags

#|
||Flag | Description ||
|| `--profile` | `string`

Set the custom profile. ||
|| `--region` | `string`

Set the region. ||
|| `--cloud-id` | `string`

Set the ID of the cloud to use. ||
|| `--folder-id` | `string`

Set the ID of the folder to use. ||
|| `--folder-name` | `string`

Set the name of the folder to use (will be resolved to id). ||
|| `--debug` | Debug logging. ||
|| `--debug-grpc` | Debug gRPC logging. Very verbose, used for debugging connection problems. ||
|| `--no-user-output` | Disable printing user intended output to stderr. ||
|| `--pager` | `string`

Set the custom pager. ||
|| `--no-pager` | Do not pipe help output through a pager. ||
|| `--retry` | `int`

Enable gRPC retries. By default, retries are enabled with maximum 5 attempts.
Pass 0 to disable retries. Pass any negative value for infinite retries.
Even infinite retries are capped with 2 minutes timeout. ||
|| `--timeout` | `string`

Set the timeout. ||
|| `--token` | `string`

Set the IAM token to use. ||
|| `--impersonate-service-account-id` | `string`

Set the ID of the service account to impersonate. ||
|| `--no-browser` | Disable opening browser for authentication. ||
|| `--query` | `string`

Query to select values from the response using jq syntax ||
|| `--print-metadata` | Print operation metadata along with result. ||
|| `--syntax` | `string`

Choose syntax option. ||
|| `--cli-auto-prompt` | `string[="on"]`

Enable interactive auto-prompt mode. Values: on, partial, off. Bare --cli-auto-prompt is equivalent to --cli-auto-prompt=on. ||
|| `--no-cli-auto-prompt` | Disable interactive auto-prompt mode (overrides --cli-auto-prompt, env and profile). ||
|| `-h`, `--help` | Display help for the command. ||
|| `--jq` | `string`

Query to select values from the response using jq syntax ||
|| `--endpoint` | `string`

Set the Cloud API endpoint (host:port). ||
|#