---
title: Создать триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-full-name }}
description: Следуя данной инструкции, вы сможете создать триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-name }}.
alternate:
  - href: ru/functions/operations/trigger/yandex-forms-trigger-create.md
    type: text/markdown
    title: Markdown version
---

# Создать триггер для {{ forms-full-name }}, который вызывает функцию {{ sf-name }}

Создайте [триггер для {{ forms-full-name }}](../../concepts/trigger/yandex-forms-trigger.md), который будет вызывать [функцию](../../concepts/function.md) {{ sf-name }} при получении ответа из формы.

## Перед началом работы {#before-you-begin}

{% include [trigger-before-you-begin](../../../_includes/functions/trigger-before-you-begin.md) %}

{% include [yandex-forms-trigger-create](../../../_includes/triggers/yandex-forms/before-you-begin.md) %}

## Создать триггер {#trigger-create}

{% include [trigger-time](../../../_includes/functions/trigger-time.md) %}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

    Чтобы создать триггер для {{ forms-full-name }}, выполните команду:

    ```bash
    yc serverless trigger v2 create yandex-forms <имя_триггера> \
      --survey-id <идентификатор_формы> \
      --cloud-organization-id <идентификатор_организации_Yandex_Cloud> \
      --oauth-token <OAuth-токен> \
      --action '{
        "invoke_function": {
          "function_id": "<идентификатор_функции>",
          "function_tag": "<тег_функции>",
          "service_account_id": "<идентификатор_сервисного_аккаунта>"
        },
        "filter": {
          "jq": "<jq-шаблон>"
        },
        "transformer": {
          "jq": "<jq-шаблон>"
        }
      }'
    ```

    Где:

    {% include [yandex-forms-trigger-cli-common-params](../../../_includes/triggers/yandex-forms/cli-source.md) %}

    {% include [functions-cli](../../../_includes/triggers/functions-cli.md) %}

    {% include [filter-transformer](../../../_includes/triggers/filter-transformer.md) %}

    Результат:

    ```text
    id: a1sanucqp47d********
    folder_id: b1gc1t4cb638********
    created_at: "2026-12-09T13:49:06.696016888Z"
    name: test
    source:
      yandex_forms:
        survey_id: gt4an5cap44d********
        cloud_organization_id: jk6sn9hap39x********
        oauth_token: ********
    action:
      - invoke_function:
          function_id: d5d8222hluom*******
          function_tag: $latest
          service_account_id: aje07l4q4vmo*******
        filter:
          jq: (.data // {}) | length > 0
        transformer:
          jq: {answer_id: .id, form_id: .survey.id, answers: (.data | map_values(.value))}
    status: ACTIVE
    ```

- {{ TF }} {#tf}

    {% include [terraform-definition](../../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../../_includes/terraform-install.md) %}

    Чтобы создать триггер для {{ forms-full-name }}:

    1. Опишите в конфигурационном файле параметры триггера:

        ```hcl
        resource "yandex_serverless_triggers" "my_trigger" {
          name = "<имя_триггера>"
          source = {
            yandex_forms = {
              survey_id             = "<идентификатор_формы>"
              cloud_organization_id = "<идентификатор_организации_Yandex_Cloud>"
              oauth_token           = "<OAuth-токен>"
            }
          }
          action = [{
            invoke_function = {
              function_id        = "<идентификатор_функции>"
              function_tag       = "<тег_функции>"
              service_account_id = "<идентификатор_сервисного_аккаунта>"
            }
            filter = {
              jq = "<jq-шаблон>"
            }
            transformer = {
              jq = "<jq-шаблон>"
            }
          }]
        }
        ```

        Где:

        {% include [tf-triggers-common-params](../../../_includes/tf-triggers-common-params.md) %}

        {% include [yandex-forms-trigger-tf-source-params](../../../_includes/triggers/yandex-forms/tf-source.md) %}

        {% include [functions-tf](../../../_includes/triggers/functions-tf.md) %}

        {% include [filter-transformer](../../../_includes/triggers/filter-transformer.md) %}

        Подробнее о параметрах ресурса `yandex_serverless_triggers` в [документации провайдера]({{ tf-provider-resources-link }}/serverless_triggers).

    1. Создайте ресурсы:

        {% include [terraform-validate-plan-apply](../../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

        {% include [terraform-check-result](../../../_tutorials/_tutorials_includes/terraform-check-result.md) %}

        ```bash
        yc serverless trigger list
        ```

- API {#api}

    Чтобы создать триггер для {{ forms-full-name }}, воспользуйтесь методом REST API [create](../../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

{% include [check-result](../../../_includes/functions/check-result.md) %}

#### Полезные ссылки {#see-also}

* [{#T}](../../../api-gateway/operations/trigger/yandex-forms-trigger-create.md)
* [{#T}](../../../serverless-containers/operations/yandex-forms-trigger-create.md)
