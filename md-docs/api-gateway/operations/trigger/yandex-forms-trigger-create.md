[Документация Yandex Cloud](../../../index.md) > [Yandex API Gateway](../../index.md) > [Пошаговые инструкции](../index.md) > Создание триггера > Создать триггер для Яндекс Формы

# Создать триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения

Создайте [триггер для Яндекс Формы](../../concepts/trigger/yandex-forms-trigger.md), который будет отправлять сообщения в [WebSocket-соединения](../../concepts/extensions/websocket.md) Yandex API Gateway при получении ответа из формы.

## Перед началом работы {#before-you-begin}

Для создания триггера вам понадобятся:

* API-шлюз. Сообщения будут отправляться в WebSocket-соединения, подключенные к API-шлюзу по пути, указанному в настройках триггера. Если у вас нет API-шлюза, [создайте его](../api-gw-create.md).

    {% note info %}

    Триггер не вызывает API-шлюз при отправке сообщений в WebSocket-соединения.

    {% endnote %}

* [Сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) с ролью `api-gateway.websocketBroadcaster`. Если у вас нет сервисного аккаунта, [создайте его](../../../iam/operations/sa/create.md).

* Форма в сервисе Яндекс Формы, при получении ответов из которой будет запускаться триггер.

* OAuth-токен пользователя, у которого есть права на изменение настроек интеграций формы.

## Создать триггер {#trigger-create}

{% note info %}

Триггер начинает работать в течение 5 минут после создания.

{% endnote %}

{% list tabs group=instructions %}

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы создать триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения, выполните команду:

    ```bash
    yc serverless trigger v2 create yandex-forms <имя_триггера> \
      --survey-id <идентификатор_формы> \
      --cloud-organization-id <идентификатор_организации_Yandex_Cloud> \
      --oauth-token <OAuth-токен> \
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

    * `--survey-id` — идентификатор формы в Яндекс Формах, при получении ответов из которой будет запускаться триггер.
    * `--cloud-organization-id` — [идентификатор организации](../../../organization/operations/organization-get-id.md) в Yandex Cloud. Используйте параметр `--organization-id`, чтобы вместо него указать идентификатор организации Яндекс 360 для бизнеса.
    * `--oauth-token` — OAuth-токен пользователя с правами на изменение настроек интеграций формы.

    * `--action` — параметры приемника. Можно указать несколько раз, чтобы триггер вызывал несколько ресурсов, в том числе разных типов. Максимальное количество ресурсов ограничено [лимитами](../../concepts/limits.md#api-gw-limits).
    
        * `gateway_websocket_broadcast` — параметры API-шлюза:
    
            * `gateway_id` — идентификатор API-шлюза.
            * `path` — путь в OpenAPI-спецификации. Через WebSocket-соединения, которые установлены по этому пути, будут отправляться события.
            * `service_account_id` — идентификатор сервисного аккаунта с правами на отправку событий в WebSocket-соединения.
    
        * `filter` — фильтрация событий перед отправкой в приемник. Необязательный блок.
        
            * `jq` — [jq-шаблон](https://jqlang.github.io/jq/manual/) для фильтрации событий, передаваемых в приемник. Если не указан, в приемник передаются все события.
        
        * `transformer` — преобразование событий перед отправкой в приемник. Необязательный блок.
        
            * `jq` — jq-шаблон для преобразования событий перед отправкой в приемник. Если не указан, события не преобразуются.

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
    action:
      - gateway_websocket_broadcast:
          gateway_id: d5d8222hluom*******
          path: /
          service_account_id: aje07l4q4vmo*******
        filter:
          jq: (.data // {}) | length > 0
        transformer:
          jq: '{answer_id: .id, form_id: .survey.id, answers: (.data | map_values(.value))}'
    status: ACTIVE
    ```

