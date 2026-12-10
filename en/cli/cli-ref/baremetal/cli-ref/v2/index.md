---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/baremetal/cli-ref/v2/
alternate:
  - href: en/cli/cli-ref/baremetal/cli-ref/v2/index.md
    type: text/markdown
    title: Markdown version
---

# yc baremetal v2

(preview) V2 Manage Baremetal resources

#### Command Usage

Syntax:

`yc baremetal v2 <group>`

#### Command Tree

- [yc baremetal v2 boot-image](boot-image/index.md) — A set of methods for managing BootImage resources.

  - [yc baremetal v2 boot-image create](boot-image/create.md) — Creates a boot image in the specified folder.

  - [yc baremetal v2 boot-image delete](boot-image/delete.md) — Deletes the specified boot image.

  - [yc baremetal v2 boot-image get](boot-image/get.md) — Returns the specific BootImage resource.

  - [yc baremetal v2 boot-image list](boot-image/list.md) — Retrieves the list of BootImage resources in the specified folder.

  - [yc baremetal v2 boot-image list-operations](boot-image/list-operations.md) — Lists operations for the specified boot image.

  - [yc baremetal v2 boot-image update](boot-image/update.md) — Updates the specified boot image.

- [yc baremetal v2 configuration](configuration/index.md) — A set of methods to retrieve information about Configuration resources.

  - [yc baremetal v2 configuration list-server-products](configuration/list-server-products.md) — Lists products available for custom server orders.

  - [yc baremetal v2 configuration resolve-configuration-default-storage](configuration/resolve-configuration-default-storage.md) — Returns the default storage for the specified configuration.

  - [yc baremetal v2 configuration resolve-configurations-default-storages](configuration/resolve-configurations-default-storages.md) — Returns the default storages for the specified configurations.

- [yc baremetal v2 extend](extend/index.md) — Manage Baremetal Extend resources



- [yc baremetal v2 hardware-pool](hardware-pool/index.md) — A set of methods to retrieve information about HardwarePool resources.

  - [yc baremetal v2 hardware-pool get](hardware-pool/get.md) — Returns the specific HardwarePool resource.

  - [yc baremetal v2 hardware-pool list](hardware-pool/list.md) — Retrieves the list of HardwarePool resources.

- [yc baremetal v2 image](image/index.md) — A set of methods to retrieve information about image.

  - [yc baremetal v2 image get](image/get.md) — Returns the specific Image resource.

  - [yc baremetal v2 image list](image/list.md) — Retrieves the list of Image resources.

  - [yc baremetal v2 image list-compatible](image/list-compatible.md) — Lists images available for installation on the selected configuration.

  - [yc baremetal v2 image resolve](image/resolve.md) — Resolves the latest published Image for each available family within the specified folder.

- [yc baremetal v2 private-cloud-connection](private-cloud-connection/index.md) — A set of methods for managing Private cloud connection resources.

  - [yc baremetal v2 private-cloud-connection create](private-cloud-connection/create.md) — Creates a private cloud connection in the specified folder.

  - [yc baremetal v2 private-cloud-connection delete](private-cloud-connection/delete.md) — Removes a private cloud connection and all allocated network resouces.

  - [yc baremetal v2 private-cloud-connection get](private-cloud-connection/get.md) — Returns the specific Private cloud connection resource.

  - [yc baremetal v2 private-cloud-connection list](private-cloud-connection/list.md) — Retrieves the list of Private cloud connection resources in the specified folder.

  - [yc baremetal v2 private-cloud-connection update](private-cloud-connection/update.md) — Updates the routing_instance_id in a private cloud connection.

- [yc baremetal v2 private-subnet](private-subnet/index.md) — A set of methods for managing PrivateSubnet resources.

  - [yc baremetal v2 private-subnet create](private-subnet/create.md) — Creates a private subnet in the specified folder.

  - [yc baremetal v2 private-subnet delete](private-subnet/delete.md) — Deletes the specified private subnet.

  - [yc baremetal v2 private-subnet get](private-subnet/get.md) — Returns the specific PrivateSubnet resource.

  - [yc baremetal v2 private-subnet list](private-subnet/list.md) — Retrieves the list of PrivateSubnet resources in the specified folder.

  - [yc baremetal v2 private-subnet list-access-bindings](private-subnet/list-access-bindings.md) — Lists access bindings for the specified private subnet.

  - [yc baremetal v2 private-subnet list-operations](private-subnet/list-operations.md) — Lists operations for the specified private subnet.

  - [yc baremetal v2 private-subnet set-access-bindings](private-subnet/set-access-bindings.md) — Sets access bindings for the specified private subnet.

  - [yc baremetal v2 private-subnet update](private-subnet/update.md) — Updates the specified private subnet.

  - [yc baremetal v2 private-subnet update-access-bindings](private-subnet/update-access-bindings.md) — Updates access bindings for the specified private subnet.

