---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/saml/federations/{federationId}/groupMapping/items
    method: patch
    path:
      type: object
      properties:
        federationId:
          description: |-
            **string**
            Required field. Federation the group mapping update is requested
            The maximum string length in characters is 50.
          type: string
      required:
        - federationId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        groupMappingItemDeltas:
          description: |-
            **[GroupMappingItemDelta](#yandex.cloud.organizationmanager.v1.GroupMappingItemDelta)**
            A collection of mapping items to add or remove (ignores update_fields).
            The number of elements must be in the range 1-1000.
          type: array
          items:
            $ref: '#/definitions/GroupMappingItemDelta'
      additionalProperties: false
    definitions:
      GroupMappingItem:
        type: object
        properties:
          externalGroupId:
            description: |-
              **string**
              Required field. External group id (received from identity provider)
              The maximum string length in characters is 1000.
            type: string
          internalGroupId:
            description: |-
              **string**
              Required field. Internal cloud group id
              The maximum string length in characters is 50.
            type: string
        required:
          - externalGroupId
          - internalGroupId
      GroupMappingItemDelta:
        type: object
        properties:
          item:
            description: |-
              **[GroupMappingItem](#yandex.cloud.organizationmanager.v1.GroupMappingItem)**
              Group mapping item to add or remove.
            $ref: '#/definitions/GroupMappingItem'
          action:
            description: |-
              **enum** (Action)
              Action to apply to the item.
              - `ADD`: Group mapping item is to be added
              - `REMOVE`: Group mapping item is to be removed
            type: string
            enum:
              - ACTION_UNSPECIFIED
              - ADD
              - REMOVE
alternate:
  - href: ru/organization/api-ref/GroupMapping/updateItems.md
    type: text/markdown
    title: Markdown version
---

# Identity Hub API, REST: GroupMapping.UpdateItems

Updates group mapping items for a specified federation
Errors:
- if federation is not found
- if internal group in the mapping added does not exist
In case of any error, no changes are applied to existing group mapping
This call is idempotent. The following actions do nothing:
- adding group mapping items that are already present
- removing group mapping items that are not present
Such parts of request will be ignored. Others will be applied.

## HTTP request

```
PATCH https://organization-manager.{{ api-host }}/organization-manager/v1/saml/federations/{federationId}/groupMapping/items
```

## Path parameters

Request for updating group mapping configuration

#|
||Field | Description ||
|| federationId | **string**

Required field. Federation the group mapping update is requested

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.organizationmanager.v1.UpdateGroupMappingItemsRequest}

```json
{
  "groupMappingItemDeltas": [
    {
      "item": {
        "externalGroupId": "string",
        "internalGroupId": "string"
      },
      "action": "string"
    }
  ]
}
```

Request for updating group mapping configuration

#|
||Field | Description ||
|| groupMappingItemDeltas[] | **[GroupMappingItemDelta](#yandex.cloud.organizationmanager.v1.GroupMappingItemDelta)**

A collection of mapping items to add or remove (ignores update_fields).

The number of elements must be in the range 1-1000. ||
|#

## GroupMappingItemDelta {#yandex.cloud.organizationmanager.v1.GroupMappingItemDelta}

Message describes the user's request to change (add or remove) a single group mapping.

#|
||Field | Description ||
|| item | **[GroupMappingItem](#yandex.cloud.organizationmanager.v1.GroupMappingItem)**

Group mapping item to add or remove. ||
|| action | **enum** (Action)

Action to apply to the item.

- `ADD`: Group mapping item is to be added
- `REMOVE`: Group mapping item is to be removed ||
|#

## GroupMappingItem {#yandex.cloud.organizationmanager.v1.GroupMappingItem}

Group mapping represents which external (federated) groups should match which internal (cloud) groups

#|
||Field | Description ||
|| externalGroupId | **string**

Required field. External group id (received from identity provider)

The maximum string length in characters is 1000. ||
|| internalGroupId | **string**

Required field. Internal cloud group id

The maximum string length in characters is 50. ||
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