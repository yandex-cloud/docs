---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/billing/cli-ref/v1/periodic-report/list/
alternate:
  - href: ru/cli/cli-ref/billing/cli-ref/v1/periodic-report/list.md
    type: text/markdown
    title: Markdown version
---

# yc billing v1 periodic-report list

Lists periodic usage reports for the billing account.
Requires the billing.accounts.listExporterTask permission on the billing account.

#### Command Usage

Syntax:

`yc billing v1 periodic-report list <BILLING-ACCOUNT-ID>`

#### Flags

#|
||Flag | Description ||
|| `--billing-account-id` | `string`

Billing account ID, that owns exporter tasks (required) ||
|| `--ids` | `[]string`

The list of exporter-task ids to filter result. If not set or empty, all ids are taken. ||
|| `--buckets` | `[]string`

The list of buckets for exporter-tasks to filter result. If not set or empty, all buckets are taken. ||
|| `--prefixes` | `[]string`

The list of exporter-task prefixes to filter result. If not set or empty, all prefixes are taken. ||
|| `--order-by` | `enum`

The field, that should be used to sort results. Possible Values: 'exporter-task-list-ordering-field-bucket', 'exporter-task-list-ordering-field-include-resources', 'exporter-task-list-ordering-field-state', 'exporter-task-list-ordering-field-created-at', 'exporter-task-list-ordering-field-updated-at', 'exporter-task-list-ordering-field-include-subaccounts' ||
|| `--ordering-mode` | `enum`

The ordering mode (ascending or descending). Possible Values: 'ordering-mode-asc', 'ordering-mode-desc' ||
|| `--page-size` | `int`

How many tasks should be returned for one page. Default value is 100. ||
|| `--page-token` | `string`

The page token to provide results for specific page. Is empty for the first page and should be taken from the response of previous pages for the next ones. ||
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
|| `--format` | `string`

Set the output format: text, yaml, json, table, summary \|\| summary[name, instance.id, instance.disks[0].size]. ||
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