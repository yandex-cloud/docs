[Документация Yandex Cloud](../../index.md) > [Monium](../index.md) > Справочник API > Аутентификация в API

# Аутентификация в API Yandex Cloud

Для выполнения операций через [API](../../glossary/rest-api.md) можно использовать [IAM-токен](../../iam/concepts/authorization/iam-token.md) или [API-ключ](../../iam/concepts/authorization/api-key.md). Любой из этих способов аутентификации подходит для работы с [Prometheus](../operations/prometheus/index.md).

У пользователя или сервисного аккаунта должны быть права на запрашиваемые ресурсы. Область действия API-ключа не расширяет права сервисного аккаунта.

Чтобы передавать телеметрию в Monium с помощью API-ключа:

1. [Создайте сервисный аккаунт](../../iam/operations/sa/create.md).
1. [Назначьте сервисному аккаунту роль](../collector/project.md#project-access) для записи нужного типа телеметрии. Например, для записи метрик в [один шард](../security/index.md#granular-access) назначьте на него роль `monium.metrics.writer`.
1. [Создайте API-ключ](../../iam/operations/authentication/manage-api-keys.md) для сервисного аккаунта с нужными областями действия:

   * `yc.monium.telemetry.write` — запись всех видов телеметрии;
   * `yc.monium.metrics.write` — запись метрик;
   * `yc.monium.logs.write` — запись логов;
   * `yc.monium.traces.write` — запись трейсов.

Для записи используйте эндпоинт `ingest.monium.yandex.cloud:443`.

Также доступны отдельные [эндпоинты](../collector/otlp-protocol.md#endpoints) для отправки телеметрии по IPv4 и IPv6.

Данные принимаются по протоколам `gRPC` и `HTTP`.

## IAM-токен {#iam-token}

_IAM-токен_ — уникальная последовательность символов, которая выдается пользователю после прохождения аутентификации.

Как получить IAM-токен:

* [Инструкция](../../iam/operations/iam-token/create.md) для аккаунта на Яндексе.
* [Инструкция](../../iam/operations/iam-token/create-for-sa.md) для сервисного аккаунта.
* [Инструкция](../../iam/operations/iam-token/create-for-federation.md) для федеративного аккаунта.
* [Инструкция](../../iam/operations/iam-token/create-for-local.md) для локального аккаунта.

Полученный IAM-токен указывайте при обращении к ресурсам Yandex Cloud через API. Передайте IAM-токен в заголовке `Authorization` в следующем формате:

```yaml
Authorization: Bearer <IAM-токен>
```

Если вы записали IAM-токен в переменную, используйте ее:

```yaml
Authorization: Bearer ${IAM_TOKEN}
```

## API-ключ {#api-key}

_API-ключ_ — секретный ключ, используемый только для упрощенной аутентификации [сервисных аккаунтов](../../iam/concepts/users/service-accounts.md) в API Yandex Cloud.

[Инструкция](../../iam/operations/authentication/manage-api-keys.md) по получению API-ключа для сервисного аккаунта.

Полученный API-ключ указывайте при обращении к ресурсам Yandex Cloud через API. Передайте API-ключ в заголовке `Authorization` в следующем формате:

```yaml
Authorization: Api-Key <API-ключ>
```

Если вы записали API-ключ в переменную, используйте ее:

```yaml
Authorization: Api-Key ${API_KEY}
```

## Ключ приложения {#application-key}

Для записи телеметрии также можно использовать [ключ приложения](../security/application-keys.md). Он разрешает запись выбранных типов телеметрии только в проект, в котором создан, и не дает доступа к чтению данных или управлению проектом.

Передавайте ключ с каждым запросом HTTP или gRPC в заголовке:

```text
Authorization: Application-Key MONIUM_Fc6m****
```


#### Полезные ссылки {#see-also}

[Аккаунты в Yandex Cloud](../../iam/concepts/users/accounts.md)