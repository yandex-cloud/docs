---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-trino/cli-ref/v0/cluster/update/
alternate:
  - href: ru/cli/cli-ref/managed-trino/cli-ref/v0/cluster/update.md
    type: text/markdown
    title: Markdown version
---

# yc managed-trino v0 cluster update

Update the specified Trino cluster

#### Command Usage

Syntax:

`yc managed-trino v0 cluster update <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

Trino cluster id. ||
|| `--name` | `string`

Trino cluster name. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--new-name` | `string`

New name for the Trino cluster ||
|| `--description` | `string`

Description of the cluster. ||
|| `--labels` | `key=value[,key=value...]`

A list of Trino cluster labels as key-value pairs. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
|| `--coordinator` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Configuration of coordinator instance.

Possible property names:

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--worker` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Configuration of worker instances.

Possible property names:

- `count`: The number of worker instances (fixed-scale policy).

- `min-count`: The minimum number of worker instances (auto-scale policy).

- `max-count`: The maximum number of worker instances (auto-scale policy).

- `cpu-utilization-target`: Target average CPU utilization of workers, in percent (auto-scale policy). An empty value resets the setting to its default.

- `query-memory-utilization-target`: Target utilization of the worker query memory pool, in percent (auto-scale policy). An empty value resets the setting to its default.

- `scale-down-stabilization-window`: How long the load must stay low before the number of workers is reduced, for example 10m (auto-scale policy). An empty value resets the setting to its default.

- `scale-to-zero-idle-timeout`: How long the last worker stays after the last query, for example 30m. Applies only when min-count is 0 (auto-scale policy). An empty value resets the setting to its default.

- `drain-timeout`: How long a worker selected for removal is given to finish its tasks, for example 20m (auto-scale policy). An empty value resets the setting to its default.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--retry-policy-enabled` | Enable retry policy. ||
|| `--retry-policy` | `string`

Retry policy level. Values: 'query', 'task' ||
|| `--retry-policy-additional-properties` | `key=value[,key=value...]`

Map entries for RetryPolicyConfig.additional_properties. ||
|| `--retry-policy-exchange-manager-service-s3` | Use service-side S3 bucket for the Exchange Manager storage. ||
|| `--retry-policy-exchange-manager-s3-bucket` | `string`

Name of the S3 bucket to use as the Exchange Manager spool destination. ||
|| `--retry-policy-exchange-manager-additional-properties` | `key=value[,key=value...]`

Map entries for ExchangeManagerConfig.additional_properties. ||
|| `--event-listener-data-catalog-enabled` | Enable or disable the Data Catalog event listener. If omitted, the current setting is preserved. ||
|| `--trusted-certs-from-files` | `[]string`

Trusted CA-certificates files. Empty list makes no effect. Each file should contain single self-signed CA-certificate or chain of CA-certificates where first certificate is the leaf and last certificate is the self-signed root. ||
|| `--remove-trusted-certs` | Whether to remove all trusted certificates from cluster TLS configuration. ||
|| `--query-properties` | `key=value[,key=value...]`

Query properties as key-value pairs for resource management configuration. ||
|| `--additional-properties` | `key=value[,key=value...]`

Additional Trino configuration properties as key-value pairs. Replaces the existing properties. Use an empty string to clear all properties. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the Trino cluster. ||
|| `--private-access` | Enable private access to the cluster. ||
|| `--service-account-id` | `string`

A service account id used to access Cloud resources. ||
|| `--version` | `string`

Trino version. ||
|| `--logging` | Use --logging to send Trino cluster logs to Monium or --logging=false to stop delivery. Omit this flag to keep the current setting. ||
|| `--logging-min-level` | `string`

Minimum severity to send to Monium. Use LEVEL_UNSPECIFIED to reset the threshold without disabling logging. Possible values: TRACE, DEBUG, INFO, WARN, ERROR, FATAL, LEVEL_UNSPECIFIED. ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance-window. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance-window. ||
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