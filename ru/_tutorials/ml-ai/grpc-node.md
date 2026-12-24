# Развертывание gRPC-сервиса на основе Docker-образа


В этом практическом руководстве вы развернете эхо-сервис, работающий по протоколу gRPC, на основе [Docker-образа](../../datasphere/concepts/deploy/index.md#docker-node). Сервис передает метрики в текстовом формате [Prometheus](https://prometheus.io/docs/instrumenting/exposition_formats/#text-based-format) и запускается на порте `9875`.

Чтобы развернуть сервис на основе gRPC-ноды:

1. [Подготовьте инфраструктуру](#infra).
1. [Подготовьте Docker-образ для развертывания сервиса](#docker).
1. [Разверните сервис в {{ ml-platform-name }}](#deploy).
1. [Проверьте работу развернутого сервиса](#check-node).


Если созданные ресурсы вам больше не нужны, [удалите их](#clear-out).

## Перед началом работы {#before-you-begin}

{% include [before-you-begin](../../_tutorials/_tutorials_includes/before-you-begin-datasphere.md) %}

### Необходимые платные ресурсы {#paid-resources}

В стоимость развертывания сервиса на основе Docker-образа входят:

* плата за постоянно запущенные инстансы ноды ([тарифы {{ ml-platform-name }}](../../datasphere/pricing.md));
* плата за запуск ячеек с кодом для проверки работы развернутого сервиса;
* объем хранилища, занятый данными {{ cloud-registry-full-name }} ([тарифы {{ cloud-registry-name }}](../../cloud-registry/pricing.md)).

## Подготовьте инфраструктуру {#infra}

{% include [intro](../../_includes/datasphere/infra-intro.md) %}

{% include [intro](../../_includes/datasphere/federation-disclaimer.md) %}

### Создайте каталог {#create-folder}

{% note info %}

В примере инфраструктура {{ yandex-cloud }} и развернутый сервис работают в одном каталоге {{ yandex-cloud }}, однако это не обязательно.

{% endnote %}

{% list tabs group=instructions %}

- Консоль управления {#console}

   1. В [консоли управления]({{ link-console-main }}) выберите облако и нажмите кнопку ![create](../../_assets/console-icons/plus.svg) **{{ ui-key.yacloud.component.console-dashboard.button_action-create-folder }}**.
   1. Введите имя каталога, например `data-folder`.
   1. Нажмите кнопку **{{ ui-key.yacloud.iam.cloud.folders-create.button_create }}**.

{% endlist %}

### Создайте реестр {{ cloud-registry-name }} {#create-registry}

{{ ml-platform-name }} может создать ноду из Docker-образа, который хранится в [{{ cloud-registry-full-name }}](../../cloud-registry/). Чтобы загрузить образ, создайте локальный реестр:

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог `data-folder`.
  1. [Перейдите]({{ link-console-main }}/link/cloud-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cloud-registry }}**.
  1. Нажмите кнопку **{{ ui-key.yacloud.cloud-registry.action_registry-create }}**.
  1. Выберите формат реестра `Docker`.
  1. В поле **Тип реестра** выберите `Local`.
  1. Задайте имя реестра, например `datasphere-registry`.
  1. Нажмите кнопку **{{ ui-key.yacloud.common.create }}**.

{% endlist %}

### Создайте сервисный аккаунт для проекта {{ ml-platform-name }} {#create-sa}

{% list tabs group=instructions %}

- Консоль управления {#console}

   1. В [консоли управления]({{ link-console-main }}) выберите каталог `data-folder`.
   1. [Перейдите]({{ link-console-main }}/link/iam) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_iam }}**.
   1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-accounts.button_add }}**.
   1. Введите имя [сервисного аккаунта](../../iam/concepts/users/service-accounts.md), например `sa-for-datasphere`.
   1. Нажмите **{{ ui-key.yacloud.iam.folder.service-account.label_add-role }}** и назначьте сервисному аккаунту [роли](../../iam/concepts/access-control/roles.md):
      * `cloud-registry.artifacts.puller` — чтобы разрешить {{ ml-platform-name }} скачивать ваш Docker-образ для создания ноды.
      * `vpc.user` — для работы с сетью {{ ml-platform-name }}.
      * `datasphere.user` — чтобы отправлять запросы в ноду.

   1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-account.popup-robot_button_add }}**.

{% endlist %}

### Создайте API-ключ для сервисного аккаунта {#create-key}

Чтобы сервисный аккаунт мог [аутентифицироваться в {{ cloud-registry-full-name }}](../../cloud-registry/operations/docker/authentication.md), создайте для него API-ключ с областью действия `yc.cloud-registry.artifacts.pull`.

{% list tabs group=instructions %}

- Консоль управления {#console}

  1. В [консоли управления]({{ link-console-main }}) выберите каталог `data-folder`.
  1. [Перейдите]({{ link-console-main }}/link/iam) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_iam }}**.
  1. На панели слева выберите ![FaceRobot](../../_assets/console-icons/face-robot.svg) **{{ ui-key.yacloud.iam.label_service-accounts }}**.
  1. В открывшемся списке выберите сервисный аккаунт `sa-for-datasphere`.
  1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-account.overview.button_create-key-popup }}** на верхней панели.
  1. Выберите пункт **{{ ui-key.yacloud.iam.folder.service-account.overview.button_create_api_key }}**.
  1. В поле **{{ ui-key.yacloud.iam.folder.service-account.overview.field_key-scope }}** выберите `yc.cloud-registry.artifacts.pull`.
  1. Нажмите кнопку **{{ ui-key.yacloud.iam.folder.service-account.overview.popup-key_button_create }}**.
  1. Сохраните секретный ключ: после закрытия диалога его значение будет недоступно.

     {% note tip %}

     Секретный ключ понадобится позднее при создании секрета для доступа {{ ml-platform-name }} в {{ cloud-registry-name }}.

     {% endnote %}

