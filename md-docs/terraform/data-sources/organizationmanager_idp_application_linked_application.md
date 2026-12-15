[Документация Yandex Cloud](../../index.md) > [Terraform в Yandex Cloud](../index.md) > Справочник Terraform > Ресурсы (англ.) > Identity Hub > Data Sources > organizationmanager_idp_application_linked_application

# yandex_organizationmanager_idp_application_linked_application (DataSource)

A Linked application resource.


## Arguments & Attributes Reference

- `application_id` (String). ID of the Linked application to return.
 To get the Linked application ID, make a [ApplicationService.List] request.
- `created_at` (*Read-Only*) (String). Creation timestamp.
- `description` (*Read-Only*) (String). Description of the application. 0-256 characters long.
- `display_name` (*Read-Only*) (String). Convenient name of the application.
- `id` (String). ID of the Linked application to return.
 To get the Linked application ID, make a [ApplicationService.List] request.
- `labels` (*Read-Only*) (Map Of String). Resource labels as `` key:value `` pairs.
- `link` (*Read-Only*) (String). Target URL opened when the user clicks the application.
- `name` (*Read-Only*) (String). Name of the application.
 The name is unique within the organization. 1-63 characters long.
- `organization_id` (*Read-Only*) (String). ID of the organization that the application belongs to.
- `status` (*Read-Only*) (String). Current status of the application.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `read` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Read operations occur during any refresh or planning operation when refresh is enabled.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
- `updated_at` (*Read-Only*) (String). Modification timestamp.
- `visible_in_my_apps` (*Read-Only*) (Bool). Whether the application is visible to assigned users in the My Applications portal.
 Default value: false.