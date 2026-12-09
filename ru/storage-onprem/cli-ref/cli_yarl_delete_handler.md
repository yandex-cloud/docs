---
alternate:
  - href: ru/storage-onprem/cli-ref/cli_yarl_delete_handler.md
    type: text/markdown
    title: Markdown version
---
# cli yarl delete handler

Delete a per-handler operation quota

```
cli yarl delete handler <entity> [flags]
```

## Options

```
  -h, --help                  help for handler
  -o, --operation Operation   handler name
  -s, --scope Scope           scope: bucket, tenant (default bucket)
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

