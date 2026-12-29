---
title: Как отозвать IAM-токен
description: Следуя данной инструкции, вы сможете отозвать полученный ранее IAM-токен.
alternate:
  - href: ru/iam/operations/iam-token/revoke-iam-token.md
    type: text/markdown
    title: Markdown version
---

# Отзыв IAM-токена

Полученный ранее [IAM-токен](../../concepts/authorization/iam-token.md) можно отозвать. Например, это может потребоваться при его [компрометации](../compromised-credentials.md) или при получении нового IAM-токена.

Чтобы отозвать IAM-токен:

{% list tabs group=instructions %}

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  1. Посмотрите описание команды отзыва IAM-токена:

      ```bash
      yc iam revoke-token --help
      ```

  1. Отзовите IAM-токен, указав его в команде:

      ```bash
      yc iam revoke-token \
        --iam-token "<IAM-токен>"
      ```

      Результат:

      ```text
      subject_id: ajei280a73vc********
      ```

- API {#api}

    Воспользуйтесь методом REST API [revoke](../../api-ref/IamToken/revoke.md) для ресурса [IamToken](../../api-ref/IamToken/index.md) или вызовом gRPC API [IamTokenService/Revoke](../../api-ref/grpc/IamToken/revoke.md).

    Пример запроса к REST API с помощью `curl`:

    ```bash
    curl \
      --request POST \
      --header 'Content-Type: application/json' \
      --header "Authorization: Bearer <IAM-токен>" \
      --data '{
          "iamToken": "<IAM-токен>"
      }' \
      https://iam.{{ api-host }}/iam/v1/tokens:revoke
    ```

    Результат:

    ```json
    {
      "subjectId": "ajei280a73vc********"
    }
    ```

    Чтобы отправить запрос к gRPC API с помощью [grpcurl](https://github.com/fullstorydev/grpcurl), клонируйте [репозиторий с описаниями API](https://github.com/yandex-cloud/cloudapi) и перейдите в его корневой каталог. Сохраните отзываемый IAM-токен в переменной окружения `IAM_TOKEN` и выполните команду:

    ```bash
    grpcurl \
      -import-path . \
      -import-path third_party/googleapis \
      -proto yandex/cloud/iam/v1/iam_token_service.proto \
      -H "Authorization: Bearer ${IAM_TOKEN}" \
      -d "{\"iamToken\":\"${IAM_TOKEN}\"}" \
      iam.{{ api-host }}:443 \
      yandex.cloud.iam.v1.IamTokenService/Revoke
    ```

    В ответе поле `subjectId` содержит идентификатор субъекта, которому принадлежал отозванный IAM-токен.

{% endlist %}

#### Полезные ссылки {#see-also}

* [{#T}](./create.md)
* [{#T}](./create-for-federation.md)
* [{#T}](./create-for-sa.md)
