[Документация Yandex Cloud](../../../../../index.md) > [Yandex Managed Service for Kubernetes](../../../../index.md) > Справочник API > [Kubernetes Marketplace gRPC (англ.)](../index.md) > [HelmRelease](index.md) > Install

# Kubernetes Marketplace, gRPC: HelmReleaseService.Install

Installs Helm release into specified Kubernetes Cluster.


## gRPC request

**rpc Install ([InstallHelmReleaseRequest](#yandex.cloud.k8s.marketplace.v1.InstallHelmReleaseRequest)) returns ([operation.Operation](#yandex.cloud.operation.Operation))**

## InstallHelmReleaseRequest {#yandex.cloud.k8s.marketplace.v1.InstallHelmReleaseRequest}

```json
{
  "cluster_id": "string",
  "product_version_id": "string",
  "user_values": [
    {
      "key": "string",
      "value": {
        // Includes only one of the fields `typed_value`
        "typed_value": "string"
        // end of the list of possible fields
      }
    }
  ],
  "federation_id": "google.protobuf.StringValue"
}
```

#|
||Field | Description ||
|| cluster_id | **string**

Required field. The ID of the Kubernetes cluster where the Helm release is to be installed. ||
|| product_version_id | **string**

The product version ID to install. ||
|| user_values[] | **[ValueWithKey](#yandex.cloud.k8s.marketplace.v1.ValueWithKey)**

User-defined values for the Helm chart during installation. ||
|| federation_id | **[google.protobuf.StringValue](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/string-value)**

Federation ID stored as installation metadata. Omit or pass an empty string to store no ID. ||
|#

## ValueWithKey {#yandex.cloud.k8s.marketplace.v1.ValueWithKey}

#|
||Field | Description ||
|| key | **string**

Required field. The key associated with the value. ||
|| value | **[Value](#yandex.cloud.k8s.marketplace.v1.Value)**

The value associated with the key. ||
|#

## Value {#yandex.cloud.k8s.marketplace.v1.Value}

#|
||Field | Description ||
|| typed_value | **string**

The typed string value.

Includes only one of the fields `typed_value`. ||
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

An Operation resource. For more information, see [Operation](../../../../../api-design-guide/concepts/operation.md).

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