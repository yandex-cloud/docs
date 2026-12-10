---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/cloudrouter/cli-ref/v1/zonal-shift/list-disabled-routing-instances/
noIndex: true
alternate:
  - href: en/cloud-router/cli-ref/v1/zonal-shift/list-disabled-routing-instances.md
    type: text/markdown
    title: Markdown version
---

# yc cloudrouter v1 zonal-shift list-disabled-routing-instances

Lists disabled routing instances (with zonal shift turned on).

#### Command Usage

Syntax:

`yc cloudrouter v1 zonal-shift list-disabled-routing-instances`

#### Flags

#|
||Flag | Description ||
|| `--limit` | `int`

Maximum number of routing instances to scan per page. ||
|| `--page-token` | `string`

Page token returned by the previous list request. ||
|| `--cloud-ids` | `shorthand/json`

IDs of clouds to list disabled routing instances for.

{% cut "Description" %}

> - ids ([]string)\
List of resource IDs.

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{
  ids = string,...
}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "ids": [
    "string", ...
  ]
}
```

{% endcut %} ||
|| `--folder-ids` | `shorthand/json`

IDs of folders to list disabled routing instances for.

{% cut "Description" %}

> - ids ([]string)\
List of resource IDs.

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{
  ids = string,...
}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "ids": [
    "string", ...
  ]
}
```

{% endcut %} ||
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