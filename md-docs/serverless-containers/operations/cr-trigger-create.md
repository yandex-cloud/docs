[Документация Yandex Cloud](../../index.md) > [Yandex Serverless Containers](../index.md) > [Пошаговые инструкции](index.md) > Создание триггера > Создать триггер для Container Registry

# Создать триггер для Container Registry, который вызывает контейнер Serverless Containers

Создайте [триггер для Container Registry](../concepts/trigger/cr-trigger.md), который будет вызывать [контейнер](../concepts/container.md) Serverless Containers при создании и удалении [Docker-образов](../../container-registry/concepts/docker-image.md) Container Registry или их тегов.

## Перед началом работы {#before-begin}

Для создания триггера вам понадобятся:

* Контейнер, который триггер будет вызывать. Если у вас нет контейнера:

    * [Создайте контейнер](create.md).
    * [Создайте ревизию контейнера](manage-revision.md).

* (Опционально) Очередь [Dead Letter Queue](../concepts/dlq.md), куда будут перенаправляться сообщения, которые не смог обработать контейнер. Если у вас нет очереди, [создайте ее](../../message-queue/operations/message-queue-new-queue.md).

* [Сервисный аккаунт](../../iam/concepts/users/service-accounts.md) с правами на вызов контейнера и (опционально) запись в очередь Dead Letter Queue. Вы можете использовать один и тот же сервисный аккаунт или разные. Если у вас нет сервисного аккаунта, [создайте его](../../iam/operations/sa/create.md).

* [Реестр](../../container-registry/concepts/registry.md), при событиях с [Docker-образами](../../container-registry/concepts/docker-image.md) в котором триггер будет запускаться. Если у вас нет реестра, [создайте его](../../container-registry/operations/registry/registry-create.md).

## Создать триггер {#trigger-create}

{% note info %}

