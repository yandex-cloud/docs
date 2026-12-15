---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/compute/cli-ref/v0/reserved-instance-pool/create/
alternate:
  - href: en/cli/cli-ref/compute/cli-ref/v0/reserved-instance-pool/create.md
    type: text/markdown
    title: Markdown version
---

# yc compute v0 reserved-instance-pool create

Create a reserved instance pool

#### Command Usage

Syntax:

`yc compute v0 reserved-instance-pool create <RESERVED-INSTANCE-POOL-NAME> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--name` | `string`

A name of the reserved instance pool. ||
|| `--description` | `string`

Specifies a textual description of the reserved instance pool. ||
|| `--labels` | `key=value[,key=value...]`

A list of label KEY=VALUE pairs to add. For example, to add two labels named 'foo' and 'bar', both with the value 'baz', use '--labels foo=baz,bar=baz'. ||
|| `--zone-id` | `string`

The zone of the reserved instance pool to create. ||
|| `--memory` | `byteSize`

Specifies how much memory instances of the reserved instance pool should have. ||
|| `--cores` | `int`

Specifies how many CPU cores instances of the reserved instance pool should have. ||
|| `--gpus` | `int`

Specifies how many GPUs instances of the reserved instance pool should have. ||
|| `--platform` | `string`

Specifies platform for the instances of the reserved instance pool. ||
|| `--gpu-cluster-id` | `string`

GPU cluster to create the instances of the reserved instance pool in. ||
|| `--gpu-cluster-name` | `string`

GPU cluster to create the instances of the reserved instance pool in. ||
|| `--placement-group-id` | `string`

Placement group to create the reserved instance pool in. ||
|| `--placement-group-partition` | `int`

Specifies placement group partition for the reserved instance pool. ||
|| `--network-settings` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Network settings for instances of the reserved instance pool.

Possible property names:

- `type`: Type of a network for instances of the reserved instance pool. Values: standard, software-accelerated ||
|| `--size` | `int`

Total number of instances (reserved or allocated) the reserved instance pool should have. ||
|| `--allow-oversubscription` | Allows the pool to contain more linked instances than the number of available slots (size without pending or unavailable slots).While running instances are still limited by available slots, stopped instances can exceed this limit.Warning: When this option is enabled, attempting to start more instances than the number of available slots will result in a "Not Enough Resources" error. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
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

Set the output format: text (default), yaml, json, json-rest. ||
|| `--retry` | `int`

Enable gRPC retries. By default, retries are enabled with maximum 5 attempts.
Pass 0 to disable retries. Pass any negative value for infinite retries.
Even infinite retries are capped with 2 minutes timeout. ||
|| `--timeout` | `string`

Set the timeout. ||
|| `--token` | `string`

Set the OAuth token to use. ||
|| `--jq` | `string`

Query to select values from the response using jq syntax ||
|| `--endpoint` | `string`

Set the Cloud API endpoint (host:port). ||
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
|#