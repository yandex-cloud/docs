---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-opensearch/cli-ref/v0/cluster/update/
alternate:
  - href: en/cli/cli-ref/managed-opensearch/cli-ref/v0/cluster/update.md
    type: text/markdown
    title: Markdown version
---

# yc managed-opensearch v0 cluster update

Update a managed OpenSearchCluster.

#### Command Usage

Syntax:

`yc managed-opensearch v0 cluster update <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--id` | `string`

ID of the OpenSearch cluster. ||
|| `--name` | `string`

Name of the OpenSearch cluster. ||
|| `--max-clause-count` | `int`

Defines the maximum product of fields and terms that are queryable simultaneously. ||
|| `--fielddata-cache-size` | `string`

The maximum size of the field data cache. ||
|| `--search-max-buckets` | `int`

The maximum number of aggregation buckets allowed in a single response. Default is 65535 ||
|| `--reindex-remote-whitelist` | `[]string`

Allowed remote hosts ||
|| `--http-max-initial-line-length` | `string`

Sets the maximum length allowed for HTTP URLs in the initial request line. URLs exceeding this limit will be rejected. Default is **4kb**. ||
|| `--snapshot-schedule` | `string`

Snapshot schedule type. Supported: 'hourly', 'daily', 'weekly'. Leave empty for default settings. ||
|| `--snapshot-day` | `string`

For weekly schedule, the day of the week ('mon', 'tue', 'wed', 'thu', 'fri', 'sat', 'sun') to start snapshot. ||
|| `--snapshot-hour` | `int`

For daily/weekly schedule, the hour (0-23) of the day ) to start snapshot. ||
|| `--snapshot-minute` | `int`

For any schedule, the minute (0-59) of the hour to start snapshot. ||
|| `--snapshot-max-age-days` | `int`

Max snapshot age in days. 7 days minimum. ||
|| `--compliance-enabled` | Enables audit logging on changes to a security index, such as changes to roles mappings and role creation or deletion. ||
|| `--log-request-body` | Includes the body of the request (if available) for both REST and the transport layer. ||
|| `--log-search-queries` | Enables indices data read requests logging. ||
|| `--log-data-modifications` | Enables indices data write request logging. ||
|| `--log-index-metadata-access` | Enables indices metadata requests logging. ||
|| `--log-monitoring-checks` | Enables monitoring data requests logging. ||
|| `--log-index-maintenance` | Enables indices maintenance requests logging, such as indices refreshes, flushes and merges. ||
|| `--log-backup-operations` | Enables snapshots and repositories requests logging. ||
|| `--log-authenticated-requests` | Enables logging of successfully authenticated REST requests. ||
|| `--log-index-events` | Enables logging of index-level events, such as creating or deleting an index. ||
|| `--log-bad-headers` | Enables logging of REST requests containing bad or spoofed security headers. ||
|| `--new-name` | `string`

Name of the cluster. ||
|| `--description` | `string`

Description of the cluster. ||
|| `--labels` | `key=value[,key=value...]`

A list of labels given as key=value pairs. ||
|| `--security-group-names` | `[]string`

A comma-separated list of security group names to be used for the cluster. ||
|| `--security-group-ids` | `[]string`

A comma-separated list of security group IDs to be used for the cluster. ||
|| `--service-account-id` | `string`

service account id. ||
|| `--service-account-name` | `string`

ID of the service account to be used for the cluster. ||
|| `--delete-protection` | `string`

Wether to inhibit or not cluster deletion. Supported values: 'true' or 'false' ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance. ||
|| `--network-id` | `string`

Network id. ||
|| `--network-name` | `string`

Network name. ||
|| `--version` | `string`

OpenSearch version. ||
|| `--admin-password` | `string`

Password for entity. Usage of --read-admin-password is more secure ||
|| `--read-admin-password` | Read password for entity from input ||
|| `--generate-admin-password` | Generate random password ||
|| `--data-transfer-access` | `string`

Wether to allow or deny access to Data Transfer. ||
|| `--serverless-access` | `string`

Wether to allow or deny access to Serverless. ||
|| `--plugins` | `[]string`

OpenSearch plugins. ||
|| `--set-keystore-settings` | `key=value[,key=value...]`

A comma-separated list of keystore settings to add/replace given as key=value pairs. Old entries not listed here will be left unchanged. ||
|| `--remove-keystore-settings` | `[]string`

A comma-separated list of keystore settings to remove. ||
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