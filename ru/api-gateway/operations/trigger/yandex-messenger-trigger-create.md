---
title: Создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения {{ api-gw-full-name }}
description: Узнайте, как создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения {{ api-gw-name }}.
alternate:
  - href: ru/api-gateway/operations/trigger/yandex-messenger-trigger-create.md
    type: text/markdown
    title: Markdown version
---

# Создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения

Создайте [триггер для Телемоста](../../concepts/trigger/yandex-messenger-trigger.md), который будет отправлять сообщения в [WebSocket-соединения](../../concepts/extensions/websocket.md) {{ api-gw-full-name }}, когда бот получает новое обновление.

## Перед началом работы {#before-you-begin}

{% include [trigger-before-you-begin](../../../_includes/api-gateway/trigger-before-you-begin.md) %}

{% include [yandex-messenger-trigger-before-you-begin](../../../_includes/triggers/yandex-messenger/before-you-begin.md) %}

## Создать триггер {#trigger-create}

{% include [trigger-time](../../../_includes/functions/trigger-time.md) %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) перейдите в каталог, в котором хотите создать триггер.

    1. [Перейдите]({{ link-console-main }}/link/api-gateway) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_api-gateway }}**.

    1. На панели слева выберите ![image](../../../_assets/console-icons/gear-play.svg) **{{ ui-key.yacloud.serverless-functions.switch_list-triggers }}**.

    1. Нажмите кнопку **{{ ui-key.yacloud.serverless-functions.triggers.list.button_create }}**.

    1. В блоке **{{ ui-key.yacloud.serverless-functions.triggers.form.section_base }}**:

        * (Опционально) Введите имя и описание триггера.
        * В поле **{{ ui-key.yacloud.serverless-functions.triggers.form.field_type }}** выберите `Телемост`.

    1. В блоке **Настройки Телемоста**:

        1. Укажите OAuth-токен бота, полученный при создании бота.
        1. (Опционально) Выберите опцию **Перезаписать вебхук**, если для бота задан вебхук с другим URL, иначе при создании триггера возникнет ошибка. Если вебхук уже указывает на этот триггер, он не изменится вне зависимости от того, выбрана ли опция.

    1. В блоке **Приёмники**:

        1. В поле **Тип приёмника** выберите `API-шлюз`.

        1. {% include [api-gateway-settings](../../../_includes/api-gateway/api-gateway-settings.md) %}

        1. {% include [trigger-console-filter](../../../_includes/functions/trigger-console-filter.md) %}

        1. {% include [trigger-console-template](../../../_includes/functions/trigger-console-template.md) %}

    1. Нажмите кнопку **{{ ui-key.yacloud.serverless-functions.triggers.form.button_create-trigger }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Чтобы создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения, выполните команду:

    ```bash
    yc serverless trigger v2 create yandex-messenger <имя_триггера> \
      --description <описание_триггера> \
      --oauth-token <токен_бота> \
      --force \
      --action '{
        "gateway_websocket_broadcast": {
          "gateway_id": "<идентификатор_API-шлюза>",
          "path": "<путь_WebSocket-соединения>",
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

    {% include [yandex-messenger-trigger-cli-common-params](../../../_includes/triggers/yandex-messenger/cli-source.md) %}

    {% include [api-gw-cli](../../../_includes/triggers/api-gw-cli.md) %}

    Результат:

    ```text
    id: a1s682uc1b1d********
    folder_id: b1gc1t4cb638********
    created_at: "2026-12-10T15:03:47.853798347Z"
    name: ya-test
    description: Сообщения бота Телемоста
    source:
      yandex_messenger:
        bot_id: 6c22****-b6**-95**-67**-c329********
        bot_login: ********
        bot_display_name: ********
    action:
      - gateway_websocket_broadcast:
          gateway_id: d5d8222hluom********
          path: /
          service_account_id: aje07l4q4vmo********
        filter:
          jq: .message.text | startswith("/")
        transformer:
          jq: .message
    status: ACTIVE
    ```

- API {#api}

  Чтобы создать триггер для Телемоста, который отправляет сообщения в WebSocket-соединения, воспользуйтесь методом REST API [create](../../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

{% include [check-result](../../../_includes/api-gateway/check-result.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../functions/operations/trigger/yandex-messenger-trigger-create.md)
* [{#T}](../../../serverless-containers/operations/yandex-messenger-trigger-create.md)
