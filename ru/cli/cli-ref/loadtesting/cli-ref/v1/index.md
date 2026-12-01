---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/loadtesting/cli-ref/v1/
alternate:
  - href: ru/cli/cli-ref/loadtesting/cli-ref/v1/index.md
    type: text/markdown
    title: Markdown version
---

# yc loadtesting v1

Manage Load Testing resources

#### Command Usage

Syntax:

`yc loadtesting v1 <group>`

#### Command Tree

- [yc loadtesting v1 agent](agent/index.md) — A set of methods for managing Load Testing agents.

  - [yc loadtesting v1 agent create](agent/create.md) — Creates an agent in the specified folder.

  - [yc loadtesting v1 agent delete](agent/delete.md) — Deletes the specified agent.

  - [yc loadtesting v1 agent get](agent/get.md) — Returns the specified agent.

  - [yc loadtesting v1 agent list](agent/list.md) — Retrieves the list of agents in the specified folder.

  - [yc loadtesting v1 agent update](agent/update.md) — Updates the specified agent.

- [yc loadtesting v1 report](report/index.md) — A set of methods for managing test reports.

  - [yc loadtesting v1 report calculate-kpi-values](report/calculate-kpi-values.md) — Returns a list of KPI values for tests matching the specified filter.

  - [yc loadtesting v1 report get-table](report/get-table.md) — Returns a report table for the specified test.

- [yc loadtesting v1 test](test/index.md) — A set of methods for managing tests.

  - [yc loadtesting v1 test create](test/create.md) — Creates (runs) a test in the specified folder.

  - [yc loadtesting v1 test delete](test/delete.md) — Deletes specified tests.

  - [yc loadtesting v1 test get](test/get.md) — Returns the specified test.

  - [yc loadtesting v1 test list](test/list.md) — Retrieves the list of test in the specified folder.

  - [yc loadtesting v1 test stop](test/stop.md) — Stops the specified test.

- [yc loadtesting v1 test-config](test-config/index.md) — A set of methods for managing test configurations.

  - [yc loadtesting v1 test-config create](test-config/create.md) — Creates a test config in the specified folder.

  - [yc loadtesting v1 test-config delete](test-config/delete.md) — Deletes the specified config.

  - [yc loadtesting v1 test-config get](test-config/get.md) — Returns the specified config.

  - [yc loadtesting v1 test-config list](test-config/list.md) — Retrieves the list of configs in the specified folder.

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