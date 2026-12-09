[Документация Yandex Cloud](../../index.md) > [On-premises Yandex Object Storage](../index.md) > Версия 26.3 > Справочник CLI (англ.) > yarl > delete > couple

# cli yarl delete couple

Delete a bucket couple quota

```
cli yarl delete couple <bucket> [flags]
```

## Options

```
      --couple int         couple ID
  -h, --help               help for couple
  -n, --namespace string   MDS namespace
      --unit Unit          quota unit: mbytes (default) or rps (deprecated) (default mbytes)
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

* [cli yarl delete](cli_yarl_delete.md)	 — Delete a yarl quota