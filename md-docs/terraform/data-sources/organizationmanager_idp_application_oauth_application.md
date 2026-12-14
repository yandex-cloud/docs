[Документация Yandex Cloud](../../index.md) > [Terraform в Yandex Cloud](../index.md) > Справочник Terraform > Ресурсы (англ.) > Identity Hub > Data Sources > organizationmanager_idp_application_oauth_application

# yandex_organizationmanager_idp_application_oauth_application (DataSource)

An OAuth application resource.

## Example usage

```terraform
//
// Get information about existing OrganizationManager Idp Application OAuth Application.
//
data "yandex_organizationmanager_idp_application_oauth_application" "app" {
  application_id = "some_application_id"
}

output "my_app.name" {
  value = data.yandex_organizationmanager_idp_application_oauth_application.app.name
}

output "my_app.status" {
  value = data.yandex_organizationmanager_idp_application_oauth_application.app.status
}

output "my_app.client_id" {
  value = data.yandex_organizationmanager_idp_application_oauth_application.app.client_grant.client_id
}
```

## Arguments & Attributes Reference

- `application_id` (String). ID of the OAuth application to return.
 To get the OAuth application ID, make a [ApplicationService.List] request.
- `client_grant` [Block]. Represents current connection to the OAuth client with specified scopes
  - `authorized_scopes` (*Read-Only*) (Set Of String). List of authorized client scopes by the application
  - `client_id` (*Read-Only*) (String). OAuth client id
- `created_at` (*Read-Only*) (String). Creation timestamp.
- `description` (*Read-Only*) (String). Description of the application. 0-256 characters long.
- `display_name` (*Read-Only*) (String). Convenient name of the application.
- `group_claims_settings` [Block]. Settings of the group claims
  - `group_claim_value` (*Read-Only*) (String). Source of the group value provided to the application.
  - `group_distribution_type` (*Read-Only*) (String). Represents current distribution type of the groups. I.e. which groups are visible for the application users.
- `id` (String). ID of the OAuth application to return.
 To get the OAuth application ID, make a [ApplicationService.List] request.
- `labels` (*Read-Only*) (Map Of String). Resource labels as `` key:value `` pairs.
- `name` (*Read-Only*) (String). Name of the application.
 The name is unique within the organization. 3-63 characters long.
- `organization_id` (*Read-Only*) (String). ID of the organization that the application belongs to.
- `status` (*Read-Only*) (String). Current status of the application.
- `target_link_uri` (*Read-Only*) (String). Optional URL used by SP to redirect the user to after successful authentication.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `read` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Read operations occur during any refresh or planning operation when refresh is enabled.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
- `updated_at` (*Read-Only*) (String). Modification timestamp.
- `visible_in_my_apps` (*Read-Only*) (Bool). Whether the application is visible to assigned users in the My Applications portal.
 Default value: false.