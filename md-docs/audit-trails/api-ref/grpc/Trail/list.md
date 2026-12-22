[Документация Yandex Cloud](../../../../index.md) > [Yandex Audit Trails](../../../index.md) > Справочник API > [gRPC (англ.)](../index.md) > [Trail](index.md) > List

# Audit Trails API, gRPC: TrailService.List

Retrieves the list of trails in the specified folder.

## gRPC request

**rpc List ([ListTrailsRequest](#yandex.cloud.audittrails.v1.ListTrailsRequest)) returns ([ListTrailsResponse](#yandex.cloud.audittrails.v1.ListTrailsResponse))**

## ListTrailsRequest {#yandex.cloud.audittrails.v1.ListTrailsRequest}

```json
{
  "folder_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string",
  "order_by": "string"
}
```

#|
||Field | Description ||
|| folder_id | **string**

Required field. ID of the folder to list trails in.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return. If the number of available
results is larger than `page_size`, the service returns a [ListTrailsResponse.next_page_token](#yandex.cloud.audittrails.v1.ListTrailsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

The maximum value is 1000. ||
|| page_token | **string**

Page token. To get the next page of results, set `page_token` to the
[ListTrailsRequest.next_page_token] returned by a previous list request.

The maximum string length in characters is 100. ||
|| filter | **string**

A filter expression that filters subscription locks listed in the response.
The expression must specify:
1. The field name. Currently you can use filtering on [Trail.name, Trail.created_at] fields.
2. An operator. Can be either `=` or `!=` for single values, `IN` or `NOT IN` for lists of values.
3. The value. Must be in double quotes `""`. Must be 3-63 characters long and match the regular expression `^[a-z][-a-z0-9]{1,61}[a-z0-9]`.
Example of a filter: `name="my-name"`. ||
|| order_by | **string**

By which column the listing should be ordered and in which direction.
format is "&lt;field&gt; desc\|acs" ||
|#

## ListTrailsResponse {#yandex.cloud.audittrails.v1.ListTrailsResponse}

```json
{
  "trails": [
    {
      "id": "string",
      "folder_id": "string",
      "created_at": "google.protobuf.Timestamp",
      "updated_at": "google.protobuf.Timestamp",
      "name": "string",
      "description": "string",
      "labels": "map<string, string>",
      "destination": {
        // Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`
        "object_storage": {
          "bucket_id": "string",
          "object_prefix": "string",
          "aggregation_period": "google.protobuf.Duration"
        },
        "cloud_logging": {
          // Includes only one of the fields `log_group_id`
          "log_group_id": "string"
          // end of the list of possible fields
        },
        "data_stream": {
          "database_id": "string",
          "stream_name": "string",
          "codec": "Codec"
        },
        "eventrouter": {
          "eventrouter_connector_id": "string"
        },
        "serverless_trigger": {
          "serverless_trigger_id": "string"
        },
        "monium": "Monium"
        // end of the list of possible fields
      },
      "service_account_id": "string",
      "status": "Status",
      "filter": {
        "path_filter": {
          "root": {
            // Includes only one of the fields `any_filter`, `some_filter`
            "any_filter": {
              "resource": {
                "id": "string",
                "type": "string"
              }
            },
            "some_filter": {
              "resource": {
                "id": "string",
                "type": "string"
              },
              "filters": [
                "PathFilterElement"
              ]
            }
            // end of the list of possible fields
          }
        },
        "event_filter": {
          "filters": [
            {
              "service": "string",
              "categories": [
                {
                  "plane": "EventCategoryFilter",
                  "type": "EventAccessTypeFilter"
                }
              ],
              "path_filter": {
                "root": {
                  // Includes only one of the fields `any_filter`, `some_filter`
                  "any_filter": {
                    "resource": {
                      "id": "string",
                      "type": "string"
                    }
                  },
                  "some_filter": {
                    "resource": {
                      "id": "string",
                      "type": "string"
                    },
                    "filters": [
                      "PathFilterElement"
                    ]
                  }
                  // end of the list of possible fields
                }
              }
            }
          ]
        }
      },
      "status_error_message": "string",
      "cloud_id": "string",
      "filtering_policy": {
        "management_events_filter": {
          "resource_scopes": [
            {
              "id": "string",
              "type": "string"
            }
          ],
          "include_rules": [
            {
              "conditions": [
                {
                  "field": "string",
                  "operator": "Operator",
                  "values": [
                    "string"
                  ]
                }
              ]
            }
          ],
          "exclude_rules": [
            {
              "conditions": [
                {
                  "field": "string",
                  "operator": "Operator",
                  "values": [
                    "string"
                  ]
                }
              ]
            }
          ]
        },
        "data_events_filters": [
          {
            // Includes only one of the fields `included_events`, `excluded_events`
            "included_events": {
              "event_types": [
                "string"
              ]
            },
            "excluded_events": {
              "event_types": [
                "string"
              ]
            },
            // end of the list of possible fields
            // Includes only one of the fields `dns_filter`
            "dns_filter": {
              "include_nonrecursive_queries": "bool"
            },
            // end of the list of possible fields
            "service": "string",
            "resource_scopes": [
              {
                "id": "string",
                "type": "string"
              }
            ],
            "include_rules": [
              {
                "conditions": [
                  {
                    "field": "string",
                    "operator": "Operator",
                    "values": [
                      "string"
                    ]
                  }
                ]
              }
            ],
            "exclude_rules": [
              {
                "conditions": [
                  {
                    "field": "string",
                    "operator": "Operator",
                    "values": [
                      "string"
                    ]
                  }
                ]
              }
            ]
          }
        ]
      }
    }
  ],
  "next_page_token": "string"
}
```

#|
||Field | Description ||
|| trails[] | **[Trail](#yandex.cloud.audittrails.v1.Trail)**

List of trails in the specified folder. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests. If the number
of results is greater than the specified [ListTrailsRequest.page_size](#yandex.cloud.audittrails.v1.ListTrailsRequest), use
the `next_page_token` as the value for the [ListTrailsRequest.page_token](#yandex.cloud.audittrails.v1.ListTrailsRequest) query parameter
in the next list request. Each subsequent list request will have its own
`next_page_token` to continue paging through the results. ||
|#

## Trail {#yandex.cloud.audittrails.v1.Trail}

Trail describes the filtering and destination configuration of the process of sending Audit events

#|
||Field | Description ||
|| id | **string**

ID of the trail ||
|| folder_id | **string**

Required field. ID of the folder that the trail belongs to

The maximum string length in characters is 50. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Required field. The timestamp for the creation operation ||
|| updated_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Required field. The timestamp of the last update operation ||
|| name | **string**

Name of the trail

Value must match the regular expression ``` |[a-z]([-a-z0-9]{0,61}[a-z0-9])? ```. ||
|| description | **string**

Description of the trail

The maximum string length in characters is 1024. ||
|| labels | **object** (map<**string**, **string**>)

Custom labels of the trail as `key:value` pairs. Maximum 64 per key

The maximum string length in characters for each value is 63. The maximum string length in characters for each key is 63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource. ||
|| destination | **[Destination](#yandex.cloud.audittrails.v1.Trail.Destination)**

Required field. Destination configuration of the trail ||
|| service_account_id | **string**

Service account ID of the trail

The maximum string length in characters is 50. ||
|| status | enum **Status**

Required field. Status of the trail

- `ACTIVE`: The trail is active and Audit events are processed
- `ERROR`: The trail configuration has issues that are preventing Audit Trails from delivering events
- `DELETED`: The trail is being deleted ||
|| filter | **[Filter](#yandex.cloud.audittrails.v1.Trail.Filter)**

Filtering configuration of the trail
deprecated: use filtering_policy instead ||
|| status_error_message | **string**

Current error message of the trail. Empty in case if the trail is active ||
|| cloud_id | **string**

Required field. ID of the cloud that the trail belongs to

The maximum string length in characters is 50. ||
|| filtering_policy | **[FilteringPolicy](#yandex.cloud.audittrails.v1.Trail.FilteringPolicy)**

Event filtering policy
Describes which groups of events will be sent and which resources will be monitored ||
|#

## Destination {#yandex.cloud.audittrails.v1.Trail.Destination}

#|
||Field | Description ||
|| object_storage | **[ObjectStorage](#yandex.cloud.audittrails.v1.Trail.ObjectStorage)**

Configuration for event delivery to Object Storage
Uploaded objects will have prefix &lt;trail_id&gt;/ by default

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|| cloud_logging | **[CloudLogging](#yandex.cloud.audittrails.v1.Trail.CloudLogging)**

Configuration for event delivery to Cloud Logging

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|| data_stream | **[DataStream](#yandex.cloud.audittrails.v1.Trail.DataStream)**

Configuration for event delivery to YDS

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|| eventrouter | **[EventRouter](#yandex.cloud.audittrails.v1.Trail.EventRouter)**

Configuration for event delivery to EventRouter

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|| serverless_trigger | **[ServerlessTrigger](#yandex.cloud.audittrails.v1.Trail.ServerlessTrigger)**

Configuration for event delivery to ServerlessTrigger

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|| monium | **[Monium](#yandex.cloud.audittrails.v1.Trail.Monium)**

Configuration for event delivery to Monium

Includes only one of the fields `object_storage`, `cloud_logging`, `data_stream`, `eventrouter`, `serverless_trigger`, `monium`. ||
|#

## ObjectStorage {#yandex.cloud.audittrails.v1.Trail.ObjectStorage}

#|
||Field | Description ||
|| bucket_id | **string**

Name of the destination bucket

The string length in characters must be 3-63. ||
|| object_prefix | **string**

Prefix for exported objects. Optional
If specified, uploaded objects will have prefix &lt;object_prefix&gt;/&lt;trail_id&gt;/ ||
|| aggregation_period | **[google.protobuf.Duration](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/duration)**

Target interval between the starts of exports to Object Storage.
Must be between 1 minute and 1 hour, inclusive.
If omitted, the default interval is 5 minutes. ||
|#

## CloudLogging {#yandex.cloud.audittrails.v1.Trail.CloudLogging}

#|
||Field | Description ||
|| log_group_id | **string**

ID of the Cloud Logging destination group

The maximum string length in characters is 64.

Includes only one of the fields `log_group_id`. ||
|#

## DataStream {#yandex.cloud.audittrails.v1.Trail.DataStream}

#|
||Field | Description ||
|| database_id | **string**

ID of the database hosting the destination YDS ||
|| stream_name | **string**

Name of the destination YDS ||
|| codec | enum **Codec**

Codec for compressing events

- `RAW`: Do not use compression. Insert raw data into the target topic
- `GZIP`: Use GZIP compression.
- `ZSTD`: Use ZSTD compression. ||
|#

## EventRouter {#yandex.cloud.audittrails.v1.Trail.EventRouter}

#|
||Field | Description ||
|| eventrouter_connector_id | **string**

ID of the EventRouter Connector

The maximum string length in characters is 64. ||
|#

## ServerlessTrigger {#yandex.cloud.audittrails.v1.Trail.ServerlessTrigger}

#|
||Field | Description ||
|| serverless_trigger_id | **string**

Required field. ID of the ServerlessTrigger

The maximum string length in characters is 64. ||
|#

## Monium {#yandex.cloud.audittrails.v1.Trail.Monium}

Monium destination has no user-configurable parameters.

#|
||Field | Description ||
|| Empty | > ||
|#

## Filter {#yandex.cloud.audittrails.v1.Trail.Filter}

#|
||Field | Description ||
|| path_filter | **[PathFilter](#yandex.cloud.audittrails.v1.Trail.PathFilter)**

Configuration of default events gathering for the trail
If not specified, default events won't be gathered for the trail ||
|| event_filter | **[EventFilter](#yandex.cloud.audittrails.v1.Trail.EventFilter)**

Configuration of additional events gathering from specific services ||
|#

## PathFilter {#yandex.cloud.audittrails.v1.Trail.PathFilter}

#|
||Field | Description ||
|| root | **[PathFilterElement](#yandex.cloud.audittrails.v1.Trail.PathFilterElement)**

Required field. Root element of the resource path filter for the trail
Resource described in that filter node must contain the trail itself ||
|#

## PathFilterElement {#yandex.cloud.audittrails.v1.Trail.PathFilterElement}

#|
||Field | Description ||
|| any_filter | **[PathFilterElementAny](#yandex.cloud.audittrails.v1.Trail.PathFilterElementAny)**

Filter element with ANY type. If used, configures the trail to gather any events from the resource

Includes only one of the fields `any_filter`, `some_filter`. ||
|| some_filter | **[PathFilterElementSome](#yandex.cloud.audittrails.v1.Trail.PathFilterElementSome)**

Filter element with SOME type. If used, configures the trail to gather some of the events from the resource

Includes only one of the fields `any_filter`, `some_filter`. ||
|#

## PathFilterElementAny {#yandex.cloud.audittrails.v1.Trail.PathFilterElementAny}

#|
||Field | Description ||
|| resource | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

Required field. Resource definition ||
|#

## Resource {#yandex.cloud.audittrails.v1.Trail.Resource}

#|
||Field | Description ||
|| id | **string**

Required field. ID of the resource

The maximum string length in characters is 64. ||
|| type | **string**

Required field. Type of the resource

The maximum string length in characters is 50. ||
|#

## PathFilterElementSome {#yandex.cloud.audittrails.v1.Trail.PathFilterElementSome}

#|
||Field | Description ||
|| resource | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

Required field. Definition of the resource that contains nested resources ||
|| filters[] | **[PathFilterElement](#yandex.cloud.audittrails.v1.Trail.PathFilterElement)**

Filters for the resources contained in the parent resource

The number of elements must be greater than 0. ||
|#

## EventFilter {#yandex.cloud.audittrails.v1.Trail.EventFilter}

#|
||Field | Description ||
|| filters[] | **[EventFilterElement](#yandex.cloud.audittrails.v1.Trail.EventFilterElement)**

List of filters for services

The minimum number of elements is 0. ||
|#

## EventFilterElement {#yandex.cloud.audittrails.v1.Trail.EventFilterElement}

#|
||Field | Description ||
|| service | **string**

Required field. Service ID of the gathered events ||
|| categories[] | **[EventFilterElementCategory](#yandex.cloud.audittrails.v1.Trail.EventFilterElementCategory)**

List of the event categories gathered for a specified service

The number of elements must be greater than 0. ||
|| path_filter | **[PathFilter](#yandex.cloud.audittrails.v1.Trail.PathFilter)**

Required field. Resource path filter for a specified service ||
|#

## EventFilterElementCategory {#yandex.cloud.audittrails.v1.Trail.EventFilterElementCategory}

#|
||Field | Description ||
|| plane | enum **EventCategoryFilter**

Required field. Plane of the gathered category

- `CONTROL_PLANE`: The events that are generated during the interaction with the service's resources
- `DATA_PLANE`: Events that are generated during interaction with data within the service's resources ||
|| type | enum **EventAccessTypeFilter**

Required field. Type of the gathered category

- `WRITE`: Events for operations that do perform some modification
- `READ`: Events for operations that do not perform any modifications ||
|#

## FilteringPolicy {#yandex.cloud.audittrails.v1.Trail.FilteringPolicy}

Combination of policies describing event filtering process of the trail
At least one filed must be filled

#|
||Field | Description ||
|| management_events_filter | **[ManagementEventsFiltering](#yandex.cloud.audittrails.v1.Trail.ManagementEventsFiltering)**

Singular filter describing gathering management events ||
|| data_events_filters[] | **[DataEventsFiltering](#yandex.cloud.audittrails.v1.Trail.DataEventsFiltering)**

List of filters describing gathering data events

The number of elements must be less than 128. ||
|#

## ManagementEventsFiltering {#yandex.cloud.audittrails.v1.Trail.ManagementEventsFiltering}

Policy for gathering management events

#|
||Field | Description ||
|| resource_scopes[] | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

A list of resources which will be monitored by the trail

The number of elements must be in the range 1-1024. ||
|| include_rules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be included. Combined using logical OR.

The maximum number of elements is 64. ||
|| exclude_rules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be excluded. Combined using logical OR.

The maximum number of elements is 64. ||
|#

## FieldFilterRule {#yandex.cloud.audittrails.v1.Trail.FieldFilterRule}

#|
||Field | Description ||
|| conditions[] | **[FieldCondition](#yandex.cloud.audittrails.v1.Trail.FieldCondition)**

Conditions within one rule are combined using logical AND.

The number of elements must be in the range 1-64. ||
|#

## FieldCondition {#yandex.cloud.audittrails.v1.Trail.FieldCondition}

#|
||Field | Description ||
|| field | **string**

Required field. Path to a scalar field.

Examples:
$.details.kind
$.details.user.groups[0]
$.details.items[2].metadata['name'] ||
|| operator | enum **Operator**

Required field. Condition operator. Controls how values array is interpreted

- `IN`: The scalar field is equal to one of the supplied values.
- `IP_IN`: The scalar field is an IP address belonging to one of the
supplied IP networks. ||
|| values[] | **string**

Textual operands interpreted according to the selected field
and operator.

The number of elements must be in the range 1-64. ||
|#

## DataEventsFiltering {#yandex.cloud.audittrails.v1.Trail.DataEventsFiltering}

Policy for gathering data events

#|
||Field | Description ||
|| included_events | **[EventTypes](#yandex.cloud.audittrails.v1.Trail.EventTypes)**

Explicitly included events of specified service
New events of the service won't be delivered by default

Includes only one of the fields `included_events`, `excluded_events`. ||
|| excluded_events | **[EventTypes](#yandex.cloud.audittrails.v1.Trail.EventTypes)**

Explicitly excluded events of specified service
New events of the service will be delivered by default

Includes only one of the fields `included_events`, `excluded_events`. ||
|| dns_filter | **[DnsDataEventsFilter](#yandex.cloud.audittrails.v1.Trail.DnsDataEventsFilter)**

Filter is allowed only if service = dns

Includes only one of the fields `dns_filter`. ||
|| service | **string**

Required field. Name of the service whose events will be delivered ||
|| resource_scopes[] | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

A list of resources which will be monitored by the trail

The number of elements must be in the range 1-1024. ||
|| include_rules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be included. Combined using logical OR.

The maximum number of elements is 64. ||
|| exclude_rules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be excluded. Combined using logical OR.

The maximum number of elements is 64. ||
|#

## EventTypes {#yandex.cloud.audittrails.v1.Trail.EventTypes}

Policy with explicitly specified event group

#|
||Field | Description ||
|| event_types[] | **string**

Array of event type names. Holds at most 1024 elements

The number of elements must be in the range 1-1024. ||
|#

## DnsDataEventsFilter {#yandex.cloud.audittrails.v1.Trail.DnsDataEventsFilter}

#|
||Field | Description ||
|| include_nonrecursive_queries | **bool**

Not only recursive queries will be delivered ||
|#