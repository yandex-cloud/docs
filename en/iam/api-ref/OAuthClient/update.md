---
editable: false
apiPlayground:
  - url: https://iam.{{ api-host }}/iam/v1/oauthClients/{oauthClientId}
    method: patch
    path:
      type: object
      properties:
        oauthClientId:
          description: |-
            **string**
            Required field. ID of the OAuthClient resource to update.
            To get the oauth client ID, use a [OAuthClientService.List](/docs/iam/api-ref/OAuthClient/list#List) request.
            The maximum string length in characters is 50.
          type: string
      required:
        - oauthClientId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        updateMask:
          description: |-
            **string** (field-mask)
            A comma-separated names off ALL fields to be updated.
            Only the specified fields will be changed. The others will be left untouched.
            If the field is specified in `` updateMask `` and no value for that field was sent in the request,
            the field's value will be reset to the default. The default value for most fields is null or 0.
            If `` updateMask `` is not sent in the request, all fields' values will be updated.
            Fields specified in the request will be updated to provided values.
            The rest of the fields will be reset to the default.
          type: string
          format: field-mask
        name:
          description: |-
            **string**
            Required field. Name of the oauth client.
            The name must be unique within folder.
            Value must match the regular expression ` [a-z]([-a-z0-9]{0,61}[a-z0-9])? `.
          pattern: '[a-z]([-a-z0-9]{0,61}[a-z0-9])?'
          type: string
        redirectUris:
          description: |-
            **string**
            List of redirect uries allowed for the oauth client.
            The maximum string length in characters for each value is 1000. The maximum number of elements is 1000.
          type: array
          items:
            type: string
        scopes:
          description: |-
            **string**
            List of oauth scopes requested by the oauth client.
            The maximum string length in characters for each value is 255. Each value must match the regular expression ` [!#-\[\]-~]+ `. The maximum number of elements is 1000.
          pattern: '[!#-\[\]-~]+'
          type: array
          items:
            type: string
        authenticationMethods:
          description: |-
            **string**
            List of authentication methods allowed for the oauth client.
            The maximum string length in characters for each value is 255. The maximum number of elements is 1000.
          type: array
          items:
            type: string
        postLogoutRedirectUris:
          description: |-
            **string**
            List of URIs to which users can be redirected after signing out of the oauth client.
            The maximum string length in characters for each value is 1000. The maximum number of elements is 1000.
          type: array
          items:
            type: string
        pkceRequired:
          description: |-
            **boolean**
            Whether PKCE (Proof Key for Code Exchange) is required for the oauth client during the authorization code flow.
          type: boolean
        initiateLoginUri:
          description: |-
            **string**
            URI where third-party initiated login requests are sent to the oauth client.
            The maximum string length in characters is 1000.
          type: string
      required:
        - name
      additionalProperties: false
    definitions: null
alternate:
  - href: en/iam/api-ref/OAuthClient/update.md
    type: text/markdown
    title: Markdown version
---

# Identity and Access Management API, REST: OAuthClient.Update

Updates the specified oauth client.

## HTTP request

```
PATCH https://iam.{{ api-host }}/iam/v1/oauthClients/{oauthClientId}
```

## Path parameters

#|
||Field | Description ||
|| oauthClientId | **string**

Required field. ID of the OAuthClient resource to update.
To get the oauth client ID, use a [OAuthClientService.List](/docs/iam/api-ref/OAuthClient/list#List) request.

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.iam.v1.UpdateOAuthClientRequest}

```json
{
  "updateMask": "string",
  "name": "string",
  "redirectUris": [
    "string"
  ],
  "scopes": [
    "string"
  ],
  "authenticationMethods": [
    "string"
  ],
  "postLogoutRedirectUris": [
    "string"
  ],
  "pkceRequired": "boolean",
  "initiateLoginUri": "string"
}
```

#|
||Field | Description ||
|| updateMask | **string** (field-mask)

A comma-separated names off ALL fields to be updated.
Only the specified fields will be changed. The others will be left untouched.
If the field is specified in `` updateMask `` and no value for that field was sent in the request,
the field's value will be reset to the default. The default value for most fields is null or 0.

If `` updateMask `` is not sent in the request, all fields' values will be updated.
Fields specified in the request will be updated to provided values.
The rest of the fields will be reset to the default. ||
|| name | **string**

Required field. Name of the oauth client.
The name must be unique within folder.

Value must match the regular expression ` [a-z]([-a-z0-9]{0,61}[a-z0-9])? `. ||
|| redirectUris[] | **string**

List of redirect uries allowed for the oauth client.

The maximum string length in characters for each value is 1000. The maximum number of elements is 1000. ||
|| scopes[] | **string**

List of oauth scopes requested by the oauth client.

The maximum string length in characters for each value is 255. Each value must match the regular expression ` [!#-\[\]-~]+ `. The maximum number of elements is 1000. ||
|| authenticationMethods[] | **string**

List of authentication methods allowed for the oauth client.

The maximum string length in characters for each value is 255. The maximum number of elements is 1000. ||
|| postLogoutRedirectUris[] | **string**

List of URIs to which users can be redirected after signing out of the oauth client.

The maximum string length in characters for each value is 1000. The maximum number of elements is 1000. ||
|| pkceRequired | **boolean**

Whether PKCE (Proof Key for Code Exchange) is required for the oauth client during the authorization code flow. ||
|| initiateLoginUri | **string**

URI where third-party initiated login requests are sent to the oauth client.

The maximum string length in characters is 1000. ||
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