---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{applicationId}
    method: get
    path:
      type: object
      properties:
        applicationId:
          description: |-
            **string**
            Required field. ID of the Linked application to return.
            To get the Linked application ID, make a [ApplicationService.List](/docs/organization/idp/application/linked/mapi-ref/Application/list#List) request.
            The maximum string length in characters is 50.
          type: string
      required:
        - applicationId
      additionalProperties: false
    query: null
    body: null
    definitions: null
alternate:
  - href: ru/organization/idp/application/linked/api-ref/Application/get.md
    type: text/markdown
    title: Markdown version
---

# Linked Application API, REST: Application.Get

Returns the specified Linked application resource.
To get the list of available Linked applications, make a [List](/docs/organization/idp/application/linked/mapi-ref/Application/list#List) request.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{applicationId}
```

## Path parameters

Request to get a Linked application.

#|
||Field | Description ||
|| applicationId | **string**

Required field. ID of the Linked application to return.
To get the Linked application ID, make a [ApplicationService.List](/docs/organization/idp/application/linked/mapi-ref/Application/list#List) request.

The maximum string length in characters is 50. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.application.linked.Application}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "name": "string",
  "organizationId": "string",
  "description": "string",
  "link": "string",
  "status": "string",
  "labels": "object",
  "createdAt": "string",
  "updatedAt": "string",
  "visibleInMyApps": "boolean",
  "displayName": "string"
}
```

A Linked application resource.

#|
||Field | Description ||
|| id | **string**

ID of the application. ||
|| name | **string**

Name of the application.
The name is unique within the organization. 1-63 characters long. ||
|| organizationId | **string**

ID of the organization that the application belongs to. ||
|| description | **string**

Description of the application. 0-256 characters long. ||
|| link | **string**

Target URL opened when the user clicks the application. ||
|| status | **enum** (Status)

Current status of the application.

- `CREATING`: The application is in the process of being created.
- `ACTIVE`: The application is active and operational.
- `SUSPENDED`: The application is suspended.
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
|| visibleInMyApps | **boolean**

Whether the application is visible to assigned users in the My Applications portal.
Default value: false. ||
|| displayName | **string**

Convenient name of the application. ||
|#