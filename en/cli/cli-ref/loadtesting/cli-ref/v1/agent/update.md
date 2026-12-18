---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/loadtesting/cli-ref/v1/agent/update/
alternate:
  - href: en/cli/cli-ref/loadtesting/cli-ref/v1/agent/update.md
    type: text/markdown
    title: Markdown version
---

# yc loadtesting v1 agent update

Updates the specified agent.

#### Command Usage

Syntax:

`yc loadtesting v1 agent update <AGENT-ID>`

#### Flags

#|
||Flag | Description ||
|| `--update-mask` | `[]string`

Field paths for FieldMask: each segment may be proto snake_case or CLI kebab-case (e.g. name, labels, network-interface). Repeat the flag or use comma-separated values. When set and non-empty, takes precedence over update_mask in the request body/file and over mask inferred from -r. If omitted or empty, the mask is built from the fields you pass (changed flags, JSON/shorthand, and request file when update_mask is absent there). ||
|| `--id` | `string`

ID of the agent to update. ||
|| `--name` | `string`

New name of the agent. ||
|| `--description` | `string`

New description of the agent. ||
|| `--compute-instance-params` | `shorthand/json`

New parameters of compute instance managed by the agent.

{% cut "Description" %}

> - labels (map[string,string])\
Resource labels as 'key:value' pairs.
> - zone-id (string)\
ID of the availability zone where the instance resides. To get a list of available zones, use the [yandex.cloud.compute.v1.ZoneService.List] request
> - resources-spec (structure)\
Computing resources of the instance, such as the amount of memory and number of cores. To get a list of available values, see documentation.
>> - memory (integer)\
The amount of memory available to the instance, specified in bytes. The value must be less than or equal to 274877906944. This field is required.
>> - cores (integer)\
The number of cores available to the instance. The value must satisfy: 2,4,6,8,10,12,14,16,18,20,22,24,26,28,30,32,34,36,40,44,48,52,56,60,64,68,72,76,80. This field is required.
>> - core-fraction (integer)\
Baseline level of CPU performance with the ability to burst performance above that baseline level. This field sets baseline performance for each core. For example, if you need only 5% of the CPU performance, you can set core_fraction=5. For more information, see documentation. The value must satisfy: 0,5,20,50,100.
>> - gpus (integer)\
The number of GPUs available to the instance. The value must satisfy: 0,1,2,4.
> - metadata (map[string,string])\
The metadata 'key:value' pairs that will be assigned to this instance. This includes custom metadata and predefined keys. The total size of all keys and values must be less than 512 KB. Values are free-form strings, and only have meaning as interpreted by the programs which configure the instance. The values must be 256 KB or less. For example, you may use the metadata in order to provide your public SSH key to the instance. For more information, see documentation.
> - boot-disk-spec (structure)\
Boot disk to attach to the instance.
>> - mode (structure)\
The mode in which to attach this disk.
>> - device-name (string)\
Specifies a unique serial number of your choice that is reflected into the /dev/disk/by-id/ tree of a Linux operating system running within the instance. This value can be used to reference the device for mounting, resizing, and so on, from within the instance. If not specified, a random value will be generated. The value must match the regular expression: '[a-z][a-z0-9-_]{,19}'.
>> - auto-delete (boolean)\
Specifies whether the disk will be auto-deleted when the instance is deleted.
>> - disk (oneof)\
Oneof disk field
>>> - disk-spec (structure)\
Disk specification.
>>>> - name (string)\
Name of the disk. The value must match the regular expression: '\|a-z?'.
>>>> - description (string)\
Description of the disk. The length must be less than or equal to 256.
>>>> - type-id (string)\
ID of the disk type. To get a list of available disk types, use the [yandex.cloud.compute.v1.DiskTypeService.List] request. The length must be less than or equal to 50.
>>>> - size (integer)\
Size of the disk, specified in bytes. The value must be between 4194304 and 4398046511104. This field is required.
>>>> - block-size (integer)\
Block size of the disk, specified in bytes. The default is 4096.
>>>> - disk-placement-policy (structure)\
Placement policy configuration.
>>>>> - placement-group-id (string)\
Placement group ID.
>>>>> - placement-group-partition (integer)
>>>> - kms-key-id (string)\
ID of KMS key for disk encryption The length must be less than or equal to 50.
>>>> - source (oneof)\
Oneof source field
>>>>> - image-id (string)\
ID of the image to create the disk from. The length must be less than or equal to 50.
>>>>> - snapshot-id (string)\
ID of the snapshot to restore the disk from. The length must be less than or equal to 50.
>>> - disk-id (string)\
ID of the disk that should be attached. The length must be less than or equal to 50.
> - network-interface-specs ([]structure)\
Network configuration for the instance. Specifies how the network interface is configured to interact with other services on the internal network and on the internet. Currently only one network interface is supported per instance.
>> - index (string)\
The index of the network interface, will be generated by the server, 0,1,2... etc if not specified.
>> - subnet-id (string)\
ID of the subnet. The length must be less than or equal to 50. This field is required.
>> - primary-v4-address-spec (structure)\
Primary IPv4 address that will be assigned to the instance for this network interface.
>>> - address (string)\
An IPv4 internal network address that is assigned to the instance for this network interface. If not specified by the user, an unused internal IP is assigned by the system.
>>> - one-to-one-nat-spec (structure)\
An external IP address configuration. If not specified, then this instance will have no external internet access.
>>>> - ip-version (structure)\
External IP address version.
>>>> - address (string)
>>>> - dns-record-specs ([]structure)\
External DNS configuration
>>>>> - fqdn (string)\
FQDN (required) This field is required.
>>>>> - dns-zone-id (string)\
DNS zone id (optional, if not set, private zone used)
>>>>> - ttl (integer)\
DNS record ttl, values in 0-86400 (optional) The value must be between 0 and 86400.
>>>>> - ptr (boolean)\
When set to true, also create PTR DNS record (optional)
>>> - dns-record-specs ([]structure)\
Internal DNS configuration
>>>> - fqdn (string)\
FQDN (required) This field is required.
>>>> - dns-zone-id (string)\
DNS zone id (optional, if not set, private zone used)
>>>> - ttl (integer)\
DNS record ttl, values in 0-86400 (optional) The value must be between 0 and 86400.
>>>> - ptr (boolean)\
When set to true, also create PTR DNS record (optional)
>>> - delegated-prefix-specs ([]structure)\
IP prefixes to delegate to the instance through this address.
>>>> - cidr-spec (oneof)\
Oneof cidr-spec field
>>>>> - ipam-cidr-id (string)\
ID of an existing IPAM CIDR to delegate. The length must be less than or equal to 50.
>>>>> - prefix-len-spec (structure)\
Allocate and delegate a prefix of the specified length from an IPAM CIDR.
>>>>>> - source-ipam-cidr-id (string)\
ID of the IPAM CIDR to allocate the prefix from. The length must be less than or equal to 50. This field is required.
>>>>>> - prefix-length (integer)\
Length of the prefix to allocate, in bits. The value must be between 0 and 128.
>> - primary-v6-address-spec (structure)\
Primary IPv6 address that will be assigned to the instance for this network interface. IPv6 not available yet.
>>> - address (string)\
An IPv4 internal network address that is assigned to the instance for this network interface. If not specified by the user, an unused internal IP is assigned by the system.
>>> - one-to-one-nat-spec (structure)\
An external IP address configuration. If not specified, then this instance will have no external internet access.
>>>> - ip-version (structure)\
External IP address version.
>>>> - address (string)
>>>> - dns-record-specs ([]structure)\
External DNS configuration
>>>>> - fqdn (string)\
FQDN (required) This field is required.
>>>>> - dns-zone-id (string)\
DNS zone id (optional, if not set, private zone used)
>>>>> - ttl (integer)\
DNS record ttl, values in 0-86400 (optional) The value must be between 0 and 86400.
>>>>> - ptr (boolean)\
When set to true, also create PTR DNS record (optional)
>>> - dns-record-specs ([]structure)\
Internal DNS configuration
>>>> - fqdn (string)\
FQDN (required) This field is required.
>>>> - dns-zone-id (string)\
DNS zone id (optional, if not set, private zone used)
>>>> - ttl (integer)\
DNS record ttl, values in 0-86400 (optional) The value must be between 0 and 86400.
>>>> - ptr (boolean)\
When set to true, also create PTR DNS record (optional)
>>> - delegated-prefix-specs ([]structure)\
IP prefixes to delegate to the instance through this address.
>>>> - cidr-spec (oneof)\
Oneof cidr-spec field
>>>>> - ipam-cidr-id (string)\
ID of an existing IPAM CIDR to delegate. The length must be less than or equal to 50.
>>>>> - prefix-len-spec (structure)\
Allocate and delegate a prefix of the specified length from an IPAM CIDR.
>>>>>> - source-ipam-cidr-id (string)\
ID of the IPAM CIDR to allocate the prefix from. The length must be less than or equal to 50. This field is required.
>>>>>> - prefix-length (integer)\
Length of the prefix to allocate, in bits. The value must be between 0 and 128.
>> - security-group-ids ([]string)\
ID's of security groups attached to the interface
> - service-account-id (string)\
ID of the service account to use for documentation. To get the service account ID, use a [yandex.cloud.iam.v1.ServiceAccountService.List] request.
> - platform-id (string)\
ID of the documentation on which the agent will be created. Default value: "standard-v2"

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{
  boot-disk-spec = {
    auto-delete = boolean,
    device-name = string,
    disk = disk-id=string | disk-spec={
      block-size = integer,
      description = string,
      disk-placement-policy = {
        placement-group-id = string,
        placement-group-partition = integer
      },
      kms-key-id = string,
      name = string,
      size = integer,
      source = image-id=string | snapshot-id=string,
      type-id = string
    },
    mode = READ_ONLY|READ_WRITE
  },
  labels = {key=string, key=...},
  metadata = {key=string, key=...},
  network-interface-specs = [
    {
      index = string,
      primary-v4-address-spec = {
        address = string,
        delegated-prefix-specs = [
          {
            cidr-spec = ipam-cidr-id=string | prefix-len-spec={
              prefix-length = integer,
              source-ipam-cidr-id = string
            }
          }, ...
        ],
        dns-record-specs = [
          {
            dns-zone-id = string,
            fqdn = string,
            ptr = boolean,
            ttl = integer
          }, ...
        ],
        one-to-one-nat-spec = {
          address = string,
          dns-record-specs = [
            {
              dns-zone-id = string,
              fqdn = string,
              ptr = boolean,
              ttl = integer
            }, ...
          ],
          ip-version = IPV4|IPV6
        }
      },
      primary-v6-address-spec = {
        address = string,
        delegated-prefix-specs = [
          {
            cidr-spec = ipam-cidr-id=string | prefix-len-spec={
              prefix-length = integer,
              source-ipam-cidr-id = string
            }
          }, ...
        ],
        dns-record-specs = [
          {
            dns-zone-id = string,
            fqdn = string,
            ptr = boolean,
            ttl = integer
          }, ...
        ],
        one-to-one-nat-spec = {
          address = string,
          dns-record-specs = [
            {
              dns-zone-id = string,
              fqdn = string,
              ptr = boolean,
              ttl = integer
            }, ...
          ],
          ip-version = IPV4|IPV6
        }
      },
      security-group-ids = string,...,
      subnet-id = string
    }, ...
  ],
  platform-id = string,
  resources-spec = {
    core-fraction = integer,
    cores = integer,
    gpus = integer,
    memory = integer
  },
  service-account-id = string,
  zone-id = string
}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "boot-disk-spec": {
    "auto-delete": "boolean",
    "device-name": "string",
    "disk": {
      "disk-id": "string",
      "disk-spec": {
        "block-size": "integer",
        "description": "string",
        "disk-placement-policy": {
          "placement-group-id": "string",
          "placement-group-partition": "integer"
        },
        "kms-key-id": "string",
        "name": "string",
        "size": "integer",
        "source": {
          "image-id": "string",
          "snapshot-id": "string"
        },
        "type-id": "string"
      }
    },
    "mode": "READ_ONLY|READ_WRITE"
  },
  "labels": {
    "<key>": "string", ...
  },
  "metadata": {
    "<key>": "string", ...
  },
  "network-interface-specs": [
    {
      "index": "string",
      "primary-v4-address-spec": {
        "address": "string",
        "delegated-prefix-specs": [
          {
            "cidr-spec": {
              "ipam-cidr-id": "string",
              "prefix-len-spec": {
                "prefix-length": "integer",
                "source-ipam-cidr-id": "string"
              }
            }
          }, ...
        ],
        "dns-record-specs": [
          {
            "dns-zone-id": "string",
            "fqdn": "string",
            "ptr": "boolean",
            "ttl": "integer"
          }, ...
        ],
        "one-to-one-nat-spec": {
          "address": "string",
          "dns-record-specs": [
            {
              "dns-zone-id": "string",
              "fqdn": "string",
              "ptr": "boolean",
              "ttl": "integer"
            }, ...
          ],
          "ip-version": "IPV4|IPV6"
        }
      },
      "primary-v6-address-spec": {
        "address": "string",
        "delegated-prefix-specs": [
          {
            "cidr-spec": {
              "ipam-cidr-id": "string",
              "prefix-len-spec": {
                "prefix-length": "integer",
                "source-ipam-cidr-id": "string"
              }
            }
          }, ...
        ],
        "dns-record-specs": [
          {
            "dns-zone-id": "string",
            "fqdn": "string",
            "ptr": "boolean",
            "ttl": "integer"
          }, ...
        ],
        "one-to-one-nat-spec": {
          "address": "string",
          "dns-record-specs": [
            {
              "dns-zone-id": "string",
              "fqdn": "string",
              "ptr": "boolean",
              "ttl": "integer"
            }, ...
          ],
          "ip-version": "IPV4|IPV6"
        }
      },
      "security-group-ids": [
        "string", ...
      ],
      "subnet-id": "string"
    }, ...
  ],
  "platform-id": "string",
  "resources-spec": {
    "core-fraction": "integer",
    "cores": "integer",
    "gpus": "integer",
    "memory": "integer"
  },
  "service-account-id": "string",
  "zone-id": "string"
}
```

{% endcut %} ||
|| `--labels` | `map<string><string>`

New labels of the agent. ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc loadtesting v1 agent update --example-json > request.json
or
yc loadtesting v1 agent update --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc loadtesting v1 agent update -r request.json
or
yc loadtesting v1 agent update -r request.yaml ||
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