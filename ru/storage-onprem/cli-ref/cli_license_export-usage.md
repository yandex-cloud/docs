---
alternate:
  - href: ru/storage-onprem/cli-ref/cli_license_export-usage.md
    type: text/markdown
    title: Markdown version
---
# cli license export-usage

Download encrypted license usage data

```
cli license export-usage [flags]
```

## Options

```
      --export-id string    Replay a previously formed export by UUID
  -f, --force               Overwrite an existing output file
  -h, --help                help for export-usage
  -o, --output string       Output file path
      --request-id string   UUIDv4 for NEXT retries (default: persist beside the output file)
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

* [cli license](cli_license.md)	 — Manage the cluster license
