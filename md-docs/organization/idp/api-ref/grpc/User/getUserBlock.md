[Документация Yandex Cloud](../../../../../index.md) > [Yandex Identity Hub](../../../../index.md) > Справочник API > gRPC (англ.) > [Identity Provider API](../index.md) > [User](index.md) > GetUserBlock

# Identity Provider API, gRPC: UserService.GetUserBlock

Returns the current sign-in block caused by failed password attempts for the specified user.

## gRPC request

**rpc GetUserBlock ([GetUserBlockRequest](#yandex.cloud.organizationmanager.v1.idp.GetUserBlockRequest)) returns ([GetUserBlockResponse](#yandex.cloud.organizationmanager.v1.idp.GetUserBlockResponse))**

## GetUserBlockRequest {#yandex.cloud.organizationmanager.v1.idp.GetUserBlockRequest}

```json
{
  "user_id": "string"
}
```

Request to get the sign-in block for a user.

#|
||Field | Description ||
|| user_id | **string**

Required field. ID of the user to check.

The maximum string length in characters is 50. ||
|#

## GetUserBlockResponse {#yandex.cloud.organizationmanager.v1.idp.GetUserBlockResponse}

```json
{
  "user_block": {
    "expires_at": "google.protobuf.Timestamp"
  }
}
```

Response for the [UserService.GetUserBlock](#GetUserBlock) operation.

#|
||Field | Description ||
|| user_block | **[UserBlock](#yandex.cloud.organizationmanager.v1.idp.UserBlock)**

Active sign-in block with the latest expiration time. Omitted if the user has no active blocks. ||
|#

## UserBlock {#yandex.cloud.organizationmanager.v1.idp.UserBlock}

A temporary sign-in block caused by failed password attempts.

#|
||Field | Description ||
|| expires_at | **[google.protobuf.Timestamp](https://developers.google.com/protocol-buffers/docs/reference/google.protobuf#timestamp)**

Time when the block expires. ||
|#