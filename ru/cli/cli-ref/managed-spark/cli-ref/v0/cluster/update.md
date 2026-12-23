---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-spark/cli-ref/v0/cluster/update/
alternate:
  - href: ru/cli/cli-ref/managed-spark/cli-ref/v0/cluster/update.md
    type: text/markdown
    title: Markdown version
---

# yc managed-spark v0 cluster update

Update the specified Spark cluster

#### Command Usage

Syntax:

`yc managed-spark v0 cluster update <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

Spark cluster id. ||
|| `--name` | `string`

Spark cluster name. ||
|| `--new-name` | `string`

New name for the Spark cluster ||
|| `--description` | `string`

Description of the cluster. ||
|| `--labels` | `key=value[,key=value...]`

A list of Spark cluster labels as key-value pairs. ||
|| `--service-account-id` | `string`

A service account id used to access Cloud resources. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the Spark cluster. ||
|| `--driver-preset-id` | `string`

ID of the preset for computational resources available to the driver (CPU, memory etc.). ||
|| `--driver-fixed-size` | `int`

Specifies the number of instances for the fixed-size driver. ||
|| `--driver-min-size` | `int`

Specifies the minimum number of instances for the auto-scaling driver. ||
|| `--driver-max-size` | `int`

Specifies the maximum number of instances for the auto-scaling driver. ||
|| `--executor-preset-id` | `string`

ID of the preset for computational resources available to the executor (CPU, memory etc.). ||
|| `--executor-fixed-size` | `int`

Specifies the number of instances for the fixed-size executor. ||
|| `--executor-min-size` | `int`

Specifies the minimum number of instances for the auto-scaling executor. ||
|| `--executor-max-size` | `int`

Specifies the maximum number of instances for the auto-scaling executor. ||
|| `--executor-preemptible` | Run executor nodes on preemptible (interruptible) VMs. ||
|| `--history-server-enabled` | Enables History Server instance creation. ||
|| `--metastore-cluster-id` | `string`

ID of the Metastore cluster to connect ||
|| `--spark-version` | `string`

Version of Apache Spark. Format: Major.Minor ||
|| `--pip-packages` | `[]string`

Additional pip dependencies to install ||
|| `--deb-packages` | `[]string`

Additional deb dependencies to install ||
|| `--logging` | Use --logging to send Spark cluster logs to Monium or --logging=false to stop delivery. Omit this flag to keep the current setting. ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance-window. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance-window. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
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