---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/smartwebsecurity/cli-ref/custom-page/custom-page/update/
alternate:
  - href: ru/cli/cli-ref/smartwebsecurity/cli-ref/custom-page/custom-page/update.md
    type: text/markdown
    title: Markdown version
---

# yc smartwebsecurity custom-page custom-page update

Updates the specified CustomPage resource.

#### Command Usage

Syntax:

`yc smartwebsecurity custom-page custom-page update <CUSTOM-PAGE-ID>`

#### Flags

#|
||Flag | Description ||
|| `--update-mask` | `[]string`

Field paths for FieldMask: each segment may be proto snake_case or CLI kebab-case (e.g. name, labels, network-interface). Repeat the flag or use comma-separated values. When set and non-empty, takes precedence over update_mask in the request body/file and over mask inferred from -r. If omitted or empty, the mask is built from the fields you pass (changed flags, JSON/shorthand, and request file when update_mask is absent there). ||
|| `--id` | `string`

ID of the custom page to update. ||
|| `--labels` | `map<string><string>`

Resource labels as 'key:value' pairs. ||
|| `--name` | `string`

Name of the custom page. ||
|| `--description` | `string`

Description of the custom page. ||
|| `--content` | `string`

Content of the custom page. ||
|| `--content-type` | `string`

MIME type of the custom page content. ||
|| `--status-code` | `enum`

HTTP status code returned with the custom page. Possible Values: 'ok', 'created', 'accepted', 'non-authoritative-information', 'no-content', 'reset-content', 'partial-content', 'multi-status', 'already-reported', 'im-used', 'multiple-choices', 'moved-permanently', 'found', 'see-other', 'not-modified', 'use-proxy', 'temporary-redirect', 'permanent-redirect', 'bad-request', 'unauthorized', 'payment-required', 'forbidden', 'not-found', 'method-not-allowed', 'not-acceptable', 'proxy-authentication-required', 'request-timeout', 'conflict', 'gone', 'length-required', 'precondition-failed', 'payload-too-large', 'uri-too-long', 'unsupported-media-type', 'range-not-satisfiable', 'expectation-failed', 'misdirected-request', 'unprocessable-entity', 'locked', 'failed-dependency', 'upgrade-required', 'precondition-required', 'too-many-requests', 'request-header-fields-too-large', 'internal-server-error', 'not-implemented', 'bad-gateway', 'service-unavailable', 'gateway-timeout', 'http-version-not-supported', 'variant-also-negotiates', 'insufficient-storage', 'loop-detected', 'not-extended', 'network-authentication-required' ||
|| `--headers` | `map<string><string>`

HTTP response headers returned with the custom page. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc smartwebsecurity custom-page custom-page update --example-json > request.json
or
yc smartwebsecurity custom-page custom-page update --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc smartwebsecurity custom-page custom-page update -r request.json
or
yc smartwebsecurity custom-page custom-page update -r request.yaml ||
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