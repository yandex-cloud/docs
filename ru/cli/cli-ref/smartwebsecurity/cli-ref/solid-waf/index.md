---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/smartwebsecurity/cli-ref/solid-waf/
alternate:
  - href: ru/cli/cli-ref/smartwebsecurity/cli-ref/solid-waf/index.md
    type: text/markdown
    title: Markdown version
---

# yc smartwebsecurity solid-waf



#### Command Usage

Syntax:

`yc smartwebsecurity solid-waf <group>`

#### Command Tree

- [yc smartwebsecurity solid-waf solid-waf-profile](solid-waf-profile/index.md) — A set of methods for managing SolidWafProfile resources.

  - [yc smartwebsecurity solid-waf solid-waf-profile create](solid-waf-profile/create.md) — Creates a Solid WAF profile in the specified folder using the data specified in the request.

  - [yc smartwebsecurity solid-waf solid-waf-profile delete](solid-waf-profile/delete.md) — Deletes the specified Solid WAF profile.

  - [yc smartwebsecurity solid-waf solid-waf-profile get](solid-waf-profile/get.md) — Returns the specified SolidWafProfile resource.

  - [yc smartwebsecurity solid-waf solid-waf-profile list](solid-waf-profile/list.md) — Retrieves the list of SolidWafProfile resources in the specified folder.

  - [yc smartwebsecurity solid-waf solid-waf-profile list-operations](solid-waf-profile/list-operations.md) — Lists operations for the specified Solid WAF profile.

  - [yc smartwebsecurity solid-waf solid-waf-profile update](solid-waf-profile/update.md) — Updates the specified Solid WAF profile.

- [yc smartwebsecurity solid-waf solid-waf-web-app](solid-waf-web-app/index.md) — A set of methods for managing Solid WAF web app resources.

  - [yc smartwebsecurity solid-waf solid-waf-web-app create-web-app](solid-waf-web-app/create-web-app.md) — Creates a web app in the specified Solid WAF profile using the data specified in the request.

  - [yc smartwebsecurity solid-waf solid-waf-web-app delete-web-app](solid-waf-web-app/delete-web-app.md) — Deletes the specified web app.

  - [yc smartwebsecurity solid-waf solid-waf-web-app get-web-app](solid-waf-web-app/get-web-app.md) — Returns the specified web app.

  - [yc smartwebsecurity solid-waf solid-waf-web-app list-web-app-operations](solid-waf-web-app/list-web-app-operations.md) — Lists operations for the specified web app.

  - [yc smartwebsecurity solid-waf solid-waf-web-app list-web-apps](solid-waf-web-app/list-web-apps.md) — Retrieves the list of web apps for the specified Solid WAF profile.

  - [yc smartwebsecurity solid-waf solid-waf-web-app update-web-app](solid-waf-web-app/update-web-app.md) — Updates the specified web app.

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