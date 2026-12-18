[Документация Yandex Cloud](../../../index.md) > [Yandex Cloud Functions](../../index.md) > [Пошаговые инструкции](../index.md) > Получение информации о функции > Получить временные AWS-учетные данные сервисного аккаунта по IMDSv2

# Получить временные AWS-учетные данные сервисного аккаунта по IMDSv2

Сервис метаданных позволяет коду [функции](../../concepts/function.md) получать [IAM-токен](../../../iam/concepts/authorization/iam-token.md) привязанного [сервисного аккаунта](../../../iam/concepts/users/service-accounts.md) и временные AWS-учетные данные. Временные AWS-учетные данные отдаются по протоколу IMDSv2 — для их получения нужен сессионный токен.

Чтобы работать по IMDSv2, [включите опцию](metadata-options.md) `awsV2HttpEndpoint` при [создании версии функции](version-manage.md).

Чтобы получить временные AWS-учетные данные сервисного аккаунта по IMDSv2:

1. Получите сессионный токен с помощью PUT-запроса:

    ```http
    PUT http://169.254.169.254/latest/api/token
    X-aws-ec2-metadata-token-ttl-seconds: <TTL_в_секундах>
    ```

    Где:

    * `X-aws-ec2-metadata-token-ttl-seconds` — срок жизни токена в секундах, от `1` до `21600`. Токен возвращается в теле ответа.

    {% note info %}

    Если заголовок отсутствует, содержит нечисловое значение или значение вне диапазона, запрос завершится ошибкой `400 Bad Request`.
    Если опция `awsV2HttpEndpoint` выключена, запрос завершится ошибкой `404 Not Found`.

    {% endnote %}

1. Получите временные AWS-учетные данные сервисного аккаунта с помощью GET-запроса:

    ```http
    GET http://169.254.169.254/latest/meta-data/iam/security-credentials/default
    X-aws-ec2-metadata-token: <сессионный_токен>
    ```

    Где:

    * `X-aws-ec2-metadata-token` — сессионный токен, полученный на предыдущем шаге.

    В ответ возвращаются временные AWS-учетные данные: `AccessKeyId`, `SecretAccessKey`, `Token`, `Expiration`.

{% cut "Пример на Python (библиотеки `requests` и `boto3`)" %}

{% note info %}

Предварительно [назначьте](../../../iam/operations/roles/grant.md) сервисному аккаунту [роль](../../../iam/concepts/access-control/roles.md) `storage.viewer` или выше для доступа к списку объектов в бакете.

{% endnote %}

Получение токена и работа с Object Storage от имени сервисного аккаунта:

```python
import requests
import boto3

# Получение сессионного токена IMDSv2
token = requests.put(
    "http://169.254.169.254/latest/api/token",
    headers={"X-aws-ec2-metadata-token-ttl-seconds": "21600"},
).text

# Получение временных AWS-учетных данных сервисного аккаунта
creds = requests.get(
    "http://169.254.169.254/latest/meta-data/iam/security-credentials/default",
    headers={"X-aws-ec2-metadata-token": token},
).json()

# Создание сессии boto3 и обращение к Object Storage
session = boto3.Session(
    aws_access_key_id=creds["AccessKeyId"],
    aws_secret_access_key=creds["SecretAccessKey"],
    aws_session_token=creds["Token"],
    region_name="ru-central1",
)
s3 = session.client("s3", endpoint_url="https://storage.yandexcloud.net")
print(s3.list_objects_v2(Bucket="<имя_бакета>"))
```

{% endcut %}