[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [SAML Application API](../index.md) > [SignatureCertificate](index.md) > Upload

# SAML Application API, gRPC: SignatureCertificateService.Upload

Uploads a service provider certificate for encrypting SAML responses.
For SIGN_RESPONSE, use [SignatureCertificateService.Create](../../../mapi-ref/grpc/SignatureCertificate/create#Create).

## gRPC request

**rpc Upload ([UploadSignatureCertificateRequest](#yandex.cloud.organizationmanager.v1.idp.application.saml.UploadSignatureCertificateRequest)) returns ([operation.Operation](#yandex.cloud.operation.Operation))**

## UploadSignatureCertificateRequest {#yandex.cloud.organizationmanager.v1.idp.application.saml.UploadSignatureCertificateRequest}

```json
{
  "application_id": "string",
  "type": "SignatureCertificateType",
  "content": "string"
}
```

Request to upload a service provider certificate.

#|
||Field | Description ||
|| application_id | **string**

Required field. ID of the SAML application to upload the certificate for.

The maximum string length in characters is 50. ||
|| type | enum **SignatureCertificateType**

Required field. Intended use of the certificate.

- `SIGN_RESPONSE`: Sign SAML responses.
- `ENCRYPT_RESPONSE`: Encrypt assertions in SAML responses. ||
|| content | **string**

Required field. Raw content of certificate file.

The maximum string length in characters is 8000. ||
|#

## operation.Operation {#yandex.cloud.operation.Operation}

```json
{
  "id": "string",
  "description": "string",
  "created_at": "google.protobuf.Timestamp",
  "created_by": "string",
  "modified_at": "google.protobuf.Timestamp",
  "done": "bool",
  "metadata": "google.protobuf.Any",
  // Includes only one of the fields `error`, `response`
  "error": "google.rpc.Status",
  "response": "google.protobuf.Any"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](../../../../../../../api-design-guide/concepts/operation.md).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| created_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Creation timestamp. ||
|| created_by | **string**

ID of the user or service account who initiated the operation. ||
|| modified_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

The time when the Operation resource was last modified. ||
|| done | **bool**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[google.rpc.Status](https://cloud.google.com/tasks/docs/reference/rpc/google.rpc#status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **[google.protobuf.Any](https://developers.google.com/protocol-buffers/docs/proto3#any)**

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