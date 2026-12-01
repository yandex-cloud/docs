---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/smartwebsecurity/cli-ref/load-balancer/
alternate:
  - href: ru/cli/cli-ref/smartwebsecurity/cli-ref/load-balancer/index.md
    type: text/markdown
    title: Markdown version
---

# yc smartwebsecurity load-balancer

Manage SmartWebSecurity load balancers

#### Command Usage

Syntax:

`yc smartwebsecurity load-balancer <group>`

#### Command Tree

- [yc smartwebsecurity load-balancer domain](domain/index.md) — A set of methods for managing domains of a Smart Web Security load balancer.

  - [yc smartwebsecurity load-balancer domain create](domain/create.md) — Creates a domain in the specified load balancer.

  - [yc smartwebsecurity load-balancer domain delete](domain/delete.md) — Deletes the specified domain.

  - [yc smartwebsecurity load-balancer domain get](domain/get.md) — Returns the specified domain.

  - [yc smartwebsecurity load-balancer domain list](domain/list.md) — Lists domains of the specified load balancer.

  - [yc smartwebsecurity load-balancer domain update](domain/update.md) — Updates the specified domain.

- [yc smartwebsecurity load-balancer load-balancer](load-balancer/index.md) — Manage SmartWebSecurity load balancers

  - [yc smartwebsecurity load-balancer load-balancer create](load-balancer/create.md) — Creates a load balancer in the specified folder.

  - [yc smartwebsecurity load-balancer load-balancer delete](load-balancer/delete.md) — Deletes the specified load balancer.

  - [yc smartwebsecurity load-balancer load-balancer get](load-balancer/get.md) — Returns the specified load balancer.

  - [yc smartwebsecurity load-balancer load-balancer list](load-balancer/list.md) — Lists load balancers in the specified folder.

  - [yc smartwebsecurity load-balancer load-balancer start](load-balancer/start.md) — Starts the specified load balancer.

  - [yc smartwebsecurity load-balancer load-balancer stop](load-balancer/stop.md) — Stops the specified load balancer.

  - [yc smartwebsecurity load-balancer load-balancer update](load-balancer/update.md) — Updates the specified load balancer.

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