- [yc baremetal v2 public-prefix-pool](public-prefix-pool/index.md) — A set of methods for managing PublicPrefixPool resources.

  - [yc baremetal v2 public-prefix-pool get](public-prefix-pool/get.md) — Returns the specified public prefix pool.

  - [yc baremetal v2 public-prefix-pool list](public-prefix-pool/list.md) — Lists public prefix pools in the specified folder.

  - [yc baremetal v2 public-prefix-pool update](public-prefix-pool/update.md) — Updates the specified public prefix pool.

- [yc baremetal v2 public-subnet](public-subnet/index.md) — A set of methods for managing PublicSubnet resources.

  - [yc baremetal v2 public-subnet create](public-subnet/create.md) — Creates a public subnet in the specified folder.

  - [yc baremetal v2 public-subnet delete](public-subnet/delete.md) — Deletes the specified public subnet.

  - [yc baremetal v2 public-subnet get](public-subnet/get.md) — Returns the specific PublicSubnet resource.

  - [yc baremetal v2 public-subnet list](public-subnet/list.md) — Retrieves the list of PublicSubnet resources in the specified folder.

  - [yc baremetal v2 public-subnet list-operations](public-subnet/list-operations.md) — Lists operations for the specified public subnet.

  - [yc baremetal v2 public-subnet update](public-subnet/update.md) — Updates the specified public subnet.

- [yc baremetal v2 rental-period](rental-period/index.md) — A set of methods to retrieve information about RentalPeriod resources.

  - [yc baremetal v2 rental-period list](rental-period/list.md) — Retrieves the list of RentalPeriod resources.

- [yc baremetal v2 server](server/index.md) — A set of methods for managing Server resources.

  - [yc baremetal v2 server batch-create](server/batch-create.md) — Creates multiple servers in the specified folder.

  - [yc baremetal v2 server create](server/create.md) — Creates a server in the specified folder.

  - [yc baremetal v2 server get](server/get.md) — Returns the specific Server resource.

  - [yc baremetal v2 server list](server/list.md) — Retrieves the list of Server resources in the specified folder.

  - [yc baremetal v2 server list-access-bindings](server/list-access-bindings.md) — Lists access bindings for the specified server.

  - [yc baremetal v2 server list-operations](server/list-operations.md) — Lists operations for the specified server.

  - [yc baremetal v2 server power-off](server/power-off.md) — Powers off the specified server.

  - [yc baremetal v2 server power-on](server/power-on.md) — Powers on the specified server.

  - [yc baremetal v2 server reboot](server/reboot.md) — Reboots the specified server.

  - [yc baremetal v2 server reinstall](server/reinstall.md) — Reinstalls the specified server.

  - [yc baremetal v2 server renew-rental](server/renew-rental.md) — Enable prolongation after rental period end

  - [yc baremetal v2 server set-access-bindings](server/set-access-bindings.md) — Sets access bindings for the specified server.

  - [yc baremetal v2 server skip-quarantine](server/skip-quarantine.md) — Skips the quarantine for the specified server.

  - [yc baremetal v2 server update](server/update.md) — Updates the specified server.

  - [yc baremetal v2 server update-access-bindings](server/update-access-bindings.md) — Updates access bindings for the specified server.

- [yc baremetal v2 vrf](vrf/index.md) — A set of methods for managing VRF resources.

  - [yc baremetal v2 vrf create](vrf/create.md) — Creates a VRF in the specified folder.

  - [yc baremetal v2 vrf delete](vrf/delete.md) — Deletes the specified VRF resource.

  - [yc baremetal v2 vrf get](vrf/get.md) — Returns the specific VRF resource.

  - [yc baremetal v2 vrf list](vrf/list.md) — Retrieves the list of VRF resources in the specified folder.

  - [yc baremetal v2 vrf list-access-bindings](vrf/list-access-bindings.md) — Lists access bindings for the specified VRF.

  - [yc baremetal v2 vrf list-operations](vrf/list-operations.md) — Lists operations for the specified vrf.

  - [yc baremetal v2 vrf set-access-bindings](vrf/set-access-bindings.md) — Sets access bindings for the specified VRF.

  - [yc baremetal v2 vrf update](vrf/update.md) — Updates the specified VRF resource.

  - [yc baremetal v2 vrf update-access-bindings](vrf/update-access-bindings.md) — Updates access bindings for the specified VRF.

- [yc baremetal v2 zone](zone/index.md) — A set of methods to retrieve information about availability zones.

  - [yc baremetal v2 zone get](zone/get.md) — Returns the specific Zone resource.

  - [yc baremetal v2 zone list](zone/list.md) — Retrieves the list of Zone resources.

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