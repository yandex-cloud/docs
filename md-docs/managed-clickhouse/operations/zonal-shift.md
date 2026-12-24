[Документация Yandex Cloud](../../index.md) > [Yandex Managed Service for ClickHouse®](../index.md) > [Пошаговые инструкции](index.md) > Проведение учений

# Проведение учений с отключением зоны доступности

{% note info %}

Эта функциональность находится на стадии [Preview](../../overview/concepts/launch-stages.md). Чтобы получить доступ, [обратитесь в техническую поддержку](https://center.yandex.cloud/support).

{% endnote %}

[Учения](../../managed-opensearch/concepts/zonal-shift.md) позволяют проверить работу кластера и приложений при потере сетевой доступности хостов в одной из зон.

{% note warning %}

Во время учений хосты кластера в выбранной зоне станут недоступны по сети. Это может повлиять на работу кластера и приложений. Рекомендуем использовать отдельный тестовый кластер и заранее предупредить пользователей кластера.

{% endnote %}

## Запланировать учения {#create}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления выберите каталог и сервис управляемой базы данных.
  1. Выберите кластер и перейдите на вкладку **Отказоустойчивость**.
  1. Нажмите **Создать конфигурацию** или **Создать конфигурацию или расписание**.
  1. В поле **Зона доступности** выберите зону, в которой хосты кластера будут недоступны.
  1. В поле **Когда выполнять** выберите **Однократно** или **По расписанию**:

     * Для однократного запуска укажите дату и время в UTC.
     * Для регулярных запусков выберите расписание и частоту, укажите дату начала действия и время запуска. Время указывается в UTC.

  1. Укажите длительность учений в минутах и при необходимости добавьте описание.
  1. В разделе **Тесты перед запуском учений** выберите проверки доступности и состояния кластера. Рекомендуем оставить обе проверки включенными.
  1. Нажмите **Создать**. Запуск появится после обработки конфигурации планировщиком.

- CLI {#cli}

  Если у вас еще нет интерфейса командной строки Yandex Cloud (CLI), [установите и инициализируйте его](../../cli/quickstart.md#install).

  По умолчанию используется каталог, указанный при [создании](../../cli/operations/profile/profile-create.md) профиля CLI. Чтобы изменить каталог по умолчанию, используйте команду `yc config set folder-id <идентификатор_каталога>`. Также для любой команды вы можете указать другой каталог с помощью параметров `--folder-name` или `--folder-id`.
  
  Если вы обращаетесь к ресурсу по имени, поиск будет выполнен в каталоге по умолчанию. Если вы обращаетесь к ресурсу по идентификатору, поиск будет выполнен глобально — во всех каталогах с учетом прав доступа.

  1. Посмотрите описание команды создания конфигурации:

     ```bash
     yc managed-zonalshift config create --help
     ```

  1. Создайте конфигурацию для однократного запуска:

     ```bash
     yc managed-zonalshift config create \
       --cluster-id <идентификатор_кластера> \
       --drill-type disable-zone \
       --zone <зона_доступности> \
       --duration 30m \
       --run-date '<дата_и_время_запуска>'
     ```

     Где:

     * `--cluster-id` — идентификатор кластера.
     * `--drill-type` — тип учений. Укажите `disable-zone`.
     * `--zone` — зона доступности, в которой будут отключены хосты кластера.
     * `--duration` — продолжительность запуска, например `30m` для 30 минут.
     * `--run-date` — дата и время запуска в формате RFC 3339, например `2027-01-18T12:00:00Z` для времени UTC.

     Чтобы проводить учения регулярно, вместо `--run-date` укажите параметр `--cron-expression` с расписанием в формате cron. При необходимости добавьте описание в параметре `--description`.

     Чтобы отключить проверку доступности кластера перед запуском, укажите `--skip-predict-availability`. Чтобы отключить проверку состояния кластера, укажите `--skip-health-check`.

  1. Сохраните идентификатор созданной конфигурации из поля `id`. Он понадобится для просмотра запусков.

  Получить список конфигураций кластера можно командой `yc managed-zonalshift config list --cluster-id <идентификатор_кластера>`, а сведения о конфигурации — командой `yc managed-zonalshift config get <идентификатор_конфигурации>`.


- REST API {#api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Выполните запрос:

    ```bash
    curl --request POST \
      --header "Authorization: Bearer $IAM_TOKEN" \
      --header 'Content-Type: application/json' \
      --data '{
        "folderId": "<идентификатор_каталога>",
        "clusterIds": ["<идентификатор_кластера>"],
        "drillConfig": {"disableZoneConfig": {"zone": "<зона_доступности>"}},
        "duration": "1800s",
        "schedule": {"runDate": "<дата_и_время_в_формате_RFC3339>"}
      }' \
      --url "https://mdb.api.cloud.yandex.net/managed-zonalshift/v1/configs"
    ```

- gRPC API {#grpc-api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
    
    ```bash
    cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
    ```
    
    Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    Вызовите метод `ZonalShiftService/Create`:

    ```bash
    grpcurl \
      -import-path ~/cloudapi/ \
      -import-path ~/cloudapi/third_party/googleapis/ \
      -proto ~/cloudapi/yandex/cloud/mdb/zonalshift/v1/zonal_shift_service.proto \
      -rpc-header "Authorization: Bearer $IAM_TOKEN" \
      -d '{
        "folderId": "<идентификатор_каталога>",
        "clusterIds": ["<идентификатор_кластера>"],
        "drillConfig": {"disableZoneConfig": {"zone": "<зона_доступности>"}},
        "duration": "1800s",
        "schedule": {"runDate": "<дата_и_время_в_формате_RFC3339>"}
      }' \
      mdb.api.cloud.yandex.net:443 \
      yandex.cloud.mdb.zonalshift.v1.ZonalShiftService/Create
    ```

{% endlist %}

В примерах API для регулярных учений вместо `runDate` укажите в объекте `schedule` поле `cronExpression` с расписанием в формате cron. Сохраните идентификатор конфигурации из ответа, чтобы просмотреть запуски. Описание методов и полей доступно в [публичной спецификации](https://github.com/yandex-cloud/cloudapi/blob/master/yandex/cloud/mdb/zonalshift/v1/zonal_shift_service.proto).

## Посмотреть запуски и события {#list-runs}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления выберите каталог, сервис и кластер.
  1. Перейдите на вкладку **Отказоустойчивость** и выберите **История запусков**. Чтобы увидеть запуски отдельной конфигурации, на вкладке **Конфигурации** выберите ее описание.
  1. Нажмите на время нужного запуска. На странице запуска отображаются его параметры, состояние и события.

     Если предварительная проверка завершилась ошибкой или запуск отменен из-за конфликта расписаний, изучите сообщение и события запуска. Если не удалось подтвердить восстановление сетевого доступа, проверьте состояние кластера и при необходимости обратитесь в поддержку. Если состояние не удалось обновить, нажмите **Обновить данные**.

- CLI {#cli}

  1. Получите список запусков конфигурации:

     ```bash
     yc managed-zonalshift task list \
       --config-id <идентификатор_конфигурации> \
       --format yaml
     ```

  1. Проверьте состояние запуска в поле `state`. Если состояние — `FAILED`, изучите события в поле `events`, чтобы узнать причину ошибки. Описание состояний запуска приведено в разделе [Состояния запуска](../../managed-opensearch/concepts/zonal-shift.md#run-states).


- REST API {#api}

    1. Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

       ```bash
       export IAM_TOKEN="<IAM-токен>"
       ```

    1. Выполните запрос:

       ```bash
       curl --request GET \
         --header "Authorization: Bearer $IAM_TOKEN" \
         --url "https://mdb.api.cloud.yandex.net/managed-zonalshift/v1/configs/<идентификатор_конфигурации>/tasks"
       ```

    1. В ответе найдите нужный запуск в массиве `tasks` и проверьте его состояние в поле `state`. Если состояние — `FAILED`, изучите события в поле `events`, чтобы узнать причину ошибки.

- gRPC API {#grpc-api}

    1. Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

       ```bash
       export IAM_TOKEN="<IAM-токен>"
       ```

    1. Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
       
       ```bash
       cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
       ```
       
       Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    1. Вызовите метод `ZonalShiftService/ListTasks`:

       ```bash
       grpcurl \
         -import-path ~/cloudapi/ \
         -import-path ~/cloudapi/third_party/googleapis/ \
         -proto ~/cloudapi/yandex/cloud/mdb/zonalshift/v1/zonal_shift_service.proto \
         -rpc-header "Authorization: Bearer $IAM_TOKEN" \
         -d '{"configId": "<идентификатор_конфигурации>"}' \
         mdb.api.cloud.yandex.net:443 \
         yandex.cloud.mdb.zonalshift.v1.ZonalShiftService/ListTasks
       ```

    1. В ответе найдите нужный запуск в массиве `tasks` и проверьте его состояние в поле `state`. Если состояние — `FAILED`, изучите события в поле `events`, чтобы узнать причину ошибки.


{% endlist %}


## Остановить запуск {#cancel}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления выберите каталог, сервис и кластер.
  1. На вкладке **Отказоустойчивость** откройте **Историю запусков** и выберите нужный запуск.
  1. Для запуска, который ожидает выполнения, нажмите **Отменить запуск**, затем **Продолжить**. Для выполняющегося запуска нажмите **Остановить запуск**, затем **Остановить**.
  1. Дождитесь подтверждения остановки и проверьте события запуска. При ошибке восстановления проверьте состояние кластера и при необходимости обратитесь в поддержку.

- CLI {#cli}

  1. Получите идентификатор запуска из списка запусков.
  1. Отмените запланированный или остановите выполняющийся запуск:

     ```bash
     yc managed-zonalshift task cancel <идентификатор_запуска>
     ```

  1. Проверьте состояние запуска. После запроса остановки выполняющегося запуска дождитесь завершения восстановления и перехода в состояние `CANCELED`.


- REST API {#api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Выполните запрос:

    ```bash
    curl --request POST \
      --header "Authorization: Bearer $IAM_TOKEN" \
      --url "https://mdb.api.cloud.yandex.net/managed-zonalshift/v1/tasks/<идентификатор_запуска>:cancel"
    ```

- gRPC API {#grpc-api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
    
    ```bash
    cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
    ```
    
    Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    Вызовите метод `ZonalShiftService/Cancel`:

    ```bash
    grpcurl \
      -import-path ~/cloudapi/ \
      -import-path ~/cloudapi/third_party/googleapis/ \
      -proto ~/cloudapi/yandex/cloud/mdb/zonalshift/v1/zonal_shift_service.proto \
      -rpc-header "Authorization: Bearer $IAM_TOKEN" \
      -d '{"taskId": "<идентификатор_запуска>"}' \
      mdb.api.cloud.yandex.net:443 \
      yandex.cloud.mdb.zonalshift.v1.ZonalShiftService/Cancel
    ```

{% endlist %}

Отмена или остановка одного запуска не отключает последующие запуски по расписанию.

## Изменить или удалить конфигурацию {#manage-config}

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В консоли управления выберите каталог, сервис и кластер.
  1. На вкладке **Отказоустойчивость** откройте **Конфигурации**.
  1. Нажмите значок ![image](../../_assets/console-icons/ellipsis.svg) в строке нужной конфигурации и выберите **Редактировать** или **Удалить**.
  1. При изменении задайте новые параметры и нажмите **Сохранить**. При удалении подтвердите действие.

- CLI {#cli}

  Чтобы изменить конфигурацию, используйте команду `yc managed-zonalshift config update <идентификатор_конфигурации>`. Чтобы удалить конфигурацию, используйте команду `yc managed-zonalshift config delete <идентификатор_конфигурации>`. Получить описание команды можно с параметром `--help`.

- REST API {#api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Чтобы изменить описание конфигурации, выполните запрос:

    ```bash
    curl --request PATCH \
      --header "Authorization: Bearer $IAM_TOKEN" \
      --header 'Content-Type: application/json' \
      --url "https://mdb.api.cloud.yandex.net/managed-zonalshift/v1/configs/<идентификатор_конфигурации>" \
      --data '{"updateMask": "description", "description": "<новое_описание>"}'
    ```

    Чтобы удалить конфигурацию, выполните запрос:

    ```bash
    curl --request DELETE \
      --header "Authorization: Bearer $IAM_TOKEN" \
      --url "https://mdb.api.cloud.yandex.net/managed-zonalshift/v1/configs/<идентификатор_конфигурации>"
    ```

- gRPC API {#grpc-api}

    Получите IAM-токен и сохраните его в переменной `IAM_TOKEN`:

    ```bash
    export IAM_TOKEN="<IAM-токен>"
    ```

    Клонируйте репозиторий [cloudapi](https://github.com/yandex-cloud/cloudapi):
    
    ```bash
    cd ~/ && git clone --depth=1 https://github.com/yandex-cloud/cloudapi
    ```
    
    Далее предполагается, что содержимое репозитория находится в директории `~/cloudapi/`.

    Чтобы изменить описание конфигурации, вызовите метод `ZonalShiftService/Update`:

    ```bash
    grpcurl \
      -import-path ~/cloudapi/ \
      -import-path ~/cloudapi/third_party/googleapis/ \
      -proto ~/cloudapi/yandex/cloud/mdb/zonalshift/v1/zonal_shift_service.proto \
      -rpc-header "Authorization: Bearer $IAM_TOKEN" \
      -d '{"configId": "<идентификатор_конфигурации>", "updateMask": "description", "description": "<новое_описание>"}' \
      mdb.api.cloud.yandex.net:443 \
      yandex.cloud.mdb.zonalshift.v1.ZonalShiftService/Update
    ```

    Чтобы удалить конфигурацию, используйте тот же вызов с методом `ZonalShiftService/Delete` и телом запроса `{"configId": "<идентификатор_конфигурации>"}`.

{% endlist %}

Конфигурацию нельзя изменить или удалить, пока связанный с ней запуск запланирован к выполнению, выполняется или останавливается.