Триггер начинает работать в течение 5 минут после создания.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) перейдите в каталог, в котором хотите создать триггер.

    1. [Перейдите](https://console.yandex.cloud/link/serverless-containers) в сервис **Serverless Containers**.

    1. На панели слева выберите ![image](../../_assets/console-icons/gear-play.svg) **Триггеры**.

    1. Нажмите кнопку **Создать триггер**.

    1. В блоке **Базовые параметры**:

        * Введите имя и описание триггера.

        * В поле **Метки** нажмите кнопку **Добавить метку** и укажите метки в формате `ключ: значение`.

        * В поле **Тип** выберите `Container Registry`.

    1. В блоке **Настройки Container Registry**:

        * В поле **Реестр** выберите реестр, для событий с образами в котором необходимо создать триггер.
        * В поле **Типы событий** выберите [события](../concepts/trigger/cr-trigger.md#event), после наступления которых триггер будет запускаться.
        * (Опционально) В поле **Имя Docker-образа** введите имя образа для [фильтрации](../concepts/trigger/cr-trigger.md#filter). Чтобы узнать имя Docker-образа, [получите список Docker-образов в реестре](../../container-registry/operations/docker-image/docker-image-list.md).
        * (Опционально) В поле **Тег Docker-образа** введите тег образа для фильтрации.

    1. В блоке **Настройки группирования сообщений** укажите:
       
       * **Время ожидания, с**. Допустимые значения от 1 до 60 секунд, значение по умолчанию — 1 секунда.
       * **Размер группы**. Допустимые значения от 1 до 1000, значение по умолчанию — 1.
       
       Триггер группирует события не дольше указанного времени ожидания и отправляет их в приемник. Число событий при этом не превышает указанный размер группы.

    1. В блоке **Приёмники**:

        1. В поле **Тип приёмника** выберите `Контейнер`.

        1. В блоке **Настройки контейнера** выберите его и [сервисный аккаунт](../../iam/concepts/users/service-accounts.md), от имени которого он будет вызываться.

        1. (Опционально) В блоке **Настройки повторных запросов**:

            * В поле **Интервал** укажите время, через которое будет сделан повторный вызов контейнера, если текущий завершился неуспешно. Допустимые значения — от 10 до 60 секунд, значение по умолчанию — 10 секунд.
            * В поле **Количество попыток** укажите количество повторных вызовов контейнера, которые будут сделаны, прежде чем триггер отправит сообщение в Dead Letter Queue. Допустимые значения — от 1 до 5, значение по умолчанию — 1.

        1. (Опционально) В блоке **Настройки Dead Letter Queue** выберите очередь Dead Letter Queue и сервисный аккаунт с правами на запись в нее.

        1. (Опционально) В поле **Фильтр** укажите jq-шаблон для фильтрации событий, передаваемых в приемник. Если фильтр не указан, в приемник передаются все события.

        1. (Опционально) В поле **Шаблон преобразования** укажите jq-шаблон для преобразования событий перед отправкой в приемник. Если шаблон не указан, события не преобразуются.

    1. Нажмите кнопку **Создать триггер**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    Чтобы создать триггер, который вызывает контейнер, выполните команду:

    ```bash
    yc serverless trigger create container-registry \
      --name <имя_триггера> \
      --registry-id <идентификатор_реестра> \
      --events 'create-image','delete-image','create-image-tag','delete-image-tag' \
      --batch-size <размер_группы_событий> \
      --batch-cutoff <максимальное_время_ожидания> \
      --invoke-container-id <идентификатор_контейнера> \
      --invoke-container-service-account-id <идентификатор_сервисного_аккаунта> \
      --retry-attempts <количество_повторных_вызовов> \
      --retry-interval <интервал_между_повторными_вызовами> \
      --dlq-queue-id <идентификатор_очереди_Dead_Letter_Queue> \
      --dlq-service-account-id <идентификатор_сервисного_аккаунта>
    ```

    Где:

    * `--name` — имя триггера.
    * `--registry-id` — [идентификатор реестра](../../container-registry/operations/registry/registry-list.md).
    * `--events` — [события](../concepts/trigger/cr-trigger.md#event), после наступления которых триггер запускается.

    * `--batch-size` — размер группы событий. Необязательный параметр. Допустимые значения от 1 до 10, значение по умолчанию — 1.
    * `--batch-cutoff` — максимальное время ожидания. Необязательный параметр. Допустимые значения от 1 до 60 секунд, значение по умолчанию — 1 секунда. Триггер группирует события не дольше `batch-cutoff` и отправляет их в контейнер. Число событий при этом не превышает `batch-size`.

    * `--invoke-container-id` — идентификатор контейнера.
    * `--invoke-container-service-account-id` — идентификатор сервисного аккаунта с правами на вызов контейнера.
    * `--retry-attempts` — количество повторных вызовов, которые будут сделаны, прежде чем триггер отправит сообщение в Dead Letter Queue. Необязательный параметр. Допустимые значения — от 1 до 5, значение по умолчанию — 1.
    * `--retry-interval` — время, через которое будет сделан повторный вызов контейнера, если текущий завершился неуспешно. Необязательный параметр. Допустимые значения — от 10 до 60 секунд, значение по умолчанию — 10 секунд.
    * `--dlq-queue-id` — идентификатор очереди Dead Letter Queue. Необязательный параметр.
    * `--dlq-service-account-id` — идентификатор сервисного аккаунта с правами на запись в очередь Dead Letter Queue. Необязательный параметр.

    Результат:

    ```text
    id: a1s5msktijh2********
    folder_id: b1gmit33hgh2********
    created_at: "2022-10-24T15:19:15.353909857Z"
    name: registry-trigger
    rule:
      container_registry:
        event_type:
        - CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE
        - CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE
        - CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG
        - CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG
        registry_id: crtlds4tdfg12kil77h2********
        batch_settings:
          size: "3"
          cutoff: 20s
        invoke_container:
          container_id: bba5jb38o8h2********
          service_account_id: aje3932acdh2********
          retry_settings:
            retry_attempts: "1"
            interval: 10s
          dead_letter_queue:
            queue-id: yrn:yc:ymq:ru-central1:aoek49ghmkh2********:dlq
            service-account-id: aje3932acdh2********
    status: ACTIVE
    ```

- Terraform {#tf}

  [Terraform](https://www.terraform.io/) позволяет быстро создать облачную инфраструктуру в Yandex Cloud и управлять ею с помощью файлов конфигураций. В файлах конфигураций хранится описание инфраструктуры на языке HCL (HashiCorp Configuration Language). При изменении файлов конфигураций Terraform автоматически определяет, какая часть вашей конфигурации уже развернута, что следует добавить или удалить.
  
  Terraform распространяется под лицензией [Business Source License](https://github.com/hashicorp/terraform/blob/main/LICENSE), а [провайдер Yandex Cloud для Terraform](https://github.com/yandex-cloud/terraform-provider-yandex) — под лицензией [MPL-2.0](https://www.mozilla.org/en-US/MPL/2.0/).
  
  Подробная информация о ресурсах провайдера в документации на сайте [Terraform](https://www.terraform.io/docs/providers/yandex/index.html) или в [зеркале](../../terraform/index.md).

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  
  
  Чтобы управлять инфраструктурой с помощью Terraform от имени сервисного аккаунта или пользовательских аккаунтов: аккаунта на Яндексе, федеративного аккаунта и локального пользователя, [аутентифицируйтесь](../../terraform/authentication.md) соответствующим способом.

  Чтобы создать триггер для Container Registry:

  1. Опишите в конфигурационном файле Terraform параметры ресурсов, которые необходимо создать:

      ```hcl
      resource "yandex_serverless_triggers" "my_trigger" {
        name = "<имя_триггера>"
        source = {
          container_registry = {
            registry_id = "<идентификатор_реестра>"
            image_name  = "<имя_образа>"
            tag         = "<тег_образа>"
            event_type = [
              "CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE",
              "CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE",
              "CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG",
              "CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG",
            ]
            batch_settings = {
              max_count = <максимальное_число_событий>
              max_bytes = <максимальный_размер_группы_в_байтах>
              cutoff    = "<максимальное_время_ожидания>"
            }
          }
        }
        action = [{
          invoke_container = {
            container_id       = "<идентификатор_контейнера>"
            path               = "<HTTP-путь>"
            service_account_id = "<идентификатор_сервисного_аккаунта>"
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

        * `container_registry` — параметры реестра:

          * `registry_id` — [идентификатор реестра](../../container-registry/operations/registry/registry-list.md).
          * `image_name` — имя образа для [фильтрации](../concepts/trigger/cr-trigger.md#filter). Чтобы узнать имя Docker-образа, [получите список Docker-образов в реестре](../../container-registry/operations/docker-image/docker-image-list.md).
          * `tag` — тег образа для фильтрации.
          * `event_type` — список [событий](../concepts/trigger/cr-trigger.md#event), после наступления которых триггер запускается. Укажите хотя бы одно значение:

              * `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE` — создание нового Docker-образа в реестре.
              * `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE` — удаление Docker-образа в реестре.
              * `CONTAINER_REGISTRY_EVENT_TYPE_CREATE_IMAGE_TAG` — создание нового тега Docker-образа в реестре.
              * `CONTAINER_REGISTRY_EVENT_TYPE_DELETE_IMAGE_TAG` — удаление тега Docker-образа в реестре.

          * `batch_settings` — параметры группировки событий. Необязательный блок.
          
              * `cutoff` — максимальное время, в течение которого события группируются. Обязательный параметр. По истечении указанного времени триггер отправляет группу событий, даже если она не полная.
              * `max_count` — максимальное число событий в группе.
              * `max_bytes` — максимальный суммарный размер событий в группе, в байтах.
          
              Хотя бы один из параметров, `max_count` или `max_bytes`, должен быть больше 0.

      * `action` — параметры приемника. В блоке можно указать несколько приемников, чтобы триггер вызывал несколько ресурсов, в том числе разных типов. Максимальное количество приемников ограничено [лимитами](../concepts/limits.md#serverless-containers-limits).
      
          * `invoke_container` — параметры контейнера:
      
              * `container_id` — идентификатор контейнера.
              * `path` — HTTP-путь, по которому будет вызван контейнер. Необязательный параметр.
              * `service_account_id` — идентификатор сервисного аккаунта с правами на вызов контейнера.
      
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

      Подробнее о параметрах ресурса `yandex_serverless_triggers` в [документации провайдера](../../terraform/resources/serverless_triggers.md).

      {% cut "Конфигурация для ресурса yandex_function_trigger" %}

      ```hcl
      resource "yandex_function_trigger" "my_trigger" {
        name = "<имя_триггера>"
        container {
          id                 = "<идентификатор_контейнера>"
          service_account_id = "<идентификатор_сервисного_аккаунта>"
          retry_attempts     = "<количество_повторных_вызовов>"
          retry_interval     = "<интервал_между_повторными_вызовами>"
        }
        container_registry {
          registry_id      = "<идентификатор_реестра>"
          image_name       = "<имя_образа>"
          tag              = "<тег_образа>"
          create_image     = true
          delete_image     = true
          create_image_tag = true
          delete_image_tag = true
          batch_cutoff     = "<максимальное_время_ожидания>"
          batch_size       = "<размер_группы_событий>"
        }
        dlq {
          queue_id           = "<идентификатор_очереди_Dead_Letter_Queue>"
          service_account_id = "<идентификатор_сервисного_аккаунта>"
        }
      }
      ```

      Где:

      * `name` — имя триггера. Формат имени:

           * длина — от 3 до 63 символов;
           * может содержать строчные буквы латинского алфавита, цифры и дефисы;
           * первый символ — буква, последний — не дефис.

      * `container` — параметры контейнера:
        
        * `id` — идентификатор контейнера.
        * `service_account_id` — идентификатор сервисного аккаунта с правами на вызов контейнера.

        * `retry_attempts` — количество повторных вызовов, которые будут сделаны, прежде чем триггер отправит сообщение в Dead Letter Queue. Необязательный параметр. Допустимые значения — от 1 до 5, значение по умолчанию — 1.
        * `retry_interval` — время, через которое будет сделан повторный вызов контейнера, если текущий завершился неуспешно. Необязательный параметр. Допустимые значения — от 10 до 60 секунд, значение по умолчанию — 10 секунд.

      * `container_registry` — параметры триггера:

        * `registry_id` — [идентификатор реестра](../../container-registry/operations/registry/registry-list.md).
        * `image_name` — имя образа для [фильтрации](../concepts/trigger/cr-trigger.md#filter). Чтобы узнать имя Docker-образа, [получите список Docker-образов в реестре](../../container-registry/operations/docker-image/docker-image-list.md).
        * `tag` — тег образа для фильтрации.
        * [События](../concepts/trigger/cr-trigger.md#event), после наступления которых триггер запускается:

          * `create_image` — триггер вызовет контейнер при создании нового Docker-образа в реестре. Принимает значения `true` или `false`.
          * `delete_image` — триггер вызовет контейнер при удалении Docker-образа в реестре. Принимает значения `true` или `false`.
          * `create_image_tag` — триггер вызовет контейнер при создании нового тега Docker-образа в реестре. Принимает значения `true` или `false`.
          * `delete_image_tag`— триггер вызовет контейнер при удалении тега Docker-образа в реестре. Принимает значения `true` или `false`.

        * `batch_cutoff` — максимальное время ожидания. Необязательный параметр. Допустимые значения от 1 до 60 секунд, значение по умолчанию — 1 секунда. Триггер группирует события не дольше `batch_cutoff` и отправляет их в контейнер. Число событий при этом не превышает `batch_size`.
        * `batch_size` — размер группы событий. Необязательный параметр. Допустимые значения от 1 до 10, значение по умолчанию — 1.

        * `dlq` — параметры очереди сообщений Dead Letter Queue:
            * `queue_id` — идентификатор очереди Dead Letter Queue.
            * `service_account_id` — идентификатор сервисного аккаунта с правами на запись в очередь Dead Letter Queue.

      Подробнее о параметрах ресурса `yandex_function_trigger` в [документации провайдера](../../terraform/resources/function_trigger.md).

      {% endcut %}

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

      Terraform создаст все требуемые ресурсы. Проверить появление ресурсов можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../cli/quickstart.md):

      ```bash
      yc serverless trigger list
      ```

- API {#api}

  Чтобы создать триггер для Container Registry, воспользуйтесь методом REST API [create](../triggers/api-ref/Trigger/create.md) для ресурса [Trigger](../triggers/api-ref/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../triggers/api-ref/grpc/Trigger/create.md).

{% endlist %}

## Проверить результат {#check-result}

Проверьте, что триггер работает корректно. Для этого посмотрите [логи контейнера](../concepts/logs.md), в них отображается информация о вызовах.

#### Полезные ссылки {#see-also}

* [Создать триггер для Container Registry, который вызывает функцию Cloud Functions](../../functions/operations/trigger/cr-trigger-create.md)
* [Создать триггер для Container Registry, который отправляет сообщения в WebSocket-соединения](../../api-gateway/operations/trigger/cr-trigger-create.md)