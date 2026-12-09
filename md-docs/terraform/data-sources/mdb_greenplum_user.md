[Документация Yandex Cloud](../../index.md) > [Terraform в Yandex Cloud](../index.md) > Справочник Terraform > Ресурсы (англ.) > Managed Service for Greenplum® > Data Sources > mdb_greenplum_user

# yandex_mdb_greenplum_user (DataSource)

Get information about a greenplum user.

## Example usage

```terraform
//
// Get information about existing MDB Greenplum database user.
//
data "yandex_mdb_greenplum_user" "my_user" {
  cluster_id = "some_cluster_id"
  name       = "test"
}

output "resource_group" {
  value = data.yandex_mdb_greenplum_user.my_user.resource_group
}
```

## Arguments & Attributes Reference

- `cluster_id` (**Required**)(String). The ID of the cluster to which user belongs to.
- `id` (*Read-Only*) (String). The resource identifier.
- `name` (**Required**)(String). The name of the user.
- `password` (*Read-Only*) (String). The password of the user.
- `resource_group` (*Read-Only*) (String). The resource group of the user.
- `settings` [Block]. Database and connection pooler settings for the user.
  - `pool_client_idle_timeout` (*Read-Only*) (Number). Client idle timeout in seconds outside a transaction. Zero disables the timeout. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_discard` (*Read-Only*) (Bool). Clean up connections when returned to the pool. If omitted, preserves the existing value; on creation, uses the service default.
  - `pool_idle_in_transaction_timeout` (*Read-Only*) (Number). Client idle timeout in seconds inside a transaction. Zero disables the timeout. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_mode` (*Read-Only*) (String). Pool mode: SESSION, TRANSACTION, or POOL_MODE_UNSPECIFIED to inherit the cluster setting. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_size` (*Read-Only*) (Number). Server pool size. Zero disables the limit. If omitted, preserves the existing value; on creation, inherits the cluster setting.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).