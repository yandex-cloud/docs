---
editable: false
apiPlayground:
  - url: https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances/{maintenanceId}:reschedule
    method: post
    path:
      type: object
      properties:
        maintenanceId:
          description: |-
            **string**
            Required field. Required. ID of the maintenance.
            The maximum string length in characters is 50.
          type: string
      required:
        - maintenanceId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        rescheduleType:
          description: |-
            **enum** (Type)
            Required. If `reschedule_type` is "SPECIFIC_TIME",
            must set up `schedule_time` as well.
            - `IMMEDIATE`: If the user wants to reschedule the maintenance to happen now.
            - `NEXT_AVAILABLE_WINDOW`: If the user wants to reschedule the maintenance for the next maintenance window.
            - `SPECIFIC_TIME`: If the user wants to reschedule the maintenance to a specific time.
          type: string
          enum:
            - TYPE_UNSPECIFIED
            - FLAT
            - HASHED
            - COMPLEX_KEY_HASHED
            - RANGE_HASHED
            - CACHE
            - COMPLEX_KEY_CACHE
            - SPARSE_HASHED
            - COMPLEX_KEY_SPARSE_HASHED
            - COMPLEX_KEY_RANGE_HASHED
            - DIRECT
            - COMPLEX_KEY_DIRECT
            - IP_TRIE
            - SSD_CACHE
            - COMPLEX_KEY_SSD_CACHE
        scheduledAt:
          description: |-
            **string** (date-time)
            Optional. Timestamp the maintenance shall be rescheduled to,
            if `reschedule_type` = "SPECIFIC_TIME".
            Must be in RFC 3339 format (e.g. "2025-11-15T16:19:00.094Z").
            String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
            `0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.
            To work with values in this field, use the APIs described in the
            [Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
            In some languages, built-in datetime utilities do not support nanosecond precision (9 digits).
          type: string
          format: date-time
      additionalProperties: false
    definitions: null
alternate:
  - href: en/managed-clickhouse/api-ref/Maintenance/reschedule.md
    type: text/markdown
    title: Markdown version
---

# Managed Service for ClickHouse API, REST: Maintenance.Reschedule

Allows user to reschedule Maintenance to another date and time.

## HTTP request

```
POST https://{{ api-host-mdb }}/managed-clickhouse/v1/maintenances/{maintenanceId}:reschedule
```

## Path parameters

RescheduleMaintenanceRequest allows to reschedule maintenance to another date and time.

#|
||Field | Description ||
|| maintenanceId | **string**

Required field. Required. ID of the maintenance.

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.maintenance.v2.RescheduleMaintenanceRequest}

```json
{
  "rescheduleType": "string",
  "scheduledAt": "string"
}
```

RescheduleMaintenanceRequest allows to reschedule maintenance to another date and time.

#|
||Field | Description ||
|| rescheduleType | **enum** (Type)

Required. If `reschedule_type` is "SPECIFIC_TIME",
must set up `schedule_time` as well.

- `IMMEDIATE`: If the user wants to reschedule the maintenance to happen now.
- `NEXT_AVAILABLE_WINDOW`: If the user wants to reschedule the maintenance for the next maintenance window.
- `SPECIFIC_TIME`: If the user wants to reschedule the maintenance to a specific time. ||
|| scheduledAt | **string** (date-time)

Optional. Timestamp the maintenance shall be rescheduled to,
if `reschedule_type` = "SPECIFIC_TIME".
Must be in RFC 3339 format (e.g. "2025-11-15T16:19:00.094Z").

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|#

## Response {#yandex.cloud.operation.Operation}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "description": "string",
  "createdAt": "string",
  "createdBy": "string",
  "modifiedAt": "string",
  "done": "boolean",
  "metadata": "object",
  // Includes only one of the fields `error`, `response`
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "response": "object"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](/docs/api-design-guide/concepts/operation).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| createdBy | **string**

ID of the user or service account who initiated the operation. ||
|| modifiedAt | **string** (date-time)

The time when the Operation resource was last modified.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| done | **boolean**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **object**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **object**

The normal response of the operation in case of success.
If the original method returns no data on success, such as Delete,
the response is [google.protobuf.Empty](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#google.protobuf.Empty).
If the original method is the standard Create/Update,
the response should be the target resource of the operation.
Any method that returns a long-running operation should document the response type, if any.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|#

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#