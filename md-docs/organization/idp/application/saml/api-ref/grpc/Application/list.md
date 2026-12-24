[Документация Yandex Cloud](../../../../../../../index.md) > [Yandex Identity Hub](../../../../../../index.md) > Справочник API > gRPC (англ.) > Identity Provider API > [SAML Application API](../index.md) > [Application](index.md) > List

# SAML Application API, gRPC: ApplicationService.List

Retrieves the list of SAML applications in the specified organization.

## gRPC request

**rpc List ([ListApplicationsRequest](#yandex.cloud.organizationmanager.v1.idp.application.saml.ListApplicationsRequest)) returns ([ListApplicationsResponse](#yandex.cloud.organizationmanager.v1.idp.application.saml.ListApplicationsResponse))**

## ListApplicationsRequest {#yandex.cloud.organizationmanager.v1.idp.application.saml.ListApplicationsRequest}

```json
{
  "organization_id": "string",
  "page_size": "int64",
  "page_token": "string",
  "filter": "string"
}
```

Request to list SAML applications in an organization.

#|
||Field | Description ||
|| organization_id | **string**

Required field. ID of the organization to list applications in.

The maximum string length in characters is 50. ||
|| page_size | **int64**

The maximum number of results per page to return.

Acceptable values are 0 to 1000, inclusive. ||
|| page_token | **string**

Page token for pagination.

The maximum string length in characters is 2000. ||
|| filter | **string**

A filter expression that filters resources listed in the response.

The maximum string length in characters is 1000. ||
|#

## ListApplicationsResponse {#yandex.cloud.organizationmanager.v1.idp.application.saml.ListApplicationsResponse}

```json
{
  "applications": [
    {
      "id": "string",
      "organization_id": "string",
      "name": "string",
      "description": "string",
      "status": "Status",
      "labels": "map<string, string>",
      "created_at": "google.protobuf.Timestamp",
      "updated_at": "google.protobuf.Timestamp",
      "service_provider": {
        "entity_id": "string",
        "acs_urls": [
          {
            "url": "string",
            "index": "google.protobuf.Int64Value"
          }
        ],
        "slo_urls": [
          {
            "url": "string",
            "response_url": "string",
            "protocol_binding": "ProtocolBinding"
          }
        ],
        "sign_on_url": "string"
      },
      "security_settings": {
        "signature_mode": "SignatureMode",
        "signature_certificate_id": "string",
        "response_encryption": {
          "require_response_encryption": "bool",
          "encryption_certificate_id": "string",
          "data_encryption_algorithm": "DataEncryptionAlgorithm",
          "key_encryption_algorithm": "KeyEncryptionAlgorithm"
        }
      },
      "attribute_mapping": {
        "name_id": {
          "format": "Format",
          "value": "string"
        },
        "attributes": [
          {
            "name": "string",
            "value": "string"
          }
        ]
      },
      "group_claims_settings": {
        "group_distribution_type": "GroupDistributionType",
        "group_attribute_name": "string",
        "group_attribute_value": "GroupAttributeValue"
      },
      "identity_provider_metadata": {
        "issuer": "string",
        "sso_url": "string",
        "metadata_url": "string",
        "slo_url": "string"
      },
      "visible_in_my_apps": "bool",
      "display_name": "string"
    }
  ],
  "next_page_token": "string"
}
```

Response message for [ApplicationService.List](#List).

#|
||Field | Description ||
|| applications[] | **[Application](#yandex.cloud.organizationmanager.v1.idp.application.saml.Application)**

List of SAML applications. ||
|| next_page_token | **string**

Token for getting the next page of the list. ||
|#

## Application {#yandex.cloud.organizationmanager.v1.idp.application.saml.Application}

A SAML application resource.

#|
||Field | Description ||
|| id | **string**

Unique identifier of the SAML application. ||
|| organization_id | **string**

ID of the organization that the application belongs to. ||
|| name | **string**

Name of the SAML application. ||
|| description | **string**

Description of the SAML application. ||
|| status | enum **Status**

Current status of the SAML application.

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
|| service_provider | **[ServiceProvider](#yandex.cloud.organizationmanager.v1.idp.application.saml.ServiceProvider)**

Service provider configuration for the SAML application. ||
|| security_settings | **[SecuritySettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.SecuritySettings)**

Security settings for the SAML application. ||
|| attribute_mapping | **[AttributeMapping](#yandex.cloud.organizationmanager.v1.idp.application.saml.AttributeMapping)**

Attribute mapping configuration for the SAML application. ||
|| group_claims_settings | **[GroupClaimsSettings](#yandex.cloud.organizationmanager.v1.idp.application.saml.GroupClaimsSettings)**

Group claims settings for the SAML application. ||
|| identity_provider_metadata | **[IdentityProviderMetadata](#yandex.cloud.organizationmanager.v1.idp.application.saml.IdentityProviderMetadata)**

Identity provider metadata for the SAML application. ||
|| visible_in_my_apps | **bool**

Whether the application is visible to assigned users in the My Applications portal.
Default value: false. ||
|| display_name | **string**

Convenient name of the application. ||
|#

## ServiceProvider {#yandex.cloud.organizationmanager.v1.idp.application.saml.ServiceProvider}

Service provider configuration for SAML applications.

#|
||Field | Description ||
|| entity_id | **string**

Required field. Service provider entity ID.

The maximum string length in characters is 8000. ||
|| acs_urls[] | **[AssertionConsumerServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.AssertionConsumerServiceURL)**

Assertion Consumer Service URLs.

The number of elements must be in the range 1-100. ||
|| slo_urls[] | **[SingleLogoutServiceURL](#yandex.cloud.organizationmanager.v1.idp.application.saml.SingleLogoutServiceURL)**

Single Logout Service URLs.

The number of elements must be in the range 0-100. ||
|| sign_on_url | **string**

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
|| index | **[google.protobuf.Int64Value](https://developers.google.com/protocol-buffers/docs/reference/csharp/class/google/protobuf/well-known-types/int64-value)**

Optional index for the assertion consumer service. ||
|#

## SingleLogoutServiceURL {#yandex.cloud.organizationmanager.v1.idp.application.saml.SingleLogoutServiceURL}

Single Logout Service URL configuration.

#|
||Field | Description ||
|| url | **string**

Required field. The URL where logout requests are sent.

The maximum string length in characters is 8000. ||
|| response_url | **string**

Optional separate URL for logout responses.

The maximum string length in characters is 8000. ||
|| protocol_binding | enum **ProtocolBinding**

Required field. Protocol binding supported by the logout endpoint.

- `HTTP_POST`: HTTP POST binding.
- `HTTP_REDIRECT`: HTTP Redirect binding. ||
|#

## SecuritySettings {#yandex.cloud.organizationmanager.v1.idp.application.saml.SecuritySettings}

Security settings for SAML applications.

#|
||Field | Description ||
|| signature_mode | enum **SignatureMode**

Signature mode for SAML messages.

- `ASSERTIONS`: Sign individual assertions.
- `RESPONSE`: Sign the entire response.
- `RESPONSE_AND_ASSERTIONS`: Sign both the response and individual assertions. ||
|| signature_certificate_id | **string**

ID of the signature certificate to use. ||
|| response_encryption | **[ResponseEncryption](#yandex.cloud.organizationmanager.v1.idp.application.saml.ResponseEncryption)**

Settings for encrypting responses. ||
|#

## ResponseEncryption {#yandex.cloud.organizationmanager.v1.idp.application.saml.ResponseEncryption}

Settings for encrypting assertions in SAML responses.

#|
||Field | Description ||
|| require_response_encryption | **bool**

Whether to encrypt assertions in SAML responses. Disabled by default. ||
|| encryption_certificate_id | **string**

ID of the service provider certificate uploaded for this application with type ENCRYPT_RESPONSE.
Required when encryption is enabled. ||
|| data_encryption_algorithm | enum **DataEncryptionAlgorithm**

Algorithm for encrypting SAML assertions.
Defaults to AES_128_CBC.

- `AES_128_CBC`: AES in CBC mode with a 128-bit key.
- `AES_256_CBC`: AES in CBC mode with a 256-bit key. ||
|| key_encryption_algorithm | enum **KeyEncryptionAlgorithm**

Algorithm for encrypting the data encryption key.
Defaults to RSA_OAEP_SHA1.

- `RSA_OAEP_SHA1`: RSA-OAEP with SHA-1.
- `RSA_OAEP_SHA256`: RSA-OAEP with SHA-256. ||
|#

## AttributeMapping {#yandex.cloud.organizationmanager.v1.idp.application.saml.AttributeMapping}

Attribute mapping configuration for SAML applications.

#|
||Field | Description ||
|| name_id | **[NameId](#yandex.cloud.organizationmanager.v1.idp.application.saml.NameId)**

Required field. NameID configuration for the SAML application. ||
|| attributes[] | **[Attribute](#yandex.cloud.organizationmanager.v1.idp.application.saml.Attribute)**

List of attribute mappings.

The maximum number of elements is 50. ||
|#

## NameId {#yandex.cloud.organizationmanager.v1.idp.application.saml.NameId}

NameID configuration for SAML applications.

#|
||Field | Description ||
|| format | enum **Format**

Required field. Format of the NameID.

- `PERSISTENT`: Persistent NameID format.
This provides a stable, opaque identifier for the user.
- `EMAIL`: Email NameID format.
This uses the user's email address as the identifier. ||
|| value | **string**

Value of the NameID. ||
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
|| group_distribution_type | enum **GroupDistributionType**

Distribution type for group claims.

- `NONE`: No groups are provided to the application.
- `ASSIGNED_GROUPS`: Only assigned groups are provided to the application.
- `ALL_GROUPS`: All groups are provided to the application. ||
|| group_attribute_name | **string**

Name of the SAML attribute that contains group information.

The maximum string length in characters is 8000. ||
|| group_attribute_value | enum **GroupAttributeValue**

Source of the group value provided to the application.

- `NAME`: The group name is provided to the application.
- `ID`: The group ID is provided to the application.
- `EXTERNAL_ID`: The group external ID is provided to the application. ||
|#

## IdentityProviderMetadata {#yandex.cloud.organizationmanager.v1.idp.application.saml.IdentityProviderMetadata}

Identity provider metadata for SAML applications.

#|
||Field | Description ||
|| issuer | **string**

Identity provider issuer identifier. ||
|| sso_url | **string**

Identity provider Single Sign-On URL. ||
|| metadata_url | **string**

Identity provider metadata URL. ||
|| slo_url | **string**

Identity provider Single Logout URL. ||
|#