---
editable: false
apiPlayground:
  - url: https://private-ca.certificate-manager.{{ api-host }}/privateca/v1/privateCertificates/{resourceId}:updateAccessBindings
    method: patch
    path:
      type: object
      properties:
        resourceId:
          description: |-
            **string**
            Required field. ID of the resource for which access bindings are being updated.
            The maximum string length in characters is 64.
          type: string
      required:
        - resourceId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        accessBindingDeltas:
          description: |-
            **[AccessBindingDelta](#yandex.cloud.access.AccessBindingDelta)**
            Updates to access bindings.
            The number of elements must be in the range 1-1000.
          type: array
          items:
            $ref: '#/definitions/AccessBindingDelta'
      additionalProperties: false
    definitions:
      BaseRDN:
        type: object
        properties:
          country:
            description: |-
              **string**
              Two letter county code
              The maximum string length in characters is 2.
            type: string
          organization:
            description: |-
              **string**
              Organization name in arbitrary form
              The maximum string length in characters is 1000.
            type: string
          organizationalUnit:
            description: |-
              **string**
              Organizational unit name in arbitrary form
              The maximum string length in characters is 1000.
            type: string
          distinguishedNameQualifier:
            description: |-
              **string**
              Distinguished name qualifier
              The maximum string length in characters is 10000.
            type: string
          stateOrProvince:
            description: |-
              **string**
              State or province name in arbitrary form
              The maximum string length in characters is 1000.
            type: string
          commonName:
            description: |-
              **string**
              Common name. For tls certificates it is domain usually.
              The maximum string length in characters is 10000.
            type: string
          emailAddress:
            description: |-
              **string**
              Email address of certificate owner
              The maximum string length in characters is 1000.
            type: string
      AdditionalRDN:
        type: object
        properties:
          serialNumber:
            description: |-
              **string**
              Serial number of certificate subject in arbitrary form. Don't confuse with certificate serial number.
              The maximum string length in characters is 100.
            type: string
          locality:
            description: |-
              **string**
              Locality of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
          title:
            description: |-
              **string**
              Title of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
          surname:
            description: |-
              **string**
              Surname of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
          givenName:
            description: |-
              **string**
              Given name of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
          initials:
            description: |-
              **string**
              Initials of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
          generationQualifier:
            description: |-
              **string**
              Generation qualifier of certificate subject in arbitrary form.
              The maximum string length in characters is 1000.
            type: string
      Subject:
        type: object
        properties:
          baseRdn:
            description: |-
              **[BaseRDN](/docs/certificate-manager/private-ca/api-ref/PrivateCaCertificate/issueCertificate#yandex.cloud.certificatemanager.v1.privateca.BaseRDN)**
              Required field. Most used field of subject
            $ref: '#/definitions/BaseRDN'
          additionalRdn:
            description: |-
              **[AdditionalRDN](/docs/certificate-manager/private-ca/api-ref/PrivateCaCertificate/issueCertificate#yandex.cloud.certificatemanager.v1.privateca.AdditionalRDN)**
              Additional fields of subject
            $ref: '#/definitions/AdditionalRDN'
        required:
          - baseRdn
      AccessBinding:
        type: object
        properties:
          roleId:
            description: |-
              **string**
              Required field. ID of the [yandex.cloud.iam.v1.Role](/docs/iam/api-ref/Role/get#yandex.cloud.iam.v1.Role) that is assigned to the [subject](#yandex.cloud.access.AccessBinding).
              The maximum string length in characters is 64.
            type: string
          subject:
            description: |-
              **[Subject](#yandex.cloud.access.Subject)**
              Required field. Identity for which access binding is being created.
              It can represent an account with a unique ID or several accounts with a system identifier.
            $ref: '#/definitions/Subject'
          celExpression:
            description: |-
              **string**
              CEL expression that must evaluate to true for the binding to apply.
              An empty expression does not restrict the binding.
              Only supported for services:
              * [yandex.cloud.resourcemanager.v1.CloudService](/docs/resource-manager/api-ref/Cloud/)
              * [yandex.cloud.resourcemanager.v1.FolderService](/docs/resource-manager/api-ref/Folder/)
              * [yandex.cloud.organizationmanager.v1.OrganizationService](/docs/organization/api-ref/Organization/)
              The maximum string length in characters is 1024.
            type: string
        required:
          - roleId
          - subject
      AccessBindingDelta:
        type: object
        properties:
          action:
            description: |-
              **enum** (AccessBindingAction)
              Required field. The action that is being performed on an access binding.
              - `ADD`: Addition of an access binding.
              - `REMOVE`: Removal of an access binding.
            type: string
            enum:
              - ACCESS_BINDING_ACTION_UNSPECIFIED
              - ADD
              - REMOVE
          accessBinding:
            description: |-
              **[AccessBinding](#yandex.cloud.access.AccessBinding)**
              Required field. Access binding. For more information, see [Access Bindings](/docs/iam/concepts/access-control/#access-bindings).
            $ref: '#/definitions/AccessBinding'
        required:
          - action
          - accessBinding
alternate:
  - href: en/certificate-manager/privateca/api-ref/PrivateCaCertificate/updateAccessBindings.md
    type: text/markdown
    title: Markdown version
---

# Certificate Manager Private CA API, REST: PrivateCaCertificate.UpdateAccessBindings

Updates the specified access bindings for a certificate.

## HTTP request

```
PATCH https://private-ca.certificate-manager.{{ api-host }}/privateca/v1/privateCertificates/{resourceId}:updateAccessBindings
```

## Path parameters

#|
||Field | Description ||
|| resourceId | **string**

Required field. ID of the resource for which access bindings are being updated.

The maximum string length in characters is 64. ||
|#

## Body parameters {#yandex.cloud.access.UpdateAccessBindingsRequest}

```json
{
  "accessBindingDeltas": [
    {
      "action": "string",
      "accessBinding": {
        "roleId": "string",
        "subject": {
          "id": "string",
          "type": "string"
        },
        "celExpression": "string"
      }
    }
  ]
}
```

#|
||Field | Description ||
|| accessBindingDeltas[] | **[AccessBindingDelta](#yandex.cloud.access.AccessBindingDelta)**

Updates to access bindings.

The number of elements must be in the range 1-1000. ||
|#

## AccessBindingDelta {#yandex.cloud.access.AccessBindingDelta}

#|
||Field | Description ||
|| action | **enum** (AccessBindingAction)

Required field. The action that is being performed on an access binding.

- `ADD`: Addition of an access binding.
- `REMOVE`: Removal of an access binding. ||
|| accessBinding | **[AccessBinding](#yandex.cloud.access.AccessBinding)**

Required field. Access binding. For more information, see [Access Bindings](/docs/iam/concepts/access-control/#access-bindings). ||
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

## Response {#yandex.cloud.operation.Operation}

**HTTP Code: 200 - OK**

```json
{
  "id": "string",
  "description": "string",
  "createdAt": "string",
  "createdBy": "string",
  "modifiedAt": "string",
  "done": "boolean",
  "metadata": "object",
  // Includes only one of the fields `error`, `response`
  "error": {
    "code": "integer",
    "message": "string",
    "details": [
      "object"
    ]
  },
  "response": "object"
  // end of the list of possible fields
}
```

An Operation resource. For more information, see [Operation](/docs/api-design-guide/concepts/operation).

#|
||Field | Description ||
|| id | **string**

ID of the operation. ||
|| description | **string**

Description of the operation. 0-256 characters long. ||
|| createdAt | **string** (date-time)

Creation timestamp.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| createdBy | **string**

ID of the user or service account who initiated the operation. ||
|| modifiedAt | **string** (date-time)

The time when the Operation resource was last modified.

String in [RFC3339](https://www.ietf.org/rfc/rfc3339.txt) text format. The range of possible values is from
`0001-01-01T00:00:00Z` to `9999-12-31T23:59:59.999999999Z`, i.e. from 0 to 9 digits for fractions of a second.

To work with values in this field, use the APIs described in the
[Protocol Buffers reference](https://developers.google.com/protocol-buffers/docs/reference/overview).
In some languages, built-in datetime utilities do not support nanosecond precision (9 digits). ||
|| done | **boolean**

If the value is `false`, it means the operation is still in progress.
If `true`, the operation is completed, and either `error` or `response` is available. ||
|| metadata | **object**

Service-specific metadata associated with the operation.
It typically contains the ID of the target resource that the operation is performed on.
Any method that returns a long-running operation should document the metadata type, if any. ||
|| error | **[Status](#google.rpc.Status)**

The error result of the operation in case of failure or cancellation.

Includes only one of the fields `error`, `response`.

The operation result.
If `done == false` and there was no failure detected, neither `error` nor `response` is set.
If `done == false` and there was a failure detected, `error` is set.
If `done == true`, exactly one of `error` or `response` is set. ||
|| response | **object**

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

## Status {#google.rpc.Status}

The error result of the operation in case of failure or cancellation.

#|
||Field | Description ||
|| code | **integer** (int32)

Error code. An enum value of [google.rpc.Code](https://github.com/googleapis/googleapis/blob/master/google/rpc/code.proto). ||
|| message | **string**

An error message. ||
|| details[] | **object**

A list of messages that carry the error details. ||
|#