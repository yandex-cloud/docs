[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [RADIUS Application API](../index.md) > [Application](index.md) > Get

# RADIUS Application API, gRPC: ApplicationService.Get

Returns the specified RADIUS application.

## gRPC request

**rpc Get ([GetApplicationRequest](#yandex.cloud.organizationmanager.v1.idp.application.radius.GetApplicationRequest)) returns ([Application](#yandex.cloud.organizationmanager.v1.idp.application.radius.Application))**

## GetApplicationRequest {#yandex.cloud.organizationmanager.v1.idp.application.radius.GetApplicationRequest}

```json
{
  "application_id": "string"
}
```

Request to get a RADIUS application by ID.

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the RADIUS application to return.

The maximum string length in characters is 50. ||
|#

## Application {#yandex.cloud.organizationmanager.v1.idp.application.radius.Application}

```json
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
```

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