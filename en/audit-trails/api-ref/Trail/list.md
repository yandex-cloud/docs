---
editable: false
apiPlayground:
  - url: https://audittrails.{{ api-host }}/audit-trails/v1/trails
    method: get
    path: null
    query:
      type: object
      properties:
        folderId:
          description: |-
            **string**
            Required field. ID of the folder to list trails in.
            The maximum string length in characters is 50.
          type: string
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page to return. If the number of available
            results is larger than `page_size`, the service returns a [ListTrailsResponse.nextPageToken](#yandex.cloud.audittrails.v1.ListTrailsResponse)
            that can be used to get the next page of results in subsequent list requests.
            Default value: 100.
            The maximum value is 1000.
          default: '100'
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. To get the next page of results, set `page_token` to the
            [ListTrailsRequest.next_page_token] returned by a previous list request.
            The maximum string length in characters is 100.
          type: string
        filter:
          description: |-
            **string**
            A filter expression that filters subscription locks listed in the response.
            The expression must specify:
            1. The field name. Currently you can use filtering on [Trail.name, Trail.created_at] fields.
            2. An operator. Can be either `=` or `!=` for single values, `IN` or `NOT IN` for lists of values.
            3. The value. Must be in double quotes `""`. Must be 3-63 characters long and match the regular expression `^[a-z][-a-z0-9]{1,61}[a-z0-9]`.
            Example of a filter: `name="my-name"`.
          type: string
        orderBy:
          description: |-
            **string**
            By which column the listing should be ordered and in which direction.
            format is "&lt;field&gt; desc|acs"
          type: string
      required:
        - folderId
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/audit-trails/api-ref/Trail/list.md
    type: text/markdown
    title: Markdown version
---

# Audit Trails API, REST: Trail.List

Retrieves the list of trails in the specified folder.

## HTTP request

```
GET https://audittrails.{{ api-host }}/audit-trails/v1/trails
```

## Query parameters {#yandex.cloud.audittrails.v1.ListTrailsRequest}

#|
||Field | Description ||
|| folderId | **string**

Required field. ID of the folder to list trails in.

The maximum string length in characters is 50. ||
|| pageSize | **string** (int64)

The maximum number of results per page to return. If the number of available
results is larger than `page_size`, the service returns a [ListTrailsResponse.nextPageToken](#yandex.cloud.audittrails.v1.ListTrailsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

The maximum value is 1000. ||
|| pageToken | **string**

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
|| orderBy | **string**

By which column the listing should be ordered and in which direction.
format is "&lt;field&gt; desc\|acs" ||
|#

## Response {#yandex.cloud.audittrails.v1.ListTrailsResponse}

**HTTP Code: 200 - OK**

```json
{
  "trails": [
    {
      "id": "string",
      "folderId": "string",
      "createdAt": "string",
      "updatedAt": "string",
      "name": "string",
      "description": "string",
      "labels": "object",
      "destination": {
        // Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`
        "objectStorage": {
          "bucketId": "string",
          "objectPrefix": "string",
          "aggregationPeriod": "string"
        },
        "cloudLogging": {
          // Includes only one of the fields `logGroupId`
          "logGroupId": "string"
          // end of the list of possible fields
        },
        "dataStream": {
          "databaseId": "string",
          "streamName": "string",
          "codec": "string"
        },
        "eventrouter": {
          "eventrouterConnectorId": "string"
        },
        "serverlessTrigger": {
          "serverlessTriggerId": "string"
        },
        "monium": "object"
        // end of the list of possible fields
      },
      "serviceAccountId": "string",
      "status": "string",
      "filter": {
        "pathFilter": {
          "root": {
            // Includes only one of the fields `anyFilter`, `someFilter`
            "anyFilter": {
              "resource": {
                "id": "string",
                "type": "string"
              }
            },
            "someFilter": {
              "resource": {
                "id": "string",
                "type": "string"
              },
              "filters": [
                "object"
              ]
            }
            // end of the list of possible fields
          }
        },
        "eventFilter": {
          "filters": [
            {
              "service": "string",
              "categories": [
                {
                  "plane": "string",
                  "type": "string"
                }
              ],
              "pathFilter": {
                "root": {
                  // Includes only one of the fields `anyFilter`, `someFilter`
                  "anyFilter": {
                    "resource": {
                      "id": "string",
                      "type": "string"
                    }
                  },
                  "someFilter": {
                    "resource": {
                      "id": "string",
                      "type": "string"
                    },
                    "filters": [
                      "object"
                    ]
                  }
                  // end of the list of possible fields
                }
              }
            }
          ]
        }
      },
      "statusErrorMessage": "string",
      "cloudId": "string",
      "filteringPolicy": {
        "managementEventsFilter": {
          "resourceScopes": [
            {
              "id": "string",
              "type": "string"
            }
          ],
          "includeRules": [
            {
              "conditions": [
                {
                  "field": "string",
                  "operator": "string",
                  "values": [
                    "string"
                  ]
                }
              ]
            }
          ],
          "excludeRules": [
            {
              "conditions": [
                {
                  "field": "string",
                  "operator": "string",
                  "values": [
                    "string"
                  ]
                }
              ]
            }
          ]
        },
        "dataEventsFilters": [
          {
            // Includes only one of the fields `includedEvents`, `excludedEvents`
            "includedEvents": {
              "eventTypes": [
                "string"
              ]
            },
            "excludedEvents": {
              "eventTypes": [
                "string"
              ]
            },
            // end of the list of possible fields
            // Includes only one of the fields `dnsFilter`
            "dnsFilter": {
              "includeNonrecursiveQueries": "boolean"
            },
            // end of the list of possible fields
            "service": "string",
            "resourceScopes": [
              {
                "id": "string",
                "type": "string"
              }
            ],
            "includeRules": [
              {
                "conditions": [
                  {
                    "field": "string",
                    "operator": "string",
                    "values": [
                      "string"
                    ]
                  }
                ]
              }
            ],
            "excludeRules": [
              {
                "conditions": [
                  {
                    "field": "string",
                    "operator": "string",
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
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| trails[] | **[Trail](#yandex.cloud.audittrails.v1.Trail)**

List of trails in the specified folder. ||
|| nextPageToken | **string**

This token allows you to get the next page of results for list requests. If the number
of results is greater than the specified [ListTrailsRequest.pageSize](#yandex.cloud.audittrails.v1.ListTrailsRequest), use
the `next_page_token` as the value for the [ListTrailsRequest.pageToken](#yandex.cloud.audittrails.v1.ListTrailsRequest) query parameter
in the next list request. Each subsequent list request will have its own
`next_page_token` to continue paging through the results. ||
|#

## Trail {#yandex.cloud.audittrails.v1.Trail}

Trail describes the filtering and destination configuration of the process of sending Audit events

#|
||Field | Description ||
|| id | **string**

ID of the trail ||
|| folderId | **string**

Required field. ID of the folder that the trail belongs to

The maximum string length in characters is 50. ||
|| createdAt | **string** (date-time)

Required field. The timestamp for the creation operation

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| updatedAt | **string** (date-time)

Required field. The timestamp of the last update operation

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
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
|| serviceAccountId | **string**

Service account ID of the trail

The maximum string length in characters is 50. ||
|| status | **enum** (Status)

Required field. Status of the trail

- `ACTIVE`: The trail is active and Audit events are processed
- `ERROR`: The trail configuration has issues that are preventing Audit Trails from delivering events
- `DELETED`: The trail is being deleted ||
|| filter | **[Filter](#yandex.cloud.audittrails.v1.Trail.Filter)**

Filtering configuration of the trail
deprecated: use filtering_policy instead ||
|| statusErrorMessage | **string**

Current error message of the trail. Empty in case if the trail is active ||
|| cloudId | **string**

Required field. ID of the cloud that the trail belongs to

The maximum string length in characters is 50. ||
|| filteringPolicy | **[FilteringPolicy](#yandex.cloud.audittrails.v1.Trail.FilteringPolicy)**

Event filtering policy
Describes which groups of events will be sent and which resources will be monitored ||
|#

## Destination {#yandex.cloud.audittrails.v1.Trail.Destination}

#|
||Field | Description ||
|| objectStorage | **[ObjectStorage](#yandex.cloud.audittrails.v1.Trail.ObjectStorage)**

Configuration for event delivery to Object Storage
Uploaded objects will have prefix &lt;trail_id&gt;/ by default

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|| cloudLogging | **[CloudLogging](#yandex.cloud.audittrails.v1.Trail.CloudLogging)**

Configuration for event delivery to Cloud Logging

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|| dataStream | **[DataStream](#yandex.cloud.audittrails.v1.Trail.DataStream)**

Configuration for event delivery to YDS

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|| eventrouter | **[EventRouter](#yandex.cloud.audittrails.v1.Trail.EventRouter)**

Configuration for event delivery to EventRouter

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|| serverlessTrigger | **[ServerlessTrigger](#yandex.cloud.audittrails.v1.Trail.ServerlessTrigger)**

Configuration for event delivery to ServerlessTrigger

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|| monium | **object**

Configuration for event delivery to Monium

Includes only one of the fields `objectStorage`, `cloudLogging`, `dataStream`, `eventrouter`, `serverlessTrigger`, `monium`. ||
|#

## ObjectStorage {#yandex.cloud.audittrails.v1.Trail.ObjectStorage}

#|
||Field | Description ||
|| bucketId | **string**

Name of the destination bucket

The string length in characters must be 3-63. ||
|| objectPrefix | **string**

Prefix for exported objects. Optional
If specified, uploaded objects will have prefix &lt;object_prefix&gt;/&lt;trail_id&gt;/ ||
|| aggregationPeriod | **string** (duration)

Target interval between the starts of exports to Object Storage.
Must be between 1 minute and 1 hour, inclusive.
If omitted, the default interval is 5 minutes. ||
|#

## CloudLogging {#yandex.cloud.audittrails.v1.Trail.CloudLogging}

#|
||Field | Description ||
|| logGroupId | **string**

ID of the Cloud Logging destination group

The maximum string length in characters is 64.

Includes only one of the fields `logGroupId`. ||
|#

## DataStream {#yandex.cloud.audittrails.v1.Trail.DataStream}

#|
||Field | Description ||
|| databaseId | **string**

ID of the database hosting the destination YDS ||
|| streamName | **string**

Name of the destination YDS ||
|| codec | **enum** (Codec)

Codec for compressing events

- `RAW`: Do not use compression. Insert raw data into the target topic
- `GZIP`: Use GZIP compression.
- `ZSTD`: Use ZSTD compression. ||
|#

## EventRouter {#yandex.cloud.audittrails.v1.Trail.EventRouter}

#|
||Field | Description ||
|| eventrouterConnectorId | **string**

ID of the EventRouter Connector

The maximum string length in characters is 64. ||
|#

## ServerlessTrigger {#yandex.cloud.audittrails.v1.Trail.ServerlessTrigger}

#|
||Field | Description ||
|| serverlessTriggerId | **string**

Required field. ID of the ServerlessTrigger

The maximum string length in characters is 64. ||
|#

## Filter {#yandex.cloud.audittrails.v1.Trail.Filter}

#|
||Field | Description ||
|| pathFilter | **[PathFilter](#yandex.cloud.audittrails.v1.Trail.PathFilter)**

Configuration of default events gathering for the trail
If not specified, default events won't be gathered for the trail ||
|| eventFilter | **[EventFilter](#yandex.cloud.audittrails.v1.Trail.EventFilter)**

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
|| anyFilter | **[PathFilterElementAny](#yandex.cloud.audittrails.v1.Trail.PathFilterElementAny)**

Filter element with ANY type. If used, configures the trail to gather any events from the resource

Includes only one of the fields `anyFilter`, `someFilter`. ||
|| someFilter | **[PathFilterElementSome](#yandex.cloud.audittrails.v1.Trail.PathFilterElementSome)**

Filter element with SOME type. If used, configures the trail to gather some of the events from the resource

Includes only one of the fields `anyFilter`, `someFilter`. ||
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
|| pathFilter | **[PathFilter](#yandex.cloud.audittrails.v1.Trail.PathFilter)**

Required field. Resource path filter for a specified service ||
|#

## EventFilterElementCategory {#yandex.cloud.audittrails.v1.Trail.EventFilterElementCategory}

#|
||Field | Description ||
|| plane | **enum** (EventCategoryFilter)

Required field. Plane of the gathered category

- `CONTROL_PLANE`: The events that are generated during the interaction with the service's resources
- `DATA_PLANE`: Events that are generated during interaction with data within the service's resources ||
|| type | **enum** (EventAccessTypeFilter)

Required field. Type of the gathered category

- `WRITE`: Events for operations that do perform some modification
- `READ`: Events for operations that do not perform any modifications ||
|#

## FilteringPolicy {#yandex.cloud.audittrails.v1.Trail.FilteringPolicy}

Combination of policies describing event filtering process of the trail
At least one filed must be filled

#|
||Field | Description ||
|| managementEventsFilter | **[ManagementEventsFiltering](#yandex.cloud.audittrails.v1.Trail.ManagementEventsFiltering)**

Singular filter describing gathering management events ||
|| dataEventsFilters[] | **[DataEventsFiltering](#yandex.cloud.audittrails.v1.Trail.DataEventsFiltering)**

List of filters describing gathering data events

The number of elements must be less than 128. ||
|#

## ManagementEventsFiltering {#yandex.cloud.audittrails.v1.Trail.ManagementEventsFiltering}

Policy for gathering management events

#|
||Field | Description ||
|| resourceScopes[] | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

A list of resources which will be monitored by the trail

The number of elements must be in the range 1-1024. ||
|| includeRules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be included. Combined using logical OR.

The maximum number of elements is 64. ||
|| excludeRules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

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
|| operator | **enum** (Operator)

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
|| includedEvents | **[EventTypes](#yandex.cloud.audittrails.v1.Trail.EventTypes)**

Explicitly included events of specified service
New events of the service won't be delivered by default

Includes only one of the fields `includedEvents`, `excludedEvents`. ||
|| excludedEvents | **[EventTypes](#yandex.cloud.audittrails.v1.Trail.EventTypes)**

Explicitly excluded events of specified service
New events of the service will be delivered by default

Includes only one of the fields `includedEvents`, `excludedEvents`. ||
|| dnsFilter | **[DnsDataEventsFilter](#yandex.cloud.audittrails.v1.Trail.DnsDataEventsFilter)**

Filter is allowed only if service = dns

Includes only one of the fields `dnsFilter`. ||
|| service | **string**

Required field. Name of the service whose events will be delivered ||
|| resourceScopes[] | **[Resource](#yandex.cloud.audittrails.v1.Trail.Resource)**

A list of resources which will be monitored by the trail

The number of elements must be in the range 1-1024. ||
|| includeRules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be included. Combined using logical OR.

The maximum number of elements is 64. ||
|| excludeRules[] | **[FieldFilterRule](#yandex.cloud.audittrails.v1.Trail.FieldFilterRule)**

List of rules defining which events will be excluded. Combined using logical OR.

The maximum number of elements is 64. ||
|#

## EventTypes {#yandex.cloud.audittrails.v1.Trail.EventTypes}

Policy with explicitly specified event group

#|
||Field | Description ||
|| eventTypes[] | **string**

Array of event type names. Holds at most 1024 elements

The number of elements must be in the range 1-1024. ||
|#

## DnsDataEventsFilter {#yandex.cloud.audittrails.v1.Trail.DnsDataEventsFilter}

#|
||Field | Description ||
|| includeNonrecursiveQueries | **boolean**

Not only recursive queries will be delivered ||
|#