[Документация Yandex Cloud](../../index.md) > [Terraform в Yandex Cloud](../index.md) > Справочник Terraform > Ресурсы (англ.) > Managed Service for Greenplum® > Resources > mdb_greenplum_user

# yandex_mdb_greenplum_user (Resource)

Manages a Greenplum user within the Yandex Cloud.

## Example usage

```terraform
//
// Create a new MDB Greenplum database user.
//
resource "yandex_mdb_greenplum_user" "my_user" {
  cluster_id     = yandex_mdb_greenplum_cluster.my_cluster.id
  name           = "alice"
  password       = "password"
  resource_group = "default_group"
}

resource "yandex_mdb_greenplum_cluster" "my_cluster" {
  name        = "test"
  environment = "PRESTABLE"
  network_id  = yandex_vpc_network.foo.id
}

// Auxiliary resources
resource "yandex_vpc_network" "foo" {}

resource "yandex_vpc_subnet" "foo" {
  zone           = "ru-central1-d"
  network_id     = yandex_vpc_network.foo.id
  v4_cidr_blocks = ["10.5.0.0/24"]
}
```

## Arguments & Attributes Reference

- `cluster_id` (**Required**)(String). The ID of the cluster to which user belongs to.
- `id` (*Read-Only*) (String). The resource identifier.
- `name` (**Required**)(String). The name of the user.
- `password` (String). The password of the user.
- `password_wo` (String). The password of the user. This attribute is write-only and is not stored in state. Requires `password_wo_version` to trigger updates. Write-only arguments are supported in Terraform 1.11 and later.
- `password_wo_version` (Number). A version number for the write-only password. Increment this to trigger a password update.
- `resource_group` (String). The resource group of the user.
- `settings` [Block]. Database and connection pooler settings for the user.
  - `pool_client_idle_timeout` (Number). Client idle timeout in seconds outside a transaction. Zero disables the timeout. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_discard` (Bool). Clean up connections when returned to the pool. If omitted, preserves the existing value; on creation, uses the service default.
  - `pool_idle_in_transaction_timeout` (Number). Client idle timeout in seconds inside a transaction. Zero disables the timeout. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_mode` (String). Pool mode: SESSION, TRANSACTION, or POOL_MODE_UNSPECIFIED to inherit the cluster setting. If omitted, preserves the existing value; on creation, inherits the cluster setting.
  - `pool_size` (Number). Server pool size. Zero disables the limit. If omitted, preserves the existing value; on creation, inherits the cluster setting.
- `timeouts` [Block]. 
  - `create` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).
  - `delete` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours). Setting a timeout for a Delete operation is only applicable if changes are saved into state before the destroy operation occurs.
  - `update` (String). A string that can be [parsed as a duration](https://pkg.go.dev/time#ParseDuration) consisting of numbers and unit suffixes, such as "30s" or "2h45m". Valid time units are "s" (seconds), "m" (minutes), "h" (hours).

## Import

The resource can be imported by using their `resource ID`. For getting it you can use Yandex Cloud [Web Console](https://console.yandex.cloud) or Yandex Cloud [CLI](../../cli/quickstart.md).

```shell
# terraform import yandex_mdb_greenplum_user.<resource Name> <resource Id>
terraform import yandex_mdb_greenplum_user.my_user ...
```