[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity and Access Management](../../../../../../index.md) > Справочник API > gRPC (англ.) > Workload Identity > [Federation](../index.md) > [Federation](index.md) > ListAccessBindings

# Federation, gRPC: FederationService.ListAccessBindings

Lists access bindings for the specified OIDC workload identity federation.

## gRPC request

**rpc ListAccessBindings ([access.ListAccessBindingsRequest](#yandex.cloud.access.ListAccessBindingsRequest)) returns ([access.ListAccessBindingsResponse](#yandex.cloud.access.ListAccessBindingsResponse))**

## access.ListAccessBindingsRequest {#yandex.cloud.access.ListAccessBindingsRequest}

```json
{
  "resource_id": "string",
  "page_size": "int64",
  "page_token": "string"
}
```

#|
||Field | Description ||
|| resource_id | **string**

Required field. ID of the resource to list access bindings for.
To get the resource ID, use a corresponding List request.
For example, use the [yandex.cloud.resourcemanager.v1.CloudService.List](../../../../../../../resource-manager/api-ref/grpc/Cloud/list.md#List) request to get the Cloud resource ID.

The maximum string length in characters is 64. ||
|| page_size | **int64**

The maximum number of results per page that should be returned. If the number of available
results is larger than `page_size`,
the service returns a [ListAccessBindingsResponse.next_page_token](#yandex.cloud.access.ListAccessBindingsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token. Set `page_token`
to the [ListAccessBindingsResponse.next_page_token](#yandex.cloud.access.ListAccessBindingsResponse)
returned by a previous list request to get the next page of results.

The maximum string length in characters is 2000. ||
|#

## access.ListAccessBindingsResponse {#yandex.cloud.access.ListAccessBindingsResponse}

```json
{
  "access_bindings": [
    {
      "role_id": "string",
      "subject": {
        "id": "string",
        "type": "string"
      },
      "cel_expression": "string"
    }
  ],
  "next_page_token": "string"
}
```

#|
||Field | Description ||
|| access_bindings[] | **[AccessBinding](#yandex.cloud.access.AccessBinding)**

List of access bindings for the specified resource. ||
|| next_page_token | **string**

This token allows you to get the next page of results for list requests. If the number of results
is larger than [ListAccessBindingsRequest.page_size](#yandex.cloud.access.ListAccessBindingsRequest), use
the `next_page_token` as the value
for the [ListAccessBindingsRequest.page_token](#yandex.cloud.access.ListAccessBindingsRequest) query parameter
in the next list request. Each subsequent list request will have its own
`next_page_token` to continue paging through the results. ||
|#

## AccessBinding {#yandex.cloud.access.AccessBinding}

#|
||Field | Description ||
|| role_id | **string**

Required field. ID of the [yandex.cloud.iam.v1.Role](../../../../../../api-ref/grpc/Role/get.md#yandex.cloud.iam.v1.Role) that is assigned to the `subject`.

The maximum string length in characters is 64. ||
|| subject | **[Subject](#yandex.cloud.access.Subject)**

Required field. Identity for which access binding is being created.
It can represent an account with a unique ID or several accounts with a system identifier. ||
|| cel_expression | **string**

CEL expression that must evaluate to true for the binding to apply.
An empty expression does not restrict the binding.
Only supported for services:
* [yandex.cloud.resourcemanager.v1.CloudService](../../../../../../../resource-manager/api-ref/grpc/Cloud/index.md)
* [yandex.cloud.resourcemanager.v1.FolderService](../../../../../../../resource-manager/api-ref/grpc/Folder/index.md)
* [yandex.cloud.organizationmanager.v1.OrganizationService](../../../../../../../organization/api-ref/grpc/Organization/index.md)

The maximum string length in characters is 1024. ||
|#

## Subject {#yandex.cloud.access.Subject}

#|
||Field | Description ||
|| id | **string**

Required field. ID of the subject.
It can contain one of the following values:
* `allAuthenticatedUsers`: A special public group that represents anyone
who is authenticated. It can be used only if the `type` is `system`.
* `allUsers`: A special public group that represents anyone. No authentication is required.
For example, you don't need to specify the IAM token in an API query.
It can be used only if the `type` is `system`.
* `group:organization:<id>:users`: A special system group that represents all members of organization
with given &lt;id&gt;. It can be used only if the `type` is `system`.
* `group:federation:<id>:users`: A special system group that represents all users of federation
with given &lt;id&gt;. It can be used only if the `type` is `system`.
* `group:userpool:<id>:users`: A special system group that represents all users of userpool
with given &lt;id&gt;. It can be used only if the `type` is `system`.
* `<cloud generated id>`: An identifier that represents a subject.
It can be used only if the `type` is `group`, `invitee`, `serviceAccount` or `userAccount`.

The maximum string length in characters is 100. ||
|| type | **string**

Required field. Type of the subject.
It can contain one of the following values:
* `invitee`: An existing or new user who has been invited to the organization but has not yet accepted the invitation.
* `group`: A group of users. This type represents the [yandex.cloud.organizationmanager.v1.Group](../../../../../../../organization/api-ref/grpc/Group/get.md#yandex.cloud.organizationmanager.v1.Group) resource.
* `userAccount`: An account on Yandex ID. This type represents the [yandex.cloud.iam.v1.UserAccount](../../../../../../api-ref/grpc/UserAccount/get.md#yandex.cloud.iam.v1.UserAccount) resource.
* `serviceAccount`: A service account. This type represents the [yandex.cloud.iam.v1.ServiceAccount](../../../../../../api-ref/grpc/ServiceAccount/get.md#yandex.cloud.iam.v1.ServiceAccount) resource.
* `system`: System group. This type represents several accounts with a common system identifier.
For more information, see [Subject to which the role is assigned](../../../../../../concepts/access-control/index.md#subject).

The maximum string length in characters is 100. ||
|#