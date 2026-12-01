---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/help/
alternate:
  - href: en/cli/cli-ref/help.md
    type: text/markdown
    title: Markdown version
---

# yc help

Help provides help for any command in the application.
Simply type yc help [path to command] for full details.

#### Command Usage

Syntax:

`yc help [command] [flags]`

#### Global Flags

#|
||Flag | Description ||
|| `--cli-auto-prompt` | `string[="on"]`

Enable interactive auto-prompt mode. Values: on, partial, off. Bare --cli-auto-prompt is equivalent to --cli-auto-prompt=on. ||
|| `--cloud-id` | `string`

Set the ID of the cloud to use. ||
|| `--debug` | Debug logging. ||
|| `--debug-grpc` | Debug gRPC logging. Very verbose, used for debugging connection problems. ||
|| `--endpoint` | `string`

Set the Cloud API endpoint (host:port). ||
|| `--folder-id` | `string`

Set the ID of the folder to use. ||
|| `--folder-name` | `string`

Set the name of the folder to use (will be resolved to id). ||
|| `--format` | `string`

Set the output format: text, yaml, json, table, summary \|\| summary[name, instance.id, instance.disks[0].size]. ||
|| `-h`, `--help` | Display help for the command. ||
|| `--impersonate-service-account-id` | `string`

Set the ID of the service account to impersonate. ||
|| `--jq` | `string`

Query to select values from the response using jq syntax ||
|| `--no-browser` | Disable opening browser for authentication. ||
|| `--no-cli-auto-prompt` | Disable interactive auto-prompt mode (overrides --cli-auto-prompt, env and profile). ||
|| `--no-pager` | Do not pipe help output through a pager. ||
|| `--no-user-output` | Disable printing user intended output to stderr. ||
|| `--pager` | `string`

Set the custom pager. ||
|| `--print-metadata` | Print operation metadata along with result. ||
|| `--profile` | `string`

Set the custom profile. ||
|| `--query` | `string`

Query to select values from the response using jq syntax ||
|| `--region` | `string`

Set the region. ||
|| `--retry` | `int`

Enable gRPC retries. By default, retries are enabled with maximum 5 attempts.
Pass 0 to disable retries. Pass any negative value for infinite retries.
Even infinite retries are capped with 2 minutes timeout. ||
|| `--syntax` | `string`

Choose syntax option. ||
|| `--timeout` | `string`

Set the timeout. ||
|| `--token` | `string`

Set the IAM token to use. ||
|#