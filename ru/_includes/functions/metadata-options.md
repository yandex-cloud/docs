Доступны следующие опции:

* `awsV1HttpEndpoint` — обеспечивает доступ к метаданным с использованием формата AWS IMDSv1. Возможные значения: `enabled`, `disabled`. Если выключены обе версии (`awsV1HttpEndpoint` и `awsV2HttpEndpoint`), GET-запрос к AWS-метаданным завершится ошибкой `404 Not Found`. Если выключен только IMDSv1, GET-запрос без токена завершится ошибкой `401 Unauthorized`, а запрос с действительным токеном будет обслужен. Значение по умолчанию: `disabled`.

    {% note info %}

    По умолчанию параметр `awsV1HttpEndpoint` выключен (`disabled`), и мы не советуем включать его. Формат IMDSv1 имеет ряд недостатков со стороны безопасности. Наиболее критичный — повышенный риск реализации некоторых атак, например [SSRF](https://portswigger.net/web-security/ssrf) (подробнее в [официальном блоге AWS](https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/)).

    {% endnote %}

* `awsV2HttpEndpoint` — включает доступ к метаданным с использованием формата AWS IMDSv2 (запросы с сессионным токеном). Возможные значения: `enabled`, `disabled`. Значение по умолчанию: `disabled`.

* `gceHttpEndpoint` — обеспечивает доступ к метаданным с использованием формата Google Compute Engine. Возможные значения: `enabled`, `disabled`. Если для опции задано значение `disabled`, то запрос к метаданным завершится ошибкой `404 Not Found`. Значение по умолчанию: `enabled`.

## Совместимость параметров {#imds-compatibility}

| Конфигурация | Запрос без токена | Запрос с действительным токеном | Запрос с недействительным токеном |
|---|---|---|---|
| IMDSv1 и IMDSv2 включены | Обслуживается по IMDSv1, возвращает IAM-токен | Обслуживается по IMDSv2, возвращает временные AWS-учетные данные | `401 Unauthorized`, без отката на IMDSv1 |
| IMDSv1 выключен, IMDSv2 включен | `401 Unauthorized` | Обслуживается по IMDSv2, возвращает временные AWS-учетные данные | `401 Unauthorized` |
| IMDSv1 включен, IMDSv2 выключен | Обслуживается по IMDSv1, возвращает IAM-токен; заголовок сессионного токена игнорируется | Обслуживается по IMDSv1, возвращает IAM-токен; заголовок сессионного токена игнорируется | Обслуживается по IMDSv1, возвращает IAM-токен; заголовок сессионного токена игнорируется |
| IMDSv1 и IMDSv2 выключены | `404 Not Found` | `404 Not Found` | `404 Not Found` |

Google Compute Engine (`gceHttpEndpoint`) настраивается отдельно. При включенном `gceHttpEndpoint` IAM-токен сервисного аккаунта по-прежнему доступен. Чтобы оставить только IMDSv2, явно отключите IMDSv1 и Google Compute Engine.
