---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/config/cli-ref/
alternate:
  - href: en/cli/cli-ref/config/cli-ref/index.md
    type: text/markdown
    title: Markdown version
---

# yc config

Set, view, and unset properties used by Yandex Cloud CLI.

#### Core properties

#|
||Property | Description ||
|| `endpoint                  Main Cloud API endpoint (host:port).` |  ||
|| `token                     OAuth token for authentication.` |  ||
|| `service-account-key       Service account IAM key, set from a JSON key file.` |  ||
|| `instance-service-account  Use the service account of the Compute instance.` |  ||
|| `organization-id           Default organization ID.` |  ||
|| `cloud-id                  Default cloud ID.` |  ||
|| `folder-id                 Default folder ID; exclusive with folder-name.` |  ||
|| `folder-name               Default folder name; exclusive with folder-id.` |  ||
|| `format                    Default output format: text, yaml, or json.` |  ||
|| `storage-endpoint          HTTP endpoint of Object Storage.` |  ||
|| `Compute Cloud property:` |  ||
|| `compute-default-zone      Default zone for instances, disks, and subnets.` |  ||
|#

#### Object Storage properties

#|
||Property | Description ||
|| `s3.max-concurrent-requests  Maximum number of concurrent requests.` |  ||
|| `s3.max-queue-size           Maximum number of queued tasks.` |  ||
|| `s3.multipart-chunksize      Multipart upload chunk size.` |  ||
|| `s3.multipart-threshold      Multipart upload threshold.` |  ||
|| `Authentication properties token, service-account-key and` |  ||
|| `instance-service-account are mutually exclusive. Setting one clears the others.` |  ||
|#

#### Command Usage

Syntax:

`yc config <group|command>`

#### Command Tree

- [yc config get](get.md) — Get a configuration property

- [yc config list](list.md) — List configuration values

- [yc config set](set.md) — Set a configuration property

- [yc config unset](unset.md) — Unset a configuration property

- [yc config profile](profile/index.md) — Manage configuration profiles

  - [yc config profile activate](profile/activate.md) — Activate a profile

  - [yc config profile create](profile/create.md) — Create and activate a profile

  - [yc config profile delete](profile/delete.md) — Delete a profile

  - [yc config profile get](profile/get.md) — Show a profile

  - [yc config profile list](profile/list.md) — List profiles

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