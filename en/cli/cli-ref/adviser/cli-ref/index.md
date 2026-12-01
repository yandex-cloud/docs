---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/adviser/cli-ref/
alternate:
  - href: en/cli/cli-ref/adviser/cli-ref/index.md
    type: text/markdown
    title: Markdown version
---

# yc adviser

Manage recommendations for managed database clusters.
Each recommendation is an issue detected by regular checks of a cluster.
Recommendations are available at the cluster, folder, and cloud levels.

#### Command Usage

Syntax:

`yc adviser <group>`

Aliases:

- `recommendation`

#### Command Tree

- [yc adviser v1](v1/index.md) — Manage recommendations for managed database clusters



- [yc adviser issue](issue/index.md) — A set of methods for working with issues detected by Advisor on cloud resources.

  - [yc adviser issue dismiss](issue/dismiss.md) — Dismisses the specified issue for the specified period of time.

  - [yc adviser issue get-dismissal-info](issue/get-dismissal-info.md) — Returns the specified dismissal.

  - [yc adviser issue list](issue/list.md) — List issues detected on the resources of the specified cloud, folder or resource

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