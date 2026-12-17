---
title: Создать триггер для Телемоста, который вызывает функцию {{ sf-full-name }}
description: Узнайте, как создать триггер для Телемоста, который вызывает функцию {{ sf-name }}.
alternate:
  - href: ru/functions/operations/trigger/yandex-messenger-trigger-create.md
    type: text/markdown
    title: Markdown version
---

# Создать триггер для Телемоста, который вызывает функцию {{ sf-name }}

Создайте [триггер для Телемоста](../../concepts/trigger/yandex-messenger-trigger.md), который будет вызывать [функцию](../../concepts/function.md) {{ sf-name }}, когда бот получает новое обновление.

## Перед началом работы {#before-you-begin}

{% include [trigger-before-you-begin](../../../_includes/functions/trigger-before-you-begin.md) %}

{% include [yandex-messenger-trigger-before-you-begin](../../../_includes/triggers/yandex-messenger/before-you-begin.md) %}

## Создать триггер {#trigger-create}

{% include [trigger-time](../../../_includes/functions/trigger-time.md) %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления]({{ link-console-main }}) перейдите в каталог, в котором хотите создать триггер.

    1. [Перейдите]({{ link-console-main }}/link/functions) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_serverless-functions }}**.

    1. На панели слева выберите ![image](../../../_assets/console-icons/gear-play.svg) **{{ ui-key.yacloud.serverless-functions.switch_list-triggers }}**.

    1. Нажмите кнопку **{{ ui-key.yacloud.serverless-functions.triggers.list.button_create }}**.

    1. В блоке **{{ ui-key.yacloud.serverless-functions.triggers.form.section_base }}**:

        * (Опционально) Введите имя и описание триггера.
        * В поле **{{ ui-key.yacloud.serverless-functions.triggers.form.field_type }}** выберите `Телемост`.

    1. В блоке **Настройки Телемоста**:

        1. Укажите OAuth-токен бота, полученный при создании бота.
        1. (Опционально) Выберите опцию **Перезаписать вебхук**, если для бота задан вебхук с другим URL, иначе при создании триггера возникнет ошибка. Если вебхук уже указывает на этот триггер, он не изменится вне зависимости от того, выбрана ли опция.

    1. В блоке **Приёмники**:

        1. В поле **Тип приёмника** выберите `Функция`.

        1. Выберите функцию и укажите:

            {% include [function-settings](../../../_includes/functions/function-settings.md) %}

        1. (Опционально) Включите опцию **{{ ui-key.yacloud.serverless-functions.triggers.form.section_function-retry }}**:

            {% include [repeat-request.md](../../../_includes/functions/repeat-request.md) %}

        1. (Опционально) Включите опцию **{{ ui-key.yacloud.serverless-functions.triggers.form.section_dlq }}**, выберите очередь Dead Letter Queue и сервисный аккаунт с правами на запись в нее.

        1. {% include [trigger-console-filter](../../../_includes/functions/trigger-console-filter.md) %}

        1. {% include [trigger-console-template](../../../_includes/functions/trigger-console-template.md) %}

    1. Нажмите кнопку **{{ ui-key.yacloud.serverless-functions.triggers.form.button_create-trigger }}**.

- CLI {#cli}

  {% include [cli-install](../../../_includes/cli-install.md) %}

  {% include [default-catalogue](../../../_includes/default-catalogue.md) %}

  Чтобы создать триггер для Телемоста, который вызывает функцию, выполните команду:

    ```bash
    yc serverless trigger v2 create yandex-messenger <имя_триггера> \
      --description <описание_триггера> \
      --oauth-token <токен_бота> \
      --force \
      --action '{
        "invoke_function": {
          "function_id": "<идентификатор_функции>",
          "function_tag": "<тег_версии_функции>",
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

    {% include [functions-cli](../../../_includes/triggers/functions-cli.md) %}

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
      - invoke_function:
          function_id: d4e4pvcpmbj1********
          function_tag: $latest
          service_account_id: aje07l4q4vmo********
        filter:
          jq: .message.text | startswith("/")
        transformer:
          jq: .message
    status: ACTIVE
    ```

- API {#api}

  Чтобы создать триггер для Телемоста, который вызывает функцию, воспользуйтесь методом REST API [create](../../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

{% include [check-result](../../../_includes/functions/check-result.md) %}


#### Полезные ссылки {#see-also}

* [{#T}](../../../api-gateway/operations/trigger/yandex-messenger-trigger-create.md)
* [{#T}](../../../serverless-containers/operations/yandex-messenger-trigger-create.md)
