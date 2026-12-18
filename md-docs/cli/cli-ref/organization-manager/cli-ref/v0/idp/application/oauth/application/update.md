[Документация Yandex Cloud](../../../../../../../../../index.md) > [Интерфейс командной строки](../../../../../../../../index.md) > [Справочник (англ.)](../../../../../../../index.md) > [organization-manager](../../../../../index.md) > [v0](../../../../index.md) > [idp](../../../index.md) > [application](../../index.md) > [oauth](../index.md) > [application](index.md) > update

# yc organization-manager v0 idp application oauth application update

Update the specified OAuth application

#### Command Usage

Syntax:

`yc organization-manager v0 idp application oauth application update <OAUTH-APPLICATION-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

OAuth application id. ||
|| `--organization-id` | `string`

Set the ID of the organization to use. ||
|| `--new-name` | `string`

A new name of the OAuth application. ||
|| `--description` | `string`

Specifies a textual description of the OAuth application. ||
|| `--display-name` | `string`

Convenient name of the application. ||
|| `--visible-in-my-apps` | Whether the application is visible to assigned users in the My Applications portal. ||
|| `--target-link-uri` | `string`

Optional URL used by SP to redirect the user to after successful authentication. ||
|| `--labels` | `key=value[,key=value...]`

A list of label KEY=VALUE pairs to add. For example, to add two labels named 'foo' and 'bar', both with the value 'baz', use '--labels foo=baz,bar=baz'. ||
|| `--group-distribution-type` | `string`

Specifies the group distribution type for the OAuth application. Values: 'none', 'assigned-groups', 'all-groups' ||
|| `--group-claim-value` | `string`

Source of the group value provided to the application. Values: 'name', 'id', 'external-id' ||
|| `--client-id` | `string`

OAuth client ID. ||
|| `--authorized-scopes` | `[]string`

List of authorized client scopes. ||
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