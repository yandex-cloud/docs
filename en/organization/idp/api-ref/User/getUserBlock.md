---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/users/{userId}:getUserBlock
    method: get
    path:
      type: object
      properties:
        userId:
          description: |-
            **string**
            Required field. ID of the user to check.
            The maximum string length in characters is 50.
          type: string
      required:
        - userId
      additionalProperties: false
    query: null
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/api-ref/User/getUserBlock.md
    type: text/markdown
    title: Markdown version
---

# Identity Provider API, REST: User.GetUserBlock

Returns the current sign-in block caused by failed password attempts for the specified user.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/users/{userId}:getUserBlock
```

## Path parameters

Request to get the sign-in block for a user.

#|
||Field | Description ||
|| userId | **string**

Required field. ID of the user to check.

The maximum string length in characters is 50. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.GetUserBlockResponse}

**HTTP Code: 200 - OK**

```json
{
  "userBlock": {
    "expiresAt": "string"
  }
}
```

Response for the [UserService.GetUserBlock](#GetUserBlock) operation.

#|
||Field | Description ||
|| userBlock | **[UserBlock](#yandex.cloud.organizationmanager.v1.idp.UserBlock)**

Active sign-in block with the latest expiration time. Omitted if the user has no active blocks. ||
|#

## UserBlock {#yandex.cloud.organizationmanager.v1.idp.UserBlock}

A temporary sign-in block caused by failed password attempts.

#|
||Field | Description ||
|| expiresAt | **string** (date-time)

Time when the block expires.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|#