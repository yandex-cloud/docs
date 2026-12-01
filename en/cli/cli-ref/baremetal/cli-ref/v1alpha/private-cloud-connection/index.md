---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/baremetal/cli-ref/v1alpha/private-cloud-connection/
alternate:
  - href: en/cli/cli-ref/baremetal/cli-ref/v1alpha/private-cloud-connection/index.md
    type: text/markdown
    title: Markdown version
---

# yc baremetal v1alpha private-cloud-connection

A set of methods for managing Private cloud connection resources.

#### Command Usage

Syntax:

`yc baremetal v1alpha private-cloud-connection <command>`

#### Command Tree

- [yc baremetal v1alpha private-cloud-connection create](create.md) — Creates a private cloud connection in the specified folder.

- [yc baremetal v1alpha private-cloud-connection delete](delete.md) — Removes a private cloud connection and all allocated network resouces

- [yc baremetal v1alpha private-cloud-connection get](get.md) — Returns the specific Private cloud connection resource.

- [yc baremetal v1alpha private-cloud-connection list](list.md) — Retrieves the list of Private cloud connection resources in the specified folder.

- [yc baremetal v1alpha private-cloud-connection update](update.md) — Updates the routing_instance_id in a private cloud connection.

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