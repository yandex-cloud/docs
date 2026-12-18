---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/organization-manager/cli-ref/v0/idp/
alternate:
  - href: en/cli/cli-ref/organization-manager/cli-ref/v0/idp/index.md
    type: text/markdown
    title: Markdown version
---

# yc organization-manager v0 idp

Manage Identity Provider

#### Command Usage

Syntax:

`yc organization-manager v0 idp <group>`

Aliases:

- `identity-provider`

#### Command Tree

- [yc organization-manager v0 idp application](application/index.md) — Manage idp applications



- [yc organization-manager v0 idp synchronization-session](synchronization-session/index.md) — Manage synchronization sessions

  - [yc organization-manager v0 idp synchronization-session get](synchronization-session/get.md) — Show information about the specified synchronization session

  - [yc organization-manager v0 idp synchronization-session list](synchronization-session/list.md) — List synchronization sessions for the specified subject container

- [yc organization-manager v0 idp synchronization-settings](synchronization-settings/index.md) — Manage synchronization settings

  - [yc organization-manager v0 idp synchronization-settings create](synchronization-settings/create.md) — Create synchronization settings for the specified subject container

  - [yc organization-manager v0 idp synchronization-settings delete](synchronization-settings/delete.md) — Delete synchronization settings for the specified subject container

  - [yc organization-manager v0 idp synchronization-settings get](synchronization-settings/get.md) — Show synchronization settings for the specified subject container

  - [yc organization-manager v0 idp synchronization-settings list-supported-attributes](synchronization-settings/list-supported-attributes.md) — List supported attributes for synchronization mappings

  - [yc organization-manager v0 idp synchronization-settings reset-replication-token](synchronization-settings/reset-replication-token.md) — Reset the replication token for the specified subject container

  - [yc organization-manager v0 idp synchronization-settings update](synchronization-settings/update.md) — Update synchronization settings for the specified subject container

- [yc organization-manager v0 idp user](user/index.md) — Manage users

  - [yc organization-manager v0 idp user convert-to-external](user/convert-to-external.md) — Convert a user to use external authentication

  - [yc organization-manager v0 idp user create](user/create.md) — Create a user in the specified user pool

  - [yc organization-manager v0 idp user delete](user/delete.md) — Delete the specified user

  - [yc organization-manager v0 idp user generate-password](user/generate-password.md) — Generate a new password

  - [yc organization-manager v0 idp user get](user/get.md) — Show information about the specified user

  - [yc organization-manager v0 idp user get-block](user/get-block.md) — Show the user's current sign-in block caused by failed password attempts

  - [yc organization-manager v0 idp user get-password-metadata](user/get-password-metadata.md) — Get metadata about the authenticated user's password

  - [yc organization-manager v0 idp user list](user/list.md) — List users in the specified user pool

  - [yc organization-manager v0 idp user reactivate](user/reactivate.md) — Reactivate a previously suspended user

  - [yc organization-manager v0 idp user remove-block](user/remove-block.md) — Remove sign-in blocks caused by failed password attempts and reset the attempt count

  - [yc organization-manager v0 idp user reset-password](user/reset-password.md) — Reset the password for the specified user

  - [yc organization-manager v0 idp user resolve-external-ids](user/resolve-external-ids.md) — Resolve external IDs to internal user IDs

  - [yc organization-manager v0 idp user set-own-password](user/set-own-password.md) — Set the password for the authenticated user

  - [yc organization-manager v0 idp user set-password](user/set-password.md) — Set the password for the specified user

  - [yc organization-manager v0 idp user set-password-hash](user/set-password-hash.md) — Set a password hash for the specified user

  - [yc organization-manager v0 idp user suspend](user/suspend.md) — Suspend the specified user

  - [yc organization-manager v0 idp user update](user/update.md) — Update the specified user

- [yc organization-manager v0 idp userpool](userpool/index.md) — Manage user pools

  - [yc organization-manager v0 idp userpool create](userpool/create.md) — Create a user pool

  - [yc organization-manager v0 idp userpool delete](userpool/delete.md) — Delete the specified user pool

  - [yc organization-manager v0 idp userpool get](userpool/get.md) — Show information about the specified user pool

  - [yc organization-manager v0 idp userpool list](userpool/list.md) — List user pools

  - [yc organization-manager v0 idp userpool list-access-bindings](userpool/list-access-bindings.md) — List access bindings for the specified user pool

  - [yc organization-manager v0 idp userpool list-operations](userpool/list-operations.md) — List operations for the specified user pool

  - [yc organization-manager v0 idp userpool set-access-bindings](userpool/set-access-bindings.md) — Set access bindings for the specified user pool

  - [yc organization-manager v0 idp userpool update](userpool/update.md) — Update the specified user pool

  - [yc organization-manager v0 idp userpool update-access-bindings](userpool/update-access-bindings.md) — Update access bindings for the specified user pool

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