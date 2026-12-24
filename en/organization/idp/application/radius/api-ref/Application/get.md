---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/radius/applications/{applicationId}
    method: get
    path:
      type: object
      properties:
        applicationId:
          description: |-
            **string**
            Required field. ID of the RADIUS application to return.
            The maximum string length in characters is 50.
          type: string
      required:
        - applicationId
      additionalProperties: false
    query: null
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/application/radius/api-ref/Application/get.md
    type: text/markdown
    title: Markdown version
---

# RADIUS Application API, REST: Application.Get

Returns the specified RADIUS application.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/radius/applications/{applicationId}
```

## Path parameters

Request to get a RADIUS application by ID.

#|
||Field | Description ||
|| applicationId | **string**

Required field. ID of the RADIUS application to return.

The maximum string length in characters is 50. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.application.radius.Application}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "organizationId": "string",
  "name": "string",
  "description": "string",
  "status": "string",
  "labels": "object",
  "createdAt": "string",
  "updatedAt": "string",
  "displayName": "string"
}
```

A RADIUS application resource.
Agent deployment settings, including NAS profiles, shared secrets and TLS configuration,
are configured locally on the RADIUS agent.

#|
||Field | Description ||
|| id | **string**

Unique identifier of the RADIUS application. ||
|| organizationId | **string**

ID of the organization that the application belongs to. ||
|| name | **string**

Name of the RADIUS application.
The name is unique within the organization. ||
|| description | **string**

Description of the RADIUS application. ||
|| status | **enum** (Status)

Current status of the RADIUS application.
Managed through lifecycle operations.

- `CREATING`: The application is in the process of being created.
- `ACTIVE`: The application is active and can be used for authentication.
- `SUSPENDED`: The application is suspended. I.e. authentication via this application is disabled.
- `DELETING`: The application is in the process of being deleted. ||
|| labels | **object** (map<**string**, **string**>)

Resource labels as `` key:value `` pairs. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| updatedAt | **string** (date-time)

Modification timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| displayName | **string**

Convenient name of the application. ||
|#