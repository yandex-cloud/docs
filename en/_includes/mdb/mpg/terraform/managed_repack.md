To enable the option to repack tables and indexes to eliminate _data bloat_ in a {{ mpg-name }} cluster, add the `config.managed_repack` section to the cluster description.

```hcl
resource "yandex_mdb_postgresql_cluster" "<cluster_name>" {
  ...
  config {
    managed_repack {
      enabled = true
    }
    ...
  }
}
```