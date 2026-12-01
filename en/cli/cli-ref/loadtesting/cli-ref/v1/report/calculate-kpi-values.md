---
editable: false
canonical: https://yandex.cloud/en/docs/cli/cli-ref/loadtesting/cli-ref/v1/report/calculate-kpi-values/
alternate:
  - href: en/cli/cli-ref/loadtesting/cli-ref/v1/report/calculate-kpi-values.md
    type: text/markdown
    title: Markdown version
---

# yc loadtesting v1 report calculate-kpi-values

Returns a list of KPI values for tests matching the specified filter.

#### Command Usage

Syntax:

`yc loadtesting v1 report calculate-kpi-values <FOLDER-ID>`

#### Flags

#|
||Flag | Description ||
|| `--folder-id` | `string`

ID of the folder containing tests. ||
|| `--test-filter` | `string`

Test filter selector to calculate KPI values for. ||
|| `--test-case` | `string`

Test case to calculate KPI values for. If not specified, KPI values will be calculated for 'overall' case. ||
|| `--kpi` | `shorthand/json`

KPI to be calculated.

{% cut "Description" %}

> - selector (structure)\
Kind of KPI.
>> - kind (oneof)\
Oneof kind field
>>> - response-time (structure)\
Response time cummulative quantile (percentile).
>>>> - quantile (structure)\
Cummulative quantile (percentile).
>>> - instances (structure)\
A number of instances throughout the test.
>>>> - agg (structure)\
Aggregation function.
>>> - imbalance-rps (structure)\
An RPS at the moment the test has been auto-stopped.
>>> - protocol-codes-absolute (structure)\
A total number of requests completed with certain protocol (HTTP, GRPC, etc.) codes.
>>>> - codes-patterns ([]string)\
Protocol (HTTP, GRPC) code patterns to match. All successful HTTP responses: ['2xx', '3xx']. All failed HTTP responses: ['0', '4xx', '5xx'].
>>> - protocol-codes-relative (structure)\
A percentage of requests completed with certain protocol (HTTP, GRPC, etc.) codes.
>>>> - codes-patterns ([]string)\
Protocol (HTTP, GRPC) code patterns to match. All successful HTTP responses: ['2xx', '3xx']. All failed HTTP responses: ['0', '4xx', '5xx'].
>>> - network-codes-absolute (structure)\
A total number of requests completed with certain network codes.
>>>> - codes-patterns ([]string)\
Network code patterns to match. All successful network responses: ['0']. All failed network responses: ['xx', 'xxx'].
>>> - network-codes-relative (structure)\
A percentage of requests completed with certain network codes.
>>>> - codes-patterns ([]string)\
Network code patterns to match. All successful network responses: ['0']. All failed network responses: ['xx', 'xxx'].
> - threshold (structure)\
A condition that should be specified.
>> - value (float64)\
Value for comparison with an actual KPI value.
>> - comparison (structure)\
Comparison operator for comparing actual with the threshold value. Rule: actual (&lt;/<=/&gt;/>=) reference

{% endcut %}

{% cut "Shorthand Syntax" %}

```hcl
{
  selector = {
    kind = imbalance-rps={} | instances={
      agg = AGGREGATION_MIN|AGGREGATION_MAX|AGGREGATION_AVG|AGGREGATION_MEDIAN|AGGREGATION_STD_DEV
    } | network-codes-absolute={
      codes-patterns = string,...
    } | network-codes-relative={
      codes-patterns = string,...
    } | protocol-codes-absolute={
      codes-patterns = string,...
    } | protocol-codes-relative={
      codes-patterns = string,...
    } | response-time={
      quantile = QUANTILE_TYPE_50|QUANTILE_TYPE_75|QUANTILE_TYPE_80|QUANTILE_TYPE_85|QUANTILE_TYPE_90|QUANTILE_TYPE_95|QUANTILE_TYPE_98|QUANTILE_TYPE_99|QUANTILE_TYPE_100
    }
  },
  threshold = {
    comparison = COMPARISON_LT|COMPARISON_LTE|COMPARISON_GT|COMPARISON_GTE,
    value = float64
  }
}
```

{% endcut %}

{% cut "JSON Syntax" %}

```json
{
  "selector": {
    "kind": {
      "imbalance-rps": {},
      "instances": {
        "agg": "AGGREGATION_MIN|AGGREGATION_MAX|AGGREGATION_AVG|AGGREGATION_MEDIAN|AGGREGATION_STD_DEV"
      },
      "network-codes-absolute": {
        "codes-patterns": [
          "string", ...
        ]
      },
      "network-codes-relative": {
        "codes-patterns": [
          "string", ...
        ]
      },
      "protocol-codes-absolute": {
        "codes-patterns": [
          "string", ...
        ]
      },
      "protocol-codes-relative": {
        "codes-patterns": [
          "string", ...
        ]
      },
      "response-time": {
        "quantile": "QUANTILE_TYPE_50|QUANTILE_TYPE_75|QUANTILE_TYPE_80|QUANTILE_TYPE_85|QUANTILE_TYPE_90|QUANTILE_TYPE_95|QUANTILE_TYPE_98|QUANTILE_TYPE_99|QUANTILE_TYPE_100"
      }
    }
  },
  "threshold": {
    "comparison": "COMPARISON_LT|COMPARISON_LTE|COMPARISON_GT|COMPARISON_GTE",
    "value": "float64"
  }
}
```

{% endcut %} ||
|| `-r`, `--request-file` | `string`

Path to a request file. ||
|| `--example-json` | Generates a JSON template of the request. ||
|| `-e`, `--example-yaml` | Generates a YAML template of the request.

The template can be customized and used as input for the command.

Usage example:

1. Generate template:
yc loadtesting v1 report calculate-kpi-values --example-json > request.json
or
yc loadtesting v1 report calculate-kpi-values --example-yaml > request.yaml

2. Edit the template file

3. Run with template:
yc loadtesting v1 report calculate-kpi-values -r request.json
or
yc loadtesting v1 report calculate-kpi-values -r request.yaml ||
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