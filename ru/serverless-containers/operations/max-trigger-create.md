---
title: Создать триггер для мессенджера MAX, который вызывает контейнер {{ serverless-containers-full-name }}
description: Узнайте, как создать триггер для мессенджера MAX, который вызывает контейнер {{ serverless-containers-name }}.
alternate:
  - href: ru/serverless-containers/operations/max-trigger-create.md
    type: text/markdown
    title: Markdown version
---

# Создать триггер для мессенджера MAX, который вызывает контейнер {{ serverless-containers-name }}

Создайте [триггер для мессенджера MAX](../concepts/trigger/max-trigger.md), который будет вызывать [контейнер](../concepts/container.md) {{ serverless-containers-name }}, когда бот получает событие выбранного типа.

## Перед началом работы {#before-you-begin}

{% include [trigger-before-you-begin](../../_includes/serverless-containers/trigger-before-you-begin.md) %}

{% include notitle [max-trigger-before-you-begin](../../_includes/triggers/max/before-you-begin.md) %}

## Создать триггер {#trigger-create}

{% include [trigger-time](../../_includes/functions/trigger-time.md) %}

{% list tabs group=instructions %}


- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы создать триггер для мессенджера MAX, выполните команду:

    ```bash
    yc serverless trigger v2 create max <имя_триггера> \
      --description <описание_триггера> \
      --bot-token <токен_бота_MAX> \
      --update-types <тип_события>,<тип_события> \
      --force \
      --action '{
        "invoke_container": {
          "container_id": "<идентификатор_контейнера>",
          "path": "<HTTP-путь>",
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

    {% include [max-trigger-cli-common-params](../../_includes/triggers/max/cli-source.md) %}

    {% include [sc-cli](../../_includes/triggers/sc-cli.md) %}

    Результат:

    ```text
    id: a1s682uc1b1d********
    folder_id: b1gc1t4cb638********
    created_at: "2026-12-10T15:03:47.853798347Z"
    name: max-test
    description: Сообщения бота MAX
    source:
      max_message:
        update_types:
          - message_created
          - message_edited
    action:
      - invoke_container:
          container_id: d5d8222hluom********
          path: /
          service_account_id: aje07l4q4vmo********
        filter:
          jq: '(.message.body.text // "") | startswith("/")'
        transformer:
          jq: .message
    status: ACTIVE
    ```

- {{ TF }} {#tf}

    {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../_includes/terraform-install.md) %}

    Чтобы создать триггер для мессенджера MAX:

    1. Опишите в конфигурационном файле параметры триггера:

        ```hcl
        resource "yandex_serverless_triggers" "my_trigger" {
          name        = "<имя_триггера>"
          description = "<описание_триггера>"
          source = {
            max_message = {
              bot_token    = "<токен_бота_MAX>"
              update_types = [ "<тип_события>", "<тип_события>" ]
              force        = true
            }
          }
          action = [{
            invoke_container = {
              container_id       = "<идентификатор_контейнера>"
              path               = "<HTTP-путь>"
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

        {% include [tf-triggers-common-params](../../_includes/tf-triggers-common-params.md) %}

        {% include [max-trigger-tf-source-params](../../_includes/triggers/max/tf-source.md) %}

        {% include [sc-tf](../../_includes/triggers/sc-tf.md) %}

        Подробнее о параметрах ресурса `yandex_serverless_triggers` в [документации провайдера]({{ tf-provider-resources-link }}/serverless_triggers).

    1. Создайте ресурсы:

        {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

        {% include [terraform-check-result](../../_tutorials/_tutorials_includes/terraform-check-result.md) %}

        ```bash
        yc serverless trigger v2 list
        ```

- API {#api}

    Чтобы создать триггер для мессенджера MAX, воспользуйтесь методом REST API [create](../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

{% include [check-result](../../_includes/serverless-containers/check-result.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../functions/operations/trigger/max-trigger-create.md)
* [{#T}](../../api-gateway/operations/trigger/max-trigger-create.md)
