---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications
    method: get
    path: null
    query:
      type: object
      properties:
        organizationId:
          description: |-
            **string**
            Required field. ID of the organization to list Linked applications in.
            The maximum string length in characters is 50.
          type: string
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page to return.
            If the number of available results is larger than `pageSize`,
            the service returns a [ListApplicationsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
            that can be used to get the next page of results in subsequent list requests.
            Default value: 100.
            Acceptable values are 0 to 1000, inclusive.
          default: '100'
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. To get the next page of results, set `pageToken`
            to the [ListApplicationsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
            returned by a previous list request.
            The maximum string length in characters is 2000.
          type: string
        filter:
          description: |-
            **string**
            A filter expression that filters resources listed in the response.
            The maximum string length in characters is 1000.
          type: string
      required:
        - organizationId
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/application/linked/api-ref/Application/list.md
    type: text/markdown
    title: Markdown version
---

# Linked Application API, REST: Application.List

Retrieves the list of Linked applications in the specified organization.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications
```

## Query parameters {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest}

Request to list Linked applications.

#|
||Field | Description ||
|| organizationId | **string**

Required field. ID of the organization to list Linked applications in.

The maximum string length in characters is 50. ||
|| pageSize | **string** (int64)

The maximum number of results per page to return.
If the number of available results is larger than `pageSize`,
the service returns a [ListApplicationsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Page token. To get the next page of results, set `pageToken`
to the [ListApplicationsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
returned by a previous list request.

The maximum string length in characters is 2000. ||
|| filter | **string**

A filter expression that filters resources listed in the response.

The maximum string length in characters is 1000. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse}

**HTTP Code: 200 - OK**

```json
{
  "applications": [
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
  ],
  "nextPageToken": "string"
}
```

Response message for [ApplicationService.List](#List).

#|
||Field | Description ||
|| applications[] | **[Application](#yandex.cloud.organizationmanager.v1.idp.application.linked.Application)**

List of Linked applications. ||
|| nextPageToken | **string**

This token allows you to get the next page of results for list requests.
If the number of results is larger than [ListApplicationsRequest.pageSize](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest),
use the `nextPageToken` as the value for the [ListApplicationsRequest.pageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest)
query parameter in the next list request. ||
|#

## Application {#yandex.cloud.organizationmanager.v1.idp.application.linked.Application}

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