[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [Linked Application API](../index.md) > [Application](index.md) > List

# Linked Application API, gRPC: ApplicationService.List

Retrieves the list of Linked applications in the specified organization.

## gRPC request

**rpc List ([ListApplicationsRequest](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest)) returns ([ListApplicationsResponse](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse))**

## ListApplicationsRequest {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest}

```json
{
  "organization_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string"
}
```

Request to list Linked applications.

#|
||Field | Description ||
|| organization_id | **string**

Required field. ID of the organization to list Linked applications in.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return.
If the number of available results is larger than `page_size`,
the service returns a [ListApplicationsResponse.next_page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. To get the next page of results, set `page_token`
to the [ListApplicationsResponse.next_page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse)
returned by a previous list request.

The maximum string length in characters is 2000. ||
|| filter | **string**

A filter expression that filters resources listed in the response.

The maximum string length in characters is 1000. ||
|#

## ListApplicationsResponse {#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsResponse}

```json
{
  "applications": [
    {
      "id": "string",
      "name": "string",
      "organization_id": "string",
      "description": "string",
      "link": "string",
      "status": "Status",
      "labels": "map<string, string>",
      "created_at": "google.protobuf.Timestamp",
      "updated_at": "google.protobuf.Timestamp",
      "visible_in_my_apps": "bool",
      "display_name": "string"
    }
  ],
  "next_page_token": "string"
}
```

Response message for [ApplicationService.List](#List).

#|
||Field | Description ||
|| applications[] | **[Application](#yandex.cloud.organizationmanager.v1.idp.application.linked.Application)**

List of Linked applications. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests.
If the number of results is larger than [ListApplicationsRequest.page_size](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest),
use the `next_page_token` as the value for the [ListApplicationsRequest.page_token](#yandex.cloud.organizationmanager.v1.idp.application.linked.ListApplicationsRequest)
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
|| organization_id | **string**

ID of the organization that the application belongs to. ||
|| description | **string**

Description of the application. 0-256 characters long. ||
|| link | **string**

Target URL opened when the user clicks the application. ||
|| status | enum **Status**

Current status of the application.

- `CREATING`: The application is in the process of being created.
- `ACTIVE`: The application is active and operational.
- `SUSPENDED`: The application is suspended.
- `DELETING`: The application is in the process of being deleted. ||
|| labels | **object** (map<**string**, **string**>)

Resource labels as `` key:value `` pairs. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| updated_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Modification timestamp. ||
|| visible_in_my_apps | **bool**

Whether the application is visible to assigned users in the My Applications portal.
Default value: false. ||
|| display_name | **string**

Convenient name of the application. ||
|#