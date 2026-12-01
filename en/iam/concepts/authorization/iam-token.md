---
alternate:
  - href: en/iam/concepts/authorization/iam-token.md
    type: text/markdown
    title: Markdown version
---
# IAM token

An IAM token is a unique sequence of characters issued to a user after authentication. This is the preferred authentication method for both users and applications (using [service accounts](../users/service-accounts.md)). IAM tokens are issued for [Yandex accounts](../../operations/iam-token/create.md), [service accounts](../../operations/iam-token/create-for-sa.md), [federated accounts](../../operations/iam-token/create-for-federation.md), and [local accounts](../../operations/iam-token/create-for-local.md).

IAM token authentication is supported for most operations, except in individual services or APIs where other types of credentials are required.

## Using the token {#use}

IAM tokens are used for authentication in {{ yandex-cloud }} services as well as authentication of [Docker](../../../container-registry/operations/authentication.md) and [Helm](../../../container-registry/operations/helm-chart/helm-chart-push.md) clients in {{ container-registry-full-name }}.

If you are using the management console or the command line interface (CLI), you do not need to do anything to get or use a token.

You can use IAM tokens for authentication when making API calls to {{ yandex-cloud }} services. When accessing {{ yandex-cloud }} resources through the API, specify the IAM token you got in the `Authorization` header in the following format:

```yaml
Authorization: Bearer <IAM_token>
```

To work with {{ TF }}, [add an IAM token to environment variables](../../../terraform/authentication.md) or specify it in the [provider configuration file](../../../tutorials/infrastructure-management/terraform-quickstart.md#configure-provider):

```hcl
provider "yandex" {
  token = "<IAM_token>"
}
```

## Lifetime {#lifetime}

IAM tokens are valid for a maximum of {{ iam-token-lifetime }}. A token's lifetime is specified in a response from the service that returns the token, e.g., the [VM metadata service](../../../compute/operations/vm-connect/auth-inside-vm.md).

To avoid situations when your token has expired and you do not have a new token yet, request it beforehand.

If you generate a new {{ iam-short-name }} token, the previous one continues to be valid until its lifetime ends or you [revoke](../../operations/iam-token/revoke-iam-token.md) it.

If a token is created using cookies (for example, under [federated authentication](../../../cli/operations/authentication/federated-user.md)), its lifetime is limited to that of the cookies. If the cookies are revoked (for example, when the user logs out), all the tokens generated for the cookies are canceled.

The {{ iam-short-name }} API may return the same token in response to different requests if it is still a long time before it expires.

## IAM token revocation {#revoke}

If your IAM token has been [compromised](../../operations/compromised-credentials.md), or you want to terminate your old IAM token when issuing a new one for security reasons, you can [revoke](../../operations/iam-token/revoke-iam-token.md) the token before its lifetime expires.

Any authenticated user can revoke an IAM token using the [CLI](../../operations/iam-token/revoke-iam-token.md#cli_1) or [API](../../operations/iam-token/revoke-iam-token.md#api_1).

## Token representation {#iam-token-format}

The following regular expression describes a token:

```javascript
t1\.[A-Z0-9a-z_-]+[=]{0,2}\.[A-Z0-9a-z_-]{86}[=]{0,2}
```

Use regular expressions carefully because the service may update the token format in the future. The update might appear in the documentation with a delay.

{% note tip %}

Updating the token format involves changing its prefix to a value different from `t1.`.

{% endnote %}

Sample token:

```text
t1.7euelSbPyceKx87JqpuRl1qZiY-Ryi3rnpWaksrKaZqUppnLncmDnpeajZvl8_dZNAFl-e8ENXMH_t3z9xljfmT57wQ1cwf-.-LErty1vRh4S__VEp-aDnM5huB5MEfm_Iu1u2IzNgyrn0emiWDYA6rSQXDvzjE0O3HBbUlqoDeCmXYYInzZ6Cg
```

## Use cases {#examples}

* [{#T}](../../tutorials/wlif-k8s-integration.md)
* [{#T}](../../../tutorials/archive/copy-files-from-object-storage.md)
* [{#T}](../../../tutorials/serverless/websocket-app.md)

#### Useful links {#see-also}

* [{#T}](../../operations/iam-token/create.md)
* [{#T}](../../operations/iam-token/create-for-sa.md)
* [{#T}](../../operations/iam-token/create-for-federation.md)
* [{#T}](../../../compute/operations/vm-connect/auth-inside-vm.md)
* [{#T}](../../../functions/operations/function-sa.md)
* [{#T}](./index.md)
* [{#T}](../../operations/iam-token/revoke-iam-token.md)
