---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/billing/cli-ref/v1/periodic-report/create/
alternate:
  - href: en/cli/cli-ref/billing/cli-ref/v1/periodic-report/create.md
    type: text/markdown
    title: Markdown version
---

# yc billing v1 periodic-report create

Creates a periodic usage report and optionally exports a historical period.
Requires the billing.accounts.createExporterTask permission on the billing account.

#### Command Usage

Syntax:

`yc billing v1 periodic-report create <BILLING-ACCOUNT-ID>`

#### Flags

#|
||Flag | Description ||
|| `--billing-account-id` | `string`

Billing account ID, for that periodic report should be created (required) ||
|| `--bucket` | `string`

The name of S3 bucket, where reports should be stored (required) ||
|| `--prefix` | `string`

The path prefix inside bucket, where reports should be stored. If not provided, reports will be stored in bucket root. ||
|| `--locale` | `string`

Locale for reports: 'ru' or 'en' (required) ||
|| `--include-resources` | If true, result consumption report is aggregated by resources ||
|| `--include-subaccounts` | If true, include subaccounts data in the exported consumption report ||
|| `--start-date` | `time`

The begin of past period for consumption report. If not specified, no past period will be exported. (RFC3339) ||
|| `--end-date` | `time`

The end of past period for consumption report. If only 'start_date' is specified, it is equal to it. (RFC3339) ||
|| `--client-service-account` | `string`

ID of the service account used to upload reports to Object Storage. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc billing v1 periodic-report create --example-json > request.json
or
yc billing v1 periodic-report create --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc billing v1 periodic-report create -r request.json
or
yc billing v1 periodic-report create -r request.yaml ||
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