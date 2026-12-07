[Документация Yandex Cloud](../../../../../../index.md) > [Yandex Serverless Containers](../../../../../index.md) > Справочник API Triggers v2 > [gRPC (англ.)](../index.md) > [Trigger](index.md) > ListOperations

# Cloud Functions Triggers Service, gRPC: TriggerService.ListOperations

Lists operations for the specified trigger.

## gRPC request

**rpc ListOperations ([ListTriggerOperationsRequest](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsRequest)) returns ([ListTriggerOperationsResponse](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsResponse))**

## ListTriggerOperationsRequest {#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsRequest}

```json
{
  "trigger_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string"
}
```

#|
||Field | Description ||
|| trigger_id | **string**

Required field. ID of the trigger to list operations for. ||
|| page_size | **int64**

The maximum number of results per page that should be returned. If the number of available
results is larger than `pageSize`, the service returns a [ListTriggerOperationsResponse.next_page_token](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. To get the next page of results, set `pageToken` to the
[ListTriggerOperationsResponse.next_page_token](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsResponse) returned by a previous list request.

The maximum string length in characters is 100. ||
|| filter | **string**

A filter expression that filters resources listed in the response.
The expression must specify:
1. The field name. Currently filtering can only be applied to the [Trigger.name](../../../../../../functions/triggers/api-ref/v2/grpc/Trigger/get.md#yandex.cloud.serverless.triggers.v2.Trigger) field.
2. An `=` operator.
3. The value in double quotes (`"`). Must be 3-63 characters long and match the regular expression `[a-z][-a-z0-9]{1,61}[a-z0-9]`.
Example of a filter: `name=my-function`.

The maximum string length in characters is 1000. ||
|#

## ListTriggerOperationsResponse {#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsResponse}

```json
{
  "operations": [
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
  ],
  "next_page_token": "string"
}
```

#|
||Field | Description ||
|| operations[] | **[Operation](#yandex.cloud.operation.Operation)**

List of operations for the specified trigger. ||
|| next_page_token | **string**

Token for getting the next page of the list. If the number of results is greater than
the specified [ListTriggerOperationsRequest.page_size](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsRequest), use `nextPageToken` as the value
for the [ListTriggerOperationsRequest.page_token](#yandex.cloud.serverless.triggers.v2.ListTriggerOperationsRequest) parameter in the next list request.
Each subsequent page will have its own `nextPageToken` to continue paging through the results. ||
|#

## Operation {#yandex.cloud.operation.Operation}

An Operation resource. For more information, see [Operation](../../../../../../api-design-guide/concepts/operation.md).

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