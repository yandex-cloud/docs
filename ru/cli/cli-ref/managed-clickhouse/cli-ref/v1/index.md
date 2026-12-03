---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-clickhouse/cli-ref/v1/
alternate:
  - href: ru/cli/cli-ref/managed-clickhouse/cli-ref/v1/index.md
    type: text/markdown
    title: Markdown version
---

# yc managed-clickhouse v1

Manage ClickHouse resources

#### Command Usage

Syntax:

`yc managed-clickhouse v1 <group>`

#### Command Tree

- [yc managed-clickhouse v1 extension](extension/index.md) — 

  - [yc managed-clickhouse v1 extension get](extension/get.md) — Returns the specified extension.

  - [yc managed-clickhouse v1 extension list](extension/list.md) — Lists extensions available in the specified folder.

- [yc managed-clickhouse v1 maintenance](maintenance/index.md) — Manage maintenances.



- [yc managed-clickhouse v1 resource-preset](resource-preset/index.md) — A set of methods for managing ResourcePreset resources.

  - [yc managed-clickhouse v1 resource-preset get](resource-preset/get.md) — Returns the specified ResourcePreset resource.

  - [yc managed-clickhouse v1 resource-preset list](resource-preset/list.md) — Retrieves the list of available ResourcePreset resources.

- [yc managed-clickhouse v1 version](version/index.md) — A set of methods for managing ClickHouse versions.

  - [yc managed-clickhouse v1 version list](version/list.md) — Returns list of available ClickHouse versions.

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