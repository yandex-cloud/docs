---
title: '{{ monium-name }} API authentication'
description: 'To work with the {{ monium-name }} API, obtain an IAM token for your account. Specify this IAM token to access {{ yandex-cloud }} resources through the API formatted as Authorization: Bearer <IAM-TOKEN>'
alternate:
  - href: en/monium/api-ref/authentication.md
    type: text/markdown
    title: Markdown version
---

# {{ yandex-cloud }} API authentication

To work via the API, you can use an [IAM token](../../iam/concepts/authorization/iam-token.md) or an [API key](../../iam/concepts/authorization/api-key.md). You can use any of these authentication methods to work with [{{ prometheus-name }}](../operations/prometheus/index.md).

To transmit telemetry to {{ monium-name }} using an API key:

1. [Create a service account](../../iam/operations/sa/create.md).
1. [Create an API key](../../iam/operations/authentication/manage-api-keys.md) for the service account with the required scopes:

   {% include [api-key-scopes](../../_includes/monium/api-key-scopes.md) %}

Use the `{{ api-host-monium }}:443` endpoint for writing.

{% include [otlp-ipv4-ipv6](../../_includes/monium/otlp-ipv4-ipv6.md) %}

The data is received over the `gRPC` and `HTTP` protocols.

## IAM token {#iam-token}

{% include [authentication-iam-token](../../_includes/authentication-iam-token.md) %}

## API key {#api-key}

{% include [authentication-api-key](../../_includes/authentication-api-key.md) %}

## Application key {#application-key}

You can also record telemetry using an [application key](../security/application-keys.md). This key allows recording selected telemetry types only to the project it was created in and does not give any data read or project management access.

Provide the key with each HTTP or gRPC request in the header:

```text
Authorization: Application-Key MONIUM_Fc6m****
```


#### Useful links {#see-also}

[{#T}](../../iam/concepts/users/accounts.md)