- Terraform {#tf}

    [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
    
    Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
    
    Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

    Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
    
    
    Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

    Чтобы создать триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения:

    1. Опишите в конфигурационном файле параметры триггера:

        ```hcl
        resource "yandex_serverless_triggers" "my_trigger" {
          name = "<имя_триггера>"
          description = "<описание_триггера>"
          source = {
            yandex_forms = {
              survey_id             = "<идентификатор_формы>"
              cloud_organization_id = "<идентификатор_организации_Yandex_Cloud>"
              oauth_token           = "<OAuth-токен>"
            }
          }
          action = [{
            gateway_websocket_broadcast = {
              gateway_id         = "<идентификатор_API-шлюза>"
              path               = "<путь_WebSocket-соединения>"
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

        * `name` — имя триггера. Формат имени:
        
            * длина — от 3 до 63 символов;
            * может содержать строчные буквы латинского алфавита, цифры и дефисы;
            * первый символ — буква, последний — не дефис.
        
        * `description` — описание триггера. Необязательный параметр.
        * `labels` — метки триггера в формате `ключ:значение`. Необязательный параметр.

        * `source` — параметры источника событий:
        
          * `yandex_forms` — параметры формы:
        
            * `survey_id` — идентификатор формы в Яндекс Формах, при ответах из которой будет запускаться триггер.
            * `cloud_organization_id` — [идентификатор организации](../../../organization/operations/organization-get-id.md) в Yandex Cloud. Используйте параметр `organization_id`, чтобы вместо него указать идентификатор организации Яндекс 360 для бизнеса.
            * `oauth_token` — OAuth-токен пользователя с правами на изменение настроек интеграций формы.

        * `action` — параметры приемника. Блок можно указать несколько раз, чтобы триггер вызывал несколько ресурсов, в том числе разных типов. Максимальное количество ресурсов ограничено [лимитами](../../concepts/limits.md#api-gw-limits).
        
            * `gateway_websocket_broadcast` — параметры API-шлюза:
        
                * `gateway_id` — идентификатор API-шлюза.
                * `path` — путь в OpenAPI-спецификации. Через WebSocket-соединения, которые установлены по этому пути, будут отправляться события.
                * `service_account_id` — идентификатор сервисного аккаунта с правами на отправку событий в WebSocket-соединения.
        
            * `filter` — фильтрация событий перед отправкой в приемник. Необязательный блок.
            
                * `jq` — [jq-шаблон](https://jqlang.github.io/jq/manual/) для фильтрации событий, передаваемых в приемник. Если не указан, в приемник передаются все события.
            
            * `transformer` — преобразование событий перед отправкой в приемник. Необязательный блок.
            
                * `jq` — jq-шаблон для преобразования событий перед отправкой в приемник. Если не указан, события не преобразуются.
    
        Подробнее о параметрах ресурса `yandex_serverless_triggers` в [документации провайдера](../../../terraform/resources/serverless_triggers.md).

    1. Создайте ресурсы:

        1. В терминале перейдите в директорию с конфигурационным файлом.
        1. Проверьте корректность конфигурации с помощью команды:
        
           ```bash
           terraform validate
           ```
        
           Если конфигурация является корректной, появится сообщение:
        
           ```bash
           Success! The configuration is valid.
           ```
        
        1. Выполните команду:
        
           ```bash
           terraform plan
           ```
        
           В терминале будет выведен список планируемых изменений: ресурсы и/или выходные переменные. На этом этапе изменения не будут внесены. Если в конфигурации есть ошибки, Terraform на них укажет.
        1. Примените изменения конфигурации:
        
           ```bash
           terraform apply
           ```
        
        1. Подтвердите изменения: введите в терминале слово `yes` и нажмите **Enter**.

        Terraform создаст все требуемые ресурсы. Проверить появление ресурсов можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../../cli/quickstart.md):

        ```bash
        yc serverless trigger list
        ```

- API {#api}

    Чтобы создать триггер для Яндекс Формы, который отправляет сообщения в WebSocket-соединения, воспользуйтесь методом REST API [create](../../triggers/api-ref/v2/Trigger/create.md) для ресурса [Trigger](../../triggers/api-ref/v2/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../../triggers/api-ref/v2/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

Проверьте, что триггер работает корректно. Для этого посмотрите [логи API-шлюза](../api-gw-logs.md), в них отображается информация об обращениях к нему.

#### Полезные ссылки {#see-also}

* [Создать триггер для Яндекс Формы, который вызывает функцию Cloud Functions](../../../functions/operations/trigger/yandex-forms-trigger-create.md)
* [Создать триггер для Яндекс Формы, который вызывает контейнер Serverless Containers](../../../serverless-containers/operations/yandex-forms-trigger-create.md)