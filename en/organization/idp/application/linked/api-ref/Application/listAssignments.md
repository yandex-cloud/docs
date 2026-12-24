---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{applicationId}:listAssignments
    method: get
    path:
      type: object
      properties:
        applicationId:
          description: |-
            **string**
            Required field. ID of the Linked application to list assignments for.
            To get the Linked application ID, make a [ApplicationService.List](/docs/organization/idp/application/linked/mapi-ref/Application/list#List) request.
            The maximum string length in characters is 50.
          type: string
      required:
        - applicationId
      additionalProperties: false
    query:
      type: object
      properties:
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page to return.
            If the number of available results is larger than `pageSize`,
            the service returns a [ListAssignmentsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
            that can be used to get the next page of results in subsequent list requests.
            Acceptable values are 0 to 1000, inclusive.
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. To get the next page of results, set `pageToken`
            to the [ListAssignmentsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
            returned by a previous list request.
            The maximum string length in characters is 2000.
          type: string
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/application/linked/api-ref/Application/listAssignments.md
    type: text/markdown
    title: Markdown version
---

# Linked Application API, REST: Application.ListAssignments

Lists assignments for the specified Linked application.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{applicationId}:listAssignments
```

## Path parameters

Request to list assignments for a Linked application.

#|
||Field | Description ||
|| applicationId | **string**

Required field. ID of the Linked application to list assignments for.
To get the Linked application ID, make a [ApplicationService.List](/docs/organization/idp/application/linked/mapi-ref/Application/list#List) request.

The maximum string length in characters is 50. ||
|#

## Query parameters {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest}

Request to list assignments for a Linked application.

#|
||Field | Description ||
|| pageSize | **string** (int64)

The maximum number of results per page to return.
If the number of available results is larger than `pageSize`,
the service returns a [ListAssignmentsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
that can be used to get the next page of results in subsequent list requests.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Page token. To get the next page of results, set `pageToken`
to the [ListAssignmentsResponse.nextPageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse)
returned by a previous list request.

The maximum string length in characters is 2000. ||
|#

## Response {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsResponse}

**HTTP Code: 200 - OK**

```json
{
  "assignments": [
    {
      "subjectId": "string"
    }
  ],
  "nextPageToken": "string"
}
```

Response message for [ApplicationService.ListAssignments](#ListAssignments).

#|
||Field | Description ||
|| assignments[] | **[Assignment](#yandex.cloud.organizationmanager.v1.idp.application.linked.Assignment)**

List of assignments. ||
|| nextPageToken | **string**

This token allows you to get the next page of results for list requests.
If the number of results is larger than [ListAssignmentsRequest.pageSize](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest),
use the `nextPageToken` as the value for the [ListAssignmentsRequest.pageToken](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListAssignmentsRequest)
query parameter in the next list request. ||
|#

## Assignment {#yandex.cloud.organizationmanager.v1.idp.application.linked.Assignment}

An assignment for the Linked application

#|
||Field | Description ||
|| subjectId | **string**

Required field. ID of the subject to be assigned to the Linked application.
Supported subject categories: UserAccount, ServiceAccount, Group, MetaGroup, PublicGroup.

The maximum string length in characters is 100. ||
|#