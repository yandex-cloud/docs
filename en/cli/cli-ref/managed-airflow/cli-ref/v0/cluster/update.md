---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/managed-airflow/cli-ref/v0/cluster/update/
alternate:
  - href: en/cli/cli-ref/managed-airflow/cli-ref/v0/cluster/update.md
    type: text/markdown
    title: Markdown version
---

# yc managed-airflow v0 cluster update

Update the specified Airflow cluster

#### Command Usage

Syntax:

`yc managed-airflow v0 cluster update <CLUSTER-NAME>|<CLUSTER-ID> [Flags...] [Global Flags...]`

#### Flags

#|
||Flag | Description ||
|| `--id` | `string`

Airflow cluster id. ||
|| `--name` | `string`

Airflow cluster name. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `--new-name` | `string`

New name for the Airflow cluster ||
|| `--description` | `string`

Description of the cluster. ||
|| `--labels` | `key=value[,key=value...]`

A list of Airflow cluster labels as key-value pairs. ||
|| `--webserver` | `key=value[,key=value...]`

Configuration of webserver instances.

Possible property names:

- `count`: The number of instances in the cluster.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--scheduler` | `key=value[,key=value...]`

Configuration of scheduler instances.

Possible property names:

- `count`: The number of instances in the cluster.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--dag-processor` | `key=value[,key=value...]`

Configuration of dag-processor instances.

Possible property names:

- `count`: The number of instances in the cluster.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--triggerer` | `key=value[,key=value...]`

Configuration of triggerer instances.

Possible property names:

- `count`: The number of instances in the cluster.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--worker` | `key=value[,key=value...]`

Configuration of worker instances.

Possible property names:

- `min-count`: The min number of instances in the cluster.

- `max-count`: The max number of instances in the cluster.

- `resource-preset-id`: ID of the preset for computational resources available to the component (CPU, memory etc.). ||
|| `--maintenance-window-slot` | `PROPERTY=VALUE[,PROPERTY=VALUE...]`

Weekly maintenance slot. Can be repeated; replaces the complete schedule. Cannot be combined with --maintenance-anytime or --maintenance-window. Example: day=MONDAY,start-time=01:30:00,duration=1h,allow-temporary-unavailability=true

Possible property names:

- `day`: Day of week: MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY. Values: 'monday', 'tuesday', 'wednesday', 'thursday', 'friday', 'saturday', 'sunday'

- `start-time`: Start time in UTC, in HH:MM:SS format.

- `duration`: Positive slot duration, for example 1h or 90m.

- `allow-temporary-unavailability`: Allow temporary unavailability during this slot. ||
|| `--maintenance-anytime` | Allow maintenance at any time. Replaces the complete schedule. Cannot be combined with --maintenance-window-slot or --maintenance-window. ||
|| `--airflow-config` | `key=value[,key=value...]`

Configuration of the Apache Airflow application itself. The key format is "&lt;section-name&gt;.&lt;property-name&gt;". For more information about possible properties see documentation https://airflow.apache.org/docs/apache-airflow/stable/configurations-ref.html.
Example of usage: --airflow-config api.maximum_page_limit=150. ||
|| `--deb-packages` | `[]string`

A list of system packages that are installed in the cluster. ||
|| `--pip-packages` | `[]string`

A list of python packages that are installed in the cluster. ||
|| `--airflow-version` | `string`

Version of Apache Airflow. ||
|| `--python-version` | `string`

Version of Python that Airflow will run on ||
|| `--lockbox-secrets-backend` | Whether the Lockbox Secret Backend will be allowed for the cluster. ||
|| `--datacatalog-enabled` | Whether sending data to Datacatalog will be allowed for the cluster. ||
|| `--security-group-ids` | `[]string`

A list of security groups for the Airflow cluster. ||
|| `--service-account-id` | `string`

A service account id used to access Cloud resources. ||
|| `--deletion-protection` | Deletion Protection inhibits deletion of the cluster. ||
|| `--logging` | Use --logging to send Airflow cluster logs to Monium or --logging=false to stop delivery. Omit this flag to keep the current setting. ||
|| `--logging-min-level` | `string`

Minimum severity to send to Monium. Use LEVEL_UNSPECIFIED to reset the threshold without disabling logging. Possible values: TRACE, DEBUG, INFO, WARN, ERROR, FATAL, LEVEL_UNSPECIFIED. ||
|| `--gitsync` | `key=value[,key=value...]`

Configuration of gitsync.

Possible property names:

- `repo`: Git repository URL.

- `branch`: Git branch.

- `subpath`: Subpath in the repository.

- `ssh-key`: SSH private key.

- `ssh-key-path`: Path to SSH private key.

- `username`: Username for repository authentication. For access token in GitLab use oauth2; for GitHub use the user name. See git repository docs.

- `password`: Password or access token for repository authentication.

- `password-path`: Path to file with password or access token. Use it if the password contains ',', '{', '}', '[' or ']'. ||
|| `--dags-bucket` | `string`

A name of the s3 bucket to store dags. ||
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