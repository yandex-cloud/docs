---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/init/
alternate:
  - href: ru/cli/cli-ref/init.md
    type: text/markdown
    title: Markdown version
---

# yc init

CLI initialization

#### Command Usage

Syntax:

`yc init`

#### Flags

#|
||Flag | Description ||
|| `--federation-id` | `string`

Set the Federation ID to use for authentication. ||
|| `--userpool-id` | `string`

Set the Userpool ID to use for authentication. ||
|| `--username` | `string`

Set the username to use for authentication. ||
|| `--federation-endpoint` | `string`

Set the Federation endpoint. ||
|| `--region` | `string`

Set the region. ||
|| `--endpoint` | `string`

Set the Cloud API endpoint (host:port). ||
|| `--cloud-id` | `string`

Set the cloud ID. ||
|| `--folder-id` | `string`

Set the folder ID. ||
|| `--folder-name` | `string`

Set the folder name. ||
|| `--dpop` | Initialize DPOP authenticator. ||
|#

#### Global Flags

#|
||Flag | Description ||
|| `--profile` | `string`

Set the custom profile. ||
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
|#