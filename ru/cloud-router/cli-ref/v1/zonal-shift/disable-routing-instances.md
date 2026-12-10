---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/cloudrouter/cli-ref/v1/zonal-shift/disable-routing-instances/
noIndex: true
alternate:
  - href: ru/cloud-router/cli-ref/v1/zonal-shift/disable-routing-instances.md
    type: text/markdown
    title: Markdown version
---

# yc cloudrouter v1 zonal-shift disable-routing-instances

Disables routing instances in the specified zone (turns zonal shift on).

#### Command Usage

Syntax:

`yc cloudrouter v1 zonal-shift disable-routing-instances <ZONE-ID>`

#### Flags

#|
||Flag | Description ||
|| `--zone-id` | `string`

ID of the availability zone where the zonal shift is changed. ||
|| `--cloud-ids` | `shorthand/json`

IDs of clouds whose routing instances are selected.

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

IDs of folders whose routing instances are selected.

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
|| `--routing-instance-ids` | `shorthand/json`

IDs of the routing instances to select.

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
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc cloudrouter v1 zonal-shift disable-routing-instances --example-json > request.json
or
yc cloudrouter v1 zonal-shift disable-routing-instances --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc cloudrouter v1 zonal-shift disable-routing-instances -r request.json
or
yc cloudrouter v1 zonal-shift disable-routing-instances -r request.yaml ||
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