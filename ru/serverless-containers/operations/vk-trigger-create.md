---
title: Создать триггер для сообщества ВКонтакте, который вызывает контейнер {{ serverless-containers-full-name }}
description: Узнайте, как настроить вызов контейнера {{ serverless-containers-name }} при наступлении событий в сообществе ВКонтакте, изменить типы событий или заменить ключ доступа.
alternate:
  - href: ru/serverless-containers/operations/vk-trigger-create.md
    type: text/markdown
    title: Markdown version
---

# Создать триггер для сообщества ВКонтакте, который вызывает контейнер {{ serverless-containers-name }}

Создайте [триггер для сообщества ВКонтакте](../concepts/trigger/vk-trigger.md), который будет вызывать [контейнер](../concepts/container.md) {{ serverless-containers-name }}, когда в сообществе происходит событие выбранного типа.

## Перед началом работы {#before-you-begin}

{% include [trigger-before-you-begin](../../_includes/serverless-containers/trigger-before-you-begin.md) %}

{% include notitle [vk-trigger-before-you-begin](../../_includes/triggers/vk/before-you-begin.md) %}

## Создать триггер {#trigger-create}

{% include [trigger-time](../../_includes/functions/trigger-time.md) %}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [cli-install](../../_includes/cli-install.md) %}

    {% include [default-catalogue](../../_includes/default-catalogue.md) %}

    Чтобы создать триггер для сообщества ВКонтакте, выполните команду:

    ```bash
    yc serverless trigger v2 create vk <имя_триггера> \
      --description <описание_триггера> \
      --bot-token <ключ_доступа_сообщества> \
      --events <тип_события>,<тип_события> \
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

    {% include [vk-trigger-cli-common-params](../../_includes/triggers/vk/cli-source.md) %}

    {% include [sc-cli](../../_includes/triggers/sc-cli.md) %}

    Результат:

    ```text
    id: a1s682uc1b1d********
    folder_id: b1gc1t4cb638********
    created_at: "2026-12-10T15:03:47.853798347Z"
    name: vk-test
    description: Сообщения сообщества ВКонтакте
    source:
      vk_messenger:
        events:
          - message_new
    action:
      - invoke_container:
          container_id: d5d8222hluom********
          path: /
          service_account_id: aje07l4q4vmo********
        filter:
          jq: '(.object.message.text // "") | startswith("/")'
        transformer:
          jq: .object.message
    status: ACTIVE
    ```

- {{ TF }} {#tf}

    {% include [terraform-definition](../../_tutorials/_tutorials_includes/terraform-definition.md) %}

    {% include [terraform-install](../../_includes/terraform-install.md) %}

    Чтобы создать триггер для сообщества ВКонтакте:

    1. Опишите в конфигурационном файле параметры триггера:

        ```hcl
        resource "yandex_serverless_triggers" "my_trigger" {
          name        = "<имя_триггера>"
          description = "<описание_триггера>"
          source = {
            vk_messenger = {
              bot_token = "<ключ_доступа_сообщества>"
              events    = [ "<тип_события>", "<тип_события>" ]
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

        {% include [vk-trigger-tf-source-params](../../_includes/triggers/vk/tf-source.md) %}

        {% include [sc-tf](../../_includes/triggers/sc-tf.md) %}

        Подробнее о параметрах ресурса `yandex_serverless_triggers` в [документации провайдера]({{ tf-provider-resources-link }}/serverless_triggers).

    1. Создайте ресурсы:

        {% include [terraform-validate-plan-apply](../../_tutorials/_tutorials_includes/terraform-validate-plan-apply.md) %}

        {% include [terraform-check-result](../../_tutorials/_tutorials_includes/terraform-check-result.md) %}

        ```bash
        yc serverless trigger v2 list
        ```

- API {#api}

    Чтобы создать триггер для сообщества ВКонтакте, воспользуйтесь методом REST API [create](../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Изменить типы событий или ключ доступа {#update}

{% include [vk-update-info](../../_includes/triggers/vk/update-info.md) %}

{% list tabs group=instructions %}

- CLI {#cli}

    {% include [vk-update-cli](../../_includes/triggers/vk/update-cli.md) %}

- {{ TF }} {#tf}

    {% include [vk-update-tf](../../_includes/triggers/vk/update-tf.md) %}

- API {#api}

    Чтобы изменить типы событий или ключ доступа, воспользуйтесь методом REST API [update](../triggers/api-ref/v2/Trigger/update.md) для ресурса [Trigger](../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Update](../triggers/api-ref/v2/grpc/Trigger/update.md).

{% endlist %}

## Проверить результат {#check-result}

{% include [check-result](../../_includes/serverless-containers/check-result.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../functions/operations/trigger/vk-trigger-create.md)
* [{#T}](../../api-gateway/operations/trigger/vk-trigger-create.md)
