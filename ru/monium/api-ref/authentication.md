---
title: Аутентификация в API {{ monium-name }}
description: 'Для выполнения операций через API {{ monium-name }} необходимо получить IAM-токен для своего аккаунта. Полученный IAM-токен указывайте при обращении к ресурсам {{ yandex-cloud }} через API в формате Authorization: Bearer <IAM-TOKEN>'
alternate:
  - href: ru/monium/api-ref/authentication.md
    type: text/markdown
    title: Markdown version
---

# Аутентификация в API {{ yandex-cloud }}

Для выполнения операций через [API](../../glossary/rest-api.md) можно использовать [IAM-токен](../../iam/concepts/authorization/iam-token.md) или [API-ключ](../../iam/concepts/authorization/api-key.md). Любой из этих способов аутентификации подходит для работы с [{{ prometheus-name }}](../operations/prometheus/index.md).

У пользователя или сервисного аккаунта должны быть права на запрашиваемые ресурсы. Область действия API-ключа не расширяет права сервисного аккаунта.

Чтобы передавать телеметрию в {{ monium-name }} с помощью API-ключа:

1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md).
1. [Назначьте сервисному аккаунту роль](../collector/project.md#project-access) для записи нужного типа телеметрии. Например, для записи метрик в [один шард](../security/index.md#granular-access) назначьте на него роль `monium.metrics.writer`.
1. [Создайте API-ключ](../../iam/operations/authentication/manage-api-keys.md) для сервисного аккаунта с нужными областями действия:

   {% include [api-key-scopes](../../_includes/monium/api-key-scopes.md) %}

Для записи используйте эндпоинт `{{ api-host-monium }}:443`.

{% include [otlp-ipv4-ipv6](../../_includes/monium/otlp-ipv4-ipv6.md) %}

Данные принимаются по протоколам `gRPC` и `HTTP`.

## IAM-токен {#iam-token}

{% include [authentication-iam-token](../../_includes/authentication-iam-token.md) %}

## API-ключ {#api-key}

{% include [authentication-api-key](../../_includes/authentication-api-key.md) %}

## Ключ приложения {#application-key}

Для записи телеметрии также можно использовать [ключ приложения](../security/application-keys.md). Он разрешает запись выбранных типов телеметрии только в проект, в котором создан, и не дает доступа к чтению данных или управлению проектом.

Передавайте ключ с каждым запросом HTTP или gRPC в заголовке:

```text
Authorization: Application-Key MONIUM_Fc6m****
```


#### Полезные ссылки {#see-also}

[{#T}](../../iam/concepts/users/accounts.md)
