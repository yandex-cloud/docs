---
editable: false
apiPlayground:
  - url: https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/saml/applications/{applicationId}
    method: patch
    path:
      type: object
      properties:
        applicationId:
          description: |-
            **string**
            Required field. ID of the SAML application to update.
            The maximum string length in characters is 50.
          type: string
      required:
        - applicationId
      additionalProperties: false
    query: null
    body:
      type: object
      properties:
        updateMask:
          description: |-
            **string** (field-mask)
            A comma-separated names off ALL fields to be updated.
            Only the specified fields will be changed. The others will be left untouched.
            If the field is specified in `` updateMask `` and no value for that field was sent in the request,
            the field's value will be reset to the default. The default value for most fields is null or 0.
            If `` updateMask `` is not sent in the request, all fields' values will be updated.
            Fields specified in the request will be updated to provided values.
            The rest of the fields will be reset to the default.
          type: string
          format: field-mask
        name:
          description: |-
            **string**
            New name for the SAML application.
            Value must match the regular expression ` |[a-z]([-a-z0-9]{0,61}[a-z0-9])? `.
          pattern: '|[a-z]([-a-z0-9]{0,61}[a-z0-9])?'
          type: string
        description:
          description: |-
            **string**
            New description for the SAML application.
            The maximum string length in characters is 256.
          type: string
        labels:
          description: |-
            **object** (map<**string**, **string**>)
            New resource labels as `` key:value `` pairs.
            The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource.
          type: object
          additionalProperties:
            type: string
            pattern: '[-_0-9a-z]*'
            maxLength: 63
          propertyNames:
            type: string
            pattern: '[a-z][-_0-9a-z]*'
            maxLength: 63
            minLength: 1
          maxProperties: 64
        serviceProvider:
          description: |-
            **[ServiceProvider](#yandex.cloud.organizationmanager.v1.idp.application.saml.ServiceProvider)**
            New service provider configuration for the SAML application.
          $ref: '#/definitions/ServiceProvider'
        securitySettings:
          description: |-
            **[SecuritySettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.SecuritySettings)**
            New security settings for the SAML application.
          $ref: '#/definitions/SecuritySettings'
        attributeMapping:
          description: |-
            **[AttributeMappingSpec](#yandex.cloud.organizationmanager.v1.idp.application.saml.AttributeMappingSpec)**
            New attribute mapping configuration for the SAML application.
          $ref: '#/definitions/AttributeMappingSpec'
        groupClaimsSettings:
          description: |-
            **[GroupClaimsSettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.GroupClaimsSettings)**
            New group claims settings for the SAML application.
          $ref: '#/definitions/GroupClaimsSettings'
        visibleInMyApps:
          description: |-
            **boolean**
            Whether the application is visible to assigned users in the My Applications portal.
            Default value: false.
          default: false
          type: boolean
        displayName:
          description: |-
            **string**
            Convenient name of the application.
            The maximum string length in characters is 256.
          type: string
      additionalProperties: false
    definitions:
      AssertionConsumerServiceURL:
        type: object
        properties:
          url:
            description: |-
              **string**
              Required field. The URL where SAML responses are sent.
              The maximum string length in characters is 8000.
            type: string
          index:
            description: |-
              **string** (int64)
              Optional index for the assertion consumer service.
            type: string
            format: int64
        required:
          - url
      SingleLogoutServiceURL:
        type: object
        properties:
          url:
            description: |-
              **string**
              Required field. The URL where logout requests are sent.
              The maximum string length in characters is 8000.
            type: string
          responseUrl:
            description: |-
              **string**
              Optional separate URL for logout responses.
              The maximum string length in characters is 8000.
            type: string
          protocolBinding:
            description: |-
              **enum** (ProtocolBinding)
              Required field. Protocol binding supported by the logout endpoint.
              - `HTTP_POST`: HTTP POST binding.
              - `HTTP_REDIRECT`: HTTP Redirect binding.
            type: string
            enum:
              - PROTOCOL_BINDING_UNSPECIFIED
              - HTTP_POST
              - HTTP_REDIRECT
        required:
          - url
          - protocolBinding
      ServiceProvider:
        type: object
        properties:
          entityId:
            description: |-
              **string**
              Required field. Service provider entity ID.
              The maximum string length in characters is 8000.
            type: string
          acsUrls:
            description: |-
              **[AssertionConsumerServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.AssertionConsumerServiceURL)**
              Assertion Consumer Service URLs.
              The number of elements must be in the range 1-100.
            type: array
            items:
              $ref: '#/definitions/AssertionConsumerServiceURL'
          sloUrls:
            description: |-
              **[SingleLogoutServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.SingleLogoutServiceURL)**
              Single Logout Service URLs.
              The number of elements must be in the range 0-100.
            type: array
            items:
              $ref: '#/definitions/SingleLogoutServiceURL'
          signOnUrl:
            description: |-
              **string**
              SP-initiated sign-on URL.
              The maximum string length in characters is 8000.
            type: string
        required:
          - entityId
      ResponseEncryption:
        type: object
        properties:
          requireResponseEncryption:
            description: |-
              **boolean**
              Whether to encrypt assertions in SAML responses. Disabled by default.
            type: boolean
          encryptionCertificateId:
            description: |-
              **string**
              ID of the service provider certificate uploaded for this application with type ENCRYPT_RESPONSE.
              Required when encryption is enabled.
            type: string
          dataEncryptionAlgorithm:
            description: |-
              **enum** (DataEncryptionAlgorithm)
              Algorithm for encrypting SAML assertions.
              Defaults to AES_128_CBC.
              - `AES_128_CBC`: AES in CBC mode with a 128-bit key.
              - `AES_256_CBC`: AES in CBC mode with a 256-bit key.
            type: string
            enum:
              - DATA_ENCRYPTION_ALGORITHM_UNSPECIFIED
              - AES_128_CBC
              - AES_256_CBC
          keyEncryptionAlgorithm:
            description: |-
              **enum** (KeyEncryptionAlgorithm)
              Algorithm for encrypting the data encryption key.
              Defaults to RSA_OAEP_SHA1.
              - `RSA_OAEP_SHA1`: RSA-OAEP with SHA-1.
              - `RSA_OAEP_SHA256`: RSA-OAEP with SHA-256.
            type: string
            enum:
              - KEY_ENCRYPTION_ALGORITHM_UNSPECIFIED
              - RSA_OAEP_SHA1
              - RSA_OAEP_SHA256
      SecuritySettings:
        type: object
        properties:
          signatureMode:
            description: |-
              **enum** (SignatureMode)
              Signature mode for SAML messages.
              - `ASSERTIONS`: Sign individual assertions.
              - `RESPONSE`: Sign the entire response.
              - `RESPONSE_AND_ASSERTIONS`: Sign both the response and individual assertions.
            type: string
            enum:
              - SIGNATURE_MODE_UNSPECIFIED
              - ASSERTIONS
              - RESPONSE
              - RESPONSE_AND_ASSERTIONS
          signatureCertificateId:
            description: |-
              **string**
              ID of the signature certificate to use.
            type: string
          responseEncryption:
            description: |-
              **[ResponseEncryption](#yandex.cloud.organizationmanager.v1.idp.application.saml.ResponseEncryption)**
              Settings for encrypting responses.
            $ref: '#/definitions/ResponseEncryption'
      NameIdSpec:
        type: object
        properties:
          format:
            description: |-
              **enum** (Format)
              Required field. Format of the NameID.
              - `PERSISTENT`: Persistent NameID format.
              This provides a stable, opaque identifier for the user.
              - `EMAIL`: Email NameID format.
              This uses the user's email address as the identifier.
            type: string
            enum:
              - FORMAT_UNSPECIFIED
              - PERSISTENT
              - EMAIL
          value:
            description: |-
              **string**
              Value of the NameID.
              The maximum string length in characters is 50.
            type: string
        required:
          - format
      Attribute:
        type: object
        properties:
          name:
            description: |-
              **string**
              Required field. Name of the SAML attribute.
              The maximum string length in characters is 8000.
            type: string
          value:
            description: |-
              **string**
              Required field. Value of the SAML attribute.
              The maximum string length in characters is 50.
            type: string
        required:
          - name
          - value
      AttributeMappingSpec:
        type: object
        properties:
          nameId:
            description: |-
              **[NameIdSpec](#yandex.cloud.organizationmanager.v1.idp.application.saml.NameIdSpec)**
              Required field. NameID configuration.
            $ref: '#/definitions/NameIdSpec'
          attributes:
            description: |-
              **[Attribute](#yandex.cloud.organizationmanager.v1.idp.application.saml.Attribute)**
              List of attribute mappings.
              The maximum number of elements is 50.
            type: array
            items:
              $ref: '#/definitions/Attribute'
        required:
          - nameId
      GroupClaimsSettings:
        type: object
        properties:
          groupDistributionType:
            description: |-
              **enum** (GroupDistributionType)
              Distribution type for group claims.
              - `NONE`: No groups are provided to the application.
              - `ASSIGNED_GROUPS`: Only assigned groups are provided to the application.
              - `ALL_GROUPS`: All groups are provided to the application.
            type: string
            enum:
              - GROUP_DISTRIBUTION_TYPE_UNSPECIFIED
              - NONE
              - ASSIGNED_GROUPS
              - ALL_GROUPS
          groupAttributeName:
            description: |-
              **string**
              Name of the SAML attribute that contains group information.
              The maximum string length in characters is 8000.
            type: string
          groupAttributeValue:
            description: |-
              **enum** (GroupAttributeValue)
              Source of the group value provided to the application.
              - `NAME`: The group name is provided to the application.
              - `ID`: The group ID is provided to the application.
              - `EXTERNAL_ID`: The group external ID is provided to the application.
            type: string
            enum:
              - GROUP_ATTRIBUTE_VALUE_UNSPECIFIED
              - NAME
              - ID
              - EXTERNAL_ID
alternate:
  - href: ru/organization/idp/application/saml/api-ref/Application/update.md
    type: text/markdown
    title: Markdown version
---

# SAML Application API, REST: Application.Update

Updates the specified SAML application.

## HTTP request

```
PATCH https://organization-manager.{{ api-host }}/organization-manager/v1/idp/application/saml/applications/{applicationId}
```

## Path parameters

Request to update an existing SAML application.

#|
||Field | Description ||
|| applicationId | **string**

Required field. ID of the SAML application to update.

The maximum string length in characters is 50. ||
|#

## Body parameters {#yandex.cloud.organizationmanager.v1.idp.application.saml.UpdateApplicationRequest}

```json
{
  "updateMask": "string",
  "name": "string",
  "description": "string",
  "labels": "object",
  "serviceProvider": {
    "entityId": "string",
    "acsUrls": [
      {
        "url": "string",
        "index": "string"
      }
    ],
    "sloUrls": [
      {
        "url": "string",
        "responseUrl": "string",
        "protocolBinding": "string"
      }
    ],
    "signOnUrl": "string"
  },
  "securitySettings": {
    "signatureMode": "string",
    "signatureCertificateId": "string",
    "responseEncryption": {
      "requireResponseEncryption": "boolean",
      "encryptionCertificateId": "string",
      "dataEncryptionAlgorithm": "string",
      "keyEncryptionAlgorithm": "string"
    }
  },
  "attributeMapping": {
    "nameId": {
      "format": "string",
      "value": "string"
    },
    "attributes": [
      {
        "name": "string",
        "value": "string"
      }
    ]
  },
  "groupClaimsSettings": {
    "groupDistributionType": "string",
    "groupAttributeName": "string",
    "groupAttributeValue": "string"
  },
  "visibleInMyApps": "boolean",
  "displayName": "string"
}
```

Request to update an existing SAML application.

#|
||Field | Description ||
|| updateMask | **string** (field-mask)

A comma-separated names off ALL fields to be updated.
Only the specified fields will be changed. The others will be left untouched.
If the field is specified in `` updateMask `` and no value for that field was sent in the request,
the field's value will be reset to the default. The default value for most fields is null or 0.

If `` updateMask `` is not sent in the request, all fields' values will be updated.
Fields specified in the request will be updated to provided values.
The rest of the fields will be reset to the default. ||
|| name | **string**

New name for the SAML application.

Value must match the regular expression ``` |[a-z]([-a-z0-9]{0,61}[a-z0-9])? ```. ||
|| description | **string**

New description for the SAML application.

The maximum string length in characters is 256. ||
|| labels | **object** (map<**string**, **string**>)

New resource labels as `` key:value `` pairs.

The maximum string length in characters for each value is 63. The string length in characters for each key must be 1-63. Each key must match the regular expression ` [a-z][-_0-9a-z]* `. Each value must match the regular expression ` [-_0-9a-z]* `. No more than 64 per resource. ||
|| serviceProvider | **[ServiceProvider](#yandex.cloud.organizationmanager.v1.idp.application.saml.ServiceProvider)**

New service provider configuration for the SAML application. ||
|| securitySettings | **[SecuritySettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.SecuritySettings)**

New security settings for the SAML application. ||
|| attributeMapping | **[AttributeMappingSpec](#yandex.cloud.organizationmanager.v1.idp.application.saml.AttributeMappingSpec)**

New attribute mapping configuration for the SAML application. ||
|| groupClaimsSettings | **[GroupClaimsSettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.GroupClaimsSettings)**

New group claims settings for the SAML application. ||
|| visibleInMyApps | **boolean**

Whether the application is visible to assigned users in the My Applications portal.
Default value: false. ||
|| displayName | **string**

Convenient name of the application.

The maximum string length in characters is 256. ||
|#

## ServiceProvider {#yandex.cloud.organizationmanager.v1.idp.application.saml.ServiceProvider}

Service provider configuration for SAML applications.

#|
||Field | Description ||
|| entityId | **string**

Required field. Service provider entity ID.

The maximum string length in characters is 8000. ||
|| acsUrls[] | **[AssertionConsumerServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.AssertionConsumerServiceURL)**

Assertion Consumer Service URLs.

The number of elements must be in the range 1-100. ||
|| sloUrls[] | **[SingleLogoutServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.SingleLogoutServiceURL)**

Single Logout Service URLs.

The number of elements must be in the range 0-100. ||
|| signOnUrl | **string**

SP-initiated sign-on URL.

The maximum string length in characters is 8000. ||
|#

## AssertionConsumerServiceURL {#yandex.cloud.organizationmanager.v1.idp.application.saml.AssertionConsumerServiceURL}

Assertion Consumer Service URL configuration.

#|
||Field | Description ||
|| url | **string**

Required field. The URL where SAML responses are sent.

The maximum string length in characters is 8000. ||
|| index | **string** (int64)

Optional index for the assertion consumer service. ||
|#

## SingleLogoutServiceURL {#yandex.cloud.organizationmanager.v1.idp.application.saml.SingleLogoutServiceURL}

Single Logout Service URL configuration.

#|
||Field | Description ||
|| url | **string**

Required field. The URL where logout requests are sent.

The maximum string length in characters is 8000. ||
|| responseUrl | **string**

Optional separate URL for logout responses.

The maximum string length in characters is 8000. ||
|| protocolBinding | **enum** (ProtocolBinding)

Required field. Protocol binding supported by the logout endpoint.

- `HTTP_POST`: HTTP POST binding.
- `HTTP_REDIRECT`: HTTP Redirect binding. ||
|#

## SecuritySettings {#yandex.cloud.organizationmanager.v1.idp.application.saml.SecuritySettings}

Security settings for SAML applications.

#|
||Field | Description ||
|| signatureMode | **enum** (SignatureMode)

Signature mode for SAML messages.

- `ASSERTIONS`: Sign individual assertions.
- `RESPONSE`: Sign the entire response.
- `RESPONSE_AND_ASSERTIONS`: Sign both the response and individual assertions. ||
|| signatureCertificateId | **string**

ID of the signature certificate to use. ||
|| responseEncryption | **[ResponseEncryption](#yandex.cloud.organizationmanager.v1.idp.application.saml.ResponseEncryption)**

Settings for encrypting responses. ||
|#

## ResponseEncryption {#yandex.cloud.organizationmanager.v1.idp.application.saml.ResponseEncryption}

Settings for encrypting assertions in SAML responses.

#|
||Field | Description ||
|| requireResponseEncryption | **boolean**

Whether to encrypt assertions in SAML responses. Disabled by default. ||
|| encryptionCertificateId | **string**

ID of the service provider certificate uploaded for this application with type ENCRYPT_RESPONSE.
Required when encryption is enabled. ||
|| dataEncryptionAlgorithm | **enum** (DataEncryptionAlgorithm)

Algorithm for encrypting SAML assertions.
Defaults to AES_128_CBC.

- `AES_128_CBC`: AES in CBC mode with a 128-bit key.
- `AES_256_CBC`: AES in CBC mode with a 256-bit key. ||
|| keyEncryptionAlgorithm | **enum** (KeyEncryptionAlgorithm)

Algorithm for encrypting the data encryption key.
Defaults to RSA_OAEP_SHA1.

- `RSA_OAEP_SHA1`: RSA-OAEP with SHA-1.
- `RSA_OAEP_SHA256`: RSA-OAEP with SHA-256. ||
|#

## AttributeMappingSpec {#yandex.cloud.organizationmanager.v1.idp.application.saml.AttributeMappingSpec}

Attribute mapping specification for SAML application.

#|
||Field | Description ||
|| nameId | **[NameIdSpec](#yandex.cloud.organizationmanager.v1.idp.application.saml.NameIdSpec)**

Required field. NameID configuration. ||
|| attributes[] | **[Attribute](#yandex.cloud.organizationmanager.v1.idp.application.saml.Attribute)**

List of attribute mappings.

The maximum number of elements is 50. ||
|#

## NameIdSpec {#yandex.cloud.organizationmanager.v1.idp.application.saml.NameIdSpec}

NameID specification for SAML application.

#|
||Field | Description ||
|| format | **enum** (Format)

Required field. Format of the NameID.

- `PERSISTENT`: Persistent NameID format.
This provides a stable, opaque identifier for the user.
- `EMAIL`: Email NameID format.
This uses the user's email address as the identifier. ||
|| value | **string**

Value of the NameID.

The maximum string length in characters is 50. ||
|#

## Attribute {#yandex.cloud.organizationmanager.v1.idp.application.saml.Attribute}

Attribute mapping for SAML applications.

#|
||Field | Description ||
|| name | **string**

Required field. Name of the SAML attribute.

The maximum string length in characters is 8000. ||
|| value | **string**

Required field. Value of the SAML attribute.

The maximum string length in characters is 50. ||
|#

## GroupClaimsSettings {#yandex.cloud.organizationmanager.v1.idp.application.saml.GroupClaimsSettings}

Group claims settings for SAML applications.

#|
||Field | Description ||
|| groupDistributionType | **enum** (GroupDistributionType)

Distribution type for group claims.

- `NONE`: No groups are provided to the application.
- `ASSIGNED_GROUPS`: Only assigned groups are provided to the application.
- `ALL_GROUPS`: All groups are provided to the application. ||
|| groupAttributeName | **string**

Name of the SAML attribute that contains group information.

The maximum string length in characters is 8000. ||
|| groupAttributeValue | **enum** (GroupAttributeValue)

Source of the group value provided to the application.

- `NAME`: The group name is provided to the application.
- `ID`: The group ID is provided to the application.
- `EXTERNAL_ID`: The group external ID is provided to the application. ||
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