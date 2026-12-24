[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [Linked Application API](../index.md) > [Application](index.md) > Get

# Linked Application API, gRPC: ApplicationService.Get

Returns the specified Linked application resource.
To get the list of available Linked applications, make a [List](../../../mapi-ref/grpc/Application/list#List) request.

## gRPC request

**rpc Get ([GetApplicationRequest](#yandex.cloud.organizationmanager.v1.idp.application.linked.GetApplicationRequest)) returns ([Application](#yandex.cloud.organizationmanager.v1.idp.application.linked.Application))**

## GetApplicationRequest {#yandex.cloud.organizationmanager.v1.idp.application.linked.GetApplicationRequest}

```json
{
  "application_id": "string"
}
```

Request to get a Linked application.

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the Linked application to return.
To get the Linked application ID, make a [ApplicationService.List](../../../mapi-ref/grpc/Application/list#List) request.

The maximum string length in characters is 50. ||
|#

## Application {#yandex.cloud.organizationmanager.v1.idp.application.linked.Application}

```json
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
```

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