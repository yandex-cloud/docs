---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/loadtesting/cli-ref/v1/test/create/
alternate:
  - href: ru/cli/cli-ref/loadtesting/cli-ref/v1/test/create.md
    type: text/markdown
    title: Markdown version
---

# yc loadtesting v1 test create

Creates (runs) a test in the specified folder.

#### Command Usage

Syntax:

`yc loadtesting v1 test create <FOLDER-ID>`

#### Flags

#|
||Flag | Description ||
|| `--folder-id` | `string`

ID of the folder to create a test in. ||
|| `--configurations` | `shorthand/json`

Test configuration associated with agents on which they will be executed. In case of multiple configurations, a multitest will be created.

{% cut "Description" %}

> - config-id (string)\
ID of the config.
> - agent-selector (structure)\
Agent selection criterion.
>> - agent (oneof)\
Oneof agent field
>>> - agent-id (string)\
Selection by agent ID.
>>> - match-by-filter (string)\
Selection by filter string.
>>> - anonymous-agent (boolean)\
Select anonymoud (i.e. not registered) agents.
> - files (map[string,structure])\
Additional files to be used during test execution, represented as 'rel_path:file' pairs. 'rel_path' can be either a simple file name, a relative path, or absolute path. Files are downloaded by the agent to appropriate location. Use cases include: - documentation. - Custom Pandora executable. - JMeter executable or ".jmx" scenario. - etc.
>> - file-pointer (oneof)\
Oneof file-pointer field
>>> - object-storage (structure)\
Reference to a file in Object Storage.
>>>> - bucket (string)\
Bucket name.
>>>> - name (string)\
File name.

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
[
  {
    agent-selector = {
      agent = agent-id=string | anonymous-agent=boolean | match-by-filter=string
    },
    config-id = string,
    files = {key={
      file-pointer = object-storage={
        bucket = string,
        name = string
      }
    }, key=...}
  }, ...
]
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
[
  {
    "agent-selector": {
      "agent": {
        "agent-id": "string",
        "anonymous-agent": "boolean",
        "match-by-filter": "string"
      }
    },
    "config-id": "string",
    "files": {
      "<key>": {
        "file-pointer": {
          "object-storage": {
            "bucket": "string",
            "name": "string"
          }
        }
      }, ...
    }
  }, ...
]
```

{% endcut %} ||
|| `--test-details` | `shorthand/json`

Test details. Name, tags etc.

{% cut "Description" %}

> - name (string)\
Name of the test.
> - description (string)\
Description of the test.
> - tags ([]structure)\
Tags assigned to the test.
>> - key (string)\
Key of the tag.
>> - value (string)\
Value of the tag.
> - logging-log-group-id (string)\
ID of the logging group to which test artifacts are uploaded.
> - artifact-settings (structure)\
Settings which define where to upload test artifacts and which files should be included.
>> - is-archive (boolean)\
Setting which defines whether artifact files should be archived prior to uploading.
>> - filter-include ([]string)\
Filter strings defining which files should be included to artifacts. GLOB format. Example: - ['*'] - all files will be uploaded. - ['*.log', '*.yaml] - all '.log' and '.yaml' files will be uploaded.
>> - filter-exclude ([]string)\
Filter strings defining which files should be excluded from artifacts. GLOB format. Example: - filter_include=['*'], filter_exclude=['phout.log'] - upload all '.log' files excluding 'phout.log'.
>> - upload-to (oneof)\
Oneof upload-to field
>>> - object-storage-bucket (string)\
Name of output object storage bucket in test's folder.

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{
  artifact-settings = {
    filter-exclude = string,...,
    filter-include = string,...,
    is-archive = boolean,
    upload-to = object-storage-bucket=string
  },
  description = string,
  logging-log-group-id = string,
  name = string,
  tags = [
    {
      key = string,
      value = string
    }, ...
  ]
}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "artifact-settings": {
    "filter-exclude": [
      "string", ...
    ],
    "filter-include": [
      "string", ...
    ],
    "is-archive": "boolean",
    "upload-to": {
      "object-storage-bucket": "string"
    }
  },
  "description": "string",
  "logging-log-group-id": "string",
  "name": "string",
  "tags": [
    {
      "key": "string",
      "value": "string"
    }, ...
  ]
}
```

{% endcut %} ||
|| `--async` | Display information about the operation in progress, without waiting for the operation to complete. ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc loadtesting v1 test create --example-json > request.json
or
yc loadtesting v1 test create --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc loadtesting v1 test create -r request.json
or
yc loadtesting v1 test create -r request.yaml ||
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