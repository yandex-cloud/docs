[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [RADIUS Application API](../index.md) > [Application](index.md) > List

# RADIUS Application API, gRPC: ApplicationService.List

Retrieves the list of RADIUS applications in the specified organization.

## gRPC request

**rpc List ([ListApplicationsRequest](#yandex.cloud.organizationmanager.v1.idp.application.radius.ListApplicationsRequest)) returns ([ListApplicationsResponse](#yandex.cloud.organizationmanager.v1.idp.application.radius.ListApplicationsResponse))**

## ListApplicationsRequest {#yandex.cloud.organizationmanager.v1.idp.application.radius.ListApplicationsRequest}

```json
{
  "organization_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string"
}
```

Request to list RADIUS applications in an organization.

#|
||Field | Description ||
|| organization_id | **string**

Required field. ID of the organization to list applications in.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token for pagination.

The maximum string length in characters is 2000. ||
|| filter | **string**

A filter expression that filters resources listed in the response.

The maximum string length in characters is 1000. ||
|#

## ListApplicationsResponse {#yandex.cloud.organizationmanager.v1.idp.application.radius.ListApplicationsResponse}

```json
{
  "applications": [
    {
      "id": "string",
      "organization_id": "string",
      "name": "string",
      "description": "string",
      "status": "Status",
      "labels": "map<string, string>",
      "created_at": "google.protobuf.Timestamp",
      "updated_at": "google.protobuf.Timestamp",
      "display_name": "string"
    }
  ],
  "next_page_token": "string"
}
```

Response message for [ApplicationService.List](#List).

#|
||Field | Description ||
|| applications[] | **[Application](#yandex.cloud.organizationmanager.v1.idp.application.radius.Application)**

List of RADIUS applications. ||
|| next_page_token | **string**

Token for getting the next page of the list. ||
|#

## Application {#yandex.cloud.organizationmanager.v1.idp.application.radius.Application}

A RADIUS application resource.
Agent deployment settings, including NAS profiles, shared secrets and TLS configuration,
are configured locally on the RADIUS agent.

#|
||Field | Description ||
|| id | **string**

Unique identifier of the RADIUS application. ||
|| organization_id | **string**

ID of the organization that the application belongs to. ||
|| name | **string**

Name of the RADIUS application.
The name is unique within the organization. ||
|| description | **string**

Description of the RADIUS application. ||
|| status | enum **Status**

Current status of the RADIUS application.
Managed through lifecycle operations.

- `CREATING`: The application is in the process of being created.
- `ACTIVE`: The application is active and can be used for authentication.
- `SUSPENDED`: The application is suspended. I.e. authentication via this application is disabled.
- `DELETING`: The application is in the process of being deleted. ||
|| labels | **object** (map<**string**, **string**>)

Resource labels as `` key:value `` pairs. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| updated_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Modification timestamp. ||
|| display_name | **string**

Convenient name of the application. ||
|#