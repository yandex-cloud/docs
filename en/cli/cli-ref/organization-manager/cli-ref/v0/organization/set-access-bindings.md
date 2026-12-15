---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/organization-manager/cli-ref/v0/organization/set-access-bindings/
alternate:
  - href: en/cli/cli-ref/organization-manager/cli-ref/v0/organization/set-access-bindings.md
    type: text/markdown
    title: Markdown version
---

# yc organization-manager v0 organization set-access-bindings

Set access bindings for the specified organization and delete all existing access bindings if there were any

#### Command Usage

Syntax:

`yc organization-manager v0 organization set-access-bindings <ORGANIZATION-NAME>|<ORGANIZATION-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

organization id. ||
|| `--name` | `string`

organization name. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--access-binding` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Access binding to set. Can be used multiple times.

Possible property names:

- `role`: Binding role ID.

- `cel-expression`: CEL expression that must evaluate to true for the binding to apply. An empty expression does not restrict the binding.

- `service-account-id`: Service account, whose access will be updated.

- `service-account-name`: Service account, whose access will be updated.

- `user-account-id`: User account, whose access will be updated.

- `user-yandex-login`: User account, whose access will be updated.

- `all-authenticated-users`: Access will be updated for all authenticated users

- `group-members`: Update access for members of the group with specified ID

- `organization-users`: Update access for users of organization with specified ID

- `federation-users`: Update access for users of federation with specified ID

- `subject`: Subject whose access will be updated; in TYPE:ID format, e.g. userAccount:&lt;ID&gt;, serviceAccount:&lt;ID&gt;, system:&lt;ID&gt;. ||
|| `-y`, `--yes` | Automatic yes to prompts. ||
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