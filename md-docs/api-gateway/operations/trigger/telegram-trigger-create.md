[Документация Yandex Cloud](../../../index.md) > [Yandex API Gateway](../../index.md) > [Пошаговые инструкции](../index.md) > Создание триггера > Создать триггер для Telegram

# Создать триггер для Telegram, который отправляет сообщения в WebSocket-соединения

Создайте [триггер для Telegram](../../concepts/trigger/telegram-trigger.md), который будет отправлять сообщения в [WebSocket-соединения](../../concepts/extensions/websocket.md) Yandex API Gateway, когда Telegram-бот получает новое обновление.

## Перед началом работы {#before-you-begin}

Для создания триггера вам понадобятся:

* API-шлюз. Сообщения будут отправляться в WebSocket-соединения, подключенные к API-шлюзу по пути, указанному в настройках триггера. Если у вас нет API-шлюза, [создайте его](../api-gw-create.md).

    {% note info %}

    Триггер не вызывает API-шлюз при отправке сообщений в WebSocket-соединения.

    {% endnote %}

* [Сервисный аккаунт](../../../iam/concepts/users/service-accounts.md) с ролью `api-gateway.websocketBroadcaster`. Если у вас нет сервисного аккаунта, [создайте его](../../../iam/operations/sa/create.md).

* Telegram-бот и его токен. Если у вас нет бота, создайте его через [@BotFather](https://core.telegram.org/bots/features#botfather) и скопируйте выданный токен.

## Создать триггер {#trigger-create}

{% note info %}

Триггер начинает работать в течение 5 минут после создания.

{% endnote %}

{% list tabs group=instructions %}


- Terraform {#tf}

    [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
    
    Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
    
    Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../../terraform/index.md).

    Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
    
    
    Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../../terraform/authentication.md) соответствующим способом.

    Чтобы создать триггер для Telegram, который отправляет сообщения в WebSocket-соединения:

    1. Опишите в конфигурационном файле параметры триггера:

       ```hcl
       resource "yandex_serverless_triggers" "my_trigger" {
         name = "<имя_триггера>"
         source = {
           telegram_message = {
             bot_token       = "<токен_Telegram-бота>"
             allowed_updates = [ "<тип_обновления>", "<тип_обновления>" ]
             force           = true
           }
         }
         action = [{
           gateway_websocket_broadcast = {
             gateway_id         = "<идентификатор_API-шлюза>"
             path               = "<путь_WebSocket-соединения>"
             service_account_id = "<идентификатор_сервисного_аккаунта>"
           }
           filter = {
             jq = ".message.text | startswith(\"/\")"
           }
           transformer = {
             jq = ".message"
           }
           retry_policy = {
             retry_attempts = <количество_повторных_отправок>
             interval       = "<интервал_между_повторными_отправками>"
           }
           dead_letter = {
             dead_letter_queue = {
               queue_arn          = "<ARN_очереди_Dead_Letter_Queue>"
               service_account_id = "<идентификатор_сервисного_аккаунта>"
             }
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

         * `telegram_message` — параметры Telegram-бота:

           * `bot_token` — токен Telegram-бота, полученный от [@BotFather](https://core.telegram.org/bots/features#botfather). Значение передается только при создании и изменении триггера и не возвращается в выводе Terraform. При изменении токена вебхук регистрируется заново.
           * `allowed_updates` — список типов [обновлений Telegram](https://core.telegram.org/bots/api#update), на которые подписывается бот. Необязательный параметр, значение по умолчанию — `[ "message" ]`.
           * `force` — переустановка вебхука, если для бота уже настроен вебхук на другой URL. Без этого параметра создание триггера завершится ошибкой. Если вебхук уже указывает на этот триггер, параметр ничего не меняет. Необязательный параметр.

       * `action` — параметры приемника. В блоке можно указать несколько приемников, чтобы триггер вызывал несколько ресурсов, в том числе разных типов. Максимальное количество приемников ограничено [лимитами](../../concepts/limits.md#api-gw-limits).
       
           * `gateway_websocket_broadcast` — параметры API-шлюза:
       
               * `gateway_id` — идентификатор API-шлюза.
               * `path` — путь в OpenAPI-спецификации. Через WebSocket-соединения, которые установлены по этому пути, будут отправляться события.
               * `service_account_id` — идентификатор сервисного аккаунта с правами на отправку событий в WebSocket-соединения.
           
           * `filter` — фильтрация событий перед отправкой в приемник. Необязательный блок.
           
               * `jq` — [jq-шаблон](https://jqlang.github.io/jq/manual/) для фильтрации событий, передаваемых в приемник. Если не указан, в приемник передаются все события.
           
           * `transformer` — преобразование событий перед отправкой в приемник. Необязательный блок.
           
               * `jq` — jq-шаблон для преобразования событий перед отправкой в приемник. Если не указан, события не преобразуются.
           
           * `retry_policy` — параметры повторных запросов. Необязательный блок.
           
               * `interval` — время, через которое будет сделана повторная отправка события, если текущая завершилась неуспешно.
               * `retry_attempts` — количество повторных отправок, которые будут сделаны, прежде чем триггер отправит событие в Dead Letter Queue.
           
           * `dead_letter` — параметры очереди сообщений Dead Letter Queue. Необязательный блок.
           
               * `dead_letter_queue` — параметры очереди:
           
                   * `queue_arn` — ARN очереди.
                   * `service_account_id` — идентификатор сервисного аккаунта с правами на запись в очередь.
                   * `message_attributes` — атрибуты, которые будут добавлены к каждому сообщению в очереди, в формате `ключ:значение`. Необязательный параметр.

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

{% endlist %}

## Проверить результат {#check-result}

Проверьте, что триггер работает корректно. Для этого посмотрите [логи API-шлюза](../api-gw-logs.md), в них отображается информация об обращениях к нему.

#### Полезные ссылки {#see-also}

* [Триггер для Telegram, который вызывает функцию Cloud Functions](../../../functions/operations/trigger/telegram-trigger-create.md)
* [Триггер для Telegram, который вызывает контейнер Serverless Containers](../../../serverless-containers/operations/telegram-trigger-create.md)