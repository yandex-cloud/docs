---
alternate:
  - href: ru/storage-onprem/cli-ref/cli_ops_certs_install-cert-s3.md
    type: text/markdown
    title: Markdown version
---
# cli ops certs install-cert-s3

Install signed S3 certificate returned by client CA

```
cli ops certs install-cert-s3 [flags]
```

## Options

```
      --cert-file string   Signed certificate file path (PEM)
      --csr string         CSR name (from generate-csr)
  -h, --help               help for install-cert-s3
      --wait               Wait for task completion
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

* [cli ops certs](cli_ops_certs.md)	 — Manage certificates