{% endlist %}

## Подготовьте Docker-образ для развертывания сервиса {#docker}

Если у вас еще нет Docker, [установите](https://docs.docker.com/install/) его.

### Создайте Docker-образ {#create-docker}

1. Создайте папку, в которой будет храниться конфигурация Docker-образа и все необходимые файлы, например `/home/docker-images`.
1. Склонируйте [репозиторий на GitHub](https://github.com/yandex-cloud-examples/yc-datasphere-grpc-service-deploy) и поместите файлы в созданную папку.
1. Запустите [Docker Desktop](https://docs.docker.com/desktop/).
1. В командной оболочке перейдите в папку, где хранится созданный вами Dockerfile.

   ```bash
   cd docker-images
   ```

1. Соберите Docker-образ:

   ```bash
   docker build --platform linux/amd64 -t grpc-docker .
   ```

### Загрузите Docker-образ в {{ cloud-registry-name }} {#push-docker}

{% include [install cli](../../_includes/cli-install.md) %}

{% list tabs group=instructions %}

- CLI {#cli}

   1. [Задайте](../../cli/operations/profile/manage-properties.md) каталог `data-folder` каталогом по умолчанию:

      ```bash
      yc config set folder-id <идентификатор_каталога>
      ```

   1. [Аутентифицируйтесь в {{ cloud-registry-name }}](../../cloud-registry/operations/docker/authentication.md). Настройте Docker credential helper:

      ```bash
      yc cloud-registry configure-docker
      ```

      Команда добавит в файл `~/.docker/config.json` настройку `credHelpers` для домена `{{ cloud-registry }}`. После этого выполнять `docker login` не нужно.

   1. Получите список реестров каталога `data-folder`:

      ```bash
      yc cloud-registry registry list
      ```

      Идентификатор реестра понадобится вам на следующем шаге. Пример вывода команды:

      ```text
      +-----------------------+---------------------+--------+-------+----------------------+
      |          ID           |        NAME         |  KIND  | TYPE  |     MODIFIED AT      |
      +-----------------------+---------------------+--------+-------+----------------------+
      | cn155996f1ok2******** | datasphere-registry | DOCKER | LOCAL | 2026-12-22T09:12:19Z |
      +-----------------------+---------------------+--------+-------+----------------------+
      ```

   1. Загрузите Docker-образ в {{ cloud-registry-name }}, подставив идентификатор вашего реестра `datasphere-registry`:

      ```bash
      docker tag grpc-docker {{ cloud-registry }}/<идентификатор_реестра>/grpc:v1
      docker push {{ cloud-registry }}/<идентификатор_реестра>/grpc:v1
      ```

{% endlist %}

## Разверните сервис в {{ ml-platform-name }} {#deploy}

1. {% include [ui-find-community](../../_includes/datasphere/ui-find-community.md) %}
1. Выберите сообщество с привязанным платежным аккаунтом.
1. [Создайте проект](../../datasphere/operations/projects/create.md) `Node from Docker`.
1. [В настройках проекта](../../datasphere/operations/projects/update.md) укажите:
   *  **Каталог по умолчанию** — `data-folder`.
   *  **Сервисный аккаунт** — `sa-for-datasphere`.
1. [Создайте секрет](../../datasphere/operations/data/secrets.md) `api-key-for-sa`, хранящий значение секретного ключа API для сервисного аккаунта `sa-for-datasphere`.
1. Создайте ноду. Для этого на странице проекта в правом верхнем углу нажмите кнопку **Создать ресурс**. Во всплывающем окне выберите **Нода**. Укажите настройки ноды:
   1. В поле **Имя** введите имя ноды — `grpc`.
   1. В блоке **Образ Docker**:
      * **Тип** — выберите **Docker-образ**.
      * **Хранилище Docker-образов** — выберите **Другое**.
      * **Путь к образу** — задайте путь к образу {{ cloud-registry-name }} вида `{{ cloud-registry }}/<идентификатор_реестра>/<имя_образа>:<тег>`. Идентификатор реестра можно получить в CLI, выполнив команду `yc cloud-registry registry list`.
      * **Имя пользователя** — `api_key`.
      * **Секрет с паролем** — выберите `api-key-for-sa`.
   1. В блоке **Эндпоинт**:
      * **Тип** — выберите протокол **gRPC**.
      * **Порт** — 9875.
   1. Включите опцию **Телеметрия** и укажите:
      * **Тип** — выберите **{{ prometheus-name }}**.
      * **HTTP-адрес** — `/`.
      * **Порт** — 9875.
   1. Включите опцию **Проверка** и укажите:
      * **Тип** — выберите **gRPC**.
      * **Путь** — `echo.v1.Echo`.
      * **Порт** — 9875.
      * **Таймаут** — 1.
      * **Интервал** — 15.
      * **Неудачные проверки** — 3.
      * **Пройденные проверки** — 3.
   1. В блоке **Каталог** выберите каталог `data-folder`.
   1. В блоке **Обеспечение** выберите [конфигурацию](../../datasphere/concepts/configurations.md) `g1.1`.
   1. Нажмите кнопку **Создать**.

## Проверьте работу развернутого сервиса {#check-node}

{% list tabs %}

- gRPCurl

  1. {% include [find project](../../_includes/datasphere/ui-find-project.md) %}
  1. В списке ресурсов выберите **Нода**.
  1. Нажмите на созданную ноду `grpc`.
  1. Перейдите на вкладку **Запрос**.
  1. В поле **Path** введите `echo.v1.Echo/Reflect`.
  1. В поле входные значения введите `{"message": "Hello, world!"}`.
  1. Выполните полученную команду в терминале, подставив значение IAM-токена.
  
     Результат:
  
     ```json
     {
       "message": "Hello, world!"
     }
     ```

- Python

  Скрипт `client.py` выполняет запрос к ноде. Чтобы запустить его и проверить работу сервиса, откройте терминал в папке со скачанным репозиторием и выполните следующие команды:
  
  1. Создайте и активируйте виртуальное окружение Python:
  
     ```bash
     python -m venv venv && source venv/bin/activate
     ```
  
  1. Установите необходимые зависимости:
  
     ```bash
     pip install -r requirements.txt
     ```
  
  1. Сгенерируйте код gRPC сервисов из протофайлов:
  
     ```bash     
     python -m grpc_tools.protoc -I ./proto --python_out=. --grpc_python_out=. ./proto/echo/v1/echo.proto
     ```
  
  1. Укажите переменные окружения, подставив необходимые значения:
  
     ```bash
     export NODE_IAM=<IAM-токен>
     export FOLDER_ID=<идентификатор_каталога>
     export NODE_ID=<идентификатор_ноды>
     ```
  
  1. Выполните скрипт:
  
     ```bash
     python client.py
     ```

     Результат:

     ```
     Echo message: Hello, world!
     ```

{% endlist %}

## Как удалить созданные ресурсы {#clear-out}

{% include [node warning](../../_includes/datasphere/nodes-pricing-warn.md) %}

1. [Удалите](../../datasphere/operations/deploy/node-delete.md) ноду.
1. [Удалите](../../datasphere/operations/data/secrets.md#delete) секрет.
1. [Удалите](../../iam/operations/authentication/manage-api-keys.md#delete-api-key) API-ключ сервисного аккаунта.
1. [Удалите](../../cloud-registry/operations/artifacts/delete.md) Docker-образ.
1. Удалите реестр {{ cloud-registry-name }}:

   1. [Перейдите]({{ link-console-main }}/link/cloud-registry) в сервис **{{ ui-key.yacloud.iam.folder.dashboard.label_cloud-registry }}**.
   1. Выберите реестр `datasphere-registry`.
   1. Нажмите кнопку ![image](../../_assets/console-icons/ellipsis.svg) и выберите **{{ ui-key.yacloud.common.delete }}**.
   1. В открывшемся окне подтвердите удаление.