---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{resourceId}:listAccessBindings
    method: get
    path:
      type: object
      properties:
        resourceId:
          description: |-
            **string**
            Required field. ID of the resource to list access bindings for.
            To get the resource ID, use a corresponding List request.
            For example, use the [yandex.cloud.resourcemanager.v1.CloudService.List](/docs/resource-manager/api-ref/Cloud/list#List) request to get the Cloud resource ID.
            The maximum string length in characters is 64.
          type: string
      required:
        - resourceId
      additionalProperties: false
    query:
      type: object
      properties:
        pageSize:
          description: |-
            **string** (int64)
            The maximum number of results per page that should be returned. If the number of available
            results is larger than `pageSize`,
            the service returns a [ListAccessBindingsResponse.nextPageToken](#yandex.cloud.access.ListAccessBindingsResponse)
            that can be used to get the next page of results in subsequent list requests.
            Default value: 100.
            Acceptable values are 0 to 1000, inclusive.
          default: '100'
          type: string
          format: int64
        pageToken:
          description: |-
            **string**
            Page token. Set `pageToken`
            to the [ListAccessBindingsResponse.nextPageToken](#yandex.cloud.access.ListAccessBindingsResponse)
            returned by a previous list request to get the next page of results.
            The maximum string length in characters is 2000.
          type: string
      additionalProperties: false
    body: null
    definitions: null
alternate:
  - href: en/organization/idp/application/linked/api-ref/Application/listAccessBindings.md
    type: text/markdown
    title: Markdown version
---

# Linked Application API, REST: Application.ListAccessBindings

Lists access bindings for the specified Linked application.

## HTTP request

```
GET https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/linked/applications/{resourceId}:listAccessBindings
```

## Path parameters

#|
||Field | Description ||
|| resourceId | **string**

Required field. ID of the resource to list access bindings for.
To get the resource ID, use a corresponding List request.
For example, use the [yandex.cloud.resourcemanager.v1.CloudService.List](/docs/resource-manager/api-ref/Cloud/list#List) request to get the Cloud resource ID.

The maximum string length in characters is 64. ||
|#

## Query parameters {#yandex.cloud.access.ListAccessBindingsRequest}

#|
||Field | Description ||
|| pageSize | **string** (int64)

The maximum number of results per page that should be returned. If the number of available
results is larger than `pageSize`,
the service returns a [ListAccessBindingsResponse.nextPageToken](#yandex.cloud.access.ListAccessBindingsResponse)
that can be used to get the next page of results in subsequent list requests.
Default value: 100.

Acceptable values are 0 to 1000, inclusive. ||
|| pageToken | **string**

Page token. Set `pageToken`
to the [ListAccessBindingsResponse.nextPageToken](#yandex.cloud.access.ListAccessBindingsResponse)
returned by a previous list request to get the next page of results.

The maximum string length in characters is 2000. ||
|#

## Response {#yandex.cloud.access.ListAccessBindingsResponse}

**HTTP Code: 200 - OK**

```json
{
  "accessBindings": [
    {
      "roleId": "string",
      "subject": {
        "id": "string",
        "type": "string"
      },
      "celExpression": "string"
    }
  ],
  "nextPageToken": "string"
}
```

#|
||Field | Description ||
|| accessBindings[] | **[AccessBinding](#yandex.cloud.access.AccessBinding)**

List of access bindings for the specified resource. ||
|| nextPageToken | **string**

This token allows you to get the next page of results for list requests. If the number of results
is larger than [ListAccessBindingsRequest.pageSize](#yandex.cloud.access.ListAccessBindingsRequest), use
the `nextPageToken` as the value
for the [ListAccessBindingsRequest.pageToken](#yandex.cloud.access.ListAccessBindingsRequest) query parameter
in the next list request. Each subsequent list request will have its own
`nextPageToken` to continue paging through the results. ||
|#

## AccessBinding {#yandex.cloud.access.AccessBinding}

#|
||Field | Description ||
|| roleId | **string**

Required field. ID of the [yandex.cloud.iam.v1.Role](/docs/iam/api-ref/Role/get#yandex.cloud.iam.v1.Role) that is assigned to the `subject`.

The maximum string length in characters is 64. ||
|| subject | **[Subject](#yandex.cloud.access.Subject)**

Required field. Identity for which access binding is being created.
It can represent an account with a unique ID or several accounts with a system identifier. ||
|| celExpression | **string**

CEL expression that must evaluate to true for the binding to apply.
An empty expression does not restrict the binding.
Only supported for services:
* [yandex.cloud.resourcemanager.v1.CloudService](/docs/resource-manager/api-ref/Cloud/)
* [yandex.cloud.resourcemanager.v1.FolderService](/docs/resource-manager/api-ref/Folder/)
* [yandex.cloud.organizationmanager.v1.OrganizationService](/docs/organization/api-ref/Organization/)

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
* `group`: A group of users. This type represents the [yandex.cloud.organizationmanager.v1.Group](/docs/organization/api-ref/Group/get#yandex.cloud.organizationmanager.v1.Group) resource.
* `userAccount`: An account on Yandex ID. This type represents the [yandex.cloud.iam.v1.UserAccount](/docs/iam/api-ref/UserAccount/get#yandex.cloud.iam.v1.UserAccount) resource.
* `serviceAccount`: A service account. This type represents the [yandex.cloud.iam.v1.ServiceAccount](/docs/iam/api-ref/ServiceAccount/get#yandex.cloud.iam.v1.ServiceAccount) resource.
* `system`: System group. This type represents several accounts with a common system identifier.
For more information, see [Subject to which the role is assigned](/docs/iam/concepts/access-control/#subject).

The maximum string length in characters is 100. ||
|#