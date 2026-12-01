---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/smartwebsecurity/cli-ref/waf/
alternate:
  - href: ru/cli/cli-ref/smartwebsecurity/cli-ref/waf/index.md
    type: text/markdown
    title: Markdown version
---

# yc smartwebsecurity waf

Manage WAF profiles and rule set descriptors

#### Command Usage

Syntax:

`yc smartwebsecurity waf <group>`

#### Command Tree

- [yc smartwebsecurity waf rule-set-descriptor](rule-set-descriptor/index.md) — A set of methods for managing RuleSetDescriptor resources.

  - [yc smartwebsecurity waf rule-set-descriptor get](rule-set-descriptor/get.md) — Returns the specified RuleSetDescriptor resource.

- [yc smartwebsecurity waf waf-profile](waf-profile/index.md) — A set of methods for managing WafProfile resources.

  - [yc smartwebsecurity waf waf-profile create](waf-profile/create.md) — Creates a WAF profile in the specified folder using the data specified in the request.

  - [yc smartwebsecurity waf waf-profile delete](waf-profile/delete.md) — Deletes the specified WAF profile.

  - [yc smartwebsecurity waf waf-profile get](waf-profile/get.md) — Returns the specified WafProfile resource.

  - [yc smartwebsecurity waf waf-profile list](waf-profile/list.md) — Retrieves the list of WafProfile resources in the specified folder.

  - [yc smartwebsecurity waf waf-profile update](waf-profile/update.md) — Updates the specified WAF profile.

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