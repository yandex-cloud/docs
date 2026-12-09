[Документация Yandex Cloud](../../index.md) > [On-premises Yandex Object Storage](../index.md) > Версия 26.3 > Справочник CLI (англ.) > tenants > members > change

# cli tenants members change

change tenant member role
Valid values are viewer/editor/admin/bucket_manager

```
cli tenants members change <tenant_id> <username> role1,role2 [flags]
```

## Options

```
  -h, --help   help for change
```

## Options inherited from parent commands

```
  -c, --config-dir string   path to configuration directory
      --debug               enable debug mode
      --insecure            use if console has self-signed certificate
      --out format          output format (json, text) (default text)
  -p, --profile string      configuration profile
```

## See also

* [cli tenants members](cli_tenants_members.md)	 — Manage tenant members