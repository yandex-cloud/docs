[Документация Yandex Cloud](../../index.md) > [Практические руководства](../index.md) > [Бессерверные технологии](index.md) > Рабочие процессы и автоматизация на Serverless > Создание триггера для уведомлений о потреблении, который вызывает функцию Cloud Functions для остановки ВМ

# Создание триггера для уведомлений о потреблении, который вызывает функцию Cloud Functions для остановки ВМ

# Создание триггера для уведомлений о потреблении, который вызывает функцию Cloud Functions для остановки ВМ


Создайте триггер для [уведомлений о потреблении](../../billing/concepts/budget.md), который вызывает [функцию](../../functions/concepts/function.md) Cloud Functions. Функция будет останавливать [виртуальные машины](../../compute/concepts/vm.md#project) Compute Cloud при превышении пороговых значений, заданных в уведомлении о потреблении.

Чтобы развернуть проект:
1. [Скачайте проект](#download).
1. [Создайте сервисный аккаунт](#create-sa).
1. [Подготовьте ZIP-архив с кодом функции](#prepare-zip).
1. [Создайте функцию Cloud Functions](#create-function).
1. [Создайте уведомление о потреблении](#create-budget).
1. [Создайте триггер для уведомлений о потреблении](#create-trigger).
1. [Создайте виртуальные машины Compute Cloud](#create-vm).
1. [Проверьте, что ВМ останавливаются по триггеру](#test).

Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

Зарегистрируйтесь в Yandex Cloud и создайте [платежный аккаунт](../../billing/concepts/billing-account.md):
1. Перейдите в [консоль управления](https://console.yandex.cloud), затем войдите в Yandex Cloud или зарегистрируйтесь.
1. На странице **[Yandex Cloud Billing](https://center.yandex.cloud/billing/accounts)** убедитесь, что у вас подключен платежный аккаунт, и он находится в [статусе](../../billing/concepts/billing-account-statuses.md) `ACTIVE` или `TRIAL_ACTIVE`. Если платежного аккаунта нет, [создайте его](../../billing/quickstart/index.md) и [привяжите](../../billing/operations/pin-cloud.md) к нему облако.

Если у вас есть активный платежный аккаунт, вы можете создать или выбрать [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором будет работать ваша инфраструктура, на [странице облака](https://console.yandex.cloud/cloud).

[Подробнее об облаках и каталогах](../../resource-manager/concepts/resources-hierarchy.md).

### Необходимые платные ресурсы {#paid-resources}

В стоимость ресурсов входят:
* Плата за использование виртуальных машин ([тарифы Compute Cloud](../../compute/pricing.md)).
* Плата за количество вызовов функции, вычислительные ресурсы, выделенные для выполнения функции, и исходящий трафик ([тарифы Cloud Functions](../../functions/pricing.md)).

## Скачайте проект {#download}

Склонируйте репозиторий с проектом:

```bash
git clone https://github.com/yandex-cloud-examples/yc-serverless-trigger-budget
```

## Создайте сервисный аккаунт {#create-sa}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором хотите создать сервисный аккаунт.
    1. [Перейдите](https://console.yandex.cloud/link/iam) в сервис **Identity and Access Management**.
    1. Нажмите кнопку **Создать сервисный аккаунт**.
    1. Введите имя сервисного аккаунта `service-account-for-budget`.
    1. Нажмите **Добавить роль** и назначьте сервисному аккаунту роли `compute.admin`, `iam.serviceAccounts.user` и `functions.functionInvoker`.
    1. Нажмите кнопку **Создать**.

- CLI {#cli}

    Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

    По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
    
    Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

    1. Создайте сервисный аккаунт `service-account-for-budget`:

        ```bash
        yc iam service-account create --name service-account-for-budget
        ```

        Результат:
        ```text
        id: ajersamh4sjq********
        folder_id: b1gc1t4cb638********
        created_at: "2022-12-07T10:36:29.726397755Z"
        name: service-account-for-budget
        ```

    1. Получите список каталогов в облаке:

        ```bash
        yc resource-manager folder list
        ```

        Результат:
        ```text
        +----------------------+----------------------+--------+--------+
        |          ID          |         NAME         | LABELS | STATUS |
        +----------------------+----------------------+--------+--------+
        | b1gp7arme3nn******** | my-folder            |        | ACTIVE |
        | b1g0itj57rbj******** | test-folder          |        | ACTIVE |
        +----------------------+----------------------+--------+--------+
        ```

        Сохраните идентификатор каталога, в котором будет работать сервисный аккаунт.

    1. Получите список сервисных аккаунтов в каталоге:

        ```bash
        yc iam service-account list
        ```

        Результат:
        ```text
        +----------------------+------------------------------+
        |          ID          |             NAME             |
        +----------------------+------------------------------+
        | aje07l4q4vmo******** | test-sa                      |
        | ajersamh4sjq******** | service-account-for-budget   |
        +----------------------+------------------------------+
        ```

        Сохраните идентификатор сервисного аккаунта `service-account-for-budget`.

    1. Назначьте сервисному аккаунту роли `compute.admin`, `iam.serviceAccounts.user` и `functions.functionInvoker` на каталог:

        ```bash
        yc resource-manager folder add-access-binding <идентификатор_каталога> \
           --role compute.admin \
           --subject serviceAccount:<идентификатор_сервисного_аккаунта>

        yc resource-manager folder add-access-binding <идентификатор_каталога> \
           --role iam.serviceAccounts.user \
           --subject serviceAccount:<идентификатор_сервисного_аккаунта>

        yc resource-manager folder add-access-binding <идентификатор_каталога> \
           --role functions.functionInvoker \
           --subject serviceAccount:<идентификатор_сервисного_аккаунта>
        ```

        Результат:
        ```text
        done (1s)
        ```

- API {#api}

    Чтобы создать сервисный аккаунт, воспользуйтесь методом [create](../../iam/api-ref/ServiceAccount/create.md) для ресурса [ServiceAccount](../../iam/api-ref/ServiceAccount/index.md).

    Чтобы назначить сервисному аккаунту роли `compute.admin`, `iam.serviceAccounts.user` и `functions.functionInvoker` на каталог, воспользуйтесь методом [setAccessBindings](../../iam/api-ref/ServiceAccount/setAccessBindings.md) для ресурса [ServiceAccount](../../iam/api-ref/ServiceAccount/index.md).

{% endlist %}

## Подготовьте ZIP-архив с кодом функции {#prepare-zip}

Перейдите в директорию `yc-serverless-trigger-budget/steps/2-create-function/` и добавьте файлы в ZIP-архив `src.zip`:

```bash
zip src.zip index.go go.mod
```

## Создайте функцию Cloud Functions {#create-function}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором создали сервисный аккаунт.
    1. [Перейдите](https://console.yandex.cloud/link/functions) в сервис **Cloud Functions**.
    1. Создайте функцию:
        1. Нажмите кнопку **Создать функцию**.
        1. Введите имя функции `function-for-budget`.
        1. Нажмите кнопку **Создать**.
    1. Создайте версию функции:
        1. Выберите среду выполнения `Go`, выключите опцию **Добавить файлы с примерами кода** и нажмите кнопку **Продолжить**.
        1. Укажите способ загрузки **ZIP-архив** и выберите архив, который создали на предыдущем шаге.
        1. Укажите точку входа `index.StopComputeInstances`.
        1. В блоке **Параметры** укажите:
            * **Таймаут** — `5`;
            * **Память** — `512 МБ`;
            * **Сервисный аккаунт** — `service-account-for-budget`;
            * **Переменные окружения**:
                * `FOLDER_ID` — идентификатор каталога, в котором вы хотите останавливать виртуальные машины.
                * `TAG` — `target-for-stop`.
        1. Нажмите кнопку **Сохранить изменения**.

- CLI {#cli}

    1. Создайте функцию `function-for-budget`:

        ```bash
        yc serverless function create --name function-for-budget
        ```

        Результат:
        ```text
        done (1s)
        id: d4eiqjdbqt7s********
        folder_id: b1gc1t4cb638********
        created_at: "2022-12-07T10:44:13.156Z"
        name: function-for-budget
        log_group_id: ckg6bie2rtgd********
        http_invoke_url: https://functions.yandexcloud.net/d4eiqjdbqt7s********
        status: ACTIVE
        ```

    1. Создайте версию функции `function-for-budget`:

        ```bash
        yc serverless function version create \
          --function-name function-for-budget \
          --memory=512m \
          --execution-timeout=5s \
          --runtime=golang119 \
          --entrypoint=index.StopComputeInstances \
          --service-account-id=<идентификатор_сервисного_аккаунта> \
          --environment FOLDER_ID=<идентификатор_каталога> \
          --environment TAG=target-for-stop \
          --source-path=./src.zip
        ```

        Где:
        * `--function-name` — имя функции, версия которой создается.
        * `--memory` — объем RAM.
        * `--execution-timeout` — максимальное время выполнения функции до достижения таймаута.
        * `--runtime` — среда выполнения.
        * `--entrypoint` — точка входа.
        * `--service-account-id` — идентификатор сервисного аккаунта `service-account-for-budget`.
        * `--environment` — переменные окружения. `FOLDER_ID` — идентификатор каталога, в котором вы хотите останавливать виртуальные машины.
        * `--source-path` — путь до ZIP-архива `src.zip`.

        Результат:
        ```text
        done (2m7s)
        id: d4ev38dddr41********
        function_id: d4eiqjdbqt7s********
        created_at: "2022-12-07T11:14:07.802Z"
        runtime: golang119
        entrypoint: index.StopComputeInstances
        resources:
          memory: "536870912"
        execution_timeout: 5s
        service_account_id: ajersamh4sjq********
        image_size: "19587072"
        status: ACTIVE
        tags:
          - $latest
        log_group_id: ckg6bie2rtgd********
        environment:
          FOLDER_ID: b1gc1t4cb638********
          TAG: target-for-stop
        log_options:
          folder_id: b1gc1t4cb638********
        ```

- API {#api}

    Чтобы создать функцию, воспользуйтесь методом [create](../../functions/functions/api-ref/Function/create.md) для ресурса [Function](../../functions/functions/api-ref/Function/index.md).

    Чтобы создать версию функции, воспользуйтесь методом [createVersion](../../functions/functions/api-ref/Function/createVersion.md) для ресурса [Function](../../functions/functions/api-ref/Function/index.md).

{% endlist %}

## Создайте уведомление о потреблении {#create-budget}

Чтобы создать уведомление о потреблении, у пользователя должна быть [роль](../../iam/concepts/access-control/roles.md) `editor`. Чтобы получать оповещения, достаточно роли `viewer`.

{% list tabs group=instructions %}

- Интерфейс Yandex Cloud Billing {#billing}

  1. Перейдите в сервис [**Yandex Cloud Billing**](https://center.yandex.cloud/billing/accounts).
  1. Выберите [платежный аккаунт](../../billing/concepts/billing-account.md).
  1. В верхней части экрана в поле **ID** скопируйте идентификатор платежного аккаунта. Он понадобится при создании [триггера](../../functions/concepts/trigger/index.md) для уведомлений о потреблении.
  1. На панели слева выберите ![megaphone](../../_assets/console-icons/megaphone.svg) **Уведомления о потреблении** и нажмите кнопку **Создать уведомление**. В открывшемся окне:

      1. Задайте основные параметры уведомления:

          * В поле **Имя** укажите `vm-budget`.
          * В поле **Условие отправки** выберите `Потребление со скидками превышает`.
          * В поле **Сумма** задайте сумму расходов на потребление, например `10 ₽`.
          * В поле **Период контроля** выберите `Месяц`.
          * В поле **Дата окончания** задайте дату окончания действия уведомления.

            Дата окончания устанавливает, когда уведомление перестанет учитывать потребление и отправлять уведомления. Дата окончания — последнее число месяца. Не может быть позднее, чем через пять лет от текущей даты.
          * В поле **Уведомить** выберите себя.
      1. Разверните блок **Дополнительно** и задайте дополнительные параметры уведомления:

          * В поле **В каких сервисах** выберите сервис **Compute Cloud**.
          * В поле **В каких облаках и каталогах** выберите [каталог](../../resource-manager/concepts/resources-hierarchy.md#folder), в котором ведете работу.
      1. Нажмите кнопку **Создать**.
  1. В открывшемся окне появится новое уведомление о потреблении `vm-budget`. В поле **Идентификатор** скопируйте идентификатор созданного уведомления. Он понадобится позднее при создании триггера.

- API {#api}

  Чтобы создать уведомление о потреблении, воспользуйтесь методом [create](../../billing/api-ref/Budget/create.md) для ресурса [Budget](../../billing/api-ref/Budget/index.md) или вызовом gRPC API [BudgetService/Create](../../billing/api-ref/grpc/Budget/create.md).

{% endlist %}

## Создайте триггер для уведомлений о потреблении {#create-trigger}

{% list tabs group=instructions %}

- Консоль управления {#console}

    1. В [консоли управления](https://console.yandex.cloud) выберите каталог, в котором создали сервисный аккаунт и функцию.
    1. [Перейдите](https://console.yandex.cloud/link/functions) в сервис **Cloud Functions**.
    1. На панели слева выберите ![image](../../_assets/console-icons/gear-play.svg) **Триггеры**.
    1. Нажмите кнопку **Создать триггер**.
    1. В блоке **Базовые параметры**:

        * Введите имя триггера `vm-stop-trigger`.
        * В поле **Тип** выберите `Уведомления о потреблении`.
        * В поле **Запускаемый ресурс** выберите `Функция`.

    1. В блоке **Настройки уведомлений о потреблении** выберите платежный аккаунт и уведомление о потреблении `vm-budget`, которое создали на предыдущем шаге.
    1. В блоке **Настройки функции** выберите функцию `function-for-budget` и укажите сервисный аккаунт `service-account-for-budget`. От его имени будет вызываться функция.
    1. Нажмите кнопку **Создать триггер**.

- CLI {#cli}

    Чтобы создать триггер для уведомлений о потреблении, который вызывает функцию `function-for-budget`, выполните команду:

    ```bash
    yc serverless trigger create billing-budget \
      --name vm-stop-trigger \
      --billing-account-id <идентификатор_платежного_аккаунта> \
      --budget-id <идентификатор_уведомления_о_потреблении> \
      --invoke-function-id <идентификатор_функции> \
      --invoke-function-service-account-id <идентификатор_сервисного_аккаунта>
    ```

    Где:

    * `--name` — имя триггера.
    * `--billing-account-id` — идентификатор [платежного аккаунта](../../billing/concepts/billing-account.md).
    * `--budget-id` — идентификатор уведомления о потреблении `vm-budget`.
    * `--invoke-function-id` — идентификатор функции `function-for-budget`.
    * `--invoke-function-service-account-id` — идентификатор сервисного аккаунта `service-account-for-budget`.

    Результат:

    ```text
    id: a1sfe084v4**********
    folder_id: b1g88tflru**********
    created_at: "2022-12-04T08:45:31.131391Z"
    name: vm-stop-trigger
    rule:
      billing-budget:
        billing-account-id: dn2char50j**********
        budget-id: dn2jnshmdlc1********
        invoke_function:
          function_id: d4eofc7n0m03********
          function_tag: $latest
          service_account_id: aje3932acd0c********
    status: ACTIVE
    ```

- API {#api}

    Чтобы создать триггер для уведомлений о потреблении, воспользуйтесь методом [create](../../functions/triggers/api-ref/Trigger/create.md) для ресурса [Trigger](../../functions/triggers/api-ref/Trigger/index.md).

{% endlist %}

## Создайте виртуальные машины Compute Cloud {#create-vm}

{% list tabs group=instructions %}

- CLI {#cli}

    1. Выберите подсеть:

        ```bash
        yc vpc subnet list
        ```

    1. Создайте виртуальную машину:

        ```bash
        yc compute instance create \
           --name target-instance-1 \
           --labels target-for-stop=true \
           --zone <зона_доступности> \
           --network-interface subnet-name=<имя_подсети>,nat-ip-version=ipv4 \
           --create-boot-disk image-folder-id=standard-images,image-family=ubuntu-2004-lts-oslogin \
           --ssh-key ~/.ssh/<имя_ключа>.pub
        ```

        Где:

        * `--name` — имя виртуальной машины.
        * `--labels` — метка. Триггер для уведомлений о потреблении будет останавливать виртуальную машину при достижении пороговых значений, если значение метки `target-for-stop` равно `true`.
        * `--zone` — [зона доступности](../../overview/concepts/geo-scope.md), которая соответствует выбранной подсети.

          Список зон доступности можно получить командой `yc compute zone list`.

        * `subnet-name` — имя выбранной подсети.
        * `nat-ip-version` — версия публичного IP-адреса, которая будет присвоена ВМ.
        * `image-family` — [семейство образов](../../compute/concepts/image.md#family). Эта опция позволит установить последнюю версию операционной системы из указанного семейства.
        * `--ssh-key` — путь до публичного SSH-ключа. Для этого ключа на виртуальной машине будет автоматически создан пользователь `yc-user`. [Как создать пару SSH-ключей](../../compute/operations/vm-connect/ssh.md#creating-ssh-keys).

        Результат:
        ```text
        done (34s)
        id: fhm8lon8b9a9********
        folder_id: b1gc1t4cb638********
        created_at: "2022-12-07T11:29:39Z"
        name: target-instance-1
        labels:
          target-for-stop: "true"
        zone_id: ******
        platform_id: standard-v2
        resources:
          memory: "2147483648"
          cores: "2"
          core_fraction: "100"
        status: RUNNING
        metadata_options:
          gce_http_endpoint: ENABLED
          aws_v1_http_endpoint: ENABLED
          gce_http_token: ENABLED
          aws_v1_http_token: ENABLED
        boot_disk:
          mode: READ_WRITE
          device_name: fhm459pv68ta********
          auto_delete: true
          disk_id: fhm459pv68ta********
        network_interfaces:
          - index: "0"
            mac_address: d0:0d:8a:********
            subnet_id: e9b3vsm91fl7********
            primary_v4_address:
              address: 10.128.0.4
              one_to_one_nat:
                address: 158.160.47.82
                ip_version: IPV4
        fqdn: fhm8lon8b9a9********.auto.internal
        scheduling_policy: {}
        network_settings:
          type: STANDARD
        placement_policy: {}
        ```

- API {#api}

    Чтобы создать виртуальную машину, воспользуйтесь методом [create](../../compute/api-ref/Instance/create.md) для ресурса [Instance](../../compute/api-ref/Instance/index.md).

{% endlist %}

Аналогичным образом создайте еще две виртуальные машины — `target-instance-2` и `target-instance-3`. У последней укажите значение `false` для метки `target-for-stop`.

## Убедитесь, что ВМ останавливаются по триггеру {#test}

Дождитесь, когда будут достигнуты пороговые значения, которые вы указали в уведомлении о потреблении. Убедитесь, что триггер для уведомлений о потреблении запустил функцию, а виртуальные машины `target-instance-1` и `target-instance-2` остановились.

## Как удалить созданные ресурсы {#clear-out}

Чтобы перестать платить за созданные ресурсы:

1. [Удалите](../../functions/operations/trigger/trigger-delete.md) триггер для уведомлений о потреблении.
1. [Удалите](../../functions/operations/function/function-delete.md) функцию.
1. [Удалите](../../compute/operations/vm-control/vm-delete.md) виртуальные машины.
1. [Удалите](../../iam/operations/sa/delete.md) сервисный аккаунт.