---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/cloud-registry/cli-ref/v1/migration/
alternate:
  - href: ru/cli/cli-ref/cloud-registry/cli-ref/v1/migration/index.md
    type: text/markdown
    title: Markdown version
---

# yc cloud-registry v1 migration

A set of methods for managing cloud migration.

#### Command Usage

Syntax:

`yc cloud-registry v1 migration <command>`

#### Command Tree

- [yc cloud-registry v1 migration get-cloud-migration-status-dashboard](get-cloud-migration-status-dashboard.md) — Returns migration status dashboard for the specified cloud.

- [yc cloud-registry v1 migration get-folder-migration-status-dashboard](get-folder-migration-status-dashboard.md) — Returns migration status dashboard for the specified folder.

- [yc cloud-registry v1 migration start-cloud](start-cloud.md) — Starts migration for all registries in the specified cloud.

- [yc cloud-registry v1 migration start-folder](start-folder.md) — Starts migration for all registries in the specified folder.

- [yc cloud-registry v1 migration toggle-cloud-redirects](toggle-cloud-redirects.md) — Toggles whether redirects are allowed for all registries in the specified cloud.

- [yc cloud-registry v1 migration toggle-folder-redirects](toggle-folder-redirects.md) — Toggles whether redirects are allowed for all registries in the specified folder.

- [yc cloud-registry v1 migration toggle-registry-redirects](toggle-registry-redirects.md) — Toggles whether redirects are allowed for the specified registry.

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