---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/smartwebsecurity/cli-ref/match-list/
alternate:
  - href: en/cli/cli-ref/smartwebsecurity/cli-ref/match-list/index.md
    type: text/markdown
    title: Markdown version
---

# yc smartwebsecurity match-list

Manage match lists

#### Command Usage

Syntax:

`yc smartwebsecurity match-list <group>`

#### Command Tree

- [yc smartwebsecurity match-list match-list](match-list/index.md) — Manage match lists

  - [yc smartwebsecurity match-list match-list create](match-list/create.md) — Creates a MatchList resource in the specified folder.

  - [yc smartwebsecurity match-list match-list delete](match-list/delete.md) — Deletes the specified MatchList resource.

  - [yc smartwebsecurity match-list match-list get](match-list/get.md) — Returns the specified MatchList resource.

  - [yc smartwebsecurity match-list match-list list](match-list/list.md) — Retrieves the list of MatchList resources in the specified folder.

  - [yc smartwebsecurity match-list match-list update](match-list/update.md) — Updates the specified MatchList resource.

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