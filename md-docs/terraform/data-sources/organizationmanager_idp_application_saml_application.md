[Документация Yandex Cloud](../../index.md) > [Terraform в Yandex Cloud](../index.md) > Справочник Terraform > Ресурсы (англ.) > Identity Hub > Data Sources > organizationmanager_idp_application_saml_application

# yandex_organizationmanager_idp_application_saml_application (DataSource)

A SAML application resource.

## Example usage

```terraform
//
// Get information about existing OrganizationManager Idp SAML Application.
//
data "yandex_organizationmanager_idp_application_saml_application" "saml_app" {
  application_id = "some_application_id"
}

output "my_saml_app.name" {
  value = data.yandex_organizationmanager_idp_application_saml_application.saml_app.name
}

output "my_saml_app.organization_id" {
  value = data.yandex_organizationmanager_idp_application_saml_application.saml_app.organization_id
}

output "my_saml_app.status" {
  value = data.yandex_organizationmanager_idp_application_saml_application.saml_app.status
}
```

## Arguments & Attributes Reference

- `application_id` (String). ID of the SAML application to return.
- `attribute_mapping` [Block]. Attribute mapping configuration for the SAML application.
  - `attributes` [Block]. List of attribute mappings.
    - `name` (*Read-Only*) (String). Name of the SAML attribute.
    - `value` (*Read-Only*) (String). Value of the SAML attribute.
  - `name_id` [Block]. NameID configuration for the SAML application.
    - `format` (*Read-Only*) (String). Format of the NameID.
    - `value` (*Read-Only*) (String). Value of the NameID.
- `created_at` (*Read-Only*) (String). Creation timestamp.
- `description` (*Read-Only*) (String). Description of the SAML application.
- `display_name` (*Read-Only*) (String). Convenient name of the application.
- `group_claims_settings` [Block]. Group claims settings for the SAML application.
  - `group_attribute_name` (*Read-Only*) (String). Name of the SAML attribute that contains group information.
  - `group_attribute_value` (*Read-Only*) (String). Source of the group value provided to the application.
  - `group_distribution_type` (*Read-Only*) (String). Distribution type for group claims.
  - `mapping` [Block]. Mapping of groups to SAML attribute values.
    - `group_id` (*Read-Only*) (String). ID of the group. Subject IDs cannot contain whitespace or colons.
    - `output_values` (*Read-Only*) (Set Of String). Values provided to the application for the group.
- `id` (String). ID of the SAML application to return.
- `identity_provider_metadata` [Block]. Identity provider metadata for the SAML application.
  - `issuer` (*Read-Only*) (String). Identity provider issuer identifier.
  - `metadata_url` (*Read-Only*) (String). Identity provider metadata URL.
  - `slo_url` (*Read-Only*) (String). Identity provider Single Logout URL.
  - `sso_url` (*Read-Only*) (String). Identity provider Single Sign-On URL.
- `labels` (*Read-Only*) (Map Of String). Resource labels as `` key:value `` pairs.
- `name` (*Read-Only*) (String). Name of the SAML application.
- `organization_id` (*Read-Only*) (String). ID of the organization that the application belongs to.
- `security_settings` [Block]. Security settings for the SAML application.
  - `response_encryption` [Block]. Settings for encrypting responses.
    - `data_encryption_algorithm` (*Read-Only*) (String). Algorithm for encrypting SAML assertions.
 Defaults to AES_128_CBC.
    - `encryption_certificate_id` (*Read-Only*) (String). ID of the service provider certificate uploaded for this application with type ENCRYPT_RESPONSE.
 Required when encryption is enabled.
    - `key_encryption_algorithm` (*Read-Only*) (String). Algorithm for encrypting the data encryption key.
 Defaults to RSA_OAEP_SHA1.
    - `require_response_encryption` (*Read-Only*) (Bool). Whether to encrypt assertions in SAML responses. Disabled by default.
  - `signature_certificate_id` (*Read-Only*) (String). ID of the signature certificate to use.
  - `signature_mode` (*Read-Only*) (String). Signature mode for SAML messages.
- `service_provider` [Block]. Service provider configuration for the SAML application.
  - `acs_urls` [Block]. Assertion Consumer Service URLs.
    - `index` (*Read-Only*) (Number). Optional index for the assertion consumer service.
    - `url` (*Read-Only*) (String). The URL where SAML responses are sent.
  - `entity_id` (*Read-Only*) (String). Service provider entity ID.
  - `sign_on_url` (*Read-Only*) (String). SP-initiated sign-on URL.
  - `slo_urls` [Block]. Single Logout Service URLs.
    - `protocol_binding` (*Read-Only*) (String). Protocol binding supported by the logout endpoint.
    - `response_url` (*Read-Only*) (String). Optional separate URL for logout responses.
    - `url` (*Read-Only*) (String). The URL where logout requests are sent.
- `status` (*Read-Only*) (String). Current status of the SAML application.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `read` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Read operations occur during any refresh or planning operation when refresh is enabled.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
- `updated_at` (*Read-Only*) (String). Modification timestamp.
- `visible_in_my_apps` (*Read-Only*) (Bool). Whether the application is visible to assigned users in the My Applications portal.
 Default value: false.