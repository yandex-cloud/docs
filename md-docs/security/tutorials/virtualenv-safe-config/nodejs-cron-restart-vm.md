[Документация Yandex Cloud](../../../index.md) > [Безопасность в Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > Безопасная конфигурация виртуальной среды > Развертывание отказоустойчивой архитектуры с прерываемыми виртуальными машинами

# Развертывание отказоустойчивой архитектуры с прерываемыми виртуальными машинами


В этом руководстве вы создадите [функцию](../../../functions/concepts/function.md) [Yandex Cloud Functions](../../../functions/index.md) на языке [Node.js](../../../functions/lang/nodejs/index.md), которая будет вызываться по расписанию и запускать [прерываемую ВМ](../../../compute/concepts/preemptible-vm.md) Yandex Compute Cloud, если ВМ остановлена.

Описанная в руководстве архитектура подходит для [ВМ](../../../compute/concepts/vm.md) с некритичной нагрузкой. Архитектура позволяет использовать ценовое преимущество тарифов на прерываемые ВМ и при этом в случае отключения ВМ обеспечивать время простоя не более одной минуты.

Чтобы развернуть отказоустойчивую архитектуру с прерываемой ВМ:
1. [Подготовьте окружение](#prepare).
1. [Подготовьте ZIP-архив с кодом функции](#zip-archive).
1. [Создайте функцию](#func-create).
1. [Создайте триггер](#trigger-create).
1. [Протестируйте работу функции](#test).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../../billing/quickstart/index.md) и [привяжите](../../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

В стоимость поддержки инфраструктуры входят:
* Плата за вычислительные ресурсы ВМ ([тарифы Compute Cloud](../../../compute/pricing.md#instance-resources)).
* Плата за [диски](../../../compute/concepts/disk.md) ВМ ([тарифы Compute Cloud](../../../compute/pricing.md#disk)).
* Плата за использование динамического или статического [публичного IP-адреса](../../../vpc/concepts/address.md#public-addresses) ([тарифы Yandex Virtual Private Cloud](../../../vpc/pricing.md#prices-public-ip)).
* Плата за количество вызовов функции, вычислительные ресурсы, выделенные для выполнения функции, и исходящий трафик ([тарифы Cloud Functions](../../../functions/pricing.md)).
* Плата за запись и хранение данных в [лог-группе](../../../logging/migration-to-monium.md) ([тарифы Yandex Cloud Logging](../../../logging/migration-to-monium.md)), если вы используете сервис [Cloud Logging](../../../logging/migration-to-monium.md).

## Подготовьте окружение {#prepare}

1. [Создайте](../../../iam/operations/sa/create.md) [сервисный аккаунт](../../../iam/concepts/users/service-accounts.md), от имени которого будет вызываться функция, и [назначьте](../../../iam/operations/sa/assign-role-for-sa.md) ему [роли](../../../iam/concepts/access-control/roles.md) `functions.functionInvoker` и `compute.operator`.
1. [Создайте](../../../compute/operations/vm-create/create-preemptible-vm.md#create-preemptible) прерываемую ВМ.

## Подготовьте ZIP-архив с кодом функции {#zip-archive}

1. Сохраните следующий код в файл с названием `index.js`:

   ```javascript
   import { Session } from '@yandex-cloud/nodejs-sdk';
   import { instanceService, instance } from '@yandex-cloud/nodejs-sdk/compute-v1';

   const FOLDER_ID = process.env.FOLDER_ID;
   const INSTANCE_ID = process.env.INSTANCE_ID;

   export const handler = async function (event, context) {
     const session = new Session({ iamToken: context.token.access_token });
     const instanceClient = session.client(instanceService.InstanceServiceClient);

     const list = await instanceClient.list(instanceService.ListInstancesRequest.fromPartial({
       folderId: FOLDER_ID,
     }));

     const state = await instanceClient.get(instanceService.GetInstanceRequest.fromPartial({
       instanceId: INSTANCE_ID,
     }));

     var status = state.status;

     if (status == 4) {
       await instanceClient.start(instanceService.StartInstanceRequest.fromPartial({
         instanceId: INSTANCE_ID,
       }));
     }

     return {
       statusCode: 200,
       body: { status },
     };
   };
   ```

1. Сохраните следующий код в файл с названием `package.json`:

   ```json
   {
     "name": "my-awesome-package",
     "version": "1.0.0",
     "type": "module",
     "dependencies": {
       "@yandex-cloud/nodejs-sdk": "latest"
     }
   }
   ```

1. Добавьте файлы `index.js` и `package.json` в ZIP-архив `function-js.zip`.

## Создайте функцию {#func-create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором хотите создать функцию.
  1. [Перейдите](https://console.yandex.cloud/link/functions) в сервис **Cloud Functions**.
  1. Создайте функцию:
     1. Нажмите кнопку **Создать функцию**.
     1. В открывшемся окне введите имя функции `function-restart-vms`.
     1. Нажмите кнопку **Создать**.
  1. Создайте [версию функции](../../../functions/concepts/function.md#version):
     1. Выберите среду выполнения `nodejs22`, отключите опцию **Добавить файлы с примерами кода** и нажмите кнопку **Продолжить**.
     1. В поле **Источник кода** выберите `ZIP-архив`.
     1. В поле **Файл** нажмите кнопку **Прикрепить файл** и выберите архив `function-js.zip`, который создали ранее.
     1. Укажите точку входа `index.handler`.
     1. В блоке **Параметры** укажите:
        * **Таймаут** — `3`.
        * **Память** — `128 МБ`.
        * **Сервисный аккаунт** — выберите созданный ранее сервисный аккаунт с правами на вызов функции.
        * **Переменные окружения**:
          * `FOLDER_ID` — [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md), в котором вы хотите запускать остановленную ВМ.
          * `INSTANCE_ID` — [идентификатор ВМ](../../../compute/operations/vm-info/get-info.md#outside-instance), которую вы хотите запускать при прерывании.
        * Если вы не хотите сохранять логи и платить за использование сервиса Cloud Logging, в блоке **Логирование**, в поле **Назначение**, выберите `Не задано`, чтобы отключить логирование.
     1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

  1. Создайте функцию `function-restart-vms`:

     ```bash
     yc serverless function create --name function-restart-vms
     ```

     Результат:

     ```text
     id: d4ebrmenrr7l********
     folder_id: b1g9d2k0itu4********
     created_at: "2023-10-28T17:26:58.200799757Z"
     name: function-restart-vms
     http_invoke_url: https://functions.yandexcloud.net/d4ebrmenrr7l********
     status: ACTIVE
     ```

  1. Создайте [версию функции](../../../functions/concepts/function.md#version) `function-restart-vms`:

     ```bash
     yc serverless function version create \
       --function-name function-restart-vms \
       --memory=128m \
       --execution-timeout=3s \
       --runtime=nodejs22 \
       --entrypoint=index.handler \
       --service-account-id=<идентификатор_сервисного_аккаунта> \
       --environment FOLDER_ID=<идентификатор_каталога>,INSTANCE_ID=<идентификатор_ВМ> \
       --source-path=./function-js.zip \
       --no-logging
     ```

     Где:
     * `--function-name` — имя функции, версия которой создается.
     * `--memory` — объем RAM.
     * `--execution-timeout` — максимальное время выполнения функции до таймаута.
     * `--runtime` — среда выполнения.
     * `--entrypoint` — точка входа.
     * `--service-account-id` — [идентификатор](../../../iam/operations/sa/get-id.md) сервисного аккаунта с правами на вызов функции.
     * `--environment` — переменные окружения:
       * `FOLDER_ID` — [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md), в котором вы хотите запускать остановленную ВМ.
       * `INSTANCE_ID` — [идентификатор ВМ](../../../compute/operations/vm-info/get-info.md#outside-instance), которую вы хотите запускать при прерывании.
     * `--source-path` — путь к созданному ранее ZIP-архиву `function-js.zip`.
     * (опционально) `--no-logging` — укажите этот флаг, если вы не хотите сохранять логи и платить за использование сервиса Cloud Logging.

     Результат:

     ```text
     done (16s)
     id: d4etv5f4sjet********
     function_id: d4ebrmenrr7l********
     ...
     log_options:
       disabled: true
       folder_id: b1g9d2k0itu4********
     ```

- Terraform {#tf}

  Если у вас еще нет Terraform, [установите его и настройте провайдер Yandex Cloud](../../../tutorials/infrastructure-management/terraform-quickstart.md#install-terraform).
  1. Опишите в конфигурационном файле параметры функции `function-restart-vms` и ее [версии](../../../functions/concepts/function.md#version):

     ```hcl
     resource "yandex_function" "function-restart-vms" {
       name               = "function-restart-vms"
       user_hash          = "first function"
       runtime            = "nodejs22"
       entrypoint         = "index.handler"
       memory             = "128"
       execution_timeout  = "3"
       service_account_id = "<идентификатор_сервисного_аккаунта>"
       folder_id = "<идентификатор_каталога>"
       environment = {
         FOLDER_ID = "<идентификатор_каталога>"
         INSTANCE_ID = "<идентификатор_ВМ>"
       }
       content {
         zip_filename = "./function-js.zip"
       }
     }
     ```

     Где:
     * `name` — имя функции.
     * `user_hash` — произвольная строка, определяющая версию функции.
     * `runtime` — [среда выполнения](../../../functions/concepts/runtime/index.md) функции.
     * `entrypoint` — точка входа.
     * `memory` — объем памяти в мегабайтах, отведенный для выполнения функции.
     * `execution_timeout` — таймаут выполнения функции.
     * `service_account_id` — [идентификатор](../../../iam/operations/sa/get-id.md) сервисного аккаунта с правами на вызов функции.
     * `folder_id` — [идентификатор каталога](../../../resource-manager/operations/folder/get-id.md), в котором вы создаете функцию.
     * `environment` — переменные окружения:
       * `FOLDER_ID` — идентификатор каталога, в котором вы хотите запускать остановленную ВМ.
       * `INSTANCE_ID` — [идентификатор ВМ](../../../compute/operations/vm-info/get-info.md#outside-instance), которую вы хотите запускать при прерывании.
     * `zip_filename` — путь к созданному ранее ZIP-архиву `function-js.zip`.

     Подробнее о параметрах ресурса `yandex_function` смотрите в [документации провайдера](../../../terraform/resources/function.md).
  1. Проверьте корректность конфигурационных файлов.
     1. В командной строке перейдите в папку, где вы создали конфигурационный файл.
     1. Выполните проверку с помощью команды:

        ```bash
        terraform plan
        ```

     Если конфигурация описана верно, в терминале отобразится список создаваемых ресурсов и их параметров. Если в конфигурации есть ошибки, Terraform на них укажет.
  1. Разверните облачные ресурсы.
     1. Если в конфигурации нет ошибок, выполните команду:

        ```bash
        terraform apply
        ```

     1. Подтвердите создание функции: введите в терминал слово `yes` и нажмите **Enter**.

        После этого в указанном каталоге будет создана функция `function-restart-vms`. Проверить появление ресурсов и их настройки можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../../cli/quickstart.md):

        ```bash
        yc serverless function get function-restart-vms
        ```

        Результат:

        ```text
        id: d4ees84gsdsd********
        folder_id: b1g9d2k0itu4********
        created_at: "2023-08-09T10:11:40.740Z"
        name: function-restart-vms
        log_group_id: ckgjitlio5aj********
        http_invoke_url: https://functions.yandexcloud.net/d4ees84gsdsd********
        status: ACTIVE
        ```

- API {#api}

  Чтобы создать функцию, воспользуйтесь методом [create](../../../functions/functions/api-ref/Function/create.md) для ресурса [Function](../../../functions/functions/api-ref/Function/index.md) или вызовом gRPC API [FunctionService/Create](../../../functions/functions/api-ref/grpc/Function/create.md).

  Чтобы создать версию функцию, воспользуйтесь методом [createVersion](../../../functions/functions/api-ref/Function/createVersion.md) для ресурса [Function](../../../functions/functions/api-ref/Function/index.md) или вызовом gRPC API [FunctionService/CreateVersion](../../../functions/functions/api-ref/grpc/Function/createVersion.md).

{% endlist %}

## Создайте триггер {#trigger-create}

{% note info %}

Триггер начинает работать в течение 5 минут после создания.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором хотите создать [триггер](../../../functions/concepts/trigger/index.md).
  1. [Перейдите](https://console.yandex.cloud/link/functions) в сервис **Cloud Functions**.
  1. На панели слева выберите ![image](../../../_assets/console-icons/gear-play.svg) **Триггеры**.
  1. Нажмите кнопку **Создать триггер**.
  1. В блоке **Базовые параметры**:
     * Введите имя триггера — `timer`.
     * В поле **Тип** выберите `Таймер`.
     * В поле **Запускаемый ресурс** выберите `Функция`.
  1. В блоке **Настройки таймера** введите `* * ? * * *` или выберите `Каждую минуту`.
  1. В блоке **Настройки функции** выберите функцию `function-restart-vms` и укажите:
     * [**Тег версии функции**](../../../functions/concepts/function.md#tag) — `$latest`.
     * Сервисный аккаунт с правами на вызов функции, который создали ранее.
  1. Нажмите кнопку **Создать триггер**.

- CLI {#cli}

  Чтобы создать [триггер](../../../functions/concepts/trigger/index.md), который вызывает функцию, выполните команду:

  ```bash
  yc serverless trigger create timer \
    --name timer \
    --cron-expression '* * ? * * *' \
    --invoke-function-name function-restart-vms \
    --invoke-function-service-account-id <идентификатор_сервисного_аккаунта>
  ```

  Где:
  * `--name` — имя триггера.
  * `--cron-expression` — расписание вызова функции в формате [cron-выражения](../../../functions/concepts/trigger/timer.md#cron-expression).
  * `--invoke-function-name` — имя вызываемой функции.
  * `--invoke-function-service-account-id` — идентификатор сервисного аккаунта с правами на вызов функции.

  Результат:

  ```text
  id: a1sv54ekvknb********
  folder_id: b1g9d2k0itu4********
  created_at: "2023-08-08T19:46:22.860681482Z"
  ...
        function_tag: $latest
        service_account_id: ajeh2dukocg3********
  status: ACTIVE
  ```

- Terraform {#tf}

  Чтобы создать [триггер](../../../functions/concepts/trigger/index.md), который запускает функцию:
  1. Опишите в конфигурационном файле параметры триггера `timer`:

     ```hcl
     resource "yandex_function_trigger" "timer" {
       name        = "timer"
       timer {
         cron_expression = "* * ? * * *"
       }
       function {
         id = "<идентификатор_функции>"
         service_account_id = "<идентификатор_сервисного_аккаунта>"
       }
     }
     ```

     Где:
     * `name` — имя триггера.
     * `cron_expression` — расписание вызова функции в формате [cron-выражения](../../../functions/concepts/trigger/timer.md#cron-expression).
     * `id` — идентификатор функции, которую будет запускать триггер.
     * `service_account_id` — идентификатор сервисного аккаунта с правами на вызов функции.

     Подробнее о параметрах ресурсов в Terraform в [документации провайдера](../../../terraform/resources/function_trigger.md).
  1. Проверьте корректность конфигурационных файлов.
     1. В командной строке перейдите в папку, где вы создали конфигурационный файл.
     1. Выполните проверку с помощью команды:

        ```bash
        terraform plan
        ```

     Если конфигурация описана верно, в терминале отобразится список создаваемых ресурсов и их параметров. Если в конфигурации есть ошибки, Terraform на них укажет.
  1. Разверните облачные ресурсы.
     1. Если в конфигурации нет ошибок, выполните команду:

        ```bash
        terraform apply
        ```

     1. Подтвердите создание ресурсов: введите в терминал слово `yes` и нажмите **Enter**.

        После этого в указанном каталоге будет создан триггер `timer`. Проверить появление ресурсов и их настройки можно в [консоли управления](https://console.yandex.cloud) или с помощью команды [CLI](../../../cli/quickstart.md):

        ```bash
        yc serverless trigger get timer
        ```

        Результат:

        ```text
        id: a1s4bvdvmod0********
        folder_id: b1g9d2k0itu4********
        created_at: "2023-08-09T10:19:12.356Z"
        ...
              function_id: d4ebrmenrr7l********
              service_account_id: ajeh2dukocg3********
        status: ACTIVE
        ```

- API {#api}

  Чтобы создать таймер, воспользуйтесь методом REST API [create](../../../functions/triggers/api-ref/Trigger/create.md) для ресурса [Trigger](../../../functions/triggers/api-ref/Trigger/index.md) или вызовом gRPC API [TriggerService/Create](../../../functions/triggers/api-ref/grpc/Trigger/create.md).

{% endlist %}

## Протестируйте работу функции {#test}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором создана ваша прерываемая ВМ.
  1. [Перейдите](https://console.yandex.cloud/link/compute) в сервис **Compute Cloud**.
  1. На панели слева выберите **Виртуальные машины**.
  1. Напротив имени нужной ВМ нажмите значок ![image](../../../_assets/console-icons/ellipsis.svg) и выберите **Остановить**.
  1. В открывшемся окне нажмите кнопку **Остановить**. Статус ВМ изменится на `Stopped`.
  1. Проверьте состояние ВМ через 1 минуту или более. Статус ВМ должен измениться на `Running`.

{% endlist %}

## Как удалить созданные ресурсы {#clear-out}

Чтобы перестать платить за созданные ресурсы:
1. [Удалите триггер](../../../functions/operations/trigger/trigger-delete.md).
1. [Удалите функцию](../../../functions/operations/function/function-delete.md).
1. [Удалите ВМ](../../../compute/operations/vm-control/vm-delete.md).
1. Если вы записывали логи в лог-группу, [удалите ее](../../../logging/migration-to-monium.md).