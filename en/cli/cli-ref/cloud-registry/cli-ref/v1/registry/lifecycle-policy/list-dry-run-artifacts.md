---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/cloud-registry/cli-ref/v1/registry/lifecycle-policy/list-dry-run-artifacts/
alternate:
  - href: en/cli/cli-ref/cloud-registry/cli-ref/v1/registry/lifecycle-policy/list-dry-run-artifacts.md
    type: text/markdown
    title: Markdown version
---

# yc cloud-registry v1 registry lifecycle-policy list-dry-run-artifacts

Returns the list of artifacts that the dry run would delete.

#### Command Usage

Syntax:

`yc cloud-registry v1 registry lifecycle-policy list-dry-run-artifacts <DRY-RUN-ID>`

#### Flags

#|
||Flag | Description ||
|| `--dry-run-id` | `string`

ID of the dry run. ||
|| `--page-size` | `int`

The maximum number of results per page to return. ||
|| `--page-token` | `string`

Page token. To get the next page of results, set page_token to the ListDryRunLifecyclePolicyArtifactsResponse.next_page_token returned by a previous list request. ||
|| `--path-filter` | `string`

Filter by artifact path. The expression must specify: 1. The field path 2. An operator: =, !=. 3. The value in double quotes. Examples: path = "pool/main/all" path != "pool/main/all" No regular expressions allowed. ||
|| `--version-filter` | `string`

Filter by artifact version. The expression must specify: 1. The field version 2. An operator: =, !=. 3. The value in double quotes. Examples: version = "latest" version != "latest" No regular expressions allowed. ||
|| `--order-by` | `string`

Sort order. Comma-separated "field [asc\|desc]", e.g. "path desc". Valid fields: path. Defaults to "path asc" when empty. ||